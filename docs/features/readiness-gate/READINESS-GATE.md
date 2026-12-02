# READINESS-GATE

One-line purpose: make the first Distrobox enter a systemd oneshot so every other enter for that box waits until init is finished.

Pointers: [AGENTS.md](../../../AGENTS.md) (if present), [TESTING.md](../../../TESTING.md), [SECURITY.md](../../../SECURITY.md).

## Locked decisions

| Decision | Choice |
|---|---|
| Mutex | `start-CONTAINER.service` (`Type=oneshot`, `RemainAfterExit=yes`) |
| First enter | `distrobox-enter -n CONTAINER -- /bin/true` |
| Desktop / CLI | Wrapper waits on `systemctl --user is-active --wait` |
| Ready file | Side marker only; Distrobox does not read it |
| Timeout | `TimeoutStartSec=60` (headroom; observed first enter under 5s on i5-8250U) |
| Example | `email-dbx` only |
| Distrobox patch | Out of scope; see the upstream research note |

## What shipped

| Path | Behavior |
|---|---|
| `templates/distrobox-start` | Host/box-aware wrapper; re-exec via `distrobox-host-exec` |
| `templates/systemd/start-CONTAINER.service` | The gate |
| `templates/systemd/start-CONTAINER.timer` | Backup kick 25s after startup |
| `templates/systemd/example-app.service` | `After=` / `Requires=` the gate |
| `examples/email-dbx.md` | Worked example |

## Related

- [docs/researches/upstream-race/UPSTREAM-RACE.md](../../researches/upstream-race/UPSTREAM-RACE.md)
- [github.com/archerallstars/distrobox-pwa-desktop-sync](https://github.com/archerallstars/distrobox-pwa-desktop-sync)
