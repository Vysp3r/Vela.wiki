# Notifications and OSD

`NotificationWindow.qml` owns the notification UI and connects to `NotificationStore.qml`. The store tracks live notification objects without keeping notification history. Preserve timeout, resident/critical, replacement, action, and close semantics. Reloaded QML must not lose outstanding live notification behavior.

The Rust backend supplies replacement IDs that the installed Quickshell API does not expose reliably. Its dedicated BecomeMonitor connection filters Notify calls and discards message content before publishing IDs. See [backend protocol](https://github.com/Vysp3r/Vela/blob/main/docs/backend.md).

Only one shell/notification daemon should own the notification bus. Start Vela after the previous owner exits. Verify actions and placement in a real session after relevant changes.

`ReloadNotice.qml` reports reload problems and copies `qs -c vela log` for diagnostics. `osd/VolumeOsd.qml` displays audio feedback through the shared theme and audio service.

Notification app labels resolve the sender's desktop-entry hint through native `DesktopEntries` before falling back to its app name. For unnamed or generic “App” senders, a desktop entry matching the app icon supplies the name when available. This allows Electron/Flatpak clients such as Equibop to use their installed application name in popups. Replacement notifications refresh their labels.

Popup presentation lives in `NotificationCard.qml`: a GNOME-inspired rounded banner with a small app icon, subdued sender label, circular dismiss target, a title wrapping to two lines, and a body wrapping to three. App icons resolve from the notification or desktop entry with the shared fallback. Actions sit below the message; a single action spans the text column. Empty or whitespace-only bodies occupy no space. Text is rendered as plain text. Cards size to their visible content; width and close-control scaling live in `Theme.qml`. Notification ownership, queueing, actions and timeouts remain in the existing window/store.

Notification actions keep their supplied labels. Empty or whitespace-only labels use “Open” for the default action, “Run action” for a single custom action, or numbered labels for multiple unnamed custom actions. This only changes presentation; the original action is still invoked.

The popup Repeater receives only the first three visible notices, so queued notices do not instantiate cards. NotificationStore still tracks every live object, including queued expiry timers, replacement deadlines, actions and dismissal. When a displayed notice closes, the next still-live notice is promoted; a notice that expired while queued never reappears. DND suppression remains independent of popup rendering.

## Settings

Notifications contains Do Not Disturb and Message previews. Existing private
per-app preview choices are respected. Settings → Notifications, search and
`qs -c vela ipc call notifications open` open these settings.
Expired and dismissed content is not
collected; the store retains only outstanding live objects and transient reload
bookkeeping. Critical notifications bypass Do Not Disturb; ordinary suppressed
notifications do not replay when it ends.

## Popup transitions

The visible popup stack maintains stable notification IDs in a presentation-only ListModel.
Insertion/removal fades and displaced cards move using Theme's page duration; replacing a
notification updates its existing card. An exiting card retains only its display snapshot,
and its actions are disabled as soon as the native notification disappears. Closing the
surface releases all remaining delegates. NotificationStore remains the owner of expiry,
queueing and preview privacy. Reduced motion uses zero-duration transitions.
