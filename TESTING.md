# TESTING.md

Living outline of what is live-verified. Unit syntax checks are a gate, not a substitute for a live box.

## Gates

- [x] `bash -n templates/distrobox-start` (this round)
- [ ] `systemd-analyze verify` on installed user units (needs a host with the files under `~/.config/systemd/user`)

## Features

- [x] Readiness oneshot + wrapper on `email-dbx`: login autostart and `.desktop` launches wait on `start-email-dbx.service` (`Type=oneshot`, `RemainAfterExit=yes`, wrapper `is-active --wait`). Proven on the author's machine (i5-8250U, first enter under 5 seconds after login, `TimeoutStartSec=60`).
- [ ] Templates installed unchanged on a second Distrobox host (replace `CONTAINER` only).

## Not features

- Patching Distrobox itself.
- A flock inside `distrobox-enter`.
- Inventory of other boxes on the author's machine.
