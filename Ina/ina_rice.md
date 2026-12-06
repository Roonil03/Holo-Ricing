# Install the Ina configuration

[ina.sh](ina.sh) is the full configuration entry point. It applies by default. Use `--dry-run` explicitly to preview. The underlying [ina_rice.sh](ina_rice.sh) previews by default and accepts the same options. Run the examples from the repository root as your Cinnamon desktop user.

The target is Linux Mint 22.3, Cinnamon 6.6.9, X11, with a systemd user session. Other desktop versions are refused for live desktop application. See the [component guide](README.md) for dependencies, individual commands, image sources, and known limits.

## Get the Ina checkout

Open a terminal in your Cinnamon session as your desktop user. With Git already installed, clone the `ina` branch and enter the checkout:

```bash
git clone -b ina https://github.com/Roonil03/Holo-Ricing.git
cd Holo-Ricing
```

Follow package setup, image and application selection, preview, and application below in order. Keep this terminal in the repository root for all commands.

## Install packages first

```bash
bash initilalization.sh --dry-run
bash initilalization.sh --apply
```

Run package setup without sudo; it invokes sudo for APT. The default selection includes Ina's runtime dependencies, build tools for native helpers, Mint themes and icons, the cursor theme, Nemo, and ImageMagick. It requires an existing Cinnamon 6.6.9 desktop and refuses a package plan that would change Cinnamon. It does not install Firefox or VS Code by default. Source: [package setup](../initilalization.sh).

Optional groups add tools and applications, for example:

```bash
bash initilalization.sh --dry-run --group vscode --group gaming --group checks
bash initilalization.sh --apply --group vscode --group gaming --group checks
```

Use `--help` for all groups. `original` includes the original utility and application selection, with exa/eza and speedtest/speedtest-cli fallbacks; `all` adds VS Code. Requested applications must be available from your configured repositories. The script adds no repositories. Apply refreshes APT sources, refuses unavailable or held requested packages, simulates installation, and installs available candidates without removing packages. Requested packages can be upgraded; upstream latest versions are not guaranteed. Preview uses the existing local APT cache, which may be stale.

Before applying, the script saves package versions, selections, manual/automatic marks, holds, APT configuration, requested packages, and repository sources under `$XDG_STATE_HOME/ina/package-inventory/run.*`, defaulting to `~/.local/state/ina/package-inventory/run.*`. This inventory supports manual recovery; package changes have no automatic rollback and older versions may be unavailable.

Repository identity and optional GitHub SSH setup are separate. Follow the [Git setup guide](../gitConfig.md), without sudo.

## Preview and apply

For a first installation, choose and approve a static desktop image and save it to an existing local file. Supply your own image, separate from all lock images. Replace `$HOME/Pictures/CHOSEN-INA-IMAGE.jpg` below with its absolute path.

The full runner prepares eight lock images when it finds no configured playlist, even with live rotation off. Preview lists the downloads without contacting the hosts. A download failure during application can leave earlier desktop changes in place. ArtStation returned HTTP 403 during the November 22, 2026 check. See the [image manifest](dotfiles/image-sources.json) for the default sources.

