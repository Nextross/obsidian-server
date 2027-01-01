<!--
  README skeleton. Replace:
    - Nextross            → your GitHub user/org
    - obsidian-server  → final project name (banner: python3 tools/gen_banner.py docs "new-name")
    - obsidiand        → final binary name
    - every "TBD" / TODO once CI produces real numbers
-->

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/banner-dark.svg">
    <img alt="obsidian-server – distroless, rootless drop-in replacement for itzg/minecraft-server" src="docs/banner-light.svg" width="900">
  </picture>
</p>

<p align="center">
  <b>A hardened Minecraft server container image.</b><br>
  No shell. No package manager. No root. Same environment variables you already use.
</p>

<p align="center">
  <!--<a href="https://github.com/Nextross/obsidian-server/actions/workflows/ci.yml"><img alt="CI" src="https://github.com/Nextross/obsidian-server/actions/workflows/ci.yml/badge.svg"></a>-->
  <a href="https://github.com/Nextross/obsidian-server/releases"><img alt="Release" src="https://img.shields.io/github/v/release/Nextross/obsidian-server?sort=semver"></a>
  <a href="LICENSE"><img alt="License: Apache-2.0" src="https://img.shields.io/badge/license-Apache--2.0-blue"></a>
  <!-- TODO: generate from the Grype/Trivy job, e.g. a JSON endpoint for shields.io -->
  <img alt="CVEs" src="https://img.shields.io/badge/CVEs-TBD-lightgrey">
  <img alt="Signed with cosign" src="https://img.shields.io/badge/signed-cosign-6e40c9">
</p>

---

