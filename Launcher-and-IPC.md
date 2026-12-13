Open the launcher with **Super+Space** when using Vela’s shared Hyprland bindings. Type a name to find apps, settings, and actions such as taking a screenshot. Use [workspace previews](https://github.com/Vysp3r/Vela/wiki/Workspace-Previews) to see open windows on other workspaces.

## Pin and launch apps

| Task | What to do |
| --- | --- |
| Open an app | Select it and press Enter. Space also opens a focused pin. |
| Pin or unpin | Press Ctrl+P or choose the action from the app’s menu. |
| Reorder pins | Use Ctrl+Left or Ctrl+Right from the grid or empty search field. |
| Open an app’s actions | Right-click it or press the Menu key. |
| Move the selection | Use the arrow keys. |

## Open a setting

Search for a page or control, such as **Night Light** or **font size**. **F1** opens Shortcuts. In Settings, **Ctrl+F** focuses search, and **Escape** backs out of the current view.

## Application entries

Vela reads installed desktop entries. Put personal `.desktop` files in `${XDG_DATA_HOME:-$HOME/.local/share}/applications`. The entry supplies the name, icon, and launch command.

## IPC commands

Prefix each command below with `qs -c vela ipc call`.

| Command | Action |
| --- | --- |
| `launcher toggle` | Toggle the launcher. Use `launcher open` or `launcher close` for an explicit state. |
| `launcher page Wallpaper` | Open a page. Names such as `Network`, `Bluetooth`, `Display`, `Audio`, `Battery`, and `Settings` also work. |
| `launcher power` | Open session power actions. |
| `capture open` | Open the screenshot toolbar. |
| `notifications open` | Open notification settings. |
| `media toggle`, `media next`, `media previous` | Control playback. |
| `launcher reload` | Reload the shell. |

See [Input and shortcuts](https://github.com/Vysp3r/Vela/wiki/Input-and-Shortcuts) for the full keyboard list.
