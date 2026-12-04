# ContainerNetwork AutoFix (CNAF) — ProphetSe7en fork

Automatically recreates Docker containers that depend on a master container's network when the master container restarts. Designed for Unraid but works on any Docker host.

![GitHub Release](https://img.shields.io/github/v/release/ProphetSe7en/containernetwork-autofix?label=latest)
![License](https://img.shields.io/badge/license-MIT-green)

> **About this fork:** This is a fork of [`buxxdev/containernetwork-autofix`](https://github.com/buxxdev/containernetwork-autofix) with the template parser rewritten using `xmlstarlet` instead of hand-rolled `sed` regex. The rewrite fixes three bugs in the upstream parser:
>
> - **Healthchecks broken after rebuild** — `<ExtraParams>` was not XML-entity-decoded, leaving literal `&amp;gt;` instead of `>` in `--health-cmd` strings (containers stuck `unhealthy`).
> - **WebUI right-click broken in Unraid GUI** ([upstream issue #1](https://github.com/buxxdev/containernetwork-autofix/issues/1)) — recreated containers were missing `net.unraid.docker.{webui,shell,support,project}` labels.
> - **Hardware passthrough lost on rebuild** ([upstream issue #2](https://github.com/buxxdev/containernetwork-autofix/issues/2)) — the parser had no `Device` case, so GPU/DVB/USB devices were stripped.
>
> The fork keeps the upstream env-var contract intact (`MASTER_CONTAINER`, `RESTART_WAIT_TIME`, etc.) so it works as a drop-in replacement — only the `<Repository>` line in your Unraid template needs to change. See [CHANGELOG.md](CHANGELOG.md) for full details.

## Problem It Solves

When using Docker's `--net=container:` networking mode (container networking), dependent containers reference the master container by its container ID. When the master container restarts (e.g., after an update), it gets a new container ID, breaking the network connection for all dependent containers.

**Common scenario:** You have containers routing through a VPN container (like GluetunVPN). When the VPN container updates and restarts, dependent containers lose network connectivity until manually recreated.

**CNAF automates that process.**

## Features

- ✅ **Auto-detection** - Automatically finds all containers using the master container's network
- ✅ **State preservation** - Maintains running/stopped state of dependent containers
- ✅ **Smart waiting** - Waits for VPN/master container to fully establish before recreating dependents
- ✅ **Log rotation** - Automatic log management to prevent unbounded growth
- ✅ **Retry logic** - Handles startup race conditions gracefully
- ✅ **Zero configuration** - Just set the master container name and it handles the rest

## Installation

### Unraid (Recommended)

1. Open Unraid Web UI
2. Go to **Apps** tab
3. Search for **"ContainerNetwork AutoFix"** or **"CNAF"**
4. Click **Install**
5. Configure the master container name (default: GluetunVPN)
6. Click **Apply**

### Docker Run (Manual)
```bash
docker run -d \
  --name='ContainerNetwork-AutoFix' \
  --restart=unless-stopped \
  -e MASTER_CONTAINER='GluetunVPN' \
  -e RESTART_WAIT_TIME='15' \
  -v /var/run/docker.sock:/var/run/docker.sock \
  -v /boot/config/plugins/dockerMan/templates-user:/templates:ro \
  -v /mnt/user/appdata/containernetwork-autofix:/var/log \
  ghcr.io/prophetse7en/containernetwork-autofix:latest
```

### Switching from upstream

Already running `buxxdev/containernetwork-autofix`? Stop the container, change the `<Repository>` in your Unraid template from `buxxdev/containernetwork-autofix:latest` to `ghcr.io/prophetse7en/containernetwork-autofix:latest`, then Apply. All env vars and mounts stay the same — the fork is a drop-in replacement.

## Configuration

All configuration is done via environment variables:

| Variable | Default | Description |
|----------|---------|-------------|
| `MASTER_CONTAINER` | `GluetunVPN` | Name of the master container to monitor |
| `RESTART_WAIT_TIME` | `15` | Seconds to wait after the master restarts before recreating dependents. Only used when the master has no healthcheck. |
| `MASTER_HEALTH_TIMEOUT` | `300` | When the master has a healthcheck, CNAF waits until it reports healthy before recreating dependents, for at most this many seconds. If it is still not healthy by then, CNAF goes ahead anyway so the dependents are at least attached to it. |
| `MAX_LOG_LINES` | `1000` | Maximum number of log lines to keep (automatic rotation) |
| `MAX_RETRIES` | `10` | Number of times to retry finding master container on startup |
| `RETRY_DELAY` | `10` | Seconds between retry attempts |
| `RESTART_STOPPED_DEPENDENTS` | `false` | When the master restarts, also start dependents that were stopped at that moment. Default keeps the original behavior (stopped dependents stay stopped). Set to `true` if you want CNAF to bring stopped dependents back up alongside the running ones whenever the master cycles. Note: this only triggers on the master-restart event. CNAF never auto-restarts a container that crashes on its own. |
| `SKIP_COMPOSE_DEPENDENTS` | `true` | Leave containers created by docker compose alone. CNAF cannot recreate them (they have no Unraid template), and removing one loses it, so the default is to skip and log which compose project to bring up instead. Set to `false` only if you relied on the old behaviour and your `my-<name>.xml` templates are accurate for those containers. |
| `RECREATE_COMPOSE_DEPENDENTS` | `false` | Opt-in. Recreate dependents created by docker compose with `docker compose up -d --no-deps --force-recreate <service>`, using the project, service and compose files recorded in the container's labels. The compose files must be mounted into CNAF at the same path as on the host (see [Compose dependents](#compose-dependents)). The container is not stopped or removed beforehand, and a compose container is never recreated from a template, whatever fails. Takes precedence over `SKIP_COMPOSE_DEPENDENTS`. |
| `FIX_STALE_ON_START` | `true` | When CNAF starts, repair containers that point at a network namespace which no longer exists. They have no network in that state, so reconnecting them can only help; this covers a master that changed while CNAF was not running. Set to `false` to only report them. |

## Volume Mounts

### Required (Unraid)

| Volume | Container Path | Description |
|--------|---------------|-------------|
| `/var/run/docker.sock` | `/var/run/docker.sock` | Access to Docker daemon |
| `/boot/config/plugins/dockerMan/templates-user` | `/templates` | Unraid container templates |

### Optional

| Volume | Container Path | Description |
|--------|---------------|-------------|
| `/mnt/user/appdata/containernetwork-autofix` | `/var/log` | Persistent log storage |

## Compose dependents

If the master and its dependents all live in one compose project, compose can
do the job on its own: `network_mode: service:<master>` with `depends_on`, and
`docker compose up -d`. CNAF fills the gap in mixed setups, where the master is
an Unraid (dockerMan) container and the dependents are compose services, and
nothing runs that command when the master restarts.

Set `RECREATE_COMPOSE_DEPENDENTS=true` and mount the compose files read-only at
the **same path** as on the host. CNAF reads the paths from the
`com.docker.compose.project.config_files` and
`com.docker.compose.project.working_dir` labels, so they must resolve inside
the container. For example, with the Compose Manager plugin on Unraid:

```
-v /boot/config/plugins/compose.manager/projects:/boot/config/plugins/compose.manager/projects:ro
```

Some plugins add generated override files (Compose Manager writes one under
`/var/tmp/compose-icon-normalize`); mount those too, or CNAF logs that the file
was skipped and recreates the service without it.

What CNAF does for a compose dependent:

1. Reads project, service, working directory and config files from the labels,
   rejecting empty, `<no value>` or malformed project/service names.
2. Runs `docker compose -p <project> [--project-directory <dir>] -f <file>...
   up -d --no-deps --force-recreate <service>`. The container is not stopped or
   removed first, so a failure before this point leaves it untouched.
3. Verifies that the container exists, is running and is attached to the
   current master id.
4. Never falls back to a dockerMan template, in any failure path.

## How It Works

1. **Startup**: CNAF starts and waits for the master container to be available
2. **Detection**: Identifies the master container's ID and finds all dependent containers
3. **Monitoring**: Continuously monitors Docker events for master container restarts
4. **Recreation**: When master restarts:
   - Waits until the master reports healthy (or `RESTART_WAIT_TIME` if it has no healthcheck). Further starts during the wait are handled in the same pass.
   - Identifies containers still using the old master container ID
   - Skips any that are already running in the master's current network (for example because Unraid recreated them itself)
   - Records each container's state (running/stopped)
   - Stops and removes each dependent container
   - Recreates from Unraid template
   - Restores original state

## Use Cases

### VPN Containers (Primary Use Case)

Route multiple containers through a VPN:
```bash
# qBittorrent routing through GluetunVPN
docker run -d \
  --name=qBittorrent \
  --net=container:GluetunVPN \
  ...
```

When GluetunVPN updates, CNAF automatically recreates qBittorrent with the new network reference.

**Supported VPN Containers:**
- GluetunVPN
- OpenVPN-Client
- WireGuard
- NordVPN
- Any container using `--net=container:` mode

## Troubleshooting

### "Master container not found"
- Ensure MASTER_CONTAINER name matches exactly (case-sensitive)
- Check master container is running: `docker ps | grep GluetunVPN`
- Increase MAX_RETRIES or RETRY_DELAY

### "Template not found"
- Unraid only: Ensure templates path is correctly mounted
- Check template exists: `ls /boot/config/plugins/dockerMan/templates-user/my-CONTAINERNAME.xml`

### "No broken containers found"
- Normal if no containers are using the master's network
- Or if dependent containers auto-reconnected

### Logs

View real-time logs:
```bash
docker logs -f ContainerNetwork-AutoFix
```

View log file (if using persistent volume):
```bash
tail -f /mnt/user/appdata/containernetwork-autofix/containernetwork-autofix.log
```

## Limitations

- **Unraid specific**: Currently requires Unraid's template system
- **Network mode only**: Only handles `--net=container:` mode
- **Single master**: Monitors one master container at a time

## Roadmap

- [ ] Support for multiple master containers

## Contributing

Issues and pull requests welcome on the fork!

**Fork repository:** https://github.com/prophetse7en/containernetwork-autofix
**Upstream repository:** https://github.com/buxxdev/containernetwork-autofix

## License

MIT License — see [LICENSE](LICENSE). Original copyright © buxxdev, fork copyright © ProphetSe7en.

## Support

- **Fork issues:** https://github.com/prophetse7en/containernetwork-autofix/issues
- **GHCR:** https://github.com/prophetse7en/containernetwork-autofix/pkgs/container/containernetwork-autofix
- **Upstream issues:** https://github.com/buxxdev/containernetwork-autofix/issues
- **Unraid Forums (upstream thread):** https://forums.unraid.net/topic/194313-support-containernetwork-autofix-cnaf-auto-fix-vpn-dependent-containers/

## Development

The fork is maintained with active AI assistance (Claude, Anthropic) under human direction. Bug-fix decisions, code review, testing on a real Unraid + Docker stack, and releases are done by ProphetSe7en. Issues and PRs go through a human review.

## Credits

Original tool created by [@buxxdev](https://github.com/buxxdev). Fork maintained by [@ProphetSe7en](https://github.com/prophetse7en) with bug fixes for the Unraid template parser. See [CREDITS.md](CREDITS.md).

---

**ContainerNetwork AutoFix (CNAF)** - Keep your container networks healthy, automatically.
