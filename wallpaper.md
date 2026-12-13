# Wallpaper

Open Settings → Wallpaper, or search for wallpaper/background. Existing
`launcher page Wallpaper` IPC resolves to this same editor.

Vela can draw a background on each connected display with native Quickshell
background-layer windows. Wallpaper management is always active after valid settings
load, with a solid black background when no wallpaper has been selected. Vela never
stops, edits or configures another wallpaper application; ordering between competing
background clients is controlled by the compositor.

The editor is always available. Choose image opens the file chooser;
Use solid color clears the image. Background color opens an opaque RGB color picker.
Accepted image, color, layout and particle changes save automatically. Image file details retains an optional
absolute-path editor. Fill, Fit, Stretch and Center appear when an image is selected.
The background color remains visible around fitted images or after image-load errors.
Choose All displays to edit the default, or a connector to override it. Disconnected
saved connectors remain editable. Use the default wallpaper removes that override.
Changes queue in WallpaperService per display. There are
no Apply/Discard buttons. Switching displays or leaving Settings does not drop accepted
edits. Rapid changes coalesce, and a newer edit waits for the in-flight write to finish.
Failed displays retain their edits and show an error with Retry saving; other displays
can still save. Manual image paths save when editing finishes, not while typing.

Choose **Particles** in Wallpaper type for dim blue-gray dots on a pure-black
background. The type is saved per display and inherits from All displays like images.
Image paths, colors and layouts are preserved when switching types. Switching back to images checks
the saved image files again. Particle backgrounds always use black, regardless of the
saved image background color. Choosing a type saves it automatically.

Expand **Particle options** to adjust style, shape, density, speed and color.
The disclosure state survives Settings navigation; accepted values live in the service. Particle style offers
**Drifting** (the existing default) and **Starry night**.
Starry night uses slowly drifting, scattered round stars with varied sizes and brightness,
each moving in its own stable direction at a depth-dependent speed,
with gentle independent twinkling. Density and color apply to both styles; the speed
control becomes Animation speed for stars and adjusts both drift and twinkling.
Stars fade at the edges before wrapping. Reduce motion freezes both motion and twinkling.
The saved per-display `particles.style` is `drift` or `starry`; older preferences
keep drifting. Switching styles preserves the drift shape and other options.

Particle shape for Drifting offers Circle (default), Square and Diamond, all using the same
small native rectangles without extra effects. Shape is saved per display.
Density offers Sparse (24), Balanced (48, default) and Dense (96). Drift speed
has Slow, Normal and Fast choices. Choose color opens a color picker for any
opaque RGB particle color, with a swatch and hex value in the editor. Accepting the
picker updates and saves the color. Cancel leaves the current value unchanged. The background stays pure black. Older Cool blue, Soft white and Warm
gold preferences retain their original colors.
These settings preview immediately and persist per display under `particles`
(`style`, `shape`, `density`, `speed`, `color` as `#RRGGBB`; legacy color names also load). Switching to images preserves them. Density is
bounded independently of resolution; speed changes drift distance, not the frame rate.

Particles use 24–96 small native Qt Quick rectangles per output, with stable scattered
positions and gently curving upward drift, or slower twinkling stars. Depth varies size, brightness and speed;
particles fade at the edges before wrapping. Dot sizes adapt to the preview and
output size. A native frame animation advances motion using elapsed frame time,
clamped after stalls to avoid jumps. There is no browser, Canvas, blur, linking-line
calculation or new dependency. The component is only loaded for that type. Reduce
motion freezes the dots in place, and hidden or zero-size components stop animation. The editor shares
the same renderer. Animation pauses on an output whose active normal workspace has
an actual fullscreen window (maximized windows do not qualify), unless a special
workspace is visible. A scoped Rust logind observer pauses all wallpaper motion when
the session reports locked or inactive. Missing session state falls back to normal
animation and reconnects; it never changes locking or power policy.

Compositor frame callbacks remain the DPMS throttle: there is no shell polling or
independent animation timer. The installed Quickshell API does not expose a live
output-power signal, so Vela does not freeze from a potentially stale monitor snapshot.
Physical power-off/wake behavior, including mixed powered-on/off outputs, needs live
acceptance. Ordinary overlapping windows do not pause animation. Actual GPU/power
cost on high-resolution, multi-monitor desktops requires live measurement.

Preferences live in `$XDG_CONFIG_HOME/vela/wallpaper.json` (normally
`~/.config/vela/wallpaper.json`), written atomically with private permissions.
Malformed files produce a visible error and leave wallpaper disabled; loading
does not overwrite them. Saving is blocked until the corrupt file is repaired or
moved aside, then **Retry loading** succeeds. Reads accept only regular files and
consume at most 512 KiB; FIFOs, oversized files and unavailable links are preserved.
A ten-second worker deadline releases a stalled operation and offers Retry loading.
A timed-out save must be reloaded before another edit, since it may have reached disk.
The legacy `enabled` field is ignored by the shell after a successful load and saved
as true on the next accepted edit. Loading alone does not rewrite existing files.
Missing images on other saved displays do not prevent
editing the current display. Qt image decoder errors show a solid-color fallback;
the editor preview identifies unreadable images. Image availability is checked
when saving an edited entry. PNG, JPEG, WebP, BMP and AVIF paths are accepted;
actual decoding depends on installed Qt image plugins. Files above 100 MiB are
refused. Background windows do not request keyboard focus or pointer input.

Pending accepted edits belong to the service and survive page destruction. A shell
reload releases queued edits; completed writes remain on disk. A failed display does not
block valid edits to another display. Validation covers private atomic persistence, malformed-store preservation,
legacy rotation ignored without a write, per-display precedence, particle animation and
reduced-motion behavior. Run `python3 -m unittest discover -s tests -p test_wallpaper.py`
and `sh tests/run-wallpaper-ui.sh`. Hardware performance, actual output placement,
hotplug, native chooser and missing-image fallback still require live acceptance.

## Particle rendering budget

Particle binding updates are capped at 30 Hz within the native frame lifecycle, independent
of the output refresh rate. No independent background timer forces scene updates. Independent
particle seeds, directions, twinkle and boundary fading are preserved. Time advances by
at most 50 ms per update using frame elapsed time, never wall-clock time; hiding/disabling
animation clears the accumulated frame budget,
so resume does not jump. Reduced motion still stops animation.

Run `python3 tests/benchmark-wallpaper.py --output /tmp/wallpaper-cost.json` for a private
Cage/software-renderer comparison at sparse/normal/dense settings, one/two surfaces and
stopped animation. The fixture records actual surface sizes and scene-update intervals and verifies
that animation occurred. Its results describe isolated software rendering; physical
GPU and power cost require live measurement.

Current regression budgets and measurements are in [Performance](https://github.com/Vysp3r/Vela/blob/main/docs/performance.md).
Particle updates now assign each dot's position/opacity in one pass, retaining cached
per-dot constants instead of a chain of changing QML properties. Image previews opt
out of Qt's shared image cache so visiting different wallpapers does not retain them
there after the editor unloads. Saved wallpaper choices and animation density are unchanged.
