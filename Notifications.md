Open **Settings → Notifications**, search for **Notifications**, or run:

```sh
qs -c vela ipc call notifications open
```

## Quiet popups or hide previews

| Control | Effect |
| --- | --- |
| Do Not Disturb | Suppresses ordinary popups for 30 minutes, one hour, or until you turn it off. Critical notices still appear. |
| Message previews | Controls whether popups show notification content. Existing private per-app preview choices are respected. |

Vela shows up to three live popups at once. Dismissed and expired messages leave the queue permanently. The shell keeps no notification history.

## If notifications go missing

Make sure Vela is the only desktop shell or notification daemon handling notifications in this session. If a reload fails, the reload notice can copy diagnostics from `qs -c vela log`.
