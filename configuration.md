# Configuration and integrations

## Preferences

Preferences live at `$XDG_CONFIG_HOME/vela/preferences.json`, outside both the package and checkout. Legacy data is migrated without deleting the original; see [setup and migration](https://github.com/Vysp3r/Vela/blob/main/docs/setup.md). The file stores favorites, audio choices, appearance, privacy and comfort preferences. Defaults remain in `Preferences.qml`.

Open **Settings** from the launcher button, search, or `launcher page Settings`.
The sections appear in this order.

| Section | Contents |
| --- | --- |
| Connectivity | Network and Bluetooth. Opens on Network. |
| Sound | Output, Input and Applications |
| Displays | Monitors, Brightness and Night Light |
| Power & Lock | Power profile, battery and UPS readings, charge limits and screen-lock timing |
| Appearance | Style and Wallpaper |
| Notifications | Do Not Disturb and message previews |
| Shortcuts | Launcher navigation and keyboard shortcut reference |
| About | Shell information and credits |

Select a category to show its sidebar entries. Settings search can take you directly
to a page or control. Use the Left and Right arrow keys to move between a category,
its entries and the page controls.

Setup is a separate installation workflow. Existing private settings and integration
files remain user-owned.

Workspace-name feedback appears for **1.6 seconds** by default.
Saved per-monitor workspace order remains editable by dragging previews; see [input and shortcuts](https://github.com/Vysp3r/Vela/wiki/input-and-shortcuts).
Keyboard navigation and theme support for readable sizing, larger targets and
reduced motion remain built in; existing private accessibility values still load.

- **Color Scheme**: Vela uses one Adwaita-inspired interface. The color-mode selector offers **Automatic**, **Light**, **Dark** (charcoal), and **Pure Black**. Selecting a mode saves immediately. Automatic switches between light and charcoal dark using the local clock, defaulting to **07:00–19:00** light hours. Its schedule fields accept 24-hour `HH:MM` times; equal or invalid times are rejected, overnight intervals are supported, and the start minute is inclusive. **Use pure black at night**, shown only in Automatic mode, replaces scheduled dark hours with OLED black while keeping light hours unchanged.
## Network

Open **Settings → Connectivity → Network**. The **Ethernet** section appears first when available.
In the **Wi-Fi** section, the **Wireless adapter** card
contains the switch and a refresh button to look
for access points. Nearby networks appear directly below the card, followed by
saved Wi-Fi profiles.


## Audio

Open **Settings → Sound** and choose **Output**, **Input** or **Applications** in the sidebar.

Device settings inside each Output/Input card provide Name and Profile. Edit Name and press Enter or leave the field to save a Vela-only alias; Escape cancels and clearing the field restores the original name. Off disables the entire hardware card, and its inactive card remains available to choose another profile. Mono/stereo/surround hardware choices depend on the advertised profiles.

Applications groups streams from the same application into a card with independent
volume and mute controls. The session manager owns routing. `audioNames` retains local aliases.
Hardware profile persistence is managed by WirePlumber.

## Monitors

Open **Settings → Displays → Monitors** for monitor configuration. Choose
**Brightness** or **Night Light** in the Displays sidebar to open those controls.

The Monitors page has a numbered arrangement preview and keyboard-accessible selector above the selected screen’s settings. The centered preview, settings and Apply/Discard actions use the same Settings scroller. Display uses a larger centered panel, capped to the available screen; selecting screens does not resize it. Select a screen to edit it; adding screens does not increase the panel height. The preview reflects draft positions, rotation, and scale; only enabled screens appear in the preview. Disabled screens remain selectable in the dropdown. Overlapping or very small screens remain selectable using the dropdown. Display labels show model names without serial numbers or raw hardware descriptions; connectors are available in tooltips.

- **Display settings** read live connectors and advertised modes. Refresh rates are listed numerically from lowest to highest, preserving fractional rates. Resolution, refresh rate, interface scale (0.5–4), and enabled state remain available. Color/HDR and 8/10-bit depth rows sit directly below refresh rate, without a disclosure; VRR policy remains visible when supported. Scale examples explain the multiplier; invalid scale input restores the current draft value. HDR selects 10-bit output and depends on monitor/driver support; support is not inferred from a marketing name. VRR policies follow [Hyprland’s variables](https://wiki.hypr.land/Configuring/Basics/Variables/); color modes follow its [monitor documentation](https://wiki.hypr.land/Configuring/Basics/Monitors/).
- **Arrangement** is edited directly in the preview: drag screens into position and let their edges snap together. Arrow keys move the focused screen by 20 logical pixels; Shift moves by one pixel. Orientation is always visible in the settings group. Moves are staged until Apply. Mirrored displays are rejected rather than silently changing their mirror relationship.

Edits stay in the page until **Apply changes**. A separate systemd user worker is armed before any output changes; keep or revert within 35 seconds. If confirmation is absent, the worker attempts to restore the previous live modes, layout, colors, and enabled states even if Vela exits. Output activation is verified before other outputs are disabled. At least one display must remain enabled. All editor changes share the same transaction and lock. Do not disconnect the previous displays during a test, since recovery requires them.

**Keep** atomically saves the confirmed output settings to private `~/.config/vela/display-settings.lua`. The shared desktop loader reads this file after private overrides, so confirmed layout, HDR/color, depth and VRR settings survive login and compositor reload. Unconfirmed, expired and reverted trials never replace it; a save failure leaves recovery armed. Independent Hyprland configurations must load this file after their own monitor rules.

The Rust backend reads the connector’s immutable DRM `vrr_capable` property and parses its EDID through libdisplay-info. HDR requires advertised PQ/Type-1 metadata and the driver’s HDR metadata property; wide-color choices require advertised BT.2020 RGB signal support. Detection runs with the display snapshot and hotplug events. Missing libraries, permissions, corrupt EDID, or ambiguous connector names leave support unknown.

Only advertised choices are offered: sRGB and Automatic remain available; HDR/EDID HDR and wide/EDID color appear when detected. Fixed DCI-P3, Display P3, and Adobe RGB presets are manual overrides rather than capability flags, so they are no longer offered as new choices. An already configured or loaded mode remains visible as “current”, preserving existing drafts. VRR is hidden unless supported or an existing positive VRR setting needs to remain visible. Unknown HDR support is identified in the row subtitle. Capabilities are refreshed from the live connector, never taken from draft data. Advertised support does not guarantee every resolution, refresh rate, bit depth, cable, and driver combination will work; the existing guarded Apply flow remains necessary.

Hyprland exposes current VRR activity but not the configured per-output VRR policy. Vela therefore initializes and restores that policy from its last editor transaction in the current session, falling back to the last confirmed persistent output settings, or the system default when neither exists. External runtime VRR overrides are not discoverable and cannot be restored exactly by this editor. Live resolution, refresh, position, scale, transform, and color mode come from the compositor.

## Shell appearance

`Theme.qml` owns Vela's Adwaita light/dark and black palettes. `SharedPalette.qml`
supplies the default font. **Settings → Appearance → Style** offers installed fonts,
point sizes and icon themes. Selecting a value applies it to Vela and desktop applications.
This updates only font/icon keys in GNOME settings and private GTK/Qt toolkit files.
The optional Hyprlock package
ships a static black template. See [appearance](https://github.com/Vysp3r/Vela/wiki/appearance).

## Session

`systemd/vela.service` starts `qs --no-duplicate -c vela` under `graphical-session.target`. Use either the service or compositor/manual startup; avoid starting two notification owners. Other desktop services and Noctalia package installation are outside the installer scope.

Display recommendations are computed alongside capability filtering: Automatic falls back to sRGB if unavailable. Hyprland’s Automatic preset chooses sRGB at 8-bit or supported wide color at 10-bit; HDR capability alone does not make persistent HDR the recommended default. Preserved current-only modes are never recommendation candidates. The recommendation badges do not modify the draft, change current selections, or apply display settings.

Selecting HDR or HDR EDID sets 10-bit output and disables the color-depth dropdown. Switching to an SDR mode re-enables it.

Hyprland reports the resolved color preset after applying Automatic. Vela preserves a known Automatic policy from its completed transaction in the same compositor session when the reported preset matches the expected result. The snapshot retains the resolved preset separately. An external change to the identical resolved preset cannot be distinguished from Automatic through this API.

## Notifications, comfort and tray

Private preferences retain tray order, global/per-sender notification previews and Night
Light mode/temperature/schedule. Writes coalesce for 120 ms and use private mode 0600.
Saved workspace order remains active in the switcher and compositor cycling.
See [comfort](https://github.com/Vysp3r/Vela/wiki/privacy-and-comfort), [appearance](https://github.com/Vysp3r/Vela/wiki/appearance) and
[application entries](https://github.com/Vysp3r/Vela/wiki/launcher#application-entries).

## Application launch workspace

Vela launches desktop entries through Hyprland’s native exec dispatcher, which
creates a fresh launch-workspace token, then through `uwsm app -t service`.
The token is passed explicitly as a per-service `Environment` property because
UWSM service mode does not automatically inherit it. Desktop IDs are shell-quoted;
app commands remain owned by the desktop entry and UWSM.

Shared desktop defaults use `misc.initial_workspace_tracking = 1` for single-use
placement. Personal Hyprland configurations need this setting
and equivalent token forwarding in app keybindings:

```lua
hl.config({ misc = { initial_workspace_tracking = 1 } })
local launch = 'uwsm app -t service -p "Environment=HL_INITIAL_WORKSPACE_TOKEN=$HL_INITIAL_WORKSPACE_TOKEN" -- '
hl.bind("SUPER + Return", hl.dsp.exec_cmd(launch .. "xdg-terminal-exec"))
```

Explicit monitor/workspace rules can override launch tracking. In particular,
`workspace = "unset"` cancels the tracked destination; remove it from rules for
apps that should stay on their launch workspace. Existing app processes need a
fresh launch to receive a token. An app that forwards a request to an existing
process may retain that process’s placement; setup does not move existing windows.

The shared launch helper also passes `VELA_LAUNCH_WORKSPACE` and `VELA_LAUNCH_TIME`
to recover startup placement when a splash consumes the native token. This fallback
expires after 120 seconds and skips processes with another visible, mapped,
nonfloating window. Untimestamped legacy markers are ignored. It does not keep
future browser windows or children of long-running launchers on an old workspace.
No game-specific workspace routing or return policy is applied.

See [Hyprland workspace tracking](https://wiki.hypr.land/Configuring/Basics/Variables/).

## Window placement and workspace cycling

`integrations/hyprland/window-placement.lua` retains launch-origin recovery, ordinary
floating centering, bounded off-output XWayland recovery and Godot menu anchors.
It never assigns game workspaces or reads `gaming-monitor`.

`workspace-cycle.lua` returns a binding callback for a direction. It cycles regular
workspaces on the pointer's monitor. It dispatches through Vela's workspace IPC so
the popup and compositor binding follow the same saved per-monitor order. New workspaces append in numbered then named order;
navigation wraps. The switcher does not renumber workspaces or move windows.

Monitors → Identify displays shows screen numbers without applying display drafts.
Vela-only readability preferences remain private.

## Shared desktop and private overrides

[Desktop migration](https://github.com/Vysp3r/Vela/blob/main/docs/desktop-migration.md) defines the source-owned compositor/session/greeter defaults, private override boundaries, automatic checkpoints and reviewed restore. Existing personal compositor files remain overrides; the source does not absorb their monitor names or application policy.


The [shared desktop loader](https://github.com/Vysp3r/Vela/blob/main/docs/desktop-migration.md#shared-hyprland-implementation-and-an-existing-desktop)
loads repository behavior before private settings. Use its `VELA_DESKTOP.bind` API
when replacing a supplied shortcut. Print opens screenshot controls or cancels a
pending delay. Super+Print captures the desktop and Super+Shift+Print captures the
active visible window. See [Input and shortcuts](https://github.com/Vysp3r/Vela/wiki/input-and-shortcuts#shared-desktop-bindings)
for the shared defaults.

### Startup windows and persistent-token loss

Hyprland 0.56.2 removes a persistent launch token when its first owning window
unmaps (`CWindow::onUnmap`), even if that process or its children will open another
window. A splash/updater closing can therefore make the main window follow the
pointer despite `initial_workspace_tracking = 2` and correct UWSM token forwarding.
See the [versioned compositor source](https://github.com/hyprwm/Hyprland/blob/v0.56.2/src/desktop/view/Window.cpp).

The shared `VELA_DESKTOP.launch` captures an additional per-process
`VELA_LAUNCH_WORKSPACE` property before spawning. The launcher uses that common path;
independent compositor configs retain native token forwarding. The existing compositor
window-open adapter restores the captured workspace before floating placement. It
does not change focus, recreate missing workspaces, move already open windows, or create a persistent settings store. Child processes inherit the
same origin, independently of the lifetime of the first window. Processes launched
before this change need a fresh launch to receive the fallback.

For deliberate per-app placement rules that should override the launch origin, add
`tag = "+vela-no-launch-tracking"` to the private matching window rule. Ordinary
manual moves after opening are left alone; later child windows still use the saved
launch origin. Origin recovery only applies to launches through the shared path.

Confirmed-settings and transaction reads require regular files and are
bounded to 1 MiB. Special files and oversized data report failure instead of blocking the
worker or replacing recovery data. This does not exercise display switching or rollback.
