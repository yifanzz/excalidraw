# Work Log

## 2026-05-21 05:30 | yifan-patch | infra
Promoted the prod-build server off PM2 onto launchd. Part of a machine-wide
move to a three-tier service model: PM2 is becoming ephemeral (dev servers
only), launchd owns always-on "production on my machine" services. The plist
lives in `deploy/co.yifan.excalidraw.plist` and is symlinked into
`~/Library/LaunchAgents/` so it's versioned with the code rather than living
as untracked machine state. `serve-prod.sh` was already PATH-independent, so
the plist just wraps it with `RunAtLoad`/`KeepAlive`.
