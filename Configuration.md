Open **Settings** from the launcher or search for a setting by name. Use the sidebar to browse.

| Category | What you can change |
| --- | --- |
| Connectivity | Network opens first. Bluetooth is a separate sidebar entry. |
| Sound | Choose Output, Input, or Applications. |
| Displays | Choose Monitors, Brightness, or Night Light. |
| Power & Lock | Set a power profile, check Battery or UPS, and set lock and sleep delays. |
| Appearance | Choose Style or Wallpaper. |
| Notifications | Set Do Not Disturb and message preview privacy. |
| Shortcuts | Look up launcher and desktop bindings. |
| About | Find version information and project links. |

## Network and Bluetooth

- **Ethernet** shows the connection and its settings when available.
- **Wi-Fi** has the adapter switch and scan button in the same row. Nearby networks appear above saved profiles.
- Use **Bluetooth** to turn on an adapter and pair or reconnect devices.
- Configure VPN profiles in **Network**. NetworkManager needs the matching plugin for plugin-based VPNs. [Supported VPN plugins](https://github.com/Vysp3r/Vela/blob/main/docs/packaging.md#optional-vpn-plugins)

## Sound

Choose **Settings → Sound → Output**, **Input**, or **Applications**.

- **Output and Input** let you choose devices, change their levels, rename them, and select an advertised hardware profile. Enter saves a name. Escape cancels it.
- **Applications** lets you adjust and mute streams grouped by app.

## Monitors

Use **Settings → Displays → Monitors** to select a monitor, arrange outputs, or change modes. Choose **Identify displays** to match a monitor to its number. Use the selector for an overlapping or disabled monitor.

1. Drag a monitor in the preview, or move a focused monitor with the arrow keys. Hold Shift for one-pixel steps.
2. Review resolution, refresh rate, scale, and any color or VRR controls shown for the selected output.
3. Select **Apply changes**. Confirm with **Keep** within 35 seconds, or revert. Keep the previous displays connected during the trial so Vela can restore them.

Confirmed settings persist with Vela's shared Hyprland loader. If you maintain your own compositor configuration, see [display settings integration](https://github.com/Vysp3r/Vela/blob/main/docs/ui.md).

## Personal settings and shared defaults

- Vela preferences live in `${XDG_CONFIG_HOME:-$HOME/.config}/vela/preferences.json`.
- Edit personal shortcuts and Hyprland rules through the [private override paths](https://github.com/Vysp3r/Vela/blob/main/docs/desktop-migration.md#shared-hyprland-implementation-and-an-existing-desktop).
- Use [setup recovery](https://github.com/Vysp3r/Vela/blob/main/docs/setup.md) to review or recover applied desktop integrations.
- Use [desktop entries](https://github.com/Vysp3r/Vela/wiki/Launcher-and-IPC#application-entries) to change which apps appear and what their labels say.
