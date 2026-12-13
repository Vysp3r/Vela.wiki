# Launcher and IPC

`LauncherWindow.qml` composes favorites, search results, the status row, media header, and detail pages. `AppTile.qml` and `AppIcon.qml` render applications. `services/Preferences.qml` owns persistent favorites, appearance and its time schedule, and reduced motion.

Favorites and search results share one pointer/keyboard selection. Hover or pointer movement
selects the item that Enter will activate; arrow keys replace that selection even while the
pointer remains over another item. Moving focus to the footer or another control clears
the app highlight, retaining its index for return navigation. Selection changes are immediate
so a fading highlight cannot make two items appear selected.

Search rows keep their identity when window titles or other provider results refresh.
An unchanged app keeps its pending click and open Pin/Unpin menu across those updates.
Keyboard selection still scrolls the current result into view.
App menus use shared `ShellMenu`/`ShellMenuItem` controls with explicit themed
backgrounds and labels. They render in the launcher's existing overlay (`Popup.Item`),
avoiding a separate platform popup surface. Pointer and keyboard opening keep the
same Pin/Unpin actions; favorites also retain their reorder actions.
`tests/tst_search_results.qml` injects a window-title refresh between press and release
for both buttons and while the app menu is open. It also checks row reordering and
keyboard scrolling at normal and enlarged sizes. These isolated checks and the
normal/scaled launcher fixture passed with Qt 6.12 / Quickshell 0.3.2; real Hyprland
pointer input and app launching still require live acceptance.

Use native desktop entry discovery. Preserve desktop-entry launch semantics and UWSM app-unit isolation.

| IPC call after `qs -c vela ipc call` | Effect |
| --- | --- |
| `launcher toggle`, `open`, `close` | Launcher visibility |
| `launcher power` | Open the power page |
| `launcher page Audio` | Open a detail page |
| `launcher reload` | Force a Quickshell reload |
| `notifications open` | Notification settings |
| `media toggle`, `next`, `previous` | Playback shortcuts (no media page) |

Supported page names include `Notifications`, `Network`, `Bluetooth`, `Display`,
`Audio`, `Battery` and `Settings`. The launcher, media and notification IPC targets
remain available.

Tray filtering belongs in `services/TrayService.qml`. Unknown applications remain
available in the overflow tray.

The top-right now-playing summary shows the title, artist and artwork. It is
informational. Playback shortcuts target the player by its stable MPRIS bus identity.

## Lazy views and search indexing

Transient detail pages are active only while the launcher is open. Closing releases
those views, focus scopes, controls and local timers. Settings snapshots visited editors and their pending drafts in the running shell,
including close/reopen; a reload releases those page-local drafts. Inactive editors
unload unless an operation or sensitive draft requires temporary retention. Hardware discovery remains gated by launcher
visibility and the selected destination. Service-owned state outlives views.

Detail-page bindings guard the loaded component's type during route changes.
The content-sized Power panel measures only a matching loaded page; a previous
viewport-sized page must not feed its height back into the panel. The navigation fixture
checks these transitions in normal and enlarged layouts, including QML warnings and binding loops.

