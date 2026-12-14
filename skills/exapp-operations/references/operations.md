<!--
  - SPDX-FileCopyrightText: 2026 Nextcloud GmbH and Nextcloud contributors
  - SPDX-License-Identifier: AGPL-3.0-or-later
-->

# AppAPI operations reference

This is the operations reference for Nextcloud **AppAPI** and **External Apps (ExApps)**: installing the
deploy daemon on a real Nextcloud, managing ExApps day to day, and troubleshooting. It is written so an AI
assistant can pick it up as context and help a colleague set up, verify and troubleshoot AppAPI correctly.

If you are helping someone **install or run** AppAPI, start at [Quickstart](#2-quickstart-zero-to-a-working-exapp)
and [Troubleshooting](#10-troubleshooting-symptom-first).

Applies to **Nextcloud 33, 34 and 35**, and to Nextcloud 36 where noted. In the
[nextcloud/app_api](https://github.com/nextcloud/app_api) repository, `main` is the NC36 dev line; released
majors live on `stableXX` branches. Behavior that differs by version is called out in
[Version notes](#11-version-notes-nc33--34--35--36). Source citations like `lib/Command/...` refer to the
app_api sources.

For building the ExApp side, start at
[exapp-development.md](../../exapp-development/references/exapp-development.md) (any language); Python
developers can use the sibling project **nc_py_api** (`cloud-py-api/nc_py_api`), which implements the ExApp
contract for you.

Last verified against: Nextcloud master (35), AppAPI 35.0.0-dev.1, HaRP 0.4.3, plus a released AppAPI 34
(NC34) and 33 (NC33) for the version notes, on 2026-08-11.

**Detailed runbooks** live next to this file and in the sibling skills of this repository:

- Operations: [Kubernetes](kubernetes.md), [ExApps on a separate host](remote-daemon.md),
  [Nextcloud AIO](aio.md), [HaRP itself](../../harp-operations/references/harp-operations.md),
  [the AI stack](../../nextcloud-ai-stack/references/ai-stack.md)
- Development: [set up a dev environment](../../nextcloud-dev-setup/references/dev-environment.md),
  [develop ExApps in any language](../../exapp-development/references/exapp-development.md),
  [fix or extend an installed ExApp](../../exapp-maintenance/references/exapp-ai-maintenance.md)
- Reference: [ExApp manifest](../../exapp-development/references/exapp-contract.md)

<!-- Editors: the section numbers below are load-bearing; sibling runbooks link these anchors (CI validates
  them). Renumber only together with every link. -->

## Table of contents

1. [What AppAPI is](#1-what-appapi-is)
2. [Quickstart: zero to a working ExApp](#2-quickstart-zero-to-a-working-exapp)
3. [Deploy daemons: which to use](#3-deploy-daemons-which-to-use)
4. [Setup cases (topologies)](#4-setup-cases-topologies)
5. [`occ app_api:daemon:register` reference](#5-occ-app_apidaemonregister-reference)
6. [ExApp lifecycle (occ)](#6-exapp-lifecycle-occ)
7. [Operating AppAPI](#7-operating-appapi)
8. [App store / fetcher](#8-app-store--fetcher)
9. [Runtime and the ExApp contract](#9-runtime-and-the-exapp-contract)
10. [Troubleshooting (symptom-first)](#10-troubleshooting-symptom-first)
11. [Version notes (NC33 / 34 / 35 / 36)](#11-version-notes-nc33--34--35--36)
12. [Related links](#12-related-links)

Throughout, `occ` means the Nextcloud server console. Where it runs depends on your install:

- **Docker / docker compose**: inside the Nextcloud container, e.g.
  `docker exec -u www-data <nextcloud-container> php occ <command>` (find the container with `docker compose ps`
  or `docker ps`).
- **Snap**: `nextcloud.occ <command>`.
- **Bare-metal / other**: `sudo -u www-data php occ <command>` (or `./occ`).

Every AppAPI option below is long-form only (there are no short flags).

## 1. What AppAPI is

AppAPI is the Nextcloud component that enables **External Apps (ExApps)**: apps whose backend runs **outside**
the Nextcloud PHP process (usually as a Docker container), while still integrating with Nextcloud users,
permissions and the web UI.

- **app_api**: PHP backend + Vue frontend. It stores daemon configuration, manages ExApp
  lifecycle (install, enable, disable, update, remove), and authorizes/routes traffic to ExApps.
- **Deploy Daemon**: the external service Nextcloud talks to in order to install, start/stop and reach ExApps.
  Without a configured Deploy Daemon, AppAPI cannot deploy anything, and Nextcloud shows the admin warning
  "AppAPI default deploy daemon is not set".
- **HaRP** (`nextcloud/HaRP`): the recommended daemon (NC32+) and the only Docker daemon on NC36, a
  high-performance reverse proxy that proxies the Docker Engine, routes requests straight to ExApps (bypassing
  PHP, enabling WebSockets), and uses FRP tunnels so ExApps need not expose host ports.
- **nc_py_api**: the Python framework used to write ExApps that call back into Nextcloud through AppAPI.

ExApps are **trusted, first-class apps**, comparable to PHP apps running inside Nextcloud: they authenticate
with a per-install app secret and integrate with user sessions. Install only ExApps you trust, exactly as you
would with regular Nextcloud apps.

AppAPI is only useful if you want to install or develop External Apps. If you do not, you can disable it
(`occ app:disable app_api`) and the "default deploy daemon" warning disappears.

## 2. Quickstart: zero to a working ExApp

The golden path on a Docker-based Nextcloud, using HaRP. This is the setup most colleagues want. Replace the
placeholders in angle brackets; never paste a real secret into a shared file.

Setting up a local **development** environment instead? Start at
[dev-environment.md](../../nextcloud-dev-setup/references/dev-environment.md).

**Prerequisites**: Nextcloud 33+ with admin access; a Docker Engine reachable from where you run HaRP; HaRP
able to reach your Nextcloud URL.

- **On Nextcloud AIO**: HaRP is auto-registered as the `harp_aio` daemon (NC33+); skip Steps 2-6 and go to
  Step 7. See [aio.md](aio.md).
- **If Nextcloud itself is not in Docker** (snap/bare-metal): in Step 3 omit `--network` and publish HaRP's
  ports; in Step 5 drop `--net`, set `host` to `localhost:8780` and `--harp_frp_address localhost:8782`. Run
  `occ` natively (see the note above).

**Step 1. Enable AppAPI.**

```bash
occ app:enable app_api
```

**Step 2. Pick one shared secret.** HaRP and AppAPI authenticate to each other with a single shared key. Use
a strong ASCII string and reuse the exact same value in Step 3 and Step 5.

```bash
export HP_SHARED_KEY="<CHOOSE_A_STRONG_ASCII_SECRET>"
```

**Step 3. Start HaRP** (the Deploy Daemon). Put it on the same Docker network as Nextcloud so they can reach
each other by container name.

```bash
docker run -d \
    --name appapi-harp -h appapi-harp \
    --restart unless-stopped \
    --network <your-nextcloud-docker-network> \
    -e HP_SHARED_KEY="$HP_SHARED_KEY" \
    -e NC_INSTANCE_URL="<nextcloud-url-reachable-from-harp>" \
    -v /var/run/docker.sock:/var/run/docker.sock \
    -v "$(pwd)/certs:/certs" \
    -p 8780:8780 \
    -p 8782:8782 \
    ghcr.io/nextcloud/nextcloud-appapi-harp:release
```

- Find `<your-nextcloud-docker-network>` with `docker network ls` (a compose install usually names it
  `<project>_default`, e.g. `nextcloud_default`).
- `HP_SHARED_KEY` and `NC_INSTANCE_URL` are the only required env vars. Set `NC_INSTANCE_URL` to this
  Nextcloud's URL as reachable **from inside the Docker network** (your public URL usually works; never
  `localhost`). Reuse the same value in Step 5.
- Ports: `8780` = ExApps HTTP frontend (the reverse-proxy target in Step 4). `8782` = FRP TCP frontend.
  `8781` = optional HTTPS (needs `/certs`). Behind a reverse proxy, add `-e HP_TRUSTED_PROXY_IPS="<proxy-cidr>"`.

> **Security.** Mounting the Docker socket gives HaRP root-equivalent control of the host: run it only on a
> host you trust, from the official image. The `-p` mappings publish on all interfaces by default; on a single
> host prefer `-p 127.0.0.1:8780:8780` and reach `8782` over the internal Docker network, or firewall both
> ports so they are never on a public interface. Do not set `HP_FRP_DISABLE_TLS` on an untrusted network.

**Step 4. Route `/exapps/` to HaRP on your Nextcloud reverse proxy.** On whatever proxy already terminates TLS
for Nextcloud, forward `/exapps/` to HaRP `:8780`. Browsers reach ExApp frontends through this rule (bypassing
PHP; required for WebSockets/streaming), **and so does AppAPI itself**: on a HaRP daemon it addresses the ExApp
as `<nextcloud_url>/exapps/<appid>` (`DockerActions::resolveExAppUrl()`), so the install-time `/heartbeat` poll,
`/init` and `/enabled` all travel this same public path. **Without this rule no ExApp can be installed**: the
container deploys, then the install fails with "heartbeat check failed" and the app is left `[disabled]`. Do not
use the Step 6 checks to decide whether this rule works: they stay green without it (verified).

nginx:

```nginx
location /exapps/ {
    proxy_pass http://<harp-host>:8780;   # container name if on the same Docker network
    proxy_http_version 1.1;
    proxy_set_header Host $host;
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection "upgrade";
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
}
```

Apache needs `mod_proxy_wstunnel` for the WebSocket upgrade (a plain `ProxyPass` proxies HTTP but silently
drops WebSockets):

```apache
# a2enmod proxy proxy_http proxy_wstunnel rewrite
RewriteEngine On
RewriteCond %{HTTP:Upgrade} websocket [NC]
RewriteRule ^/exapps/(.*)$ ws://<harp-host>:8780/exapps/$1 [P,L]
ProxyPass        /exapps/ http://<harp-host>:8780/exapps/
ProxyPassReverse /exapps/ http://<harp-host>:8780/exapps/
```

Then make sure HaRP has `-e HP_TRUSTED_PROXY_IPS="<proxy-cidr>"` (Step 3). Full examples:
https://github.com/nextcloud/HaRP

**Step 5. Register HaRP in AppAPI and make it the default daemon.** The positional order is
`name display-name accepts-deploy-id protocol host nextcloud_url`.

```bash
occ app_api:daemon:register \
    harp1 "HaRP" docker-install http <harp-host>:8780 <nextcloud-url-reachable-from-harp> \
    --net <your-nextcloud-docker-network> \
    --harp \
    --harp_frp_address <harp-host>:8782 \
    --harp_shared_key "$HP_SHARED_KEY" \
    --set-default
```

- Use the **same** URL for the `nextcloud_url` positional here and `NC_INSTANCE_URL` in Step 3.
- The single most common failure is a **shared-key mismatch**: `--harp_shared_key` must be byte-identical to
  HaRP's `HP_SHARED_KEY` from Step 2. Use `https` + port `8781` instead of `http` + `8780` only if you are
  reaching HaRP across an untrusted network with certs configured.

**Step 6. Verify the daemon.**

```bash
occ app_api:daemon:list
```

In the UI, open **Settings --> Administration --> AppAPI** and use **Check connection** and **Test deploy**
(the latter installs and removes a real test ExApp, exercising image pull + run, not just connectivity).
The admin setup checks `DaemonCheck` (daemon reachable, default set) and `HarpVersionCheck` (HaRP new enough)
should be green. Note: both report success even when the Step 4 rule is missing (verified on an instance where
no ExApp could install), because they only exercise the Nextcloud-to-daemon path. **Test deploy** is the check
that covers the full path, so it is the one that fails when Step 4 is missing or wrong.

**Step 7. Install an ExApp.** Browse installable ExApps in the UI store (**Settings --> Administration -->
AppAPI**) or at https://apps.nextcloud.com/ to find its id; there is no `occ` command
that lists store apps. Then install it (this pulls the app from the App Store and uses the default daemon):

```bash
occ app_api:app:register <appid> --wait-finish
```

**Step 8. Confirm it is running.**

```bash
occ app_api:app:list                 # shows: <appid> (<name>): <version> [enabled]
docker ps --filter name=nc_app_      # ExApp containers are prefixed nc_app_
```

That is a working ExApp. From here, [Operating AppAPI](#7-operating-appapi) covers day-2 management and
[Troubleshooting](#10-troubleshooting-symptom-first) covers what to check when a step fails.

## 3. Deploy daemons: which to use

A HaRP daemon is **not** identified by its deploy type. Both HaRP and the legacy Docker Socket Proxy (DSP) use
the `docker-install` type; a daemon is HaRP when its `deploy_config` carries a `harp` sub-array
(`HarpService::isHarp()`). The `--harp` flag on registration is what creates that array. Every
`docker-install` daemon without it counts as DSP, including one whose host is a Docker socket path.

| Deploy type | Class | When to use | Status |
|---|---|---|---|
| `docker-install` + `--harp` | `DockerActions` | Default. Docker host (local or remote) via HaRP | Recommended (NC32+), the only Docker option on NC36 |
| `docker-install` (no `--harp`) | `DockerActions` | Legacy Docker Socket Proxy (DSP) | Deprecated on NC34 and NC35, refused on NC36 (see [Docker Socket Proxy on NC36](#docker-socket-proxy-on-nc36)) |
| `kubernetes-install` | `KubernetesActions` | Kubernetes cluster, always via HaRP | Supported (NC34+) |
| `manual-install` | `ManualActions` | Local development; ExApp runs outside any orchestration ([dev-environment.md](../../nextcloud-dev-setup/references/dev-environment.md)) | Dev only |

GPU: add `--compute_device cuda` (NVIDIA) or `--compute_device rocm` (AMD) to any daemon for AI ExApps
(`cpu` is the default).

### Docker Socket Proxy on NC36

NC36 refuses new DSP daemons. `occ app_api:daemon:register` exits 1 with
``Value error: Docker Socket Proxy is no longer supported, a `docker-install` daemon requires --harp.``
The admin settings refuse them too and no longer offer the DSP templates. NC33 to NC35 still register them
(NC34 and NC35 with a deprecation warning).

Existing DSP daemons stay registered on NC36 and their ExApps keep serving, but AppAPI no longer manages them:

- `app_api:app:register` and `app_api:app:update` on them exit 2 ("Docker Socket Proxy daemons are no longer
  supported"); **Test deploy** and the ExApp log download answer the same.
- `app_api:app:enable` starts nothing: it checks the ExApp's heartbeat once (10 s) and, when the container is
  not running, fails with the reason in the ExApp status. `app_api:app:disable` leaves the container running.
- `app_api:app:unregister`, and removing the daemon in the admin UI, keep the container `nc_app_<appid>` and
  its volume `nc_app_<appid>_data`.
- The daemon can only be removed: editing it and `app_api:daemon:registry:add|remove` are refused.
- The setup checks "AppAPI Docker Socket Proxy daemons" (names every DSP daemon) and "AppAPI deploy daemon"
  (a DSP default daemon) report an error and link to the
  [HaRP README migration steps](https://github.com/nextcloud/HaRP#migrating-exapps-from-docker-socket-proxy-to-harp).

Move their ExApps to HaRP with the steps below.

### Migrating ExApps from Docker Socket Proxy to HaRP

Works on NC33 and later; on NC36 it is the only way to manage these ExApps again. HaRP names the container
`nc_app_<appid>` and the volume `nc_app_<appid>_data` as DSP did, so an ExApp reinstalled through HaRP on the
**same Docker Engine** replaces the old container and reuses its data. On another engine it starts empty.

**Step 1. List what to move.** DSP daemons show `docker-install` in `Deploy ID` and `no` in `Is HaRP`; the
daemon details in **Settings --> Administration --> AppAPI** show how many ExApps each has.

```bash
occ app_api:daemon:list
occ app_api:app:list
```

Note how each ExApp was installed (App Store, or `--info-xml`/`--json-info`) and any `--env`/`--mount`
options: unregister drops them. App config and user preferences survive (see the lifecycle notes).

**Step 2. Run HaRP on the same Docker Engine and make it the default.** Follow
[Quickstart](#2-quickstart-zero-to-a-working-exapp) Steps 2 to 6 with a new daemon name; for a DSP on another
host, see [remote-daemon.md](remote-daemon.md). On AIO, enable the HaRP community container instead
([aio.md](aio.md#moving-exapps-from-docker_aio-to-harp_aio)). Verify with the command below and **Test
deploy** on the HaRP daemon in the admin settings:

```bash
occ app_api:daemon:list   # the HaRP row: "*" in Def, "yes" in Is HaRP
```

**Step 3. Move each ExApp.** Never pass `--rm-data` (in the UI, leave the delete-data option off): it deletes
`nc_app_<appid>_data`. On NC36 the unregister keeps the old container and the HaRP install replaces it.

```bash
occ app_api:app:unregister <appid>
occ app_api:app:register <appid> <harp-daemon> --wait-finish   # plus the source and options from Step 1
```

Verify:

```bash
occ app_api:app:list                                         # <appid> (<name>): <version> [enabled]
docker volume inspect nc_app_<appid>_data --format '{{.CreatedAt}}'   # the old date: data reused
```

**Step 4. Remove the DSP daemon, then its container.** Use occ, not the admin UI: the UI removal also
uninstalls any ExApp still on the daemon, and on NC33 to NC35 deletes their data volumes. Removing the DSP
container needs explicit human approval.

```bash
occ app_api:daemon:unregister <dsp-daemon>   # refused while ExApps still use it
docker rm -f <dsp-container>                 # e.g. nextcloud-appapi-dsp
```

Verify: `occ app_api:daemon:list` no longer lists the DSP daemon, and on NC36 the "AppAPI Docker Socket Proxy
daemons" setup check passes. On NC36 an ExApp you unregistered but did not reinstall leaves its container
running: remove it with `docker rm -f nc_app_<appid>`, and its data only with explicit human approval
(`docker volume rm nc_app_<appid>_data`).

## 4. Setup cases (topologies)

| Case | How to register | Notes |
|---|---|---|
| HaRP on the same Docker host as Nextcloud | `docker-install --harp`, `host` = `<harp-host>:8780`, `--harp_frp_address <harp-host>:8782` | Most common single-host setup (the Quickstart) |
| ExApps on a **separate host** | HaRP near NC + FRP-tunneled remote engine (`--harp_docker_socket_port`), or HaRP on the ExApp host | Runbook: [remote-daemon.md](remote-daemon.md) |
| Kubernetes (NC34+) | `--k8s --harp` (forces `kubernetes-install`) + `--k8s_expose_type` | FRP address not required for K8s; all K8s ops go through HaRP. Runbook: [kubernetes.md](kubernetes.md) |
| Nextcloud AIO | auto-registered `harp_aio` daemon (`nextcloud-aio-harp:8780`) when HaRP is enabled (NC33+) | Managed by AIO. Runbook: [aio.md](aio.md) |
| Local development | `manual-install` | ExApp process runs on your machine. Runbook: [dev-environment.md](../../nextcloud-dev-setup/references/dev-environment.md) |
| Legacy Docker Socket Proxy (NC33 to NC35) | `docker-install` (no `--harp`) + `--haproxy_password` | Deprecated, refused on NC36; [migrate to HaRP](#migrating-exapps-from-docker-socket-proxy-to-harp) |

## 5. `occ app_api:daemon:register` reference

Source: `lib/Command/Daemon/RegisterDaemon.php`. Positional arguments (all required, in order):

| # | Argument | Meaning |
|---|---|---|
| 1 | `name` | Unique daemon name/id |
| 2 | `display-name` | Human-readable name shown in the UI |
| 3 | `accepts-deploy-id` | `manual-install`, `docker-install`, or `kubernetes-install` |
| 4 | `protocol` | `http` or `https` (how Nextcloud connects to the daemon) |
| 5 | `host` | Where the daemon is reachable, e.g. `<harp>:8780`; a Docker socket path only for a DSP daemon on NC33 to NC35 |
| 6 | `nextcloud_url` | URL of this Nextcloud as reachable **from the ExApps**; it becomes each ExApp's `NEXTCLOUD_URL`. On a co-located single host it equals HaRP's `NC_INSTANCE_URL`; in split topologies (K8s, remote host) it may differ from what HaRP uses |

Options:

| Option | Meaning |
|---|---|
| `--net` | Docker network name (default `host`; `bridge` for `--k8s` daemons) |
| `--haproxy_password` (NC33 to NC35) | Basic-auth password for a Docker Socket Proxy daemon (DSP only); ignored in NC36 |
| `--compute_device` | `cpu`, `cuda`, or `rocm` |
| `--set-default` | Store as the default daemon (app config key `default_daemon_config`) |
| `--harp` | Use HaRP for all Docker + ExApp communication |
| `--harp_frp_address` | `host:port` of the HaRP FRP server (the FRP port is typically `8782`); required for HaRP unless `--k8s` |
| `--harp_shared_key` | HaRP shared key; must equal HaRP's `HP_SHARED_KEY` |
| `--harp_docker_socket_port` | FRP remote port selecting the Docker Engine (default `24000` = HaRP's local engine; remote engines use `24001-24099`, see [remote-daemon.md](remote-daemon.md)) |
| `--harp_exapp_direct` | Advanced: disable the FRP tunnel between ExApps and HaRP (see note below) |
| `--k8s` (NC34+) | Mark as Kubernetes daemon (requires `--harp`; forces `kubernetes-install`) |
| `--k8s_expose_type` (NC34+) | `nodeport`, `clusterip` (default), `loadbalancer`, or `manual` |
| `--k8s_node_port` (NC34+) | NodePort `30000-32767` (nodeport type only) |
| `--k8s_upstream_host` (NC34+) | Override upstream host for HaRP-to-ExApp (required for `manual` expose type) |
| `--k8s_external_traffic_policy` (NC34+) | `Cluster` or `Local` |
| `--k8s_load_balancer_ip` (NC34+) | LoadBalancer IP (loadbalancer type only) |
| `--k8s_node_address_type` (NC34+) | `InternalIP` (default) or `ExternalIP` |

Rules the command enforces:

- `--harp` requires `--harp_shared_key`, and requires `--harp_frp_address` unless `--k8s` is set.
- `--k8s` requires `--harp` and forces `accepts-deploy-id` to `kubernetes-install`.
- A plain `docker-install` daemon without `--harp` (DSP) registers with a deprecation warning on NC34 and NC35;
  NC36 refuses it with exit 1, even for an existing name
  (see [Docker Socket Proxy on NC36](#docker-socket-proxy-on-nc36)).
- `--harp_exapp_direct` drops the reverse FRP tunnel, so the ExApp must be directly network-reachable by HaRP;
  `net=host` is disallowed in this mode. Only use it inside a trusted network segment.

Kubernetes daemons (NC34+) use `kubernetes-install` with `http` against HaRP's `:8780` and need no
`--harp_frp_address`; they are occ-only (the admin UI shows them read-only). Full setup and the register
command (HaRP `HP_K8S_*` config, RBAC, expose types): [kubernetes.md](kubernetes.md).

Verify with `occ app_api:daemon:list` and the admin UI **Check connection** / **Test deploy**.

## 6. ExApp lifecycle (occ)

Typical flow: **register (install) --> enable --> [use] --> disable --> unregister**; `update` in place.
Source: `lib/Command/ExApp/`. `appid` is the ExApp's id.

| Command | Args and key options |
|---|---|
| `app_api:app:register <appid> [daemon]` | Install an ExApp. Omit `[daemon]` to use the default. Definition source: App Store (default), or `--info-xml <url-or-abs-path>`, or `--json-info <json>`. `--env NAME=VALUE` (repeatable) sets container env, but only for variables the app **declares** in its manifest (undeclared names are silently ignored); `--mount SRC:DST[:ro\|rw]` (repeatable) adds bind mounts (Docker daemons; recorded but not mounted on K8s). `--wait-finish` blocks until deployed; `--silent`; `--test-deploy-mode` re-registers if already present. See [exapp-contract.md](../../exapp-development/references/exapp-contract.md). |
| `app_api:app:enable <appid>` | Enable a registered ExApp. No options. |
| `app_api:app:disable <appid>` | Disable a registered ExApp. No options. |
| `app_api:app:update [appid]` | Update one ExApp, or `--all` (with `--showonly` to preview, `--include-disabled` to widen). Reuses the ExApp's stored daemon and deploy options. |
| `app_api:app:unregister <appid>` | Remove an ExApp. `--rm-data` also deletes its persistent volume (data is **kept** by default). `--force` continues past errors; `--silent`. The Docker image is never removed automatically; prune it manually if disk space matters. |
| `app_api:app:list` | List ExApps: `<appid> (<name>): <version> [enabled\|disabled]`. No options. |

Notes:

- **App Store install** = `app_api:app:register <appid>` with no `--info-xml`/`--json-info`. **Manual/local
  install** = supply the definition via `--info-xml` or `--json-info`.
- If `[daemon]` is omitted, the command uses the `default_daemon_config` app-config value; if no default is
  set it fails. Set one with `--set-default` at daemon registration.
- `--keep-data` (on unregister) and `--force-scopes` (on register/update) are **deprecated no-ops**; do not
  rely on them. Data is kept by default; use `--rm-data` to delete it.
- Unregister cleans up everything the ExApp registered (UI entries, AI providers, Talk bots, webhooks, occ
  commands) but deliberately **keeps its app config and per-user preferences**, so a reinstall picks up the
  previous settings. There is no purge flag for those.
- Rebuilding and redeploying a **changed** ExApp, including locally built images that exist in no registry
  (daemon registry mapping to `local`):
  [exapp-ai-maintenance.md](../../exapp-maintenance/references/exapp-ai-maintenance.md).

## 7. Operating AppAPI

- **ExApp configuration**: `app_api:app:config:get|set|delete|list` inspect or modify an ExApp's stored
  key/value configuration.
- **Private/mirror Docker registries**: `app_api:daemon:registry:add|remove|list` map registries for a
  daemon so ExApp images can be pulled from somewhere other than the default
  (`registry:add <daemon> --registry-from <url> --registry-to <url>`). Applies to Docker and, since AppAPI
  nextcloud/app_api#1046, Kubernetes daemons. The target `local` keeps the image name: Docker skips the pull,
  Kubernetes sets `imagePullPolicy: Never` with HaRP newer than 0.4.5. Values are trimmed and trailing
  slashes dropped when stored.
- **Daemons**: `app_api:daemon:list` / `app_api:daemon:unregister` manage daemon configs; re-run
  `app_api:daemon:register ... --set-default` to change the default. Note that `daemon:register` is a no-op if
  a daemon with that `name` already exists (see [Troubleshooting](#10-troubleshooting-symptom-first)).
  Unregistering a daemon is **blocked while ExApps still use it**, and there is no command to move an installed
  ExApp between daemons: unregister the ExApp and reinstall it on the new daemon (its config survives, see the
  lifecycle notes). That is also the
  [DSP-to-HaRP migration path](#migrating-exapps-from-docker-socket-proxy-to-harp).
- **Logs**: ExApp containers are prefixed `nc_app_` (`docker logs nc_app_<appid>`); the daemon logs live in
  the HaRP container; Nextcloud-side errors are in the Nextcloud log.
- **Health checks**: the shipped admin setup checks are `DaemonCheck` (daemon reachable, default set) and
  `HarpVersionCheck` (HaRP new enough); they are the built-in post-install verification. From NC35, the
  ExApp-surfaced checks (`ExAppsErrorSetupCheck`, `ExAppsWarningSetupCheck`) also raise ExApp-reported errors
  and "not responding" warnings into the admin overview, and NC36 adds `DockerSocketProxyCheck`, which names
  the remaining DSP daemons. Background jobs such as `ExAppInitStatusCheckJob` and
  `ExAppSetupChecksRefreshJob` refresh ExApp init/health state.
- **Certificates**: Nextcloud's certificate store (`occ security:certificates`) is pushed into every ExApp
  container at **deploy time** (all daemon types), so ExApps trust the same CAs as Nextcloud, including
  self-signed setups. After importing a new CA, update or reinstall ExApps to propagate it. Daemon connections
  over `https` always verify TLS with that same store and there is no bypass flag; import a self-signed daemon
  certificate into the store first.
- **Maintenance mode** (NC35+): `occ app_api:*` commands keep working (occ prints "only AppAPI commands are
  loaded") and the HaRP control routes (ExApp metadata, init progress/state, logging) stay available, while
  ExApp end-user traffic and the ExApp config/preference APIs are rejected until maintenance ends (blocked
  AppAPI routes return 503 with `X-Nextcloud-Maintenance-Mode: 1` and `Retry-After: 120`). On NC33/34, app_api is not loaded during maintenance at all, so ExApps and
  `occ app_api:*` are unavailable for the duration.

## 8. App store / fetcher

There are **no** occ commands for the App Store; it is code-only under `lib/Fetcher/`.

- Default store URL `https://apps.nextcloud.com/api/v1` (`AppAPIFetcher::APP_STORE_URL`).
- Override with the Nextcloud system value `appstoreurl` (the only "custom app store" mechanism); the store is
  disabled if `appstoreenabled` is false.
- ExApp catalog file: `appapi_apps.json` (`ExAppFetcher`); updates are computed by `getExAppsWithUpdates()`.

## 9. Runtime and the ExApp contract

```
Browser ----.
             `--> Nextcloud reverse proxy (/exapps/*) --> HaRP (:8780) --> FRP tunnel --> ExApp container
AppAPI (PHP) '     (AppAPI uses the same public URL: <nextcloud_url>/exapps/<appid>)
```

- On a HaRP daemon AppAPI reaches the ExApp through that **public** URL as well
  (`DockerActions::resolveExAppUrl()` returns `<nextcloud_url>/exapps/<appid>`): the install-time `/heartbeat`
  poll, `/init` and `/enabled` are ordinary requests through the Quickstart Step 4 proxy rule, not an internal
  shortcut. This is why a missing `/exapps/` rule blocks installation, not just browser access.
- Nextcloud-to-daemon calls send the `harp-shared-key` header; ExApp URLs are under `/exapps/app_api/...`
  (`HarpService::initGuzzleClient()`; `getHarpSharedKey()` decrypts the key stored, encrypted, in
  `deploy_config['haproxy_password']`).
- A daemon is HaRP when `deploy_config['harp']` is set (`HarpService::isHarp()`), independent of
  `accepts_deploy_id`.
- Direct-connect mode (`--harp_exapp_direct`) drops the ExApp-to-HaRP FRP tunnel; note `net=host` is
  disallowed with HaRP direct mode.
- Some simpler UI integrations instead proxy through Nextcloud's own PHP route
  (`/index.php/apps/app_api/proxy/...`, `ExAppProxyController`), so a trivial ExApp may work even without the
  Step 4 `/exapps/` rule; WebSocket/streaming apps do not.

### The ExApp contract

AppAPI injects the same environment into every ExApp container (Docker and Kubernetes,
`DockerActions`/`KubernetesActions`):

| Env var | Meaning |
|---|---|
| `APP_ID`, `APP_VERSION`, `APP_DISPLAY_NAME` | Identity, from the ExApp's `info.xml` |
| `APP_SECRET` | Per-install shared secret for ExApp-to-Nextcloud authentication |
| `APP_HOST`, `APP_PORT` | Where the ExApp backend must listen |
| `APP_PERSISTENT_STORAGE` | Path of the persistent data volume |
| `NEXTCLOUD_URL` | The daemon's `nextcloud_url` positional |
| `COMPUTE_DEVICE` | `cpu`/`cuda`/`rocm` (plus `NVIDIA_*` vars for cuda) |
| `HP_FRP_ADDRESS`, `HP_FRP_PORT`, `HP_SHARED_KEY` | FRP tunnel wiring (HaRP Docker daemons only; K8s forces direct mode and omits them) |
| `AA_VERSION` | AppAPI version |

Lifecycle and authentication:

- After deploy, AppAPI waits for the ExApp's `/heartbeat` to respond, calls `/init`, and the ExApp reports
  init progress (0-100) back through the OCS status endpoint; at 100 it gets enabled. "Stuck initializing"
  means this loop stalled (see [Troubleshooting](#10-troubleshooting-symptom-first)).
- ExApp calls to Nextcloud carry the `EX-APP-ID`, `EX-APP-VERSION` and `AUTHORIZATION-APP-API` (base64
  `userid:APP_SECRET`) headers, validated by `AppAPIAuthMiddleware`. This is a **different credential** than
  the daemon's `harp-shared-key`: a 401 on an ExApp API call points at the app secret/headers, not the daemon
  key.
- Through these APIs an ExApp can register UI elements (top-menu entries, Files actions, scripts/styles),
  Task Processing (AI) providers, Talk bots, declarative settings, webhook listeners, and its own `occ`
  commands. All of these are cleaned up when the ExApp is unregistered.

What the ExApp itself declares (routes and their access levels, image coordinates, the env-var allow-list,
Kubernetes service roles) lives in its `info.xml` `<external-app>` manifest:
see [exapp-contract.md](../../exapp-development/references/exapp-contract.md). How to implement the ExApp side
of this contract in any language, with a reference app:
[exapp-development.md](../../exapp-development/references/exapp-development.md) and
[minimal_exapp](../../exapp-development/assets/minimal_exapp/).

## 10. Troubleshooting (symptom-first)

- **"AppAPI default deploy daemon is not set"**: no default daemon. Register one with `--set-default`
  ([Quickstart](#2-quickstart-zero-to-a-working-exapp)), or disable `app_api` if you do not use ExApps.
- **Daemon "Check connection" / `DaemonCheck` fails**: confirm `protocol`/`host` are reachable from the
  Nextcloud container; for HaRP confirm `--harp_shared_key` equals HaRP's `HP_SHARED_KEY`; confirm HaRP is
  running (`docker ps`) and on the same network as Nextcloud.
- **Shared-key errors / 401 from HaRP**: the `--harp_shared_key` and `HP_SHARED_KEY` differ, or the key has
  non-ASCII characters. Re-register the daemon with the exact key.
- **Fixed the key/host but nothing changed?** `app_api:daemon:register` is a no-op when a daemon with that
  `name` already exists (it prints "Registration skipped ..." and exits 0, so `--set-default` is skipped too).
  Run `occ app_api:daemon:unregister <name>` first, then re-register.
- **Every ExApp install fails with "heartbeat check failed" (HaRP daemon)**: the `/exapps/` reverse-proxy rule
  (Quickstart Step 4) is missing or points at the wrong host/port, so AppAPI cannot reach
  `<nextcloud_url>/exapps/<appid>/heartbeat`. `DaemonCheck` and `HarpVersionCheck` stay green in this state, so
  probe the path itself: `curl -o /dev/null -w '%{http_code}' <nextcloud-url>/exapps/app_api/info` returns `401`
  when it reaches HaRP, `404` when it falls through to Nextcloud, `502` or a timeout when the rule points nowhere or
  the IP is banned.
- **ExApp page loads but WebSockets/streaming fail**: the `/exapps/` rule is missing the `Upgrade`/`Connection`
  headers (Apache additionally needs `mod_proxy_wstunnel`).
- **ExApp will not deploy**: image pull failing (registry/network). Check `docker ps -a` for `nc_app_*`, the
  ExApp container logs, and HaRP logs; a private registry needs `app_api:daemon:registry:add`.
- **HaRP not routing / 502**: wrong `--harp_frp_address`/port (default `8782` not reachable), or the reverse
  proxy is not forwarding `/exapps/` to HaRP `:8780`, or `net=host` was combined with HaRP direct mode. Check
  HaRP container logs.
- **ExApp stuck deploying, no buttons in the app management**: the occ process deploying it was killed (container
  restart, OOM). From NC33.0.13, NC34.0.8, NC35.0.5 and on NC36 `ExAppInitStatusCheckJob` marks the deployment
  failed after `deploy_timeout` minutes (default 90), then the app management offers Remove; sooner, or on older
  versions, `occ app_api:app:unregister <appid>` removes it.
- **ExApp unhealthy / stuck initializing**: `ExAppInitStatusCheckJob` tracks init state. Check the ExApp
  container logs and confirm `nextcloud_url` (and HaRP's `NC_INSTANCE_URL`) is reachable from the ExApp side.
- **`HarpVersionCheck` warns**: the HaRP container is older than the minimum supported version; update the
  HaRP image (`:release`).
- **GPU ExApp not using the GPU**: register the daemon with `--compute_device cuda|rocm`.
- **DSP deprecation warnings** (NC34, NC35): move the ExApps to HaRP
  ([migration steps](#migrating-exapps-from-docker-socket-proxy-to-harp)).
- **Docker Socket Proxy "no longer supported"** (NC36) from occ, Test deploy, a setup check or the
  Nextcloud log: the daemon is DSP, which NC36 does not manage
  ([what still works](#docker-socket-proxy-on-nc36)); move its ExApps to HaRP.
- **ExApp on a DSP daemon fails to enable** (NC36; its status says it does not answer the heartbeat): its
  container is not running. `docker start nc_app_<appid>` and enable again, or move it to HaRP.
- **Changed an ExApp's code but the running container is unchanged**: rebuilds never apply automatically, and
  same-version updates are a no-op; the redeploy loops are in
  [exapp-ai-maintenance.md](../../exapp-maintenance/references/exapp-ai-maintenance.md).

## 11. Version notes (NC33 / 34 / 35 / 36)

In the app_api repository, `main` is the NC36 dev line; released majors are `stableXX` branches. There is no
runtime Nextcloud-version gating in the deploy/registration code, so these differences are which code shipped
in which major.

| Capability | NC33 | NC34 | NC35 | NC36 (dev) |
|---|---|---|---|---|
| HaRP daemon | yes | yes | yes | yes, the only Docker daemon |
| Legacy DSP (`docker-install`, no `--harp`) | yes, no deprecation warning | yes, deprecation warning | yes, deprecation warning | refused; existing ones stay, unmanaged |
| Kubernetes (`kubernetes-install`, `--k8s*`) | no | yes | yes | yes |
| `daemon:register` options | 9 (Docker/HaRP options, no `--k8s*`) | 16 (adds `--k8s*`) | 16 | 16 (`--haproxy_password` ignored) |
| AIO auto-daemon | `docker_aio` + `harp_aio` (neither deprecated) | `docker_aio` deprecated, `harp_aio` | `harp_aio` (`docker_aio` deprecated) | `harp_aio` only |
| Connection/HaRP setup checks | `DaemonCheck`, `HarpVersionCheck` | same | same | adds `DockerSocketProxyCheck` |
| ExApp-surfaced setup checks | no | no | yes | yes |
| AppAPI available during maintenance mode | no | no | yes (occ + HaRP control routes) | yes |

- The `--harp_*` flags are stable across NC33-36. The `--k8s_*` flags and `KubernetesActions` arrived in NC34.
- `harp_aio` auto-registration exists from NC33; NC34 deprecated `docker_aio`, and NC36 no longer registers it
  ([aio.md](aio.md)).
- NC34 and NC35 still register DSP daemons; their warning names NC35 as the removal release, but the removal
  is in NC36 ([Docker Socket Proxy on NC36](#docker-socket-proxy-on-nc36)).
- ExApp-surfaced setup checks (`ExAppsErrorSetupCheck`, `ExAppsWarningSetupCheck`) ship from NC35; NC33 and
  NC34 have only `DaemonCheck` and `HarpVersionCheck`.
- From NC35, maintenance mode keeps `occ app_api:*` and the HaRP control routes available while ExApp user
  traffic is rejected (see [Operating AppAPI](#7-operating-appapi)); NC33/34 do not load app_api during
  maintenance at all.

## 12. Related links

- **app_api** (AppAPI sources; for developing app_api itself, read `AGENTS.md` in that repository):
  https://github.com/nextcloud/app_api
- **nc_py_api** (build ExApps in Python): https://github.com/cloud-py-api/nc_py_api
- **nextcloud-docker-dev** (development environment): https://github.com/nextcloud/nextcloud-docker-dev
- **HaRP**: https://github.com/nextcloud/HaRP
- **Docker Socket Proxy** (deprecated on NC34 and NC35, removed in NC36):
  https://github.com/nextcloud/docker-socket-proxy
- **Admin docs**: https://docs.nextcloud.com/server/latest/admin_manual/exapps_management/
  ([AppAPI and External Apps](https://docs.nextcloud.com/server/latest/admin_manual/exapps_management/AppAPIAndExternalApps.html),
  [Deployment configurations](https://docs.nextcloud.com/server/latest/admin_manual/exapps_management/DeployConfigurations.html))
- **Developer docs**: https://docs.nextcloud.com/server/latest/developer_manual/exapp_development/
- **Known ExApps and examples**: [known-exapps.md](../../exapp-development/references/known-exapps.md)
