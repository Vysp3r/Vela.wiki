## Take a screenshot

1. Press **Print Screen** with Vela's shared bindings, or search for **Screenshots** in the launcher.
2. Choose **Region**, **Display**, **Desktop**, or **Window**. Set a delay of 3, 5, or 10 seconds if you need time to prepare.
3. Select **Take Screenshot**. For an interactive selection, choose the region, display, or visible window after the screen freezes.
4. Choose **Show in Folder** on the result popup to find the saved PNG.

Press **Print Screen** again or select **Cancel Screenshot** to stop a countdown. Press **Escape** to cancel a selection. Window screenshots capture the visible rectangle, including overlapping windows.

## Save and copy

Open **Options** to enable **Also copy image to clipboard** or set a custom folder.

- The default is the system Pictures directory's `Screenshots` folder, usually `~/Pictures/Screenshots`.
- For a custom folder, enter an existing absolute path and select **Save Folder**. Clear and save the field to restore the default.
- Mount a WebDAV share in your file manager before saving to its local path or `dav://` or `davs://` address.
- Clipboard copying requires `wl-copy`. A clipboard error leaves the saved PNG available.

The folder and clipboard settings also apply to direct shortcuts.

## Direct shortcuts and IPC

| Shared shortcut | Action |
| --- | --- |
| Print Screen | Open the toolbar or cancel a pending capture. |
| Super+Print Screen | Capture the desktop using no toolbar delay. |
| Super+Shift+Print Screen | Capture the active window using no toolbar delay. |

To open the toolbar from a custom binding, use `qs -c vela ipc call capture open`. The direct commands are `qs -c vela ipc call capture screenshot desktop` and `qs -c vela ipc call capture screenshot active-window`.
