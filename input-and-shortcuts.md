# Input and shortcuts

## Launcher and Settings

| Shortcut | Action |
| --- | --- |
| Type in launcher search | Search apps, windows, Settings and shell actions |
| Arrow keys | Move between pinned apps, or use Up/Down to move between search results |
| Enter | Open the selected result or pinned app |
| Space on a focused pinned app | Open the pinned app |
| Ctrl+P | Pin or unpin the selected app |
| Ctrl+Left / Ctrl+Right | Move a pin earlier or later from the grid or the empty search field |
| Menu | Open actions for a focused pin or selected app result |
| Tab / Shift+Tab | Move between controls |
| Enter / Space on a button | Activate the button |
| Escape | Cancel the current action, go back, clear launcher search or close the launcher |
| F1 | Open Settings → Shortcuts from the launcher |
| Ctrl+F in Settings | Focus Settings search |
| Down in Settings search | Enter the results. Up from the first result returns to search. |
| Up / Down in Settings | Move through search results or sections |
| Home / End in Settings | Focus the first or last result or section |

## Shared desktop bindings

Super is the Windows key. These defaults apply when the shared desktop
configuration is loaded. Personal Hyprland configuration can override them.

| Shortcut | Action |
| --- | --- |
| Super+Space | Toggle the launcher |
| Super+Enter | Open the configured terminal |
| Super+L | Lock the session |
| Super+Alt+C | Open power options |
| Super+1–3 | Select one of the first three regular workspaces on the focused monitor |
| Super+Mouse wheel | Cycle regular workspaces on the monitor under the pointer |
| Super+S / Super+Shift+S | Toggle the special workspace or move the active window to it |
| Print Screen | Open screenshot controls or cancel a delayed capture |
| Super+Print Screen | Capture the full desktop |
| Super+Shift+Print Screen | Capture the active window |
| Play/Pause / Previous / Next | Control media playback |
| Volume Up / Down / Mute | Adjust or mute output volume |
| Mic Mute | Toggle microphone mute |

The full shared binding list is in [desktop-bindings.lua](https://github.com/Vysp3r/Vela/blob/main/integrations/hyprland/desktop-bindings.lua)
and [desktop.lua](https://github.com/Vysp3r/Vela/blob/main/integrations/hyprland/desktop.lua).
The optional [standalone bindings](https://github.com/Vysp3r/Vela/blob/main/integrations/hyprland/bindings.lua)
also map F13 to the launcher. The shared desktop loads `vela/overrides/hyprland.lua`
and `vela/overrides/shortcuts.lua` for private configuration.

## Workspace switcher

Super+Mouse wheel uses Vela's `workspace cycle` IPC, follows the order shown in
the switcher and wraps at the ends.

The top-center switcher appears on the monitor whose workspace changes and hides
after 1.6 seconds. Hovering or holding a preview keeps it open. Click a preview to
switch; Super + wheel works over the popup as well as the desktop. Overflow buttons
page through larger workspace sets. Escape dismisses it; Left/Right cycle while
the popup has keyboard focus. `qs -c vela ipc call workspace open` reveals it on
the focused monitor. Drag a preview to rearrange it; an insertion marker shows the
destination, and holding near an edge pages through overflow. Dragging keeps the popup
open and never activates a workspace. Dropping outside cancels the move. Order is saved
per monitor in private preferences, including positions of temporarily absent workspaces.
New workspaces append in numbered then named order. This changes navigation order,
without renumbering workspaces or moving windows. Previews use window geometry and app
icons, without capturing window pixels. The popup, arrow keys and desktop wheel use the saved order.

The switcher refreshes native window geometry immediately on reveal and at most
every 200 ms while visible. One timer in `WindowService` serves all monitors and
stops when the last popup hides. This fills gaps in Hyprland's event cache after
window creation, resizing and tiled reflow; there are no shell subprocesses or
background refreshes for hidden previews. App icons remain static placeholders,
not captured application contents.

Workspace cycling dispatches through `hl.dsp.focus`, supporting Hyprland 0.56 and 0.57
without the changed `monitor:set_workspace` argument format. Named
workspaces can have negative IDs on 0.56 or no numeric ID on 0.57.

`lua tests/workspace-cycle.lua` checks pointer-monitor IPC routing and quoting;
`lua tests/desktop-config.lua` checks the shared bindings without executing commands.
Physical input/focus behavior still needs separate session validation.
`sh tests/run-workspace-ui.sh` checks popup timing, held clicks, preview activation,
wheel directions, drag/cancel/overflow, saved-order reload and appearance request coalescing
on an isolated Wayland compositor;
`sh tests/run-windows-ui.sh` checks monitor-local ordering and dispatch.