To use local files, put the independent `desktop_image` and three to eight approved local `lock_images` in a copy of the example configuration. Use absolute paths, remove unused lock-image entries, and add `--asset-config /absolute/path/assets.json` to both commands below. The full runner reuses that playlist as supplied. To keep existing lock images and fill the remaining slots from the default sources, use the separate preparation command in the component guide. See the [example configuration](dotfiles/assets.example.json) and [lock image preparation](README.md#lock-cycle-and-native-worker).

Choose a VS Code settings path under your home directory. Apply creates the file if you explicitly select a path where it does not exist. Choose an existing Firefox profile under your home directory and close Firefox before preview and application. The default package setup excludes both applications. To omit either from the theme, replace its path option with `--skip-vscode` or `--skip-firefox` in both commands. Replace the example image and profile paths before running the preview.

```bash
bash Ina/ina.sh --dry-run --approved \
  --desktop-image "$HOME/Pictures/CHOSEN-INA-IMAGE.jpg" \
  --vscode-settings "$HOME/.config/Code/User/settings.json" \
  --firefox-profile "$HOME/.mozilla/firefox/CHOSEN-PROFILE"
```

Apply the same selection as your desktop user.

```bash
bash Ina/ina.sh --approved \
  --desktop-image "$HOME/Pictures/CHOSEN-INA-IMAGE.jpg" \
  --vscode-settings "$HOME/.config/Code/User/settings.json" \
  --firefox-profile "$HOME/.mozilla/firefox/CHOSEN-PROFILE"
```

The runner invokes sudo for optional boot activation. If you launch the runner through sudo, it returns user configuration work to your account and tries to recover the Cinnamon session environment. If session detection fails or finds multiple sessions, preserve the intended session explicitly.

```bash
sudo --preserve-env=DISPLAY,XAUTHORITY,DBUS_SESSION_BUS_ADDRESS,XDG_RUNTIME_DIR,XDG_SESSION_TYPE,XDG_CURRENT_DESKTOP,XDG_CONFIG_HOME,XDG_DATA_HOME,XDG_STATE_HOME \
  bash Ina/ina.sh --approved \
  --desktop-image "$HOME/Pictures/CHOSEN-INA-IMAGE.jpg" \
  --vscode-settings "$HOME/.config/Code/User/settings.json" \
  --firefox-profile "$HOME/.mozilla/firefox/CHOSEN-PROFILE"
```

Run previews without sudo to inspect component plans. A preview invoked through sudo only prints the command to run as the desktop account. Relative input paths resolve from the `Ina` directory, so absolute paths make selections clearest.

The runner previews regular component plans before applying them. It includes icons, cursor, window controls, clock, calendar and system desklets, taskbar, Nemo, animations, static wallpaper, VS Code, Firefox, and lock-image preparation. It prepares GRUB when selected. When a run downloads the lock images and enables live rotation, the runner previews live setup after the regular components have applied. The runner stops on failure and keeps separate backups for completed components. It leaves the computer running. Package setup runs separately. The runner excludes older installers, `cursor-toggle.sh`, and music widgets. A game supplied after `--` runs last, after desktop and any boot changes. Use an explicit `--dry-run` to preview its settings. See the [runner](ina_rice.sh).

## Choices and approval

- `--skip-vscode` and `--skip-firefox` explicitly omit those applications.
- `--user-chrome` adds the optional Firefox CSS setup.
- `--asset-config PATH` selects an existing image configuration. Otherwise, the runner looks for `$XDG_CONFIG_HOME/ina/assets.json` or `$XDG_DATA_HOME/ina/lockscreen/assets.json`, using the usual home-directory defaults. Multiple configurations require an explicit choice.
- `--desktop-image PATH`, `--grub-image PATH`, `--vscode-settings PATH`, and `--firefox-profile PATH` override discovered choices. Missing or ambiguous initial path selections stop application before desktop writes. Later checks, including live-service validation, can fail after earlier components have applied.
- Recorded backups and unambiguous Code settings or Firefox defaults can supply application selections. The runner creates no Firefox profile.
- `--approved` authorizes the selected images and any source downloads required by the run.
- The runner selects live rotation when you pass `--enable-lock-rotation`, when the asset configuration sets `force_lock_on_activation: true`, or when the lockscreen backup records an existing managed service. The worker can explicitly lock an active screensaver that it supervises.
- `--install-grub` activates prepared GRUB files through sudo. `--adopt-existing-grub` explicitly allows adoption of a recognized existing Ina installation. `--grub-only --install-grub` limits the run to GRUB.

The lower-level components still require command-line image approval. An asset configuration alone does not authorize their application. Image approval does not establish copyright or redistribution permission. Check [credits](credits.md) and [selected source records](dotfiles/image-sources.json) before downloading or reusing assets.

Use these short commands after you have recorded unambiguous choices. Apply without `--approved` only when the selected asset configuration has `approved: true`, its desktop and GRUB choices match the run, and the runner can reuse local images. Pass `--approved` for unrecorded approval, changed image choices, lock-image downloads, or a default GRUB-source download.

```bash
bash Ina/ina.sh --dry-run
bash Ina/ina.sh
```

Use `--help` for the complete runner options.

## Live lock-screen motion

Add `--enable-lock-rotation` to the full preview and application commands to select live setup. Application compiles the native helpers, enables `ina-lockscreen.service`, and installs a managed Cinnamon login entry that starts the service with the session environment. The worker locks the active screensaver it supervises before cycling the configured images. GTK pans and zooms each image. If an unrelated screensaver already owns the session bus name, rotation waits until the worker can supervise the Cinnamon screensaver. GTK styling loads on the screensaver's next start. On unlock or service exit, the helper restores the static desktop wallpaper when it still owns the current value and preserves outside wallpaper edits. See [live setup and login startup](README.md#lock-cycle-and-native-worker) and the [lock implementation](scripts/lib/components/lockscreen.py).

The default interval is 300 seconds. To use the 10-second interval from the recorded check, run the component command after image preparation.

```bash
bash Ina/scripts/lockscreen.sh --dry-run --apply-desktop --approved \
  --asset-config "${XDG_DATA_HOME:-$HOME/.local/share}/ina/lockscreen/assets.json" \
  --force-lock-on-activation --lock-image-seconds 10
bash Ina/scripts/lockscreen.sh --apply --apply-desktop --approved \
  --asset-config "${XDG_DATA_HOME:-$HOME/.local/share}/ina/lockscreen/assets.json" \
  --force-lock-on-activation --lock-image-seconds 10
```

If you prepared a separate asset configuration, use its path in both commands. The component accepts intervals from 10 to 3600 seconds. Reapplying live setup through the full runner resets the interval to 300 seconds. Rerun the component command to set your interval again. Motion uses GTK animations on static images. Check actual locking and unlocking on the target desktop before relying on it.

## Optional GRUB installation

First preview the theme in a disposable VM. To include boot activation in the full installation, add `--install-grub --approved` to both the preview and application commands. The runner uses a local JPEG from `--grub-image PATH` or the configured `grub_image`. When neither is set, `--install-grub` prepares the theme using the single default GRUB source. The direct preparation command takes `--approved` for the selected image and `--allow-boot-change` on apply. See the [GRUB component commands](README.md#grub-preparation-and-activation).

To install only GRUB, run these commands as your desktop user. The second command invokes the privileged helper through sudo.

```bash
bash Ina/ina.sh --dry-run --grub-only --install-grub --approved
bash Ina/ina.sh --grub-only --install-grub --approved
```

The privileged helper manages `/boot/grub/themes/ina` and `/etc/default/grub.d/90-ina.cfg`. It stores a root-owned journal and the pre-install generated menu under `/var/lib/ina-rice-grub`, runs `update-grub`, and checks the generated configuration with `grub-script-check`. Repeat runs require matching prepared files. Existing Ina destinations without a journal require `--adopt-existing-grub`. Adoption validates the recognized Ina files and retains the original theme and override. Conflicts in owned boot files stop the operation before it changes them. See the [boot helper](ina_rice.sh).

Restore boot files separately:

```bash
sudo bash Ina/ina.sh --restore-grub --apply
```

Restoration removes matching runner-created boot files or restores adopted originals, regenerates and validates the menu, then archives the journal as `/var/lib/ina-rice-grub.restored-*`. The archive retains original files and `grub.cfg.before`. The helper prints the exact backup and recovery paths. If regeneration fails, use its printed fallback, for example while the active journal exists:

```bash
sudo cp -p -- /var/lib/ina-rice-grub/grub.cfg.before /boot/grub/grub.cfg
```

After successful restoration, use the printed archive path if you need the fallback. Use the privileged restore command above to undo boot installation and the user `grub` restore below to remove or revert prepared theme files.

## Restore user configuration

List available component backups, preview a restore, then apply it as your desktop user:

```bash
bash Ina/scripts/restore.sh
bash Ina/scripts/restore.sh --component taskbar --dry-run
bash Ina/scripts/restore.sh --component taskbar --apply
```

Restore each applied component separately: `icons`, `cursor`, `window-controls`, `widgets`, `taskbar`, `nemo`, `animations`, `wallpaper`, `vscode`, and `firefox`. Close Firefox first. If live lock motion was installed, restore `lockscreen` before removing `lockscreen-images`; restoring `lockscreen` stops and disables its managed service. Restore `grub` for prepared user theme files, and use the separate privileged command above for installed boot files:

```bash
bash Ina/scripts/restore.sh --component lockscreen --apply
bash Ina/scripts/restore.sh --component lockscreen-images --apply
bash Ina/scripts/restore.sh --component grub --apply
```

Backups live under `$XDG_STATE_HOME/ina/backups`, defaulting to `~/.local/state/ina/backups`. They record original settings and files. Conflicting edits to managed files or settings stop restoration. From a text console, you can use `dbus-run-session --` to restore desktop settings such as the taskbar. Restoring live lock motion also requires a connection to the desktop user's systemd manager.

```bash
dbus-run-session -- bash Ina/scripts/restore.sh --component taskbar --apply
```

Gaming mode attempts to restore settings on normal exit and catchable failure. If cleanup fails or the process is terminated without a chance to clean up, run `bash Ina/scripts/restore.sh --component gaming-mode --apply`. Restore commands leave the computer running. See [component recovery details](README.md#backups-and-restoration).

## Verification

The component guide describes the [recorded live lock test](README.md#verification-and-scope).

GRUB rendered in `grub-emu`, and isolated checks covered repeat installation and restoration. Actual boot and recovery remain [unverified]. See the [recorded GRUB checks](https://github.com/Roonil03/Holo-Ricing/commit/cef724d13124d11ca18b3face45dfeef551b57bc).

Package installation, a fresh end-to-end desktop apply, repeat full runs, complete rollback, and live lock persistence across a real reboot remain [unverified].
