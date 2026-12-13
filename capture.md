# Screenshots

Vela provides PNG screenshots of regions, displays, visible windows and the desktop.

**Print Screen**, launcher search for Screenshots, or `launcher page Capture` opens
the same compact toolbar. Choose region, display, desktop or window, an optional
3/5/10-second delay, then Capture. Escape closes the toolbar. Capture closes the
launcher and toolbar before starting selection.

The options chevron reveals clipboard copying and the save folder. Options start
collapsed on each opening. Clipboard copying and the screenshot folder persist in
private preferences; option expansion does not. Folder edits require Save folder
or Enter. Narrow displays wrap the controls.

During a screenshot delay, a click-through indicator shows **Press Print Screen to cancel**.
Applications keep keyboard and pointer input so you can prepare the screen. Invoking
`capture open` again (the shared Print Screen binding) cancels the pending capture.
It disappears for the final 350 ms of the chosen delay so it is not included
in the screenshot. With No delay, only this brief surface-closing interval remains. Area selection still accepts Escape.
Opening it again does not start a capture. Capture options are owned by the shared capture service.
The **Also copy image to clipboard** toggle is in the screenshot dialog. It is saved
as `screenshotCopyToClipboard` in private Vela preferences and restored after reload
or login. Both toolbar captures and direct screenshot shortcuts use this value.
Older preferences default to copying off; changing the toggle saves automatically. The toolbar and launcher close
before capture. No delay freezes the displays as soon as the capture UI has closed;
a 3, 5 or 10 second delay freezes them when that delay ends.

The shared desktop binding calls `qs -c vela ipc call capture open`;
`capture close` dismisses it. Existing Super+Print (desktop) and Super+Shift+Print
(active window) direct shortcuts remain available. Shared direct shortcuts use
`capture screenshot desktop` / `capture screenshot active-window` so they also close
capture controls and wait 350 ms before capture. They ignore the toolbar delay without
changing it. Compositor configuration reload or next login applies this shortcut change.
Custom Hyprland configurations
can use the same open command for Print. Shared desktop users pick up the binding
on compositor config reload or next login.

Capture offers region, display, visible-window and full-desktop PNG screenshots. It needs `grim`;
region/display/window selection also needs `slurp`, `hyprpicker` and util-linux
`setpriv`; window selection needs Hyprland and
`hyprctl`, and optional clipboard copying needs
`wl-copy` from wl-clipboard. The dialog checks installed commands and explains missing
dependencies. Nothing is installed automatically.

Choose an area and optional 3, 5 or 10 second delay, then Take screenshot. Vela
closes its launcher before the helper starts. The helper freezes all displays with
`hyprpicker -r -z` before region/display/window selection and keeps that view in place
until `grim` has saved the selected crop. Applications continue running underneath;
only the displayed image is held. Full-desktop and active-window shortcuts capture
directly because they have no interactive selection. Display selection
uses `slurp -o -r` to restrict choices to complete outputs. Escape cancels selection.
Window selection offers mapped, non-hidden windows on the active workspaces of all
monitors, including visible special workspaces. It reads compositor geometry on demand,
then restricts `slurp` to those rectangles. It does not focus, raise or move windows.
Selection uses the window rectangles read just before freezing. A window that moves
or closes during selection still appears in the frozen image; the helper does not
recheck its live geometry afterward.
The result is a screen crop: overlapping windows are included, obscured contents are not
reconstructed, and shadows outside the window rectangle are excluded. A window can still
change between the geometry read and initial freeze; capture across outputs is not atomic.
Selection times out after two minutes. The freeze is released on cancellation,
errors and timeout, and before clipboard delivery. Only the owned freezer process
is terminated; `setpriv --pdeathsig TERM` also asks it to exit if the capture helper dies.
If the freezer exits before capture completes, the helper reports an error and
removes the incomplete image instead of accepting a live-screen capture.

