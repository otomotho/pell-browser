<script lang="ts">
  import { invoke } from "@tauri-apps/api/core";
  import { listen } from "@tauri-apps/api/event";
  import { getCurrentWindow } from "@tauri-apps/api/window";
  import { revealItemInDir } from "@tauri-apps/plugin-opener";
  import { relaunch } from "@tauri-apps/plugin-process";
  import { check, type Update } from "@tauri-apps/plugin-updater";
  import { onMount, tick } from "svelte";

  type Tab = {
    id: number;
    url: string;
    title: string;
    loaded: boolean;
    discarded: boolean;
    lastUsed: number;
    /// Tab group id, `null` when the tab is ungrouped.
    groupId: number | null;
    /// Opened in a throwaway WebView2 profile.
    private: boolean;
    /// The site's icon URL, when it declares one.
    favicon: string | null;
  };
  type TabGroup = {
    id: number;
    name: string;
    color: string;
    collapsed: boolean;
    /// Made by the automatic grouping, so it may be reorganized.
    auto: boolean;
  };
  type TabInfo = { id: number; url: string; title: string; finished: boolean; favicon: string | null };
  type HistoryEntry = { url: string; title: string; at: number };
  type Rect = { x: number; y: number; width: number; height: number };
  type SessionGroup = { name: string; color: string; collapsed: boolean; auto?: boolean };
  type Session = {
    tabs: string[];
    active: number | null;
    // Optional: sessions saved before tab groups existed have neither.
    groups?: SessionGroup[];
    tabGroups?: (number | null)[];
  };
  type ExtensionEntry = {
    folder: string;
    path: string;
    name: string;
    id: string | null;
    popup: string | null;
    icon: string | null;
  };
  type Pane = { id: number; rect: Rect };
  type Divider = { position: number; vertical: boolean };
  type NewWindowRequest = {
    tab: number;
    url: string;
    popup: boolean;
    width: number;
    height: number;
  };
  type PermissionAsk = { id: number; tab: number; origin: string; kind: string };
  type FindResult = { tab: number; count: number; active: number };
  type DownloadEntry = {
    id: number;
    tab: number;
    url: string;
    file: string;
    path: string;
    state: "started" | "finished" | "failed";
  };

  const GAP = 6; // pixels left between panes for the divider
  const MIN_RATIO = 0.15;
  const GROUP_COLORS = ["#5b8def", "#98c379", "#e5c07b", "#e06c75", "#c678dd", "#56b6c2"];

  let tabs: Tab[] = $state([]);
  let groups: TabGroup[] = $state([]);
  let nextGroupId = 1;
  let editingGroupId: number | null = $state(null);
  let editingGroupName = $state("");
  // True while a saved session is being reopened: no save until it is complete.
  let restoring = false;
  let activeId: number | null = $state(null);
  const activeFavicon = $derived(tabs.find((t) => t.id === activeId)?.favicon ?? null);
  let address = $state("");
  let blocked = $state(0);
  let host: HTMLDivElement;

  let sidebar = $state(localStorage.getItem("sidebar") !== "0");

  // The window has no system title bar: the chrome draws its own controls.
  const appWindow = getCurrentWindow();
  let maximized = $state(false);

  function minimizeWindow() {
    appWindow.minimize().catch(console.error);
  }

  function toggleMaximizeWindow() {
    appWindow.toggleMaximize().catch(console.error);
  }

  function closeWindow() {
    appWindow.close().catch(console.error);
  }

  async function toggleSidebar() {
    sidebar = !sidebar;
    localStorage.setItem("sidebar", sidebar ? "1" : "0");
    await tick();
    syncBounds();
  }

  // The overflow panel: everything that is not a daily control.

  // Background tabs are unloaded after this many seconds of inactivity.
  let sleepAfter = $state(Number(localStorage.getItem("sleep-after") ?? 600));

  // Sites the user keeps awake, whatever the timer says.
  let keepSites: string[] = $state(JSON.parse(localStorage.getItem("keep-sites") ?? "[]"));

  // Memory: what the app tree really uses, and the ceiling to stay under.
  let memory = $state(0);
  let budget = $state(Number(localStorage.getItem("memory-budget") ?? 0));

  // Split view: the panes on screen, in order, and how they are arranged.
  let paneIds: number[] = $state([]);
  let ratios: number[] = $state([]);
  let splitColumn = $state(false);
  // Where a dragged tab would land.
  let dropZone: "left" | "right" | "top" | "bottom" | "center" | null = $state(null);
  // The tab context menu.

  let showExtensions = $state(false);
  let extensionEntries: ExtensionEntry[] = $state([]);
  // Extension folders pinned to the toolbar, kept across launches.
  let pinnedExtensions: string[] = $state(readPinnedExtensions());
  // The pinned extension whose popup is currently open, if any.
  let popupFolder = $state<string | null>(null);

  function readPinnedExtensions(): string[] {
    try {
      const value = JSON.parse(localStorage.getItem("pinned-extensions") ?? "[]");
      return Array.isArray(value) ? value.filter((folder): folder is string => typeof folder === "string") : [];
    } catch {
      return [];
    }
  }

  const pinnedEntries = $derived(
    pinnedExtensions
      .map((folder) => extensionEntries.find((entry) => entry.folder === folder))
      .filter((entry): entry is ExtensionEntry => entry !== undefined),
  );

  // Ctrl+K: a palette that searches the open tabs by title or URL.
  let switcherOpen = $state(false);
  let switcherQuery = $state("");
  let switcherIndex = $state(0);
  let switcherInput = $state<HTMLInputElement>();

  const switcherResults = $derived(
    tabs.filter((tab) => {
      const query = switcherQuery.trim().toLowerCase();
      return (
        !query ||
        tab.title.toLowerCase().includes(query) ||
        tab.url.toLowerCase().includes(query)
      );
    }),
  );

  function openSwitcher() {
    switcherOpen = true;
    switcherQuery = "";
    switcherIndex = 0;
    tick().then(() => switcherInput?.focus());
  }

  function closeSwitcher() {
    switcherOpen = false;
  }

  async function switcherKey(event: KeyboardEvent) {
    const results = switcherResults;
    if (event.key === "Escape") {
      closeSwitcher();
      return;
    }
    if (event.key === "ArrowDown") {
      event.preventDefault();
      switcherIndex = (switcherIndex + 1) % Math.max(1, results.length);
      return;
    }
    if (event.key === "ArrowUp") {
      event.preventDefault();
      switcherIndex = Math.max(0, switcherIndex - 1);
      return;
    }
    if (event.key === "Enter") {
      event.preventDefault();
      const tab = results[switcherIndex];
      if (tab) {
        closeSwitcher();
        await activate(tab.id);
      }
    }
  }

  async function chooseSwitcherTab(id: number) {
    closeSwitcher();
    await activate(id);
  }
  let extensionInput = $state("");
  let extensionMessage = $state("");
  let extensionBusy = $state(false);

  let updateChecking = $state(false);
  let updateMessage = $state("");
  let pendingUpdate: Update | null = $state.raw(null);

  // History, bookmarks and address-bar suggestions.
  let showHistory = $state(false);
  let showBookmarks = $state(false);
  let historyQuery = $state("");
  let historyEntries: HistoryEntry[] = $state([]);
  let bookmarkEntries: HistoryEntry[] = $state([]);
  let suggestions: HistoryEntry[] = $state([]);
  let suggestionIndex = $state(-1);
  let suggestionsOpen = $state(false);
  let currentBookmarked = $state(false);

  // The permission bubble, and what was remembered per site and kind.
  let permission: PermissionAsk | null = $state(null);
  let permissionPolicy: Record<string, "allow" | "block"> = $state(
    JSON.parse(localStorage.getItem("permission-policy") ?? "{}"),
  );

  // Find bar, driven by WebView2's find session in the active tab.
  let findOpen = $state(false);
  let findQuery = $state("");
  let findCount = $state(0);
  let findActive = $state(-1);
  let sentQuery = "";
  let findTimer: ReturnType<typeof setTimeout> | undefined;
  let findInput = $state<HTMLInputElement>();
  let addressInput = $state<HTMLInputElement>();

  // Downloads reported by the engine's on_download hook.
  let showDownloads = $state(false);
  let downloads: DownloadEntry[] = $state([]);

  // URLs of recently closed tabs, for Ctrl+Shift+T (oldest first).
  let closedStack: string[] = [];

  let hostRect: Rect = $state({ x: 0, y: 0, width: 0, height: 0 });

  function measure() {
    const r = host.getBoundingClientRect();
    hostRect = { x: r.x, y: r.y, width: r.width, height: r.height };
  }

  function contentRect(): Rect {
    return hostRect;
  }

  function visibleIds(): number[] {
    return paneIds.filter((id) => tabs.some((tab) => tab.id === id));
  }

  function equalRatios(n: number): number[] {
    return Array.from({ length: n }, () => 1 / n);
  }

  /// Widths from the ratios, the last one taking the rounding remainder.
  function widths(total: number, n: number): number[] {
    const current = ratios.length === n ? ratios : equalRatios(n);
    const result = current.map((ratio) => total * ratio);
    result[n - 1] = total - result.slice(0, n - 1).reduce((a, b) => a + b, 0);
    return result;
  }

  function layoutModel(): { panes: Pane[]; dividers: Divider[] } {
    const ids = visibleIds();
    if (ids.length === 0) return { panes: [], dividers: [] };
    const r = hostRect;
    if (ids.length === 1) return { panes: [{ id: ids[0], rect: r }], dividers: [] };
    const total = (splitColumn ? r.height : r.width) - GAP * (ids.length - 1);
    const sizes = widths(total, ids.length);
    const panes: Pane[] = [];
    const dividers: Divider[] = [];
    let offset = splitColumn ? r.y : r.x;
    ids.forEach((id, i) => {
      const length = Math.max(1, Math.round(sizes[i]));
      panes.push({
        id,
        rect: splitColumn
          ? { x: r.x, y: Math.round(offset), width: r.width, height: length }
          : { x: Math.round(offset), y: r.y, width: length, height: r.height },
      });
      offset += sizes[i];
      if (i < ids.length - 1) {
        dividers.push({ position: offset, vertical: !splitColumn });
        offset += GAP;
      }
    });
    return { panes, dividers };
  }

  const model = $derived(layoutModel());

  async function applyLayout() {
    if (paneIds.length === 0) return;
    const entries = model.panes.filter((pane) => !tabs.find((t) => t.id === pane.id)?.discarded);
    await invoke("apply_layout", { entries });
  }

  function syncBounds() {
    measure();
    applyLayout().catch(console.error);
  }

  let saveTimer: ReturnType<typeof setTimeout> | undefined;
  function scheduleSave() {
    if (restoring) return;
    clearTimeout(saveTimer);
    saveTimer = setTimeout(() => {
      // Private tabs never touch the session.
      const savable = tabs.filter((t) => !t.private);
      const active = savable.findIndex((t) => t.id === activeId);
      const session: Session = {
        tabs: savable.map((t) => t.url),
        active: active >= 0 ? active : null,
        groups: groups.map(({ name, color, collapsed, auto }) => ({ name, color, collapsed, auto })),
        tabGroups: savable.map((t) => {
          if (t.groupId === null) return null;
          const index = groups.findIndex((g) => g.id === t.groupId);
          return index >= 0 ? index : null;
        }),
      };
      invoke("save_session", { session }).catch(console.error);
    }, 400);
  }

  /// The start page, served next to the app's own assets.
  function startUrl(): string {
    return new URL("start.html", location.href).href;
  }

  async function openTab(input = startUrl(), lazy = false, privateTab = false) {
    if (findOpen) closeFind();
    const info = await invoke<TabInfo>("open_tab", {
      input: lazy ? "about:blank" : input,
      rect: contentRect(),
      private: privateTab,
    });
    tabs.push({
      ...info,
      url: input,
      loaded: !lazy,
      discarded: false,
      lastUsed: Date.now(),
      groupId: null,
      private: privateTab,
      favicon: null,
    });
    autoGroupTabs();
    activeId = info.id;
    paneIds = [info.id];
    ratios = [];
    address = input.endsWith("/start.html") ? "" : input;
    scheduleSave();
  }

  async function activate(id: number) {
    const tab = tabs.find((t) => t.id === id);
    if (!tab) return;
    // The active tab must stay visible: expand its group when it is collapsed.
    if (tab.groupId !== null) {
      const group = groups.find((g) => g.id === tab.groupId);
      if (group?.collapsed) group.collapsed = false;
    }
    // A sleeping tab has no webview left: reopen it and take the new id.
    if (tab.discarded) {
      const info = await invoke<TabInfo>("open_tab", { input: tab.url, rect: contentRect() });
      tabs = tabs.map((t) =>
        t.id === id ? { ...t, id: info.id, discarded: false, loaded: true, lastUsed: Date.now() } : t,
      );
      activeId = info.id;
      address = tab.url;
      await invoke("activate_tab", { id: info.id, rect: contentRect() });
      await applyLayout();
      scheduleSave();
      return;
    }
    if (findOpen && id !== activeId) closeFind();
    if (!paneIds.includes(id)) {
      paneIds = [id];
      ratios = [];
    }
    activeId = id;
    tab.lastUsed = Date.now();
    address = tab.url;
    await invoke("activate_tab", { id, rect: contentRect() });
    if (!tab.loaded) {
      tab.loaded = true;
      await invoke("navigate_tab", { id, input: tab.url });
    }
    await applyLayout();
    scheduleSave();
  }

  async function closeTab(id: number) {
    if (findOpen && id === activeId) closeFind();
    const closing = tabs.find((t) => t.id === id);
    if (closing) {
      closedStack.push(closing.url);
      if (closedStack.length > 10) closedStack.shift();
    }
    // A sleeping tab is already gone from the engine.
    if (!closing?.discarded) await invoke("close_tab", { id });
    tabs = tabs.filter((t) => t.id !== id);
    // A group with no tab left goes away.
    groups = groups.filter((g) => tabs.some((t) => t.groupId === g.id));
    if (paneIds.includes(id)) {
      paneIds = paneIds.filter((other) => other !== id);
      ratios = equalRatios(paneIds.length);
    }
    if (activeId === id) {
      activeId = null;
      if (paneIds[0] !== undefined) await activate(paneIds[0]);
      else if (tabs.length > 0) await activate(tabs[tabs.length - 1].id);
    }
    // The last private tab closed: erase what it left on disk.
    if (!tabs.some((t) => t.private)) {
      invoke("wipe_private_profile").catch(console.error);
    }
    await applyLayout();
    scheduleSave();
  }

  async function toggleSplit() {
    if (activeId === null) return;
    if (paneIds.length > 1) {
      paneIds = [activeId];
      ratios = [];
    } else {
      const other = tabs.find((t) => t.id !== activeId);
      if (!other) return;
      paneIds = [activeId, other.id];
      ratios = equalRatios(2);
    }
    await invoke("activate_tab", { id: activeId, rect: contentRect() });
    await applyLayout();
  }

  async function addPane() {
    if (activeId === null || paneIds.length >= 4) return;
    const next = tabs.find((t) => !paneIds.includes(t.id));
    if (!next) return;
    const count = paneIds.length;
    const kept = ratios.length === count ? ratios.map((ratio) => (ratio * count) / (count + 1)) : [];
    paneIds = [...paneIds, next.id];
    ratios = [...(kept.length === count ? kept : equalRatios(count + 1)), 1 / (count + 1)];
    await applyLayout();
  }

  let drag: { index: number; start: number; startRatios: number[]; vertical: boolean } | null = null;

  function startDrag(event: PointerEvent, index: number, vertical: boolean) {
    drag = { index, start: vertical ? event.clientX : event.clientY, startRatios: [...ratios], vertical };
    (event.currentTarget as HTMLElement).setPointerCapture(event.pointerId);
  }

  function moveDrag(event: PointerEvent) {
    if (!drag) return;
    const count = visibleIds().length;
    if (count < 2) return;
    const total = (drag.vertical ? hostRect.width : hostRect.height) - GAP * (count - 1);
    const delta = ((drag.vertical ? event.clientX : event.clientY) - drag.start) / total;
    const next = [...drag.startRatios];
    const left = next[drag.index] + delta;
    const right = next[drag.index + 1] - delta;
    const index = drag.index;
    // Dragged to the edge: let that pane go.
    if (right < 0.06) {
      drag = null;
      detachPane(index + 1).catch(console.error);
      return;
    }
    if (left < 0.06) {
      drag = null;
      detachPane(index).catch(console.error);
      return;
    }
    if (left < MIN_RATIO || right < MIN_RATIO) return;
    next[drag.index] = left;
    next[drag.index + 1] = right;
    ratios = next;
    applyLayout().catch(console.error);
  }

  function endDrag() {
    drag = null;
  }

  /// Takes one pane out of the split.
  async function detachPane(index: number) {
    const id = visibleIds()[index];
    if (id === undefined) return;
    paneIds = paneIds.filter((pane) => pane !== id);
    if (activeId === id) {
      activeId = null;
      if (paneIds[0] !== undefined) await activate(paneIds[0]);
    }
    ratios = equalRatios(paneIds.length);
    await applyLayout();
  }

  /// Where a tab dropped on the page should go.
  function zoneAt(event: DragEvent): "left" | "right" | "top" | "bottom" | "center" {
    const r = contentRect();
    const x = (event.clientX - r.x) / r.width;
    const y = (event.clientY - r.y) / r.height;
    if (x < 0.2) return "left";
    if (x > 0.8) return "right";
    if (y < 0.2) return "top";
    if (y > 0.8) return "bottom";
    return "center";
  }

  function dragOver(event: DragEvent) {
    if (!event.dataTransfer?.types.includes("application/x-pell-tab")) return;
    event.preventDefault();
    dropZone = zoneAt(event);
  }

  function dragLeave() {
    dropZone = null;
  }

  async function dropTab(event: DragEvent) {
    event.preventDefault();
    const id = Number(event.dataTransfer?.getData("application/x-pell-tab"));
    const zone = dropZone;
    dropZone = null;
    if (!id || !zone) return;
    await placeTab(id, zone);
  }

  /// Puts a tab in the split, on the asked side (or just activates it).
  async function placeTab(id: number, zone: "left" | "right" | "top" | "bottom" | "center") {
    if (zone === "center") {
      await activate(id);
      return;
    }
    splitColumn = zone === "top" || zone === "bottom";
    if (!paneIds.includes(id)) {
      const at = zone === "left" || zone === "top" ? 0 : paneIds.length;
      const next = [...paneIds];
      next.splice(at, 0, id);
      paneIds = next.slice(0, 4);
      ratios = equalRatios(paneIds.length);
    }
    await activate(id);
  }

  function tabMenuAt(event: MouseEvent, id: number) {
    event.preventDefault();
    // A small floating menu at the pointer, clamped inside the window.
    const width = 220;
    const height = 272;
    const title = tabs.find((t) => t.id === id)?.title ?? "Tab";
    const query = new URLSearchParams({ tab: String(id), title });
    invoke("toggle_menu", {
      url: new URL(`menu.html?${query}`, location.href).href,
      x: Math.max(4, Math.min(event.clientX, window.innerWidth - width - 4)),
      y: Math.max(4, Math.min(event.clientY, window.innerHeight - height - 4)),
      width,
      height,
    }).catch(console.error);
  }

  /// Opens the menu panel under the overflow button (Zen's "..." menu).
  function toggleMenuPanel(event: MouseEvent) {
    const button = event.currentTarget as HTMLElement;
    const rect = button.getBoundingClientRect();
    const width = 300;
    const x = Math.max(8, Math.min(rect.right - width, window.innerWidth - width - 8));
    invoke("toggle_menu", {
      url: new URL("menu.html", location.href).href,
      x,
      y: 42,
      width,
      height: Math.min(620, window.innerHeight - 54),
    }).catch(console.error);
  }

  /// Opens the same address in a new tab, ready to be edited.
  async function duplicateTab(id: number) {
    const tab = tabs.find((t) => t.id === id);
    if (!tab) return;
    await openTab(tab.url);
    scheduleSave();
  }

  async function closeOthers(id: number) {
    for (const tab of [...tabs]) {
      if (tab.id !== id) await closeTab(tab.id);
    }
    await activate(id);
  }

  async function navigate(input: string) {
    const trimmed = input.trim();
    if (!trimmed) return;
    suggestionsOpen = false;
    suggestionIndex = -1;
    if (activeId === null) {
      await openTab(trimmed);
      return;
    }
    const tab = tabs.find((t) => t.id === activeId);
    if (tab) {
      tab.url = trimmed;
      tab.loaded = true;
    }
    await invoke("navigate_tab", { id: activeId, input: trimmed });
    scheduleSave();
  }

  async function go(event: Event) {
    event.preventDefault();
    await navigate(address);
  }

  async function back() {
    if (activeId !== null) await invoke("back_tab", { id: activeId });
  }

  async function forward() {
    if (activeId !== null) await invoke("forward_tab", { id: activeId });
  }

  async function reload() {
    if (activeId !== null) await invoke("reload_tab", { id: activeId });
  }

  async function hideSelectorNow(selector: string) {
    if (activeId === null || !selector) return;
    await invoke("hide_selector", { id: activeId, selector });
  }

  async function sleep() {
    if (activeId !== null) await invoke("suspend_tab", { id: activeId });
  }

  async function refreshExtensions() {
    extensionEntries = await invoke<ExtensionEntry[]>("extension_entries");
    // An extension removed from the folder earlier cannot stay pinned.
    const folders = new Set(extensionEntries.map((entry) => entry.folder));
    const kept = pinnedExtensions.filter((folder) => folders.has(folder));
    if (kept.length !== pinnedExtensions.length) {
      pinnedExtensions = kept;
      localStorage.setItem("pinned-extensions", JSON.stringify(kept));
    }
  }

  function isPinned(entry: ExtensionEntry) {
    return pinnedExtensions.includes(entry.folder);
  }

  function togglePin(entry: ExtensionEntry) {
    const wasPinned = isPinned(entry);
    pinnedExtensions = wasPinned
      ? pinnedExtensions.filter((folder) => folder !== entry.folder)
      : [...pinnedExtensions, entry.folder];
    localStorage.setItem("pinned-extensions", JSON.stringify(pinnedExtensions));
    if (wasPinned && popupFolder === entry.folder) popupFolder = null;
  }

  async function toggleExtensions() {
    showExtensions = !showExtensions;
    if (!showExtensions) return;
    await refreshExtensions();
  }

  async function openPopup(entry: ExtensionEntry) {
    if (!entry.id || !entry.popup) return;
    // Drawn over the page, like Chrome's extension popup; click again to close.
    const opened = await invoke<boolean>("toggle_extension_popup", {
      url: `chrome-extension://${entry.id}/${entry.popup}`,
      rect: contentRect(),
    });
    popupFolder = opened ? entry.folder : null;
  }

  /// Ask the updater endpoint (see tauri.conf.json) for a newer release.
  async function checkUpdates() {
    if (updateChecking) return;
    updateChecking = true;
    updateMessage = "Checking for updates...";
    try {
      const update = await check();
      if (update) {
        pendingUpdate = update;
        updateMessage = `Update ${update.version} available.`;
      } else {
        pendingUpdate = null;
        updateMessage = "Pell is up to date.";
      }
    } catch (error) {
      pendingUpdate = null;
      updateMessage = `Update check failed: ${error}`;
    } finally {
      updateChecking = false;
    }
  }

  /// Download and install the pending update, then restart into it.
  async function installUpdate() {
    const update = pendingUpdate;
    if (!update || updateChecking) return;
    updateChecking = true;
    updateMessage = `Downloading ${update.version}...`;
    try {
      await update.downloadAndInstall();
      await relaunch();
    } catch (error) {
      updateMessage = `Update failed: ${error}`;
    } finally {
      updateChecking = false;
    }
  }

  // Address-bar autocomplete, backed by the Rust history search.
  let suggestionTimer: ReturnType<typeof setTimeout> | undefined;

  function scheduleSuggestions(query: string) {
    clearTimeout(suggestionTimer);
    const trimmed = query.trim();
    if (!trimmed) {
      suggestions = [];
      suggestionsOpen = false;
      suggestionIndex = -1;
      return;
    }
    suggestionTimer = setTimeout(async () => {
      const found = await invoke<HistoryEntry[]>("search_history", {
        query: trimmed,
        limit: 8,
      });
      // The field may have changed while the search was in flight.
      if (address.trim() !== trimmed) return;
      suggestions = found;
      suggestionsOpen = suggestions.length > 0;
      suggestionIndex = -1;
    }, 120);
  }

  async function chooseSuggestion(entry: HistoryEntry) {
    address = entry.url;
    await navigate(entry.url);
  }

  function addressKeydown(event: KeyboardEvent) {
    if (suggestionsOpen && suggestions.length > 0) {
      if (event.key === "ArrowDown") {
        event.preventDefault();
        suggestionIndex = (suggestionIndex + 1) % suggestions.length;
        return;
      }
      if (event.key === "ArrowUp") {
        event.preventDefault();
        suggestionIndex = suggestionIndex <= 0 ? suggestions.length - 1 : suggestionIndex - 1;
        return;
      }
      if (event.key === "Escape") {
        suggestionsOpen = false;
        suggestionIndex = -1;
        return;
      }
      if (event.key === "Enter" && suggestionIndex >= 0) {
        event.preventDefault();
        chooseSuggestion(suggestions[suggestionIndex]);
        return;
      }
    }
    if (event.key === "Enter") {
      event.preventDefault();
      go(event);
    }
  }

  async function loadHistory(query = historyQuery) {
    historyEntries = await invoke<HistoryEntry[]>("search_history", {
      query,
      limit: 200,
    });
  }

  async function toggleHistory() {
    showHistory = !showHistory;
    if (showHistory) {
      showBookmarks = false;
      await loadHistory();
    }
  }

  async function loadBookmarks() {
    bookmarkEntries = await invoke<HistoryEntry[]>("list_bookmarks");
  }

  async function toggleBookmarks() {
    showBookmarks = !showBookmarks;
    if (showBookmarks) {
      showHistory = false;
      await loadBookmarks();
    }
  }

  async function clearHistory() {
    await invoke("clear_history");
    historyEntries = [];
    suggestions = [];
  }

  async function openSaved(entry: HistoryEntry) {
    showHistory = false;
    showBookmarks = false;
    await openTab(entry.url);
  }

  async function removeBookmark(entry: HistoryEntry) {
    await invoke("toggle_bookmark", { url: entry.url, title: entry.title });
    await loadBookmarks();
  }

  async function bookmarkCurrent() {
    if (activeId === null) return;
    const tab = tabs.find((t) => t.id === activeId);
    if (!tab) return;
    currentBookmarked = await invoke<boolean>("toggle_bookmark", {
      url: tab.url,
      title: tab.title,
    });
    if (showBookmarks) await loadBookmarks();
  }

  // Keeps the star in sync with the active tab.
  $effect(() => {
    const tab = tabs.find((t) => t.id === activeId);
    const url = tab?.url ?? "";
    if (!url) {
      currentBookmarked = false;
      return;
    }
    invoke<boolean>("is_bookmarked", { url })
      .then((value) => (currentBookmarked = value))
      .catch(console.error);
  });

  async function installExtension(event: Event) {
    event.preventDefault();
    const input = extensionInput.trim();
    if (!input || extensionBusy) return;
    extensionBusy = true;
    extensionMessage = "Downloading and unpacking...";
    try {
      const id = await invoke<string>("install_extension", { input });
      extensionMessage = `Installed ${id}. Restart to load it.`;
      extensionInput = "";
      await refreshExtensions();
    } catch (error) {
      extensionMessage = `Install failed: ${error}`;
    } finally {
      extensionBusy = false;
    }
  }

  async function removeExtension(entry: ExtensionEntry) {
    const confirmed = confirm(
      `Remove "${entry.name}"?\n\nThis deletes ${entry.path} and cannot be undone.`,
    );
    if (!confirmed) return;
    try {
      await invoke("remove_extension", { folder: entry.folder });
      extensionMessage = `Removed ${entry.name}. Restart to unload it.`;
      await refreshExtensions();
    } catch (error) {
      extensionMessage = `Remove failed: ${error}`;
    }
  }

  async function revealExtension(entry: ExtensionEntry) {
    try {
      await revealItemInDir(entry.path);
    } catch (error) {
      extensionMessage = `Could not open the folder: ${error}`;
    }
  }

  async function restartApp() {
    await invoke("restart_app");
  }

  // Tab groups: a group is a named, coloured bucket of tabs. Ungrouped tabs
  // render first, then each group with its tabs (collapsible).

  // Automatic grouping by what a tab is for, without any AI:
  // a small table of sites and words decides the category.
  const CATEGORIES: { name: string; color: string; match: RegExp }[] = [
    {
      name: "Dev",
      color: "#5b8def",
      match: /github|gitlab|stackoverflow|docs\.rs|crates\.io|npmjs|localhost|127\.0\.0\.1|developer\./,
    },
    { name: "Videos", color: "#e05b5b", match: /youtube|netflix|twitch|vimeo|dailymotion/ },
    { name: "Mail", color: "#c9a227", match: /gmail|outlook|proton|mail\./ },
    {
      name: "Shopping",
      color: "#3fa66a",
      match: /amazon|ebay|aliexpress|etsy|cdiscount|fnac|shopify/,
    },
    {
      name: "Social",
      color: "#9b5be0",
      match: /twitter|x\.com|reddit|linkedin|instagram|facebook|tiktok|discord/,
    },
    { name: "Medias", color: "#2aa198", match: /spotify|soundcloud|deezer|jellyfin|plex/ },
    { name: "Lecture", color: "#8a8a93", match: /wikipedia|medium|substack|notion/ },
  ];

  let autoGroups = $state(localStorage.getItem("auto-groups") !== "0");

  function categoryFor(url: string) {
    return CATEGORIES.find((category) => category.match.test(url)) ?? null;
  }

  /// Puts every ungrouped tab in the group of its category.
  /// Never moves a tab out of a group the user made.
  function autoGroupTabs() {
    if (!autoGroups) return;
    let changed = false;
    for (const tab of tabs) {
      const current = groups.find((g) => g.id === tab.groupId);
      // A group the user made by hand is never reorganized.
      if (current && !current.auto) continue;
      const category = categoryFor(tab.url);
      if (!category) {
        if (current?.auto) {
          tab.groupId = null;
          changed = true;
        }
        continue;
      }
      if (current?.name === category.name) continue;
      let group = groups.find((g) => g.name === category.name && g.auto);
      if (!group) {
        group = makeGroup(category.name, true);
        group.color = category.color;
        // A fresh auto group stays folded: one slim line, not a wall of tabs.
        group.collapsed = true;
      }
      tab.groupId = group.id;
      changed = true;
    }
    if (changed) {
      groups = groups.filter((g) => tabs.some((t) => t.groupId === g.id));
      scheduleSave();
    }
  }

  function toggleAutoGroups() {
    autoGroups = !autoGroups;
    localStorage.setItem("auto-groups", autoGroups ? "1" : "0");
    if (autoGroups) autoGroupTabs();
  }

  function makeGroup(name: string, auto = false): TabGroup {
    groups.push({
      id: nextGroupId++,
      name,
      color: GROUP_COLORS[groups.length % GROUP_COLORS.length],
      collapsed: false,
      auto,
    });
    return groups[groups.length - 1];
  }

  function ungroupedTabs(): Tab[] {
    return tabs.filter((t) => t.groupId === null || !groups.some((g) => g.id === t.groupId));
  }

  function tabsInGroup(groupId: number): Tab[] {
    return tabs.filter((t) => t.groupId === groupId);
  }

  /// Tabs to render under a group header: all of them, or only the active one
  /// while the group is collapsed, so the active tab never disappears.
  function visibleGroupTabs(groupId: number): Tab[] {
    const members = tabsInGroup(groupId);
    const group = groups.find((g) => g.id === groupId);
    if (!group?.collapsed) return members;
    return members.filter((t) => t.id === activeId);
  }

  function newGroupFromActive() {
    const tab = tabs.find((t) => t.id === activeId);
    if (!tab) return;
    const group = makeGroup(`Group ${groups.length + 1}`);
    tab.groupId = group.id;
    startRename(group);
    scheduleSave();
  }

  function toggleGroup(groupId: number) {
    const group = groups.find((g) => g.id === groupId);
    if (!group) return;
    group.collapsed = !group.collapsed;
    scheduleSave();
  }

  function ungroup(groupId: number) {
    for (const tab of tabs) if (tab.groupId === groupId) tab.groupId = null;
    groups = groups.filter((g) => g.id !== groupId);
    if (editingGroupId === groupId) editingGroupId = null;
    scheduleSave();
  }

  function startRename(group: TabGroup) {
    editingGroupId = group.id;
    editingGroupName = group.name;
  }

  function commitRename() {
    if (editingGroupId === null) return;
    const group = groups.find((g) => g.id === editingGroupId);
    if (group) {
      const name = editingGroupName.trim();
      if (name) group.name = name;
    }
    editingGroupId = null;
    scheduleSave();
  }

  function cancelRename() {
    editingGroupId = null;
  }

  function focusOnMount(node: HTMLInputElement) {
    node.focus();
    node.select();
  }

  function hostOf(url: string): string | null {
    try {
      const parsed = new URL(url);
      if (parsed.protocol !== "http:" && parsed.protocol !== "https:") return null;
      return parsed.hostname.replace(/^www\./, "");
    } catch {
      return null;
    }
  }

  /// One click: every web tab joins a group named after its hostname.
  function groupBySite() {
    for (const tab of tabs) {
      const site = hostOf(tab.url);
      if (!site) {
        tab.groupId = null;
        continue;
      }
      const existing = groups.find((g) => g.name.toLowerCase() === site.toLowerCase());
      tab.groupId = (existing ?? makeGroup(site)).id;
    }
    // Manual groups that ended up empty are dropped.
    groups = groups.filter((g) => tabs.some((t) => t.groupId === g.id));
    scheduleSave();
  }

  async function answerPermission(allow: boolean, remember: boolean) {
    if (!permission) return;
    if (remember) {
      permissionPolicy[`${permission.origin}|${permission.kind}`] = allow ? "allow" : "block";
      localStorage.setItem("permission-policy", JSON.stringify(permissionPolicy));
    }
    const id = permission.id;
    permission = null;
    await invoke("resolve_permission", { id, allow });
  }

  async function restoreSession() {
    const session = await invoke<Session | null>("load_session");
    if (!session || session.tabs.length === 0) {
      await openTab();
      return;
    }
    restoring = true;
    try {
      for (const url of session.tabs) {
        await openTab(url, true);
      }
      groups = (session.groups ?? []).map((group) => ({
        id: nextGroupId++,
        name: group.name || "Group",
        color: group.color || GROUP_COLORS[0],
        collapsed: !!group.collapsed,
        auto: !!group.auto,
      }));
      const indices = session.tabGroups ?? [];
      tabs = tabs.map((tab, index) => {
        const groupIndex = indices[index];
        if (groupIndex === null || groupIndex === undefined) return tab;
        const group = groups[groupIndex];
        return group ? { ...tab, groupId: group.id } : tab;
      });
      const index = Math.min(session.active ?? 0, tabs.length - 1);
      await activate(tabs[index].id);
    } finally {
      restoring = false;
    }
    scheduleSave();
  }

  function focusAddress() {
    addressInput?.focus();
    addressInput?.select();
  }

  async function newTab() {
    await openTab();
    await tick();
    focusAddress();
  }

  async function cycleTab(delta: number) {
    if (tabs.length < 2) return;
    const index = tabs.findIndex((t) => t.id === activeId);
    const next = (index + delta + tabs.length) % tabs.length;
    await activate(tabs[next].id);
  }

  async function jumpToTab(position: number) {
    const tab = tabs[position];
    if (tab) await activate(tab.id);
  }

  async function reopenClosed() {
    const url = closedStack.pop();
    if (url) await openTab(url);
  }

  async function closeActive() {
    if (activeId !== null) await closeTab(activeId);
  }

  function openFind() {
    if (activeId === null) return;
    findOpen = true;
    findQuery = "";
    sentQuery = "";
    findCount = 0;
    findActive = -1;
    tick().then(() => findInput?.focus());
  }

  function closeFind() {
    findOpen = false;
    findQuery = "";
    sentQuery = "";
    findCount = 0;
    findActive = -1;
    clearTimeout(findTimer);
    if (activeId !== null) invoke("stop_find", { id: activeId }).catch(console.error);
  }

  // Typing in the find bar starts (or restarts) the search, debounced.
  function runFind() {
    if (!findOpen || activeId === null) return;
    const query = findQuery;
    clearTimeout(findTimer);
    if (!query) {
      sentQuery = "";
      invoke("stop_find", { id: activeId }).catch(console.error);
      return;
    }
    findTimer = setTimeout(() => {
      sentQuery = query;
      invoke("find_in_page", { id: activeId, query, forward: true }).catch(console.error);
    }, 120);
  }

  function stepFind(forward: boolean) {
    if (!findOpen || activeId === null || !findQuery) return;
    clearTimeout(findTimer);
    sentQuery = findQuery;
    invoke("find_in_page", { id: activeId, query: findQuery, forward }).catch(console.error);
  }

  // Chrome shortcuts. They only fire while the chrome webview has focus:
  // once a page (child webview) is clicked, keys go to the page instead.
  function onKeydown(event: KeyboardEvent) {
    if (!(event.ctrlKey || event.metaKey)) return;
    const key = event.key.toLowerCase();
    let handled = true;
    if (event.shiftKey && key === "t") void reopenClosed();
    else if (event.shiftKey && key === "n") void openTab("about:blank", false, true);
    else if (event.shiftKey && key === "b") void toggleBookmarks().catch(console.error);
    else if (event.shiftKey && key === "tab") void cycleTab(-1);
    else if (key === "tab") void cycleTab(1);
    else if (key === "t") void newTab();
    else if (key === "w") void closeActive();
    else if (key === "l") focusAddress();
    else if (key === "k") openSwitcher();
    else if (key === "y") void toggleHistory().catch(console.error);
    else if (key === "f") {
      if (findOpen) findInput?.focus();
      else openFind();
    } else if (/^[1-9]$/.test(key)) void jumpToTab(Number(key) - 1);
    else handled = false;
    if (handled) {
      event.preventDefault();
      event.stopPropagation();
    }
  }

  function siteOf(url: string): string {
    try {
      return new URL(url).hostname;
    } catch {
      return "";
    }
  }

  function keepActiveSite() {
    const tab = tabs.find((t) => t.id === activeId);
    if (!tab) return;
    const host = siteOf(tab.url);
    if (!host) return;
    keepSites = keepSites.includes(host)
      ? keepSites.filter((kept) => kept !== host)
      : [...keepSites, host];
    localStorage.setItem("keep-sites", JSON.stringify(keepSites));
  }

  /// Whether a tab may be unloaded right now: no kept site, download or sound.
  async function canSleep(tab: Tab): Promise<boolean> {
    if (keepSites.includes(siteOf(tab.url))) return false;
    if (downloads.some((d) => d.tab === tab.id && d.state === "started")) return false;
    if (await invoke<boolean>("tab_playing_audio", { id: tab.id }).catch(() => false)) return false;
    return true;
  }

  async function sleepTab(id: number) {
    await invoke("discard_tab", { id });
    tabs = tabs.map((t) => (t.id === id ? { ...t, discarded: true, loaded: false } : t));
  }

  async function discardIdleTabs() {
    memory = await invoke<number>("memory_usage").catch(() => memory);

    if (sleepAfter > 0) {
      const visible = new Set(visibleIds());
      for (const tab of [...tabs]) {
        if (visible.has(tab.id) || tab.discarded) continue;
        if (Date.now() - tab.lastUsed < sleepAfter * 1000) continue;
        if (!(await canSleep(tab))) continue;
        await sleepTab(tab.id);
      }
    }

    if (budget > 0) {
      // Least recently used first, until the app fits under its ceiling.
      const visible = new Set(visibleIds());
      const skipped = new Set<number>();
      while (memory > budget * 1024 * 1024) {
        const next = [...tabs]
          .filter((t) => !visible.has(t.id) && !t.discarded && !skipped.has(t.id))
          .sort((a, b) => a.lastUsed - b.lastUsed)[0];
        if (!next) break;
        if (!(await canSleep(next))) {
          skipped.add(next.id);
          continue;
        }
        await sleepTab(next.id);
        memory = await invoke<number>("memory_usage").catch(() => memory);
      }
    }
  }

  /// Unloads every tab that is not on screen right now.
  async function sleepTheRest() {
    const visible = new Set(visibleIds());
    for (const tab of [...tabs]) {
      if (visible.has(tab.id) || tab.discarded) continue;
      await sleepTab(tab.id);
    }
  }

  /// Actions sent by the menu panel, a webview drawn over the page.
  async function runMenuAction(action: string) {
    const [name, value] = action.split(":");
    switch (name) {
      case "new-tab":
        await newTab();
        break;
      case "new-private":
        await openTab("about:blank", false, true);
        break;
      case "extensions":
        await toggleExtensions();
        break;
      case "history":
        await toggleHistory();
        break;
      case "bookmarks":
        await toggleBookmarks();
        break;
      case "downloads":
        showDownloads = !showDownloads;
        break;
      case "new-group":
        newGroupFromActive();
        break;
      case "group-by-site":
        groupBySite();
        break;
      case "auto-groups":
        toggleAutoGroups();
        break;
      case "sidebar":
        await toggleSidebar();
        break;
      case "split":
        await toggleSplit();
        break;
      case "add-pane":
        await addPane();
        break;
      case "sleep":
        await sleep();
        break;
      case "sleep-rest":
        await sleepTheRest();
        break;
      case "keep-site":
        keepActiveSite();
        break;
      case "hide":
        await hideSelectorNow(value);
        break;
      case "sleep-after":
        sleepAfter = Number(value);
        break;
      case "memory-budget":
        budget = Number(value);
        break;
      case "check-updates":
        await checkUpdates();
        break;
      case "install-update":
        await installUpdate();
        break;
      // Actions from the tab's context menu carry the tab id.
      case "ctx-left":
        await placeTab(Number(value), "left");
        break;
      case "ctx-right":
        await placeTab(Number(value), "right");
        break;
      case "ctx-above":
        await placeTab(Number(value), "top");
        break;
      case "ctx-below":
        await placeTab(Number(value), "bottom");
        break;
      case "ctx-duplicate":
        await duplicateTab(Number(value));
        break;
      case "ctx-close":
        await closeTab(Number(value));
        break;
      case "ctx-close-others":
        await closeOthers(Number(value));
        break;
    }
  }

  onMount(() => {
    measure();
    restoreSession().catch(console.error);
    refreshExtensions().catch(console.error);
    invoke<number>("memory_usage").then((bytes) => (memory = bytes)).catch(console.error);
    invoke<number>("blocked_count").then((count) => (blocked = count)).catch(console.error);

    const observer = new ResizeObserver(syncBounds);
    observer.observe(host);
    const idleTimer = setInterval(discardIdleTabs, 15_000);
    window.addEventListener("resize", syncBounds);
    window.addEventListener("keydown", onKeydown);
    appWindow.isMaximized().then((value) => (maximized = value)).catch(console.error);
    const stopWindowResize = appWindow.onResized(() => {
      appWindow.isMaximized().then((value) => (maximized = value)).catch(console.error);
    });

    const stopTabUpdates = listen<TabInfo>("tab-updated", (event) => {
      tabs = tabs.map((t) =>
        t.id === event.payload.id
          ? {
              ...t,
              title: event.payload.title,
              url: t.loaded ? event.payload.url : t.url,
              favicon: event.payload.favicon ?? t.favicon,
            }
          : t,
      );
      if (activeId === event.payload.id)
        address = event.payload.url.endsWith("/start.html") ? "" : event.payload.url;
      autoGroupTabs();
      // Only a finished page load is a visit: `tab-updated` fires on start too.
      // Private tabs leave no trace in the history.
      const isPrivate = tabs.find((t) => t.id === event.payload.id)?.private ?? false;
      if (!isPrivate && event.payload.finished && /^https?:/.test(event.payload.url)) {
        invoke("record_visit", {
          url: event.payload.url,
          title: event.payload.title,
        }).catch(console.error);
      }
      scheduleSave();
    });
    const stopAdUpdates = listen<number>("ad-blocked", () => {
      blocked += 1;
    });
    // target=_blank / window.open from a page: the engine denied the OS
    // window, the chrome opens a tab instead.
    const stopNewWindows = listen<NewWindowRequest>("new-window", (event) => {
      const { url, popup, width, height } = event.payload;
      // window.open with a size is a popup; a plain target=_blank is a tab.
      if (popup && url.startsWith("chrome-extension://")) {
        // Extension popups belong over the page, not in a window.
        invoke("toggle_extension_popup", { url, rect: contentRect() }).catch(console.error);
      } else if (popup) {
        invoke("open_popup", { url, width, height }).catch(console.error);
      } else {
        openTab(url).catch(console.error);
      }
    });
    const stopFindResults = listen<FindResult>("find-result", (event) => {
      if (!findOpen || event.payload.tab !== activeId) return;
      findCount = event.payload.count;
      findActive = event.payload.active;
    });
    const stopDownloads = listen<DownloadEntry>("download-updated", (event) => {
      const item = event.payload;
      const index = downloads.findIndex((entry) => entry.id === item.id);
      if (index >= 0) downloads[index] = item;
      else downloads = [item, ...downloads];
    });
    // A site asks for camera, notifications...: answer silently if the choice
    // was remembered, otherwise show the bubble.
    const stopPermissions = listen<PermissionAsk>("permission-request", (event) => {
      const request = event.payload;
      const decision = permissionPolicy[`${request.origin}|${request.kind}`];
      if (decision) {
        invoke("resolve_permission", { id: request.id, allow: decision === "allow" }).catch(
          console.error,
        );
        return;
      }
      permission = request;
    });
    // The menu panel is a webview over the page; it only sends action names.
    const stopMenuActions = listen<string>("menu-action", (event) => {
      runMenuAction(event.payload).catch(console.error);
    });

    return () => {
      observer.disconnect();
      clearInterval(idleTimer);
      window.removeEventListener("resize", syncBounds);
      window.removeEventListener("keydown", onKeydown);
      stopWindowResize.then((unlisten) => unlisten());
      stopTabUpdates.then((unlisten) => unlisten());
      stopAdUpdates.then((unlisten) => unlisten());
      stopNewWindows.then((unlisten) => unlisten());
      stopFindResults.then((unlisten) => unlisten());
      stopDownloads.then((unlisten) => unlisten());
      stopPermissions.then((unlisten) => unlisten());
      stopMenuActions.then((unlisten) => unlisten());
    };
  });
