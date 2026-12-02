# Distrobox readiness gate

Serialize the first `distrobox enter` for a container so login autostart, `.desktop` launches, and extra `distrobox-enter` calls wait until Distrobox has finished initializing the box.

Copy this onto a new machine, replace `CONTAINER` with the Distrobox name, and point every launcher at the wrapper. The worked example is `email-dbx`.

## Why this exists

Distrobox 1.8.2.5 (and Distrobox v2) only wait for `container_setup_done` when Podman/Docker report the container is **not** `running`. As soon as the engine says `running`, later `distrobox enter` callers skip that wait and exec into a box whose `distrobox-init` is still working. Concurrent first-enters also share one fifo at `~/.cache/distrobox/.<name>.fifo`.

This repo does **not** patch Distrobox. It puts a systemd user oneshot in front of every enter for that box.

Upstream write-up: [docs/researches/upstream-race/UPSTREAM-RACE.md](docs/researches/upstream-race/UPSTREAM-RACE.md).

## The gate

```
graphical-session.target
        |  (timer at 25s is a backup kick)
        v
start-CONTAINER.service     Type=oneshot RemainAfterExit=yes
        ExecStart=distrobox-enter -n CONTAINER -- /bin/true
        |
        +-- example-app.service     After= / Requires=
        +-- CONTAINER-start wrapper (desktop / CLI) waits on is-active
```

`start-CONTAINER.service` is the mutex. Its `ExecStart` is the one Distrobox call that starts the container and waits on the fifo. Systemd will not run a second `ExecStart` while that job is activating. After the unit is `active`, further starts are a no-op and `distrobox-enter` is the fast path.

The ready file under `~/.cache/distrobox/` is a side marker after success. Distrobox never reads it. Callers wait on the unit.

## Install

1. Copy [templates/distrobox-start](templates/distrobox-start) to `~/.local/bin/CONTAINER-start`, set `CONTAINER`, and `chmod +x` it.
2. Copy the units under [templates/systemd/](templates/systemd/), replace `CONTAINER`, and install them as user units:

```sh
install -m 0755 templates/distrobox-start ~/.local/bin/email-dbx-start
# edit CONTAINER=email-dbx if you kept the default

mkdir -p ~/.config/systemd/user
# after replacing CONTAINER in the unit files:
cp templates/systemd/start-CONTAINER.service ~/.config/systemd/user/start-email-dbx.service
cp templates/systemd/start-CONTAINER.timer ~/.config/systemd/user/start-email-dbx.timer
cp templates/systemd/example-app.service ~/.config/systemd/user/mailspring.service

systemctl --user daemon-reload
systemctl --user enable --now start-email-dbx.service
systemctl --user enable start-email-dbx.timer
```

3. Point `.desktop` `Exec=` lines at `~/.local/bin/email-dbx-start` (or a one-line wrapper that execs it). Do not call `distrobox-enter` from autostart or desktop files for this box.
4. Give every other systemd unit that enters the box `After=` and `Requires=` `start-email-dbx.service`, and list those units on the readiness unit's `Before=`.

Worked walkthrough: [examples/email-dbx.md](examples/email-dbx.md). Feature notes: [docs/features/readiness-gate/READINESS-GATE.md](docs/features/readiness-gate/READINESS-GATE.md).

## Related

- PWA `.desktop` export for Chromium/Brave in a Distrobox: [distrobox-pwa-desktop-sync](https://github.com/archerallstars/distrobox-pwa-desktop-sync)
- [TESTING.md](TESTING.md) · [SECURITY.md](SECURITY.md)

## License

MIT
