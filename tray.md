# Wine and legacy X11 tray integration

Vela's native Quickshell tray consumes StatusNotifierItem (SNI). Wine/Proton and
older X11 applications often publish XEmbed icons instead. `vela-tray-bridge`
accepts those icons and republishes them into the same tray, including image
updates, activation and middle-clicks. This is protocol integration, not a rule
that discards Wine tray windows.

The Rust executable is built alongside `vela-backend`, installed by the checkout
and package workflows, and owned by TrayService through ProcessSupervisor. It
starts when DISPLAY is available, outlives the launcher, and stops with the shell.
The helper yields to an existing X11 tray owner; failures retry with bounded
backoff. It re-registers icons when the status-notifier watcher reappears. No
separate autostart entry or personal Hyprland configuration change is needed.

The implementation pins [xembsni](https://github.com/jmylchreest/xembsni) to revision
`7de94a2afdc8bed78afd448b4dbe49076de3b98a` in Cargo.toml/Cargo.lock. The tray-host
crate is patched in `backend/vendor/xembsni-tray-host`: invisible input/bounding
shapes prevent Hyprland from showing the embedding container at a screen edge.
Empty Wine fallback containers are hidden only for the docked explorer.exe PID
and exact Wine tray identity, and restored on shutdown. Upstream attribution and
patch notes are in that directory's VELA.md.

DBusMenu applications keep the existing native menu rendering. For applications
without a DBusMenu export, right-click and the Menu key use the version-1
`tray.context_menu` backend request (`tray_actions` subscription). The request
contains the item's Id, Title and integer screen coordinates. The backend resolves
registered tray items on the session bus and calls ContextMenu on exactly one
matching item; it rejects disappeared or ambiguous identical instances. This
fallback is needed because Quickshell 0.3.1 does not expose native ContextMenu or
the item's D-Bus address. Wine draws its own native menu. Before forwarding a
click, the bridge moves its
invisible embedding container to the interaction point and sends the icon a
root-relative ConfigureNotify. A short 50 ms grace period lets Wine process its
posted geometry update before hit-testing the click. The bridge keeps empty
bounding/input shapes and does not warp the real pointer. Missing activation
coordinates use the current X pointer position. Menu placement can vary
with compositor/XWayland scaling. Applications that ignore synthetic X11 input
may need to be opened normally; universal Wine application compatibility is not
assumed.

For checkout installs, rerun `python3 scripts/build-backend.py` before activating
new QML. Packaged installs put the bridge in `/usr/lib/vela`. No Python worker is
introduced: the existing paths.py launcher execs directly into the Rust binary.

Validation: run the disposable installation and packaging tests, the UI harness
(native-menu fallback plus click/drag preservation), and the private-bus Rust tray
test. Real-session verification must separately check icon capture, disappearance
of floating tray containers, left/right/middle-clicks, and reconnection. Test apps
that synthesize XEmbed do not establish compatibility with every Wine build.