Settings search, sidebar and detail pages share one container. Back restores the actual
origin, scroll position and focused control, including search query/focus. Narrow panels
show a category list followed by the chosen page. Automatic appearance schedules sit
beside color mode in Color Scheme; Wallpaper has its own top-level entry. Font and
icon defaults change through explicit Apply in [Color Scheme](https://github.com/Vysp3r/Vela/wiki/appearance).
Audio exposes devices, hardware profiles, volume/mute and microphone testing.
Advanced routing and combined outputs are outside the current scope.

Application search normalizes display/original name, ID, generic name, keywords and categories once per reactive index rebuild. Desktop-entry collection/field changes rebuild the index; typing only scores and sorts it. The 40-app limit remains. Search combines app, window, Settings and action relevance,
with exact matches first and one result per canonical Settings destination. App search
accepts words in any order and, when no literal app matches exist, one typo in words
of at least four characters. Cached tokens avoid repeating normalization while typing.
Favorites remain independent of search ranking.

The status row has no separate VPN or controller button. Network uses the VPN symbol while a NetworkManager VPN or WireGuard profile is active, with VPN connected in its tooltip; connecting/disconnecting profiles keep the normal network icon. Clicking it always opens Network. VPN application tray entries retain their existing filtering policy.

## Tray ordering

Only the tray strip is reorderable. System controls remain in their separate fixed row to
its right; dropping outside the strip cancels the move. A shared scaled drag threshold
separates click from drag, and completed drags never activate the item. Existing activation,
secondary activation, context menus, focus, tooltips and overflow remain available. A muted
dragged icon and thin insertion mark provide feedback; edge scrolling stays inside the strip.

`TrayService` owns ordering, through `Preferences.trayOrder` in the existing machine-local
preferences file. Stable unique StatusNotifierItem IDs survive disappearance and restart;
absent IDs retain their place. Empty, D-Bus-unique, PID-suffixed and duplicate IDs use a bounded
session identity and cannot reliably restore across restarts. No application name guesses
are persisted. The isolated UI harness checks click/drag separation and rejection over the
fixed buttons; native menus, overflow dragging and real pointer grabs still need live checks.

## Application entries

Vela discovers applications through native Quickshell desktop entries. Create or edit
`.desktop` files externally in `$XDG_DATA_HOME/applications` (normally
`~/.local/share/applications`). Names, icons, descriptions and `NoDisplay` come from
those entries. Pin/unpin and favorite reordering are available from app menus.

## Everyday desktop tools

Search for **Screenshots** to open the capture toolbar.
Wallpaper belongs in Settings → Wallpaper. The home clock is a passive time and date
display. `launcher page Wallpaper` opens its Settings destination; `launcher page Capture`
opens the standalone capture dialog. Open-window results appear in launcher search.
Services live outside the page loader: explicit capture requests continue
when the page closes. Native wallpaper surfaces load automatically after valid settings are read.
See [wallpaper](https://github.com/Vysp3r/Vela/wiki/wallpaper), [clock](https://github.com/Vysp3r/Vela/wiki/clock) and
[capture](https://github.com/Vysp3r/Vela/wiki/capture) for persistence, dependencies and limitations.


## Windows and expanded search

Search includes open windows, settings and shell actions. Enter activates a window,
opens the indicated settings control or launches an app.
See [provider coverage](https://github.com/Vysp3r/Vela/blob/main/docs/search-providers.md).

Window search activates native Wayland toplevels. No window previews are captured.

Settings includes Network, Bluetooth, Sound, Monitors, Brightness, Night Light, Power,
Color Scheme, Wallpaper, Notifications, Screen Lock, Shortcuts and About. Battery status
keeps its separate popup outside Settings.

The isolated launcher fixture runs with `sh tests/run-ui.sh` and
`sh tests/run-settings-navigation.sh`. Its pin/unpin/reorder keyboard case explicitly
focuses Search and checks the selected result after the preceding normal/scaled rendering
case, because the fixture uses a floating window whose focus can change during resizing.
This verifies synthetic key delivery; physical keyboard navigation in the live shell
remains a separate acceptance check.

## Shortcuts and transitions

F1 opens Settings → Shortcuts from any launcher page. It is also searchable.
Back restores the originating page and focus. Use Ctrl+F to focus Settings search and
Tab or Shift+Tab to move between controls. See [Input and shortcuts](https://github.com/Vysp3r/Vela/wiki/input-and-shortcuts).
`services/LauncherCatalog.js` owns tool labels, task aliases and the transient-page list;
Settings routes remain in `SettingsDestinations.js`.

The complete shell-action search list lives in `LauncherCatalog.actions()`. Settings-backed tasks such as
Notifications use their canonical Settings result instead of a second shell-action row;
their IPC routes remain available. Lock session remains searchable.

Focused search tests cover one canonical result per Settings destination,
menu pixels before hover in dark/light/OLED themes, and keyboard activation/dismissal.
These isolated checks do not establish real Hyprland popup rendering or pointer behavior.

Opening and closing fade using Theme's page duration. Closing releases keyboard ownership
and disables content immediately; the mapped surface survives only for the exit fade.
Capture closes without a lingering fade when busy; Bluetooth closes immediately
to release preview/discovery lifetimes. The input region clears as soon as closing begins. Reduced motion makes transitions instant.
Offline Network and powered-off Bluetooth shortcuts remain visible while hardware exists;
removed hardware has no keyboard stop. Connection state remains in their icons and tooltips.

## Canonical routing

`SettingsDestinations.js` owns Settings IDs, canonical labels and compatibility aliases.
`LauncherCatalog.js` owns task destinations and resolves the public `launcher page` IPC
route; the launcher uses the same Settings alias resolver. Existing page names remain
accepted. Search uses current labels and descriptive keywords, without indexing
legacy route names.
`DetailView.qml` keeps a readable component switch, including standalone editors needed
by compatibility fixtures; it does not define a second set of search aliases.

The keyboard reference lives in **Settings → Shortcuts**. F1 and the legacy
`Keyboard help` route open that Settings destination.
