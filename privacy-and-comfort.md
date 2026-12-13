# Notifications and display comfort

Services own system state. The launcher, media and notifications IPC targets remain.

## Notifications

Message previews can be disabled globally. Existing private per-sender preview exceptions
remain respected. Hidden previews are absent from display and accessibility labels.
Do Not Disturb suppresses ordinary arrivals without replaying them when it ends;
critical notifications bypass DND. Live notification expiry, replacement, actions and
reload persistence remain.

## Screen Lock

**Settings → Power & Lock → Screen Lock** contains Lock after and Sleep after, with automatic saving,
validation, queued changes and explicit retry after failure. Eligible independent
idle services activate saved policies; external configurations remain untouched.
See [session settings](https://github.com/Vysp3r/Vela/wiki/session). Lock-before-sleep and normal idle inhibition stay.

## Night Light and brightness

Open **Settings → Displays** for the Night Light and Brightness controls. Night Light offers Off, Manual and Scheduled with automatically saved temperature and
schedule values. Scheduled intervals use local time with start inclusive and end
exclusive. The native clock plus backend clock/resume events reconcile the schedule.
There is no temporary override or resume-schedule state. Hyprsunset ownership refuses
competing color managers/configuration and stops only Vela's own child.

Brightness retains exact DRM connector mapping, laptop backlight/DDC support, latest-value
coalescing, hardware readback and hotplug identity checks. No gamma dimming is introduced.

Isolated fixtures validate the remaining adapters and UI without live lock, power,
brightness, color, network or display actions. Real Wayland, portals and hardware need
separate deliberate session checks.
