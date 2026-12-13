Vela packages target x86-64 Arch Linux and CachyOS. For an existing desktop, use Hyprland 0.56.2 or newer, Quickshell 0.3.1 or newer, UWSM, and a systemd user session.

## Install from GitHub Releases

1. Open [Vela Releases](https://github.com/Vysp3r/Vela/releases), select a version, and expand **Assets**.
2. Download its five `.pkg.tar.zst` files and `SHA256SUMS` into an empty directory. All package files must come from the same release.
3. In that directory, verify the downloads.

   ```sh
   sha256sum --check --strict SHA256SUMS
   ```

   With GitHub CLI, you can also verify the checksum file against GitHub’s release attestation. Replace `v0.1.19` with your release tag.

   ```sh
   gh release verify-asset v0.1.19 SHA256SUMS --repo Vysp3r/Vela
   ```

4. Install the core package for an existing desktop. Review the dependency transaction in pacman.

   ```sh
   sudo pacman -U ./vela-[0-9]*-x86_64.pkg.tar.zst
   ```

5. Open **Vela** from your application menu. Choose **Open launcher** to try it, or **Start setup** to review optional desktop changes.

You can also [build the packages from source](https://github.com/Vysp3r/Vela/blob/main/docs/install-from-source.md).

| If you get stuck | Check |
| --- | --- |
| Pacman reports version conflicts | Use core and integration archives from the same release. |
| Vela opens with an older layout after an upgrade | Log out and back in. If it persists, check whether `~/.config/quickshell/vela` still points to a source checkout. |
| The launcher fails to open | In your Hyprland session, run `qs -c vela log` and include the Vela version and relevant error when [reporting a bug](https://github.com/Vysp3r/Vela/issues). |

## Choose optional packages

| Package | What it adds |
| --- | --- |
| `vela` | Required shell and setup tools |
| `vela-sddm-config` | Optional greeter theme and migration tools |
| `vela-hyprlock-config` | Optional lock-screen defaults |
| `vela-hypridle-config` | Optional idle defaults. Include `vela-hyprlock-config`. |
| `vela-desktop` | Full desktop metapackage. Include all five archives. |

Install the core and any chosen integrations in one `pacman -U` transaction. Read [package selection](https://github.com/Vysp3r/Vela/blob/main/docs/packaging.md#core-and-optional-integration-packages) for dependencies and paths.

## Update, recover, or remove

- **Update** by installing the newer core and every installed integration from the same release in one transaction. Log out and back in to load the new shell. Keep a known-working set of archives for rollback.
- **Recover desktop settings** with [setup recovery](https://github.com/Vysp3r/Vela/blob/main/docs/setup.md). If you applied a greeter or lock configuration, restore a working login and locking setup before removing what it depends on.
- **Remove packages** with `sudo pacman -R`, naming only the Vela packages you installed. Before stopping Vela, check for applications in its service with `systemd-cgls --user-unit vela.service`. Personal preferences and applied configuration are stored separately.

## CachyOS with No Desktop

Start from a working text-console login with networking, GPU drivers, and a regular user with sudo access. Download or build all five packages and install them together from a fresh directory.

```sh
sudo pacman -U ./*.pkg.tar.zst
```

Then follow [desktop defaults and first login](https://github.com/Vysp3r/Vela/blob/main/docs/desktop-migration.md). For graphical login with SDDM or automatic keyring unlock, use the [SDDM migration and recovery guide](https://github.com/Vysp3r/Vela/blob/main/docs/login.md).

## Development checkout

Keep the checkout in a permanent directory. Run `./install.sh` to prepare your next graphical login. Use `./update.sh` on a clean checkout, and `./uninstall.sh` to remove managed links and restore backed-up paths.

For manual startup, install with `./install.sh --no-service` and run `qs -c vela`. A checkout link at `~/.config/quickshell/vela` takes precedence over a package installation. See [moving to packages](https://github.com/Vysp3r/Vela/blob/main/docs/packaging.md#container-builds-and-explicit-host-activation) when switching.
