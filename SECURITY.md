# SECURITY.md

This project has no credentials, tokens, or network API keys.

## What exists

- User systemd units that run `distrobox-enter` as the logged-in user.
- A host wrapper that calls `systemctl --user` and, from inside another Distrobox, `distrobox-host-exec` to re-run itself on the host.
- A ready file at `~/.cache/distrobox/.<container>.ready`. It is not a secret and is not a lock. Anyone who can write the user's home can touch it; callers still wait on the systemd unit.

## Who can run it

The same user who owns the Distrobox and the user systemd instance. There is no privilege escalation. `distrobox-host-exec` is the supported Distrobox path from a box back to the host.

## What this does not protect against

- A caller that ignores the wrapper and runs `distrobox-enter` anyway. That is a convention, not a sandbox.
- Podman/Docker compromise of the container itself.
- A stuck or failed oneshot (`Restart=on-failure`). Apps will wait or fail with the unit.

## README

See [README.md](README.md) for how the gate is wired.
