# Example: email-dbx

This is the pattern as used on a Fedora Atomic-style host with a Distrobox named `email-dbx`. Copy the names, not the author's home path.

## Pieces

| Role | Name |
|---|---|
| Container | `email-dbx` |
| Gate unit | `start-email-dbx.service` |
| Backup timer | `start-email-dbx.timer` (`OnStartupSec=25`) |
| Wrapper | `~/.local/bin/email-dbx-start` (copy of `templates/distrobox-start` with `CONTAINER=email-dbx`) |
| Autostart mail | `mailspring.service` — `After=` / `Requires=` the gate, then `distrobox-enter -n email-dbx -- mailspring --background` |
| Browser | one-line wrapper that execs `email-dbx-start /usr/bin/brave-browser --enable-features=AcceleratedVideoEncoder "$@"` |
| Desktop files | `Exec=` points at the wrapper, never at `distrobox-enter` |
| Terminal launcher | `Exec=` is `email-dbx-start` with `Terminal=true` |

## Login sequence

1. `graphical-session.target` starts `start-email-dbx.service`.
2. That oneshot runs `distrobox-enter -n email-dbx -- /bin/true`. Distrobox starts the container (if needed) and waits until `container_setup_done`.
3. The unit becomes `active` (`RemainAfterExit=yes`). `ExecStartPost` touches `~/.cache/distrobox/.email-dbx.ready`.
4. `mailspring.service` and any other `After=` units start. Their `distrobox-enter` calls see a running, initialized box.
5. If the user opens Brave or a terminal during those first seconds, `email-dbx-start` runs `systemctl --user start --no-block start-email-dbx.service` and waits until the unit is active, then enters.

## Contract

Do not call `distrobox-enter -n email-dbx` from autostart, `.desktop` files, or scripts. Go through the unit or through `email-dbx-start`.

## Browser wrapper

```sh
#!/bin/bash
exec "${HOME}/.local/bin/email-dbx-start" /usr/bin/brave-browser --enable-features=AcceleratedVideoEncoder "$@"
```

Chromium PWA `.desktop` files written inside the box need a second rewrite onto the host applications directory. That is [distrobox-pwa-desktop-sync](https://github.com/archerallstars/distrobox-pwa-desktop-sync).
