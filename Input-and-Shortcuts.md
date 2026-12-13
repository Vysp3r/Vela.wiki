## Launcher and Settings

| Keys | Action |
| --- | --- |
| Type in the launcher | Search apps, settings, and shell actions. |
| Arrow keys | Move between pinned apps or through search results. |
| Enter | Open the highlighted app or result. |
| Ctrl+P | Pin or unpin the selected app. |
| Ctrl+Left / Ctrl+Right | Move a pin in the grid or from the empty search field. |
| Menu | Open actions for a focused pin or selected app result. |
| Tab / Shift+Tab | Move between controls. |
| Escape | Cancel an action, go back, clear search, or close the launcher. |
| F1 | Open **Settings → Shortcuts**. |
| Ctrl+F in Settings | Focus Settings search. |
| Down in Settings search | Enter the results. Up from the first result returns to search. |
| Right / Left in the Settings sidebar | Enter a group or return to its heading. |
| Home / End in Settings | Focus the first or last item in a section or result list. |

## Shared desktop bindings

Super is the Windows key. These defaults apply if you use Vela's shared Hyprland configuration.

| Keys | Action |
| --- | --- |
| Super+Space | Toggle the launcher. |
| Super+Enter | Open the configured terminal. |
| Super+L | Lock the session. |
| Super+Alt+C | Open power options. |
| Super+1–3 | Activate one of the first three regular workspaces on the focused display. |
| Super+mouse wheel | Cycle regular workspaces on the display under the pointer. |
| Super+S | Toggle the special workspace. |
| Super+Shift+S | Move the active window to the special workspace. |
| Print Screen | Open screenshot controls or cancel a countdown. |
| Super+Print Screen | Capture the desktop. |
| Super+Shift+Print Screen | Capture the active window. |
| Media and volume keys | Control playback, volume, or microphone mute. |

See the [full shared bindings](https://github.com/Vysp3r/Vela/blob/main/integrations/hyprland/desktop-bindings.lua) and [desktop configuration](https://github.com/Vysp3r/Vela/blob/main/integrations/hyprland/desktop.lua). Put private Hyprland and shortcut changes in `vela/overrides/hyprland.lua` and `vela/overrides/shortcuts.lua` under your config directory.

## Workspace switcher

- Click a preview to switch to that workspace. **Super+mouse wheel** works over the popup and on the desktop.
- Use **Left** and **Right** when the switcher has keyboard focus. **Escape** dismisses it.
- Run `qs -c vela ipc call workspace open` to show it on the focused display.

The list uses Hyprland's order, with numbered workspaces first and named workspaces alphabetically after them.