The Rust capture worker owns selection/save/clipboard orchestration and the bounded
freezer child. On success, cancellation and errors it sends SIGTERM and waits for
the freezer to exit, allowing hyprpicker to unlink its shared-memory buffers before
returning the result. A child that fails to exit within two seconds is killed and reaped.
Unconditional SIGKILL bypasses hyprpicker cleanup: repeated captures can fill the
session runtime filesystem and cause SIGBUS in both hyprpicker and the compositor.
Forced termination or a crash can still leave buffers; cleanup must only target
confirmed abandoned `.hyprpicker_*` files, never active buffers or unrelated runtime data.
The implementation follows [Hyprland's grimblast freeze approach](https://github.com/hyprwm/contrib/blob/main/grimblast/grimblast)
with a 200 ms render settling interval before starting slurp. Hyprpicker exposes no
readiness handshake, so slow-compositor startup and mixed-scale output rendering
still require real-session acceptance.

Opening the dialog again shows the last result
or failure and saved filename. A six-second, non-focus-taking result popup appears
after success or failure; its Open screenshots button returns to the dialog only on
request. Cancelled selection does not show a failure popup. Capture state belongs to the service and survives
closing its dialog. No screenshots happen automatically.

The dialog has a **Save folder** field for screenshots.
Enter an existing absolute filesystem path or mounted WebDAV address and press
Save folder (or Enter).
Clear and save the field to restore the default. Choices persist privately as
`screenshotDirectory`; direct shortcuts use them too.
Custom folders must exist: Vela fails instead of creating a missing mount path or
silently falling back. An unmounted share whose empty mountpoint still exists cannot
be distinguished from a regular folder. The choice is shared functionality; selected
paths remain private preferences.

Mounted WebDAV folders can be selected through their local filesystem path (including
GVfs paths under `/run/user/<uid>/gvfs/`), or a `dav://` / `davs://` address.
GIO resolves WebDAV addresses to the existing mount; Vela does not create a mount
or request credentials. Mount the share in Files first.
Remote permissions, filesystem operations, upload latency
need validation with the actual mount. A successful local write is not an independent
verification of remote durability. Vela does not manage mounts or credentials.

By default, screenshots go to the XDG Pictures directory's `Screenshots` folder, falling back
to `~/Pictures/Screenshots` when `xdg-user-dir` is unavailable or returns an invalid
path. Each file has a timestamp, random unique suffix and mode 0600, created
exclusively before capture. PNG data is written through the opened descriptor.
Incomplete or failed captures are deleted. Clipboard failure preserves the saved
file and reports a warning. Vela has no separate upload operation; a selected network
filesystem handles remote writes. Image copy replaces the
current clipboard only when explicitly selected.
Copy completion follows the `wl-copy` startup process exit status, with a ten-second
timeout. Its background clipboard owner may keep serving the image afterward;
Vela does not wait for that owner's inherited output streams to close.

All subprocesses use argument arrays, never a shell. Installed `grim -h`, `slurp -h`,
`slurp(1)` and `wl-copy --help` establish the command interfaces. Actual compositor
protocol support is evaluated only when a screenshot is requested.

## Validation

Run `python3 -m unittest discover -s tests -p 'test_capture.py'` and focused QML lint
on `services/CaptureService.qml`, `launcher/ScreenshotToolbar.qml` and
`osd/ScreenshotToolbarWindow.qml`. Tests mock every
capture/clipboard command and use temporary directories; no real screen is captured.
They cover selection/cancellation, exact arguments, invalid geometry, private unique
files, failure cleanup, timeouts, clipboard failure, missing tools and XDG path handling.
An additional subprocess regression models a successful clipboard startup with a
background child retaining stderr, ensuring this does not produce a false warning.
The installed QML metadata produces the existing QProcess exit-status lint warning.
`sh tests/run-capture-preferences.sh` verifies saving and restoring the clipboard
choice and save folder in separate shell processes, including the capture service request, cancellation
before capture and immediate/delayed helper dispatch.
`QT_QPA_PLATFORM=offscreen /usr/lib/qt6/bin/qmltestrunner -input tests/tst_capture_page.qml`
loads the screenshot toolbar and theme against a stub service,
including shared option updates, start/Escape actions, narrow toolbar layout, unavailable
tools and result states. Helper tests also cover visible/special workspace
filtering, window selection, frozen window geometry, forged selections, invalid snapshots, cancellation,
freezer startup failure, forced cleanup and freezer exit during capture. A real
subprocess fixture verifies parent-death cleanup using a fake freezer, without
connecting to Wayland.

The Python capture tests exercise the retained reference implementation. Run
`python3 -m unittest discover -s tests -p 'test_actions_backend.py'` with
`VELA_TEST_BACKEND` pointing to a freshly built executable for production Rust
coverage. Its fake freezer creates a buffer that only its SIGTERM handler removes;
success, selector failure, cancellation and invalid PNG tests check that cleanup
finishes before the response. A freezer that ignores SIGTERM checks bounded kill/reap
fallback. These tests do not exercise real Wayland capture.

Real-session checks remain: launcher/toolbar disappearance before capture, region/display choice with mixed
scales, frozen moving content at zero/3/5/10-second delays, PNG contents, clipboard image delivery, cancellation and save errors.
