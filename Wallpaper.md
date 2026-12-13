Open **Settings → Appearance → Wallpaper**, search for **Wallpaper**, or run `qs -c vela ipc call launcher page Wallpaper`.

## Choose a background

1. Choose **All displays** to edit the default or select a display to set an override.
2. Choose **Image or solid color** or **Particles**.
3. For an image, use **Choose image** and select **Fill**, **Fit**, **Stretch**, or **Center**. Use **Use solid color** to clear the image and set a color.

Accepted changes save automatically. Select **Use the default wallpaper** on a display to remove its override. Vela uses the background color around fitted images or when an image fails to load.

## Customize particles

Choose **Particles** and expand **Particle options**. Pick **Drifting** or **Starry night**, then adjust density, speed, and color. Drifting also offers circle, square, and diamond shapes.

Particles use a black background. Switching types keeps your previous image and particle settings. Reduced motion stops movement and twinkling.

## Recover a failed load or save

- Use **Retry saving** after fixing a save error.
- If the editor reports a malformed `${XDG_CONFIG_HOME:-$HOME/.config}/vela/wallpaper.json`, keep a copy and repair it or move it aside, then choose **Retry loading**.
- If another wallpaper app is active, the compositor decides which background appears.