</script>
{#snippet newTabButton(vertical: boolean)}
  {#if vertical}
    <button id="new-tab" class="new-tab-row" type="button" onclick={() => newTab()} title="New tab (Ctrl+T)">
      <svg viewBox="0 0 18 18" width="16" height="16" fill="none" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" aria-hidden="true">
        <path d="M9 3.5v11M3.5 9h11" />
      </svg>
      <span>New Tab</span>
    </button>
  {:else}
    <button id="new-tab" class="new" type="button" onclick={() => newTab()} title="New tab (Ctrl+T)" aria-label="New tab">+</button>
  {/if}
{/snippet}

{#snippet tabButton(tab: Tab)}
  <button
    class="tab"
    class:active={tab.id === activeId}
    class:split={paneIds.length > 1 && paneIds.includes(tab.id)}
    class:sleeping={tab.discarded}
    class:private={tab.private}
    type="button"
    draggable="true"
    ondragstart={(e) => {
      e.dataTransfer?.setData("application/x-pell-tab", String(tab.id));
      if (e.dataTransfer) e.dataTransfer.effectAllowed = "move";
    }}
    oncontextmenu={(e) => tabMenuAt(e, tab.id)}
    onclick={() => activate(tab.id)}
    onmousedown={(e) => {
      if (e.button === 1) e.preventDefault();
    }}
    onauxclick={(e) => {
      // Middle click closes the tab.
      if (e.button === 1) {
        e.preventDefault();
        closeTab(tab.id);
      }
    }}
    title={tab.discarded ? `${tab.url} (asleep)` : tab.url}
  >
    {#if tab.favicon}
      <img class="favicon" src={tab.favicon} alt="" draggable="false" />
    {:else}
      <span class="favicon fallback">{(tab.title || "?").charAt(0).toUpperCase()}</span>
    {/if}
    {#if tab.private}<span class="badge" title="Private tab">P</span>{/if}
    {#if tab.discarded}<span class="zzz" title="Asleep">z</span>{/if}
    <span class="title">{tab.title || "New tab"}</span>
    <span
      class="close"
      role="button"
      tabindex="0"
      aria-label="Close tab"
      onclick={(e) => {
        e.stopPropagation();
        closeTab(tab.id);
      }}
      onkeydown={(e) => e.key === "Enter" && closeTab(tab.id)}
    >
      <svg viewBox="0 0 10 10" width="10" height="10" fill="none" stroke="currentColor" stroke-width="1.4" stroke-linecap="round" aria-hidden="true">
        <path d="M1.6 1.6l6.8 6.8M8.4 1.6l-6.8 6.8" />
      </svg>
    </span>
  </button>
{/snippet}

{#snippet groupHeader(group: TabGroup)}
  <div class="group-head" style="--group-color: {group.color}">
    <button
      class="group-toggle"
      type="button"
      onclick={() => toggleGroup(group.id)}
      title={group.collapsed ? "Expand group" : "Collapse group"}
      aria-label={group.collapsed ? "Expand group" : "Collapse group"}
    >
      <svg class="chev" class:open={!group.collapsed} viewBox="0 0 16 16" width="12" height="12" fill="none" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
        <path d="M5.5 3.5 10 8l-4.5 4.5" />
      </svg>
    </button>
    <span class="group-dot" style="background: {group.color}"></span>
    {#if editingGroupId === group.id}
      <input
        class="group-rename"
        bind:value={editingGroupName}
        use:focusOnMount
        spellcheck="false"
        onkeydown={(e) => {
          if (e.key === "Enter") {
            e.preventDefault();
            commitRename();
          } else if (e.key === "Escape") {
            e.preventDefault();
            cancelRename();
          }
        }}
        onblur={commitRename}
      />
    {:else}
      <button class="group-name" type="button" onclick={() => toggleGroup(group.id)}>{group.name}</button>
    {/if}
    <span class="group-count">{tabsInGroup(group.id).length}</span>
    <button class="group-action" type="button" onclick={() => startRename(group)} title="Rename group" aria-label="Rename group">
      <svg viewBox="0 0 16 16" width="12" height="12" fill="none" stroke="currentColor" stroke-width="1.3" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
        <path d="M11.2 2.6a1.5 1.5 0 0 1 2.1 2.1L6 12l-3 .8.8-3z" />
      </svg>
    </button>
    <button class="group-action" type="button" onclick={() => ungroup(group.id)} title="Ungroup" aria-label="Ungroup">
      <svg viewBox="0 0 16 16" width="12" height="12" fill="none" stroke="currentColor" stroke-width="1.4" stroke-linecap="round" aria-hidden="true">
        <path d="M4 4l8 8M12 4l-8 8" />
      </svg>
    </button>
  </div>
{/snippet}

{#snippet sideTabList()}
  {@render newTabButton(true)}
  {#each ungroupedTabs() as tab (tab.id)}
    {@render tabButton(tab)}
  {/each}
  {#each groups as group (group.id)}
    <div class="group" style="--group-color: {group.color}">
      {@render groupHeader(group)}
      {#if visibleGroupTabs(group.id).length > 0}
        <div class="group-tabs">
          {#each visibleGroupTabs(group.id) as tab (tab.id)}
            {@render tabButton(tab)}
          {/each}
        </div>
      {/if}
    </div>
  {/each}
{/snippet}

{#snippet topTabList()}
  {#each ungroupedTabs() as tab (tab.id)}
    {@render tabButton(tab)}
  {/each}
  {#each groups as group (group.id)}
    <span class="group-run" class:open={!group.collapsed} style="--group-color: {group.color}">
      <button
        class="group-chip"
        type="button"
        onclick={() => toggleGroup(group.id)}
        title={group.collapsed ? `Expand ${group.name}` : `Collapse ${group.name}`}
      >
        <span class="group-dot" style="background: {group.color}"></span>
        <span class="group-chip-name">{group.name}</span>
        <span class="group-count">{tabsInGroup(group.id).length}</span>
      </button>
      {#each visibleGroupTabs(group.id) as tab (tab.id)}
        {@render tabButton(tab)}
      {/each}
    </span>
  {/each}
  {@render newTabButton(false)}
  <button id="new-private" class="new" type="button" onclick={() => openTab("about:blank", false, true)} title="New private tab" aria-label="New private tab">P</button>
{/snippet}

<div class="shell" class:no-sidebar={!sidebar}>
  {#if sidebar}
    <aside class="side">
      <div class="side-top" data-tauri-drag-region>
        <button
          id="sidebar-toggle"
          class="tb-btn"
          type="button"
          onclick={() => toggleSidebar()}
          title="Hide sidebar"
          aria-label="Hide sidebar"
        >
          <svg viewBox="0 0 18 18" width="16" height="16" fill="none" aria-hidden="true">
            <rect x="1.6" y="2.6" width="14.8" height="12.8" rx="2.8" fill="none" stroke="currentColor" stroke-width="1.3" />
            <path d="M6.4 3.2v11.6" stroke="currentColor" stroke-width="1.3" />
            <path d="M3.4 5.2c0-.9.7-1.6 1.6-1.6h.5v10.8h-.5c-.9 0-1.6-.7-1.6-1.6z" fill="currentColor" />
          </svg>
        </button>
      </div>
      <div class="workspace-head" data-tauri-drag-region>
        <span class="workspace-name" data-tauri-drag-region>Space</span>
      </div>
      <div class="workspace-sep"></div>
      <div class="side-tabs" data-tauri-drag-region>
        {@render sideTabList()}
      </div>
      <div class="side-foot">
        <button
          id="library-button"
          class="tb-btn"
          type="button"
          onclick={() => toggleHistory().catch(console.error)}
          title="History (Ctrl+Y)"
          aria-label="History"
        >
          <svg viewBox="0 0 18 18" width="17" height="17" fill="currentColor" aria-hidden="true">
            <path d="M13.9 2.1a.9.9 0 0 1 1.3 1.3L11.7 7 10 5.3z" />
            <path d="M9.3 6.4l2.3 2.3c-.2 2.1-1.6 4.2-3.7 5.2-1.1.6-2.3.8-3.2.9-.6.1-1-.4-.8-.9.4-1.2.6-2.2.9-3.2.4-1.4 1.2-2.3 2.1-3 .7-.6 1.5-1 2.4-1.3z" />
          </svg>
        </button>
        <button
          id="new-tab-bottom"
          class="tb-btn"
          type="button"
          onclick={() => newTab()}
          title="New tab (Ctrl+T)"
          aria-label="New tab"
        >
          <svg viewBox="0 0 18 18" width="17" height="17" fill="none" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" aria-hidden="true">
            <path d="M9 3.5v11M3.5 9h11" />
          </svg>
        </button>
      </div>
    </aside>
  {/if}

  <div class="main">
    {#if !sidebar}
      <nav class="tabs" aria-label="Tabs">{@render topTabList()}</nav>
    {/if}

    <div class="bar" data-tauri-drag-region>
      {#if !sidebar}
        <button
          id="sidebar-open"
          class="tb-btn"
          type="button"
          onclick={() => toggleSidebar()}
          title="Show sidebar"
          aria-label="Show sidebar"
        >
          <svg viewBox="0 0 18 18" width="16" height="16" fill="none" aria-hidden="true">
            <rect x="1.6" y="2.6" width="14.8" height="12.8" rx="2.8" fill="none" stroke="currentColor" stroke-width="1.3" />
            <path d="M6.4 3.2v11.6" stroke="currentColor" stroke-width="1.3" />
            <path d="M3.4 5.2c0-.9.7-1.6 1.6-1.6h.5v10.8h-.5c-.9 0-1.6-.7-1.6-1.6z" fill="currentColor" />
          </svg>
        </button>
      {/if}
      <button id="back" class="tb-btn nav-btn" type="button" onclick={back} disabled={activeId === null} title="Back" aria-label="Back">
        <svg viewBox="0 0 18 18" width="18" height="18" fill="none" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
          <path d="M9.2 3.4 3.6 9l5.6 5.6M4.2 9h10.2" />
        </svg>
      </button>
      <button id="forward" class="tb-btn nav-btn" type="button" onclick={forward} disabled={activeId === null} title="Forward" aria-label="Forward">
        <svg viewBox="0 0 18 18" width="18" height="18" fill="none" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
          <path d="M8.8 3.4 14.4 9l-5.6 5.6M13.8 9H3.6" />
        </svg>
      </button>
      <button id="reload" class="tb-btn nav-btn" type="button" onclick={reload} disabled={activeId === null} title="Reload" aria-label="Reload">
        <svg viewBox="0 0 18 18" width="18" height="18" fill="none" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
          <path d="M14.7 9a5.7 5.7 0 1 1-1.68-4.03" />
          <path d="M14.5 2.7v3.3h-3.3" />
        </svg>
      </button>

      <div class="address-wrap" data-tauri-drag-region>
        <div class="address-box">
          <span class="address-icon" aria-hidden="true">
            {#if activeFavicon}
              <img src={activeFavicon} alt="" />
            {:else}
              <svg viewBox="0 0 16 16" width="15" height="15" fill="none" stroke="currentColor" stroke-width="1.2" aria-hidden="true">
                <circle cx="8" cy="8" r="5.6" />
                <path d="M2.5 8h11M8 2.4c1.5 1.5 2.3 3.4 2.3 5.6S9.5 12.1 8 13.6C6.5 12.1 5.7 10.2 5.7 8S6.5 3.9 8 2.4z" />
              </svg>
            {/if}
          </span>
          <input
            id="address"
            bind:this={addressInput}
            value={address}
            placeholder="Search or enter address"
            spellcheck="false"
            autocomplete="off"
            oninput={(event) => {
              address = (event.currentTarget as HTMLInputElement).value;
              scheduleSuggestions(address);
            }}
            onkeydown={addressKeydown}
            onblur={() => (suggestionsOpen = false)}
          />
          <button
            id="bookmark-page"
            type="button"
            class="address-star"
            class:on={currentBookmarked}
            onclick={bookmarkCurrent}
            disabled={activeId === null}
            title="Bookmark this page"
            aria-label="Bookmark this page"
          >
            <svg viewBox="0 0 18 18" width="16" height="16" fill={currentBookmarked ? "currentColor" : "none"} stroke="currentColor" stroke-width="1.3" stroke-linejoin="round" aria-hidden="true">
              <path d="M9 2.5l2 4.1 4.5.6-3.3 3.2.8 4.5L9 12.7l-4 2.1.8-4.5L2.5 7.2 7 6.6z" />
            </svg>
          </button>
        </div>
      </div>

      {#if pinnedEntries.length > 0}
        <div class="pinned-extensions" aria-label="Pinned extensions">
          {#each pinnedEntries as entry (entry.folder)}
            <button
              class="tb-btn"
              class:open={popupFolder === entry.folder}
              type="button"
              data-name={entry.folder}
              disabled={!entry.id || !entry.popup}
              onclick={() => openPopup(entry).catch(console.error)}
              title={entry.popup ? entry.name : `${entry.name} (no popup)`}
              aria-label={entry.name}
            >
              {#if entry.icon}
                <img class="ext-icon" src={entry.icon} alt="" />
              {:else}
                <span class="ext-icon fallback">{(entry.name || "?").charAt(0).toUpperCase()}</span>
              {/if}
            </button>
          {/each}
        </div>
      {/if}

      <button id="menu-toggle" class="tb-btn" type="button" onclick={(e) => toggleMenuPanel(e)} title="More" aria-label="Menu">
        <svg viewBox="0 0 18 18" width="18" height="18" fill="currentColor" aria-hidden="true">
          <circle cx="3.6" cy="9" r="1.4" />
          <circle cx="9" cy="9" r="1.4" />
          <circle cx="14.4" cy="9" r="1.4" />
        </svg>
      </button>

      <div class="win-controls">
        <button type="button" onclick={minimizeWindow} title="Minimize" aria-label="Minimize">
          <svg viewBox="0 0 10 10" width="10" height="10" aria-hidden="true">
            <path d="M0.5 5h9" fill="none" stroke="currentColor" stroke-width="1" />
          </svg>
        </button>
        <button type="button" onclick={toggleMaximizeWindow} title={maximized ? "Restore" : "Maximize"} aria-label={maximized ? "Restore" : "Maximize"}>
          {#if maximized}
            <svg viewBox="0 0 10 10" width="10" height="10" fill="none" stroke="currentColor" stroke-width="1" aria-hidden="true">
              <rect x="0.5" y="2.5" width="7" height="7" />
              <path d="M2.5 2.5v-2h7v7h-2" />
            </svg>
          {:else}
            <svg viewBox="0 0 10 10" width="10" height="10" fill="none" stroke="currentColor" stroke-width="1" aria-hidden="true">
              <rect x="0.5" y="0.5" width="9" height="9" />
            </svg>
          {/if}
        </button>
        <button id="win-close" type="button" onclick={closeWindow} title="Close" aria-label="Close">
          <svg viewBox="0 0 10 10" width="10" height="10" aria-hidden="true">
            <path d="M0.5 0.5l9 9M9.5 0.5l-9 9" fill="none" stroke="currentColor" stroke-width="1" />
          </svg>
        </button>
      </div>
    </div>

    {#if switcherOpen}
      <div class="switcher" role="dialog" tabindex="-1" aria-label="Switch tab">
        <input
          id="switcher-input"
          bind:this={switcherInput}
          bind:value={switcherQuery}
          placeholder="Switch tab..."
          spellcheck="false"
          oninput={() => (switcherIndex = 0)}
          onkeydown={switcherKey}
        />
        <ul>
          {#each switcherResults as tab, index (tab.id)}
            <li>
              <button type="button" class:selected={index === switcherIndex} onclick={() => chooseSwitcherTab(tab.id)}>
                <span class="switcher-title">{tab.title || "New tab"}</span>
                <span class="switcher-url">{tab.url}</span>
              </button>
            </li>
          {:else}
            <li class="muted">No tab matches.</li>
          {/each}
        </ul>
      </div>
    {/if}

    {#if suggestionsOpen && suggestions.length > 0}
      <ul class="suggestions">
        {#each suggestions as entry, index (entry.url + entry.at)}
          <li>
            <button
              type="button"
              class:selected={index === suggestionIndex}
              onmousedown={(event) => event.preventDefault()}
              onclick={() => chooseSuggestion(entry)}
            >
              <span class="suggestion-title">{entry.title || entry.url}</span>
              <span class="suggestion-url">{entry.url}</span>
            </button>
          </li>
        {/each}
      </ul>
    {/if}

    {#if permission}
      <div class="permission" role="alertdialog" aria-label="Site permission">
        <span class="permission-site">{permission.origin}</span>
        <span>wants to use <strong>{permission.kind}</strong></span>
        <span class="permission-actions">
          <button id="permission-allow" type="button" onclick={() => answerPermission(true, false)}>Allow</button>
          <button id="permission-block" type="button" onclick={() => answerPermission(false, false)}>Block</button>
          <button id="permission-always" type="button" onclick={() => answerPermission(true, true)}>Always allow</button>
          <button id="permission-never" type="button" onclick={() => answerPermission(false, true)}>Always block</button>
        </span>
      </div>
    {/if}

    {#if findOpen}
      <div class="find">
        <input
          id="find-input"
          bind:this={findInput}
          bind:value={findQuery}
          placeholder="Find in page"
          spellcheck="false"
          oninput={runFind}
          onkeydown={(e) => {
            if (e.key === "Enter") {
              e.preventDefault();
              stepFind(!e.shiftKey);
            } else if (e.key === "Escape") {
              e.preventDefault();
              closeFind();
            }
          }}
        />
        <span id="find-count" class="count">
          {#if findQuery && findCount === 0}0{:else if findCount > 0}{findActive > 0 ? `${findActive}/${findCount}` : findCount}{/if}
        </span>
        <button type="button" onclick={() => stepFind(false)} title="Previous match" aria-label="Previous match" disabled={!findQuery}>&lt;</button>
        <button type="button" onclick={() => stepFind(true)} title="Next match" aria-label="Next match" disabled={!findQuery}>&gt;</button>
        <button type="button" onclick={closeFind} title="Close find" aria-label="Close find">x</button>
      </div>
    {/if}

    {#if showHistory}
      <section class="panel">
        <div class="panel-head">
          <input
            class="panel-search"
            value={historyQuery}
            oninput={(event) => {
              historyQuery = (event.currentTarget as HTMLInputElement).value;
              loadHistory(historyQuery);
            }}
            placeholder="Search history..."
            spellcheck="false"
            autocomplete="off"
          />
          <button type="button" onclick={clearHistory}>Clear history</button>
          <button type="button" onclick={toggleHistory}>Close</button>
        </div>
        <ul>
          {#each historyEntries as entry (entry.url + entry.at)}
            <li>
              <button type="button" class="entry" onclick={() => openSaved(entry)} title={entry.url}>
                <span class="entry-title">{entry.title || entry.url}</span>
                <span class="entry-url">{entry.url}</span>
              </button>
            </li>
          {:else}
            <li class="muted">No history yet.</li>
          {/each}
        </ul>
      </section>
    {/if}

    {#if showBookmarks}
      <section class="panel">
        <div class="panel-head">
          <span class="panel-title">Bookmarks</span>
          <button type="button" onclick={bookmarkCurrent} disabled={activeId === null} title="Bookmark this page">
            {currentBookmarked ? "[*]" : "[ ]"}
          </button>
          <button type="button" onclick={toggleBookmarks}>Close</button>
        </div>
        <ul>
          {#each bookmarkEntries as entry (entry.url)}
            <li class="bookmark">
              <button type="button" class="entry" onclick={() => openSaved(entry)} title={entry.url}>
                <span class="entry-title">{entry.title || entry.url}</span>
                <span class="entry-url">{entry.url}</span>
              </button>
              <button type="button" class="remove" onclick={() => removeBookmark(entry)} title="Remove bookmark">x</button>
            </li>
          {:else}
            <li class="muted">No bookmarks yet.</li>
          {/each}
        </ul>
      </section>
    {/if}

    {#if showExtensions}
      <section class="extensions">
        <form class="install" onsubmit={installExtension}>
          <input
            bind:value={extensionInput}
            placeholder="Chrome Web Store URL or extension id"
            spellcheck="false"
          />
          <button type="submit" disabled={extensionBusy || !extensionInput.trim()}>
            {extensionBusy ? "Installing..." : "Install"}
          </button>
          <button type="button" onclick={restartApp} title="Restart to load installed extensions">
            Restart
          </button>
        </form>
        <p class="limits">
          The download comes from Google's official update endpoint and the CRX header is checked
          against the id. The CRX signature is not verified.
        </p>
        {#each extensionEntries as entry (entry.folder)}
          <div class="extension">
            {#if entry.icon}
              <img class="ext-icon" src={entry.icon} alt="" />
            {:else}
              <span class="ext-icon fallback">{(entry.name || "?").charAt(0).toUpperCase()}</span>
            {/if}
            <span class="ext-text">
              <span>{entry.name}</span>
              <span class="ext-id">{entry.id ?? "not loaded"}</span>
            </span>
            <span class="ext-actions">
              <button
                class="pin"
                class:on={isPinned(entry)}
                type="button"
                data-name={entry.folder}
                onclick={() => togglePin(entry)}
                title={isPinned(entry) ? "Unpin from the toolbar" : "Pin to the toolbar"}
              >
                {isPinned(entry) ? "Unpin" : "Pin"}
              </button>
              <button
                class="popup"
                type="button"
                data-name={entry.folder}
                disabled={!entry.id || !entry.popup}
                onclick={() => openPopup(entry)}
              >
                Popup
              </button>
              <button class="folder" type="button" data-name={entry.folder} onclick={() => revealExtension(entry)}>
                Folder
              </button>
              <button class="remove" type="button" data-name={entry.folder} onclick={() => removeExtension(entry)}>
                Remove
              </button>
            </span>
          </div>
        {:else}
          <p>No extension in the Extensions folder.</p>
        {/each}
        {#if extensionMessage}
          <p class="message">{extensionMessage}</p>
        {/if}
      </section>
    {/if}

    {#if showDownloads}
      <section class="downloads">
        {#each downloads as item (item.id)}
          <div class="download" data-id={item.id}>
            <span class="file" title={item.url}>{item.file || item.url}</span>
            <span class="state">{item.state}</span>
            <span class="path" title={item.path}>{item.path}</span>
          </div>
        {:else}
          <p>No download yet.</p>
        {/each}
      </section>
    {/if}

    <div
      class="content"
      role="tabpanel"
      tabindex="-1"
      bind:this={host}
      ondragover={dragOver}
      ondragleave={dragLeave}
      ondrop={dropTab}
    >
      {#each model.dividers as divider, index (index)}
        <div
          class="divider"
          class:vertical={divider.vertical}
          style={divider.vertical
            ? `left:${divider.position - hostRect.x - GAP / 2}px`
            : `top:${divider.position - hostRect.y - GAP / 2}px`}
          onpointerdown={(e) => startDrag(e, index, divider.vertical)}
          onpointermove={moveDrag}
          onpointerup={endDrag}
          role="separator"
          aria-orientation={divider.vertical ? "vertical" : "horizontal"}
        ></div>
      {/each}
      {#if dropZone}
        <div class="drop-zone {dropZone}"></div>
      {/if}
      {#if activeId === null}
        <p class="empty">No tab open.</p>
      {/if}
    </div>
  </div>
</div>

<style>
  :global(html, body) {
    margin: 0;
    height: 100%;
    overflow: hidden;
    background: #ffffff;
  }

  :global(*),
  :global(*::before),
  :global(*::after) {
    box-sizing: border-box;
  }

  :global(:root) {
    font-family: "Segoe UI", Inter, system-ui, sans-serif;
    font-size: 14px;
    color-scheme: light;
    color: rgba(21, 21, 22, 0.9);
    background: #ffffff;
    --text: rgba(21, 21, 22, 0.9);
    --muted: rgba(21, 21, 22, 0.62);
    --faint: rgba(21, 21, 22, 0.45);
    --hover: rgba(16, 16, 16, 0.07);
    --pressed: rgba(16, 16, 16, 0.12);
    --pill: rgba(21, 21, 23, 0.07);
    --line: rgba(21, 21, 22, 0.1);
    --accent: rgb(87, 87, 164);
    --shadow-menu: 0 10px 30px rgba(0, 0, 0, 0.16), 0 1px 3px rgba(0, 0, 0, 0.1);
  }

  .shell {
    display: flex;
    height: 100vh;
    width: 100%;
    background: #ffffff;
    color: var(--text);
  }

  /* ---------- Sidebar (Zen's left column) ---------- */
  .side {
    flex: 0 0 186px;
    width: 186px;
    height: 100%;
    display: flex;
    flex-direction: column;
    padding: 0 5px 5px;
    background: #ffffff;
    user-select: none;
  }

  .side-top {
    flex: 0 0 38px;
    height: 38px;
    display: flex;
    align-items: center;
  }

  .tb-btn {
    display: inline-flex;
    align-items: center;
    justify-content: center;
    padding: 0;
    border: none;
    border-radius: 8px;
    background: transparent;
    color: rgba(21, 21, 22, 0.82);
    font: inherit;
    cursor: pointer;
    transition: background 0.1s;
  }

  .tb-btn:hover:not(:disabled) {
    background: var(--hover);
  }

  .tb-btn:active:not(:disabled) {
    background: var(--pressed);
  }

  .tb-btn:disabled {
    opacity: 0.5;
    cursor: default;
  }

  .side-top .tb-btn {
    width: 30px;
    height: 28px;
  }

  .workspace-head {
    flex: 0 0 44px;
    height: 44px;
    margin: 2px -5px 0;
    padding: 0 12px 0 16px;
    display: flex;
    align-items: center;
  }

  .workspace-name {
    display: block;
    width: 100%;
    overflow: hidden;
    color: var(--muted);
    font-size: 13px;
    font-weight: 600;
    white-space: nowrap;
    text-overflow: ellipsis;
  }

  .workspace-sep {
    position: relative;
    flex: 0 0 22px;
    height: 22px;
    margin: 0 -5px;
  }

  .workspace-sep::after {
    content: "";
    position: absolute;
    left: 5px;
    right: 5px;
    top: 50%;
    height: 1px;
    background: #e5e5e5;
  }

  .side-tabs {
    flex: 1;
    min-height: 0;
    display: flex;
    flex-direction: column;
    overflow-x: hidden;
    overflow-y: auto;
    padding-bottom: 8px;
    scrollbar-width: thin;
    scrollbar-color: rgba(21, 21, 22, 0.2) transparent;
  }

  .side-foot {
    flex: 0 0 28px;
    height: 28px;
    display: flex;
    align-items: center;
    justify-content: space-between;
  }

  .side-foot .tb-btn {
    width: 28px;
    height: 28px;
  }

  /* Zen's "+ New Tab" row in the sidebar. */
  .new-tab-row {
    display: flex;
    align-items: center;
    gap: 8px;
    width: 172px;
    height: 36px;
    margin: 2px;
    padding: 0 8px;
    border: none;
    border-radius: 14px;
    background: transparent;
    color: rgba(21, 21, 22, 0.62);
    font: inherit;
    font-size: 14px;
    cursor: pointer;
    flex: 0 0 36px;
    transition: background 0.12s;
  }

  .new-tab-row:hover {
    background: var(--hover);
  }

  .new-tab-row svg {
    flex: 0 0 16px;
  }

  /* ---------- Tabs, shared ---------- */
  .tab {
    cursor: pointer;
    font: inherit;
  }

  .favicon {
    flex: 0 0 16px;
    width: 16px;
    height: 16px;
    border-radius: 4px;
    object-fit: contain;
  }

  .favicon.fallback {
    display: inline-flex;
    align-items: center;
    justify-content: center;
    background: rgba(21, 21, 22, 0.07);
    color: rgba(21, 21, 22, 0.62);
    font-size: 9px;
    font-weight: 600;
  }

  .badge {
    flex: none;
    margin-left: -5px;
    margin-right: 5px;
    color: var(--accent);
    font-size: 10px;
    font-weight: 700;
  }

  .zzz {
    flex: none;
    margin-left: -5px;
    margin-right: 5px;
    color: var(--muted);
    font-size: 11px;
    font-style: italic;
  }

  .close {
    display: inline-flex;
    align-items: center;
    justify-content: center;
    cursor: pointer;
  }

  /* ---------- Vertical tabs in the sidebar ---------- */
  .side .tab {
    position: relative;
    display: flex;
    align-items: center;
    flex: 0 0 40px;
    width: 176px;
    height: 40px;
    margin: 0;
    padding: 2px 8px;
    border: none;
    background: transparent;
    color: var(--text);
    font-size: 14px;
    text-align: left;
  }

  .side .tab::before {
    content: "";
    position: absolute;
    inset: 2px;
    border-radius: 14px;
    background: transparent;
    pointer-events: none;
    transition: background 0.12s;
  }

  .side .tab > * {
    position: relative;
  }

  .side .tab:hover::before {
    background: var(--hover);
  }

  .side .tab.active::before {
    background: rgba(255, 255, 255, 0.74);
    box-shadow:
      0 0 1px rgba(0, 0, 0, 0.15),
      0 1px 2px rgba(0, 0, 0, 0.2);
  }

  .side .tab.split::before {
    box-shadow: inset 0 0 0 1.5px rgba(87, 87, 164, 0.55);
  }

  .side .tab.active.split::before {
    box-shadow:
      0 0 1px rgba(0, 0, 0, 0.15),
      0 1px 2px rgba(0, 0, 0, 0.2),
      inset 0 0 0 1.5px rgba(87, 87, 164, 0.6);
  }

  .side .tab.sleeping {
    opacity: 0.55;
  }

  .side .tab.private::before {
    border: 1px dashed rgba(87, 87, 164, 0.55);
  }

  .side .tab .favicon {
    margin-left: 3px;
    margin-right: 10px;
  }

  .side .tab .title {
    flex: 1;
    min-width: 0;
    padding-right: 16px;
    overflow: hidden;
    font-size: 14px;
    text-overflow: ellipsis;
    white-space: nowrap;
  }

  .side .tab .close {
    position: absolute;
    right: 10px;
    top: 50%;
    transform: translateY(-50%);
    width: 18px;
    height: 18px;
    border-radius: 6px;
    color: rgba(21, 21, 22, 0.72);
    opacity: 0;
    transition: opacity 0.12s, background 0.12s;
  }

  .side .tab:hover .close,
  .side .tab .close:focus-visible {
    opacity: 1;
  }

  .side .tab .close:hover {
    background: rgba(16, 16, 16, 0.1);
  }

  /* Tab groups read as Zen folders in the sidebar. */
  .side .group {
    display: flex;
    flex-direction: column;
    margin: 4px 0 0 4px;
    padding-left: 4px;
    border-left: 2px solid color-mix(in srgb, var(--group-color, #5b8def) 70%, transparent);
  }

  .side .group-tabs {
    display: flex;
    flex-direction: column;
  }

  .side .group .tab {
    width: 100%;
  }

  .group-head {
    display: flex;
    align-items: center;
    gap: 3px;
    height: 30px;
    margin-bottom: 2px;
    padding: 0 4px 0 2px;
    border-radius: 8px;
    color: var(--muted);
    font-size: 12px;
    white-space: nowrap;
  }

  .group-head:hover {
    background: var(--hover);
    color: var(--text);
  }

  .group-toggle,
  .group-name,
  .group-action {
    display: inline-flex;
    align-items: center;
    justify-content: center;
    padding: 0;
    border: none;
    border-radius: 6px;
    background: transparent;
    color: inherit;
    font: inherit;
    cursor: pointer;
  }

  .group-toggle {
    width: 20px;
    height: 20px;
    flex: 0 0 20px;
  }

  .group-toggle:hover,
  .group-action:hover {
    background: rgba(16, 16, 16, 0.08);
  }

  .chev {
    transition: transform 0.15s;
  }

  .chev.open {
    transform: rotate(90deg);
  }

  .group-name {
    flex: 1;
    min-width: 0;
    justify-content: flex-start;
    height: 22px;
    overflow: hidden;
    font-size: 12.5px;
    font-weight: 600;
    text-overflow: ellipsis;
  }

  .group-action {
    width: 20px;
    height: 20px;
    flex: 0 0 20px;
    opacity: 0;
    transition: opacity 0.12s;
  }

  .group-head:hover .group-action,
  .group-action:focus-visible {
    opacity: 1;
  }

  .group-dot {
    flex: none;
    width: 7px;
    height: 7px;
    border-radius: 50%;
  }

  .group-count {
    color: var(--faint);
    font-size: 11px;
  }

  .group-rename {
    flex: 1;
    min-width: 0;
    height: 22px;
    padding: 0 5px;
    border: 1px solid var(--accent);
    border-radius: 6px;
    background: #ffffff;
    color: var(--text);
    font: inherit;
    font-size: 12px;
    outline: none;
  }

  /* ---------- Horizontal strip fallback (sidebar hidden) ---------- */
  .tabs {
    flex: 0 0 auto;
    display: flex;
    align-items: center;
    gap: 4px;
    padding: 6px 8px;
    background: #fbfbfc;
    border-bottom: 1px solid #ececee;
    overflow-x: auto;
  }

  .tabs .tab {
    display: flex;
    align-items: center;
    gap: 6px;
    max-width: 210px;
    height: 30px;
    padding: 0 10px;
    border: 1px solid transparent;
    border-radius: 8px;
    background: transparent;
    color: var(--muted);
    font-size: 13px;
    text-align: left;
    transition: background 0.15s, color 0.15s;
  }

  .tabs .tab:hover {
    background: var(--hover);
    color: var(--text);
  }

  .tabs .tab.active {
    background: #ffffff;
    border-color: rgba(21, 21, 22, 0.12);
    color: var(--text);
    box-shadow: 0 1px 2px rgba(0, 0, 0, 0.08);
  }

  .tabs .tab.split {
    border: 1px dashed rgba(87, 87, 164, 0.6);
  }

  .tabs .tab.sleeping {
    opacity: 0.5;
  }

  .tabs .tab.private {
    border-style: dashed;
    border-color: rgba(87, 87, 164, 0.55);
  }

  .tabs .tab .favicon {
    width: 14px;
    height: 14px;
    flex-basis: 14px;
  }

  .tabs .tab .title {
    overflow: hidden;
    text-overflow: ellipsis;
    white-space: nowrap;
  }

  .tabs .tab .close {
    width: 16px;
    height: 16px;
    padding: 0;
    border-radius: 4px;
    opacity: 0;
  }

  .tabs .tab:hover .close,
  .tabs .tab.active .close {
    opacity: 1;
  }

  .tabs .close:hover {
    background: rgba(16, 16, 16, 0.1);
  }

  .new {
    flex: none;
    width: 30px;
    height: 30px;
    padding: 0;
    border: none;
    border-radius: 8px;
    background: transparent;
    color: var(--muted);
    font-size: 16px;
    cursor: pointer;
  }

  .new:hover {
    background: var(--hover);
    color: var(--text);
  }

  .tabs .group-run {
    display: flex;
    align-items: center;
    flex: none;
    gap: 2px;
    height: 34px;
    padding: 0 2px;
    border-bottom: 2px solid transparent;
    border-radius: 8px;
    transition: border-color 0.15s;
  }

  .tabs .group-run.open {
    border-bottom-color: var(--group-color);
  }

  .tabs .group-chip {
    display: flex;
    align-items: center;
    gap: 4px;
    height: 24px;
    padding: 0 8px;
    border: none;
    border-radius: 6px;
    background: var(--pill);
    color: var(--text);
    font: inherit;
    font-size: 11px;
    cursor: pointer;
  }

  .tabs .group-chip:hover {
    background: var(--hover);
  }

  .tabs .group-chip-name {
    max-width: 80px;
    overflow: hidden;
    text-overflow: ellipsis;
    white-space: nowrap;
  }

  /* ---------- Main column and Zen toolbar ---------- */
  .main {
    flex: 1;
    min-width: 0;
    height: 100%;
    display: flex;
    flex-direction: column;
    background: #ffffff;
  }

  .bar {
    position: relative;
    flex: 0 0 38px;
    height: 38px;
    display: flex;
    align-items: center;
    padding: 0;
    background: #ffffff;
  }

  .bar .tb-btn {
    flex: 0 0 30px;
    width: 30px;
    height: 30px;
  }

  #menu-toggle {
    flex: 0 0 33px;
    width: 33px;
    height: 28px;
  }

  .pinned-extensions {
    flex: 0 1 auto;
    display: flex;
    align-items: center;
    gap: 2px;
    padding: 0 2px;
    max-width: 240px;
    overflow: hidden;
  }

  .pinned-extensions .tb-btn.open {
    background: var(--pressed);
  }

  .ext-icon {
    flex: 0 0 16px;
    width: 16px;
    height: 16px;
    border-radius: 4px;
    object-fit: contain;
  }

  .ext-icon.fallback {
    display: inline-flex;
    align-items: center;
    justify-content: center;
    background: rgba(21, 21, 22, 0.07);
    color: var(--muted);
    font-size: 9px;
    font-weight: 700;
  }

  .address-wrap {
    flex: 1 1 auto;
    min-width: 0;
    height: 38px;
    display: flex;
    align-items: center;
    justify-content: center;
  }

  .address-box {
    position: relative;
    width: 100%;
    max-width: 808px;
    height: 34px;
    display: flex;
    align-items: center;
    padding: 0 4px 0 10px;
    border-radius: 17px;
    background: var(--pill);
    transition: background 0.12s, box-shadow 0.12s;
  }

  .address-box:focus-within {
    background: #ffffff;
    box-shadow:
      0 0 0 2px color-mix(in srgb, var(--accent) 45%, transparent),
      0 2px 8px rgba(0, 0, 0, 0.08);
  }

  .address-icon {
    flex: 0 0 16px;
    width: 16px;
    height: 16px;
    margin-right: 10px;
    display: inline-flex;
    align-items: center;
    justify-content: center;
    color: var(--muted);
  }

  .address-icon img {
    width: 16px;
    height: 16px;
    border-radius: 4px;
    object-fit: contain;
  }

  #address {
    flex: 1;
    min-width: 0;
    height: 30px;
    padding: 0;
    border: none;
    outline: none;
    background: transparent;
    color: var(--text);
    font: inherit;
    font-size: 13.8px;
    font-weight: 500;
  }

  #address::placeholder {
    color: rgba(21, 21, 22, 0.5);
    font-weight: 400;
  }

  .address-star {
    flex: 0 0 26px;
    width: 26px;
    height: 26px;
    margin-left: 4px;
    display: inline-flex;
    align-items: center;
    justify-content: center;
    padding: 0;
    border: none;
    border-radius: 8px;
    background: transparent;
    color: rgba(21, 21, 22, 0.72);
    cursor: pointer;
  }

  .address-star:hover:not(:disabled) {
    background: var(--hover);
  }

  .address-star:disabled {
    opacity: 0.4;
    cursor: default;
  }

  .address-star.on {
    color: #d99a00;
  }

  .win-controls {
    flex: 0 0 auto;
    align-self: stretch;
    display: flex;
    height: 38px;
  }

  .win-controls button {
    width: 46px;
    height: 38px;
    display: inline-flex;
    align-items: center;
    justify-content: center;
    padding: 0;
    border: none;
    background: transparent;
    color: rgba(21, 21, 22, 0.82);
    cursor: pointer;
  }

  .win-controls button:hover {
    background: rgba(0, 0, 0, 0.07);
  }

  .win-controls #win-close:hover {
    background: #e81123;
    color: #ffffff;
  }

  /* ---------- Docked panels ---------- */
  .switcher {
    flex: 0 0 auto;
    width: min(560px, calc(100% - 32px));
    margin: 4px auto 8px;
    padding: 8px;
    background: #ffffff;
    border: 1px solid var(--line);
    border-radius: 14px;
    box-shadow: var(--shadow-menu);
  }

  .switcher input {
    width: 100%;
    height: 40px;
    padding: 0 8px;
    border: none;
    border-bottom: 1px solid var(--line);
    border-radius: 0;
    background: transparent;
    color: var(--text);
    font: inherit;
    font-size: 15px;
    outline: none;
  }

  .switcher ul {
    margin: 6px 0 0;
    padding: 0;
    list-style: none;
    max-height: 280px;
    overflow-y: auto;
  }

  .switcher li button {
    display: flex;
    align-items: baseline;
    gap: 10px;
    width: 100%;
    padding: 8px 10px;
    border: none;
    border-radius: 8px;
    background: transparent;
    color: inherit;
    font: inherit;
    text-align: left;
    cursor: pointer;
  }

  .switcher li button:hover,
  .switcher li button.selected {
    background: var(--hover);
  }

  .switcher-title {
    overflow: hidden;
    text-overflow: ellipsis;
    white-space: nowrap;
  }

  .switcher-url {
    overflow: hidden;
    color: var(--faint);
    font-size: 12px;
    text-overflow: ellipsis;
    white-space: nowrap;
  }

  .suggestions {
    flex: 0 0 auto;
    width: min(808px, calc(100% - 16px));
    margin: 0 auto 6px;
    padding: 6px;
    list-style: none;
    background: #ffffff;
    border: 1px solid var(--line);
    border-radius: 14px;
    box-shadow: var(--shadow-menu);
    max-height: min(340px, 40vh);
    overflow-y: auto;
  }

  .suggestions button {
    display: flex;
    flex-direction: column;
    align-items: flex-start;
    gap: 1px;
    width: 100%;
    padding: 7px 10px;
    border: none;
    border-radius: 8px;
    background: transparent;
    color: inherit;
    font: inherit;
    text-align: left;
    cursor: pointer;
  }

  .suggestions button:hover,
  .suggestions button.selected {
    background: var(--hover);
  }

  .suggestion-title,
  .suggestion-url {
    max-width: 100%;
    overflow: hidden;
    text-overflow: ellipsis;
    white-space: nowrap;
  }

  .suggestion-title {
    font-size: 13px;
  }

  .suggestion-url {
    color: var(--muted);
    font-size: 11.5px;
  }

  .permission {
    flex: 0 0 auto;
    display: flex;
    flex-wrap: wrap;
    align-items: center;
    gap: 8px;
    width: min(808px, calc(100% - 16px));
    margin: 0 auto 6px;
    padding: 10px 12px;
    background: #ffffff;
    border: 1px solid var(--line);
    border-radius: 12px;
    box-shadow: var(--shadow-menu);
    font-size: 13px;
  }

  .permission-site {
    color: var(--text);
    font-weight: 600;
  }

  .permission-actions {
    display: flex;
    gap: 6px;
    margin-left: auto;
  }

  .permission-actions button {
    padding: 5px 10px;
    border: 1px solid var(--line);
    border-radius: 8px;
    background: #ffffff;
    color: var(--text);
    font: inherit;
    font-size: 12.5px;
    cursor: pointer;
  }

  .permission-actions button:hover {
    background: var(--hover);
  }

  .permission-actions button:first-child {
    border-color: var(--accent);
    background: var(--accent);
    color: #ffffff;
  }

  .permission-actions button:first-child:hover {
    filter: brightness(1.08);
  }

  .find {
    flex: 0 0 auto;
    display: flex;
    align-items: center;
    gap: 6px;
    width: min(520px, calc(100% - 16px));
    margin: 0 8px 6px auto;
    padding: 6px 8px;
    background: #ffffff;
    border: 1px solid var(--line);
    border-radius: 12px;
    box-shadow: var(--shadow-menu);
  }

  .find input {
    flex: 1;
    min-width: 0;
    height: 30px;
    padding: 0 10px;
    border: none;
    border-radius: 8px;
    background: var(--pill);
    color: var(--text);
    font: inherit;
    outline: none;
  }

  .find input:focus {
    background: #ffffff;
    box-shadow: 0 0 0 2px color-mix(in srgb, var(--accent) 35%, transparent);
  }

  .find .count {
    min-width: 44px;
    color: var(--muted);
    font-size: 12px;
    text-align: right;
  }

  .find button {
    width: 28px;
    height: 28px;
    display: inline-flex;
    align-items: center;
    justify-content: center;
    padding: 0;
    border: none;
    border-radius: 8px;
    background: transparent;
    color: var(--text);
    cursor: pointer;
  }

  .find button:hover:not(:disabled) {
    background: var(--hover);
  }

  .find button:disabled {
    opacity: 0.4;
    cursor: default;
  }

  .panel {
    flex: 0 0 auto;
    display: flex;
    flex-direction: column;
    gap: 8px;
    width: min(808px, calc(100% - 16px));
    margin: 0 auto 6px;
    padding: 10px;
    max-height: 40vh;
    background: #ffffff;
    border: 1px solid var(--line);
    border-radius: 14px;
    box-shadow: var(--shadow-menu);
  }

  .panel-head {
    display: flex;
    align-items: center;
    gap: 8px;
  }

  .panel-title {
    font-weight: 600;
  }

  .panel-head input {
    flex: 1;
    height: 32px;
    padding: 0 12px;
    border: 1px solid var(--line);
    border-radius: 8px;
    background: #ffffff;
    color: var(--text);
    font: inherit;
    outline: none;
  }

  .panel-head input:focus {
    border-color: var(--accent);
    box-shadow: 0 0 0 2px color-mix(in srgb, var(--accent) 25%, transparent);
  }

  .panel-head button {
    height: 30px;
    padding: 0 10px;
    border: 1px solid var(--line);
    border-radius: 8px;
    background: #ffffff;
    color: var(--text);
    font: inherit;
    font-size: 12.5px;
    cursor: pointer;
  }

  .panel-head button:hover:not(:disabled) {
    background: var(--hover);
  }

  .panel-head button:disabled {
    opacity: 0.4;
    cursor: default;
  }

  .panel ul {
    margin: 0;
    padding: 0;
    list-style: none;
    overflow-y: auto;
  }

  .panel li {
    display: flex;
    align-items: center;
    gap: 4px;
  }

  .entry {
    display: flex;
    flex-direction: column;
    flex: 1;
    min-width: 0;
    gap: 1px;
    padding: 6px 8px;
    border: none;
    border-radius: 8px;
    background: transparent;
    color: var(--text);
    font: inherit;
    text-align: left;
    cursor: pointer;
  }

  .entry:hover {
    background: var(--hover);
  }

  .entry-title,
  .entry-url {
    max-width: 100%;
    overflow: hidden;
    text-overflow: ellipsis;
    white-space: nowrap;
  }

  .entry-title {
    font-size: 13px;
  }

  .entry-url {
    color: var(--muted);
    font-size: 11.5px;
  }

  .remove {
    height: 28px;
    padding: 0 9px;
    border: 1px solid var(--line);
    border-radius: 8px;
    background: #ffffff;
    color: var(--text);
    font: inherit;
    font-size: 12px;
    cursor: pointer;
  }

  .remove:hover {
    background: var(--hover);
  }

  .muted {
    padding: 6px 8px;
    color: var(--muted);
    font-size: 13px;
  }

  .extensions,
  .downloads {
    flex: 0 0 auto;
    width: min(808px, calc(100% - 16px));
    margin: 0 auto 6px;
    padding: 10px;
    max-height: 44vh;
    overflow-y: auto;
    background: #ffffff;
    border: 1px solid var(--line);
    border-radius: 14px;
    box-shadow: var(--shadow-menu);
    font-size: 13px;
  }

  .install {
    display: flex;
    gap: 6px;
    padding-bottom: 6px;
  }

  .install input {
    flex: 1;
    min-width: 0;
    height: 32px;
    padding: 0 10px;
    border: 1px solid var(--line);
    border-radius: 8px;
    background: #ffffff;
    color: var(--text);
    font: inherit;
    outline: none;
  }

  .install input:focus {
    border-color: var(--accent);
  }

  .install button,
  .extension button {
    height: 30px;
    padding: 0 11px;
    border: 1px solid var(--line);
    border-radius: 8px;
    background: #ffffff;
    color: var(--text);
    font: inherit;
    font-size: 12.5px;
    cursor: pointer;
  }

  .install button[type="submit"] {
    border-color: var(--accent);
    background: var(--accent);
    color: #ffffff;
  }

  .install button:hover:not(:disabled),
  .extension button:hover:not(:disabled) {
    background: var(--hover);
  }

  .install button[type="submit"]:hover:not(:disabled) {
    background: var(--accent);
    filter: brightness(1.08);
  }

  .install button:disabled,
  .extension button:disabled {
    opacity: 0.4;
    cursor: default;
  }

  .extension {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 8px;
    padding: 4px 0;
  }

  .ext-text {
    display: flex;
    flex: 1;
    align-items: baseline;
    gap: 8px;
    min-width: 0;
  }

  .extension button.pin.on {
    border-color: var(--accent);
    background: color-mix(in srgb, var(--accent) 10%, transparent);
    color: var(--accent);
  }

  .extension button.pin.on:hover:not(:disabled) {
    background: color-mix(in srgb, var(--accent) 16%, transparent);
  }

  .ext-id {
    overflow: hidden;
    color: var(--faint);
    font-family: Consolas, monospace;
    font-size: 11px;
    text-overflow: ellipsis;
    white-space: nowrap;
  }

  .ext-actions {
    display: flex;
    flex-shrink: 0;
    gap: 6px;
  }

  .limits,
  .message {
    margin: 4px 0;
    color: var(--muted);
    font-size: 12px;
  }

  .download {
    display: flex;
    align-items: center;
    gap: 10px;
    padding: 3px 0;
  }

  .download .file {
    flex: 0 1 240px;
    overflow: hidden;
    text-overflow: ellipsis;
    white-space: nowrap;
  }

  .download .state {
    flex: 0 0 70px;
    color: var(--muted);
  }

  .download .path {
    flex: 1;
    overflow: hidden;
    color: var(--faint);
    font-size: 12px;
    text-overflow: ellipsis;
    white-space: nowrap;
  }

  /* ---------- Page panel ---------- */
  .content {
    position: relative;
    flex: 1;
    min-height: 0;
    margin: 0 8px 8px 0;
    border-radius: 5px;
    background: #ffffff;
    box-shadow:
      0 3px 8px rgba(0, 0, 0, 0.24),
      0 0 0 1px rgba(0, 0, 0, 0.06);
  }

  .shell.no-sidebar .content {
    margin-left: 8px;
  }

  .divider {
    position: absolute;
    z-index: 10;
    background: transparent;
    transition: background 0.12s;
  }

  .divider.vertical {
    top: 0;
    bottom: 0;
    width: 6px;
    cursor: col-resize;
  }

  .divider:not(.vertical) {
    left: 0;
    right: 0;
    height: 6px;
    cursor: row-resize;
  }

  .divider:hover,
  .divider:active {
    background: color-mix(in srgb, var(--accent) 40%, transparent);
  }

  .drop-zone {
    position: absolute;
    z-index: 5;
    border: 2px dashed var(--accent);
    background: color-mix(in srgb, var(--accent) 14%, transparent);
    pointer-events: none;
  }

  .drop-zone.left {
    inset: 0 auto 0 0;
    width: 30%;
  }

  .drop-zone.right {
    inset: 0 0 0 auto;
    width: 30%;
  }

  .drop-zone.top {
    inset: 0 0 auto 0;
    height: 30%;
  }

  .drop-zone.bottom {
    inset: auto 0 0 0;
    height: 30%;
  }

  .drop-zone.center {
    inset: 30%;
  }

  .empty {
    padding: 1rem;
    color: var(--muted);
  }
</style>
