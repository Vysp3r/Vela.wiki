# Window search

Launcher search includes open windows; selecting a result activates its native
Wayland toplevel handle. `WindowService.qml` owns the native Hyprland model.
No window history, titles or screenshots are saved, and Vela makes no native
window-capture requests.

Search ranks all matching windows before retaining the best 20, using the launcher's
shared scoring rules. Exact title matches take priority over partial matches even
when they occur later in the compositor model; equal scores and titles retain model order.

`sh tests/run-windows-ui.sh` checks the retained service with mocked windows,
including bounded ranking, search, stale windows and dispatch handling. Real window
activation remains a separate live-session check.