> [!WARNING]
> This project is in **early development.** Not all features of [`itzg/minecraft-server`](https://github.com/itzg/docker-minecraft-server) are supported yet –
> please see the [compatibility table](#compatibility-with-itzgminecraft-server) for more information.


## Why?

[`itzg/minecraft-server`](https://github.com/itzg/docker-minecraft-server) is the de-facto standard Minecraft server image.
Its default image is [based on Ubuntu](https://github.com/itzg/docker-minecraft-server/blob/master/docs/versions/java.md) and, to run its Bash-based setup scripts, includes a shell, a package manager and tools such as `curl`, `git` and `sudo`.
The container starts as root and then switches to an unprivileged user.

Convenient, but if a vulnerable server or plugin is exploited, an attacker lands in a container  with everything needed to download and run further code.

`obsidian-server` keeps the same user-facing configuration, but replaces the Bash entrypoint with a single static Go binary and ships nothing else but a Java runtime:

|                                        | `itzg/minecraft-server` (`latest`) | `obsidian-server` |
|----------------------------------------|:----------------------------------:|:-----------------:|
| Base                                   | Ubuntu 24.04                       | Wolfi, distroless |
| Packages in image                      | 317                                | TBD               |
| Shell / package manager                | ✅ / ✅                            | ❌ / ❌           |
| setuid/setgid binaries                 | 17                                 | 0                 |
| Starts as root by default              | ✅ (then switches to UID 1000)     | ❌                |
| `read_only` + `cap_drop: [ALL]`        | ⚠️ needs `user: "1000:1000"` and a tmpfs on `/tmp` | ✅ by default |
| Auto-pause without extra capabilities  | ❌ needs `NET_RAW` (knockd)        | ✅                |
| Compressed image size (java21)         | TBD                                | TBD               |
| Known CVEs (Grype, high+critical)      | TBD                                | TBD               |
| Signed image + SBOM                    | TBD                                | ✅                |

<sub><code>itzg/minecraft-server</code> values measured on <code>itzg/minecraft-server:latest</code> (2027-01-01) – see
<a href="docs/benchmarks.md">docs/benchmarks.md</a> (TODO). <code>obsidian-server</code> values are design targets
until they are verified by CI on every release.</sub>

## Migrating from itzg

For supported features, it's a one-line change:

```diff
 services:
   mc:
-    image: itzg/minecraft-server
+    image: ghcr.io/Nextross/obsidian-server
     environment:
       EULA: "TRUE"
       TYPE: PAPER
```

Existing `/data` volumes are reused as-is (UID/GID `1000`).
Unsure whether your setup is supported? Run:

```bash
docker run --rm --env-file .env ghcr.io/Nextross/obsidian-server obsidiand check
```

<!-- TODO: record with VHS (https://github.com/charmbracelet/vhs): tools/demo.tape → docs/demo.gif
<p align="center">
  <img alt="Demo: starting a Paper server, then failing to open a shell in the container" src="docs/demo.gif" width="800">
</p> -->

## Quick start

```yaml
# compose.yaml
services:
  mc:
    image: ghcr.io/Nextross/obsidian-server:java21
    ports:
      - "25565:25565"
    environment:
      EULA: "TRUE"
      TYPE: PAPER
      VERSION: "1.21.4"
      MEMORY: 4G
    volumes:
      - ./data:/data
    # Hardening – all of these are supported out of the box
    user: "1000:1000"
    read_only: true
    cap_drop: [ALL]
    security_opt: ["no-new-privileges:true"]
    tmpfs: ["/tmp:rw,exec,size=256m"]
    stop_grace_period: 90s
    healthcheck:
      test: ["CMD", "/usr/bin/obsidiand", "health"]
      start_period: 2m
```

```bash
mkdir -p data && sudo chown 1000:1000 data
docker compose up -d
```

## Features

- **Server types:** Vanilla, Paper, Purpur, Folia, Fabric, Forge, NeoForge, Quilt, … <!-- TODO: keep in sync with the matrix -->
- **Modpacks:** Modrinth (`.mrpack`), CurseForge <!-- TODO -->
- **Mods & plugins:** `MODRINTH_PROJECTS`, `MODS`, `PLUGINS`, Hangar, Spiget, `/mods` and `/plugins` sync
- **Configuration:** `server.properties` from env, ops/whitelist, MOTD placeholders, `${CFG_*}` config interpolation
- **Runtime:** graceful shutdown, RCON, console pipe, RCON hooks on (dis)connect, auto-stop
- **Supply chain:** checksum verification of every download, signed multi-arch images, SBOM

### Beyond itzg

- `obsidiand plan` – dry run: shows exactly what will be downloaded and how the server will be launched
- Strict validation – typos like `MODRINT_PROJECTS` are reported instead of silently ignored
- Offline restarts from cache, Prometheus metrics <!-- TODO -->

## Image tags

| Tag                  | Java | Architectures  |
|----------------------|------|----------------|
| `latest`, `java21`   | 21   | amd64, arm64   |
| `java25`             | 25   | amd64, arm64   |
| `java17`             | 17   | amd64, arm64   |
| `java8`              | 8    | amd64, arm64   |

Pin a digest for reproducible deployments: `ghcr.io/Nextross/obsidian-server:java21@sha256:…`

## Compatibility with itzg/minecraft-server

Environment variables keep their names and defaults. Status per area:

| Area                              | Status | Notes |
|-----------------------------------|:------:|-------|
| Core (`EULA`, `VERSION`, `MEMORY`, JVM options) | 🚧 | |
| `server.properties` mapping       | 🚧 | |
| Vanilla / Paper / Fabric          | 🚧 | |
| Forge / NeoForge / Quilt          | 📋 | |
| Modrinth modpacks / projects      | 📋 | |
| CurseForge                        | 📋 | API key required |
| Auto-pause                        | 📋 | TCP proxy instead of knockd – no `NET_RAW` needed |
| SSH / WebSocket console           | 📋 | |
| `UID` / `GID` variables           | ⚠️ | Use `user:` instead – the image never runs as root |
| `LOAD_ENV_FROM_FILE`              | ⚠️ | Parsed as plain dotenv, never executed |
| `USE_MODPACK_START_SCRIPT`        | ❌ | Requires a shell |
| Spigot `BUILD_FROM_SOURCE`        | ❌ | Use Paper or `SPIGOT_DOWNLOAD_URL` |

✅ supported · 🚧 in progress · 📋 planned · ⚠️ differs · ❌ not planned

Full list: [docs/compatibility.md](docs/compatibility.md) (TODO).

## Sending commands

```bash
docker exec mc rcon-cli say hello      # RCON
docker exec -it mc rcon-cli            # interactive RCON session
docker attach mc                       # console (needs tty + stdin_open; detach: Ctrl-p Ctrl-q)
```

There is intentionally no shell in the image. To debug, use
[`docker debug`](https://docs.docker.com/reference/cli/docker/debug/) or
`kubectl debug --image=busybox --target=mc …`.

## Podman

Works rootless. For bind mounts, let Podman fix ownership (and SELinux labels):

```bash
podman run -d --name mc -p 25565:25565 \
  -e EULA=TRUE -e TYPE=PAPER \
  -v ./data:/data:Z,U \
  --read-only --cap-drop=all --security-opt no-new-privileges \
  ghcr.io/Nextross/obsidian-server:java21
```

A [Quadlet example](examples/podman/minecraft.container) is included. <!-- TODO -->

## Kubernetes

Runs under the Pod Security Standard **restricted** without exceptions:

```yaml
securityContext:
  runAsNonRoot: true
  runAsUser: 1000
  fsGroup: 1000
  seccompProfile: { type: RuntimeDefault }
containers:
  - name: mc
    image: ghcr.io/Nextross/obsidian-server:java21
    securityContext:
      allowPrivilegeEscalation: false
      readOnlyRootFilesystem: true
      capabilities: { drop: [ALL] }
```

## How it works

```mermaid
flowchart LR
  env["ENV / config"] --> d
  subgraph C["container · distroless · nonroot · read-only"]
    d["obsidiand<br/>(Go, PID 1)"] -->|"setup: download, configure"| data[("/data")]
    d -->|"spawn + supervise"| java["Java<br/>Minecraft server"]
  end
  d -. "health · RCON · console" .- you(("you"))
```

The image contains a Java runtime (built with [apko](https://github.com/chainguard-dev/apko) from
[Wolfi](https://github.com/wolfi-dev) packages), CA certificates, timezone data and `obsidiand` – nothing else.

## Verifying the image

```bash
cosign verify ghcr.io/Nextross/obsidian-server:java21 \
  --certificate-identity-regexp 'https://github.com/Nextross/obsidian-server/' \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com
```

SBOMs are attached to every image as attestations. <!-- TODO: command to download -->

## Contributing

Contributions are welcome! Please read [CONTRIBUTING.md](CONTRIBUTING.md) (TODO).
Commits must be signed off ([DCO](https://developercertificate.org/)): `git commit -s`.

## Acknowledgements

This project is heavily inspired by – and aims to stay compatible with –
[itzg/docker-minecraft-server](https://github.com/itzg/docker-minecraft-server) by Geoff Bourne
and its contributors. Parts of the test suite and property mappings are derived from it
under the Apache License 2.0; see [NOTICE](NOTICE).

The banner uses the [Monocraft](https://github.com/IdreesInc/Monocraft) font by Idrees Hassan
(SIL Open Font License 1.1).

## License

[Apache License 2.0](LICENSE). Container images additionally contain third-party software
under their own licenses (e.g. OpenJDK, GPLv2 with Classpath Exception) – see the attached SBOM.

---

<sub>Not an official Minecraft product. Not approved by or associated with Mojang or Microsoft.
Not affiliated with the itzg project. The Minecraft server software is downloaded at runtime
from its official sources; by setting <code>EULA=TRUE</code> you accept the
<a href="https://www.minecraft.net/eula">Minecraft EULA</a>.</sub>
