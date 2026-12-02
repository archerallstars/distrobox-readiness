# Agent notes

This repo documents a Distrobox **host** pattern. Do not invent a Distrobox patch here.

- Live-verify boxes: [TESTING.md](TESTING.md)
- Threat model: [SECURITY.md](SECURITY.md)
- Feature: [docs/features/readiness-gate/READINESS-GATE.md](docs/features/readiness-gate/READINESS-GATE.md)
- Upstream: [docs/researches/upstream-race/UPSTREAM-RACE.md](docs/researches/upstream-race/UPSTREAM-RACE.md)
- Worked example: [examples/email-dbx.md](examples/email-dbx.md)

When installing on a new machine: copy `templates/distrobox-start`, replace `CONTAINER` in the systemd units, point every launcher at the wrapper, and `After=`/`Requires=` the oneshot for every other unit that enters the box.
