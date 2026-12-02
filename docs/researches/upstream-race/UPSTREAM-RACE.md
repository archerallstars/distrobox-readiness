# UPSTREAM-RACE

Investigation: should Distrobox serialize concurrent `distrobox enter` while a container is still initializing?

## Answer

Yes, Distrobox should fix this in-tree. There is no lock today. The systemd oneshot in this repo is a **host workaround** for machines that already have a user systemd. It is not a patch Distrobox should merge as a required dependency.

## What Distrobox does

v1.8.2.5 `distrobox-enter` (and v2 `Podman.Enter` / `Docker.Enter`) inspect the engine status, then:

- If status is **not** `running`: `start`, follow logs until `container_setup_done`.
- If status **is** `running`: skip the wait and `exec`.

Podman reports `running` as soon as the entrypoint process exists. `distrobox-init` is still installing packages, wiring sockets, and printing setup lines. A second `distrobox enter` in that window skips the wait.

v1 also uses one fifo per container name:

```
~/.cache/distrobox/.<container>.fifo
```

Each waiter does `rm -f` then `mkfifo`. Concurrent first-enters can steal each other's log pipe. The EXIT trap removes the fifo.

Code search for `flock` / a start lock in `89luca89/distrobox` is empty.

## Tracker

| Item | State | Relation |
|---|---|---|
| [#2271](https://github.com/89luca89/distrobox/issues/2271) concurrent enter while initializing | Open (2026-12-02) | This write-up filed as a Distrobox bug. Skip-if-running TOCTOU, fifo race, proposed flock + in-container `/run` ready marker. |
| [#1756](https://github.com/89luca89/distrobox/issues/1756) single container + autostart | Closed (question) | Same race. 2026-07-02 comment: autostart apps race the entrypoint; workaround is sequential `distrobox-enter --detach`. No lock added. |
| [#1824](https://github.com/89luca89/distrobox/issues/1824) wait for init system | Closed | Autostart before *systemd inside* an `--init` box. Adjacent, not this bug. |
| [#1382](https://github.com/89luca89/distrobox/issues/1382), [#1530](https://github.com/89luca89/distrobox/issues/1530), [#1303](https://github.com/89luca89/distrobox/issues/1303) | Closed | Fifo wait hangs / missing fifo. The wait path is fragile even for one caller. |
| [#1641](https://github.com/89luca89/distrobox/issues/1641) | Closed | Timeout on the log loop. |
| [#1042](https://github.com/89luca89/distrobox/issues/1042) | Closed | Service at boot *inside* an initful box. |

## Proposed in-tree fix (for the Distrobox issue)

1. Take an exclusive `flock` on `~/.cache/distrobox/.<name>.start.lock` around start + wait.
2. Ready marker **inside the container on tmpfs**, e.g. `/run/distrobox.ready`, written by `distrobox-init` at the same moment it prints `container_setup_done`. Wait for setup even when the engine already says `running`, unless that file exists in this instance. `/run` is empty on every new start, including after a crash, power-off, or reboot without `distrobox stop`. A host file under `~/.cache/distrobox/` would survive an unclean shutdown; a leftover host marker plus an already-`running` container (restart policy, `podman start`) would skip the wait again.
3. Do not require systemd.

## Host workaround

This repository: one `Type=oneshot` `RemainAfterExit=yes` user unit whose `ExecStart` is the first `distrobox-enter -- /bin/true`. Other units `After=` it. Desktop files go through a wrapper that `is-active --wait`s.

## Upstream issue

Opened after this repo went public:

https://github.com/89luca89/distrobox/issues/2271

Title: `Concurrent distrobox enter races while the container is still initializing`. No PR unless maintainers ask.
