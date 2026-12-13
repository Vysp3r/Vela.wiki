Tray icons appear at the bottom of the launcher, with additional items in the overflow.

| Control | Action |
| --- | --- |
| Click or Enter | Open the app or its primary menu. |
| Right-click or Menu key | Open the app’s context menu. |
| Middle-click | Run the app’s secondary action when available. |

Drag a tray icon within the strip to change its position.

## Wine, Proton, and X11 apps

Vela includes a tray bridge for older X11 icons, including icons from Wine and Proton. The bridge starts when an X11 display is available and yields to an existing X11 tray owner.

Wine draws its own menus. Menu placement can vary with XWayland scaling. If an icon or action fails, open the application directly and check the [XWayland configuration guide](https://github.com/Vysp3r/Vela/blob/main/docs/xwayland-scaling.md) for display-related issues.
