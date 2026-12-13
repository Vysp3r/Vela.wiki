Open **Settings → Power & Lock** and find **Lock & Sleep**. You can also search for **Lock after** or **Sleep after**.

## Set idle delays

1. Choose **Lock after** to set how long the session may be idle before locking, or choose **Never**.
2. Choose **Sleep after** if you want automatic suspend. The sleep delay must be longer than the lock delay. To use automatic sleep, start by choosing a lock delay.
3. Check the status below the controls to see whether the saved policy is active. Changes save automatically.

The packaged defaults for automatic locking use Hypridle and Hyprlock. See [optional package selection](https://github.com/Vysp3r/Vela/blob/main/docs/packaging.md#core-and-optional-integration-packages).

## If settings are saved but inactive

- If Vela offers **Retry**, use it after correcting the error. Saved delays are retained.
- If the page reports a custom Hypridle setup, review your configuration before applying Vela's policy. Vela can connect a standard running Hypridle service when its configuration and unit are eligible.
- Vela's policy is stored in `${XDG_CONFIG_HOME:-$HOME/.config}/vela/idle.conf`. See [desktop migration](https://github.com/Vysp3r/Vela/blob/main/docs/desktop-migration.md) for shared defaults and private override locations.

## Suspend or hibernate on demand

Open the launcher’s Power menu to see the actions supported by your system. Confirming **Suspend** or **Hibernate** first requests a screen lock. Vela proceeds only after the session reports it is locked. Hibernate availability depends on the system's configuration.
