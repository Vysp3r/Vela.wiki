# Installation and recovery

## Package installation and setup

Follow [Build and install Vela](https://github.com/Vysp3r/Vela/blob/main/docs/install-from-source.md)
on Arch Linux. Use the core package on an existing Hyprland desktop.
The build also produces optional integrations for SDDM, Hyprlock and Hypridle.
See [package selection](https://github.com/Vysp3r/Vela/blob/main/docs/packaging.md#core-and-optional-integration-packages).

## Package updates and recovery

Build the desired revision in a fresh directory. Install the core package and
any selected integration packages from the same build in one reviewed
`sudo pacman -U` transaction. Keep known-working archives for rollback.
Package updates preserve preferences, setup backups and applied desktop configuration.
Use the next logout and login to load updated code and backends.

Before removing packages, inspect the service's application descendants with
`systemd-cgls --user-unit vela.service`. Arrange a safe next session and use
[setup recovery](https://github.com/Vysp3r/Vela/blob/main/docs/setup.md) to
recover applied desktop configuration. Remove the core and any installed
integration packages together with `sudo pacman -R`, naming only installed
packages. Pacman preserves personal configuration and applied login settings.
Restore working login and locking before removing software they require.

## CachyOS with No Desktop

Start from a working text-console login with networking, GPU drivers and a
regular user with sudo access. Build the packages using the same
[source-build guide](https://github.com/Vysp3r/Vela/blob/main/docs/install-from-source.md).
To install the full desktop, include the core, the three integration archives
and the `vela-desktop` metapackage in the same transaction. Review the
[desktop defaults and first-login workflow](https://github.com/Vysp3r/Vela/blob/main/docs/desktop-migration.md)
before applying Vela's desktop defaults.
For optional graphical login, follow the
[SDDM migration and recovery guide](https://github.com/Vysp3r/Vela/blob/main/docs/login.md).

## Automatic keyring unlock

SDDM's PAM stack unlocks GNOME Keyring at password login. The migration verifies
its existing optional hooks without replacing distribution PAM rules. Keep the
Login keyring password equal to the account password. See [login and keyring
configuration](https://github.com/Vysp3r/Vela/blob/main/docs/login.md#gnome-keyring) for prerequisites and real-login checks.

## Development checkout installation

Keep the checkout in a permanent location and run:

```sh
./install.sh
```

This prepares the next graphical login. After checking that another shell or
notification daemon will not conflict, inspect any existing Vela service cgroup
before starting the service:

```sh
systemd-cgls --user-unit vela.service
systemctl --user start vela.service
qs -c vela ipc call launcher toggle
```

For manually managed startup, use `./install.sh --no-service` and `qs -c vela`.
Add the shared [Hyprland bindings](https://github.com/Vysp3r/Vela/blob/main/integrations/hyprland/bindings.lua)
to your compositor configuration when it does not already use Vela's desktop loader.

The root scripts invoke the Rust tooling through `scripts/vela-tools`. They operate per user, respect `XDG_CONFIG_HOME` and `XDG_STATE_HOME`, and never invoke sudo or a package manager. Installation first builds the locked Rust backend, smoke-tests its pipe protocol, and atomically publishes both backends under `$XDG_DATA_HOME/vela/development/<checkout-hash>`. Build failure leaves existing links and executable intact. Installation then links the permanent checkout as `quickshell/vela` and links its user service. It enables startup for the next graphical login without restarting the current session.

The manifest, exclusive installation lock, and backups are in `${XDG_STATE_HOME:-~/.local/state}/vela/`. Conflicting config/unit paths are moved into numbered backups and recorded in `installation.json`. Repeated install is safe. A different checkout or a modified installed path causes an error instead of overwriting it. Keep the state directory until uninstall has restored any backups.

`update.sh` requires a clean Git checkout with an upstream and fetches the upstream, verifies fast-forward ancestry, builds its candidate backend in a temporary extraction, then activates the executable and fast-forwards the checkout; it does not reset changes, select a branch, invent a repository URL, or publish anything. `--local` skips Git. After pulling, it re-enters the new installer. Because installation uses symlinks, source edits can reload the running shell.

`uninstall.sh` stops/disables the Vela unit, removes only managed links, and restores backup paths. The checkout and its preferences remain. It does not restore a previous service's enabled/running state, remove manually merged compositor bindings, uninstall dependencies, or change global themes. Inspect `systemd-cgls --user-unit vela.service` before stopping a shell that might contain legacy applications.

`--no-service` suppresses all systemd interaction for manual sessions and disposable tests. In this mode, stop the shell yourself before uninstalling. If service management fails, file installation may already have succeeded; fix session access and rerun the command.

Rust/Cargo 1.92 or newer, a C linker, pkg-config, GLib/Gio, libdisplay-info and libpulse development files are build prerequisites. Dependencies and checksums are pinned in `backend/Cargo.lock`; no packages are installed automatically. See [build details and protocol compatibility](https://github.com/Vysp3r/Vela/blob/main/docs/backend.md#build-and-retained-implementations).
