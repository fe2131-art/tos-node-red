# Node-RED for TOS 7 (TerraMaster App Center package)

A TOS 7 **Docker application package** for [Node-RED](https://nodered.org/) —
a low-code programming tool for wiring together hardware devices, APIs and online services — for TerraMaster NAS devices running TOS 7.0+.

Node-RED is a low-code programming tool for wiring together hardware devices, APIs and online services. Build automations in a browser-based flow editor — drag nodes onto a canvas, wire them together and deploy — all flows stay in the app's data folder on your NAS. Packaged from the official Node-RED Docker image (Apache-2.0 license). No authentication is set up by default: set an admin password in settings.js, or keep the app on a trusted network.

## Package contents

The submitted package (`node-red-fe2131art.tar.gz`, attached to this repository's
Releases) follows the TOS 7 Application Development Guide, Chapter 9
(Docker Development) and contains exactly four files:

| File | Description |
|---|---|
| `config.ini` | Application metadata (JSON) |
| `node-red-fe2131art.lang` | Multilingual listing text (26 languages) |
| `node-red-fe2131art.svg` | Application icon (original artwork, drawn for this package) |
| `docker-compose.yml` | Container orchestration (Compose Spec 3.8) |

The package runs the **official upstream Docker image**
`nodered/node-red:5.0.10` (multi-architecture: `linux/amd64` +
`linux/arm64`), pinned to a fixed version tag. It runs as the image's own `node-red` user (uid 1000), matching the package's `user: "1000:1000"`, uses no privileged mode and no host networking, and stores all
data under the TOS application data root (`DockerAppData/node-red-fe2131art/`):

- `data/` — flows, credentials, settings and installed nodes (`/data`)

Web UI port: **18095** (host) → 1880 (container). A health check reuses the image's own `node /healthcheck.js` probe.

Separate packages are provided per architecture (the only difference is the
`platform` field in `config.ini`, as required by the TOS Developer Platform):

- `node-red_x86_64.tar.gz` — for x86_64 TNAS models
- `node-red_aarch64.tar.gz` — for ARM64 TNAS models (requires the TOS
  built-in Docker Manager / DockerEngine app)

Both packages pass the official `TOSAppSelfTestingTool` v1.0.3-beta
specification check (`-c`) with "check passed" (29/29 rules, 0 warnings).

## Security note

This package ships with no authentication by default (the upstream default): set an admin password in `settings.js`, or keep the app on a trusted network.

## First run

1. Install **DockerEngine** from the TOS App Center (required dependency).
2. Install this app from the App Center and open it.
3. Open the flow editor and deploy your first flow — flows are saved into the app's data folder.

## Building the package

```bash
python3 build_packages.py --app node-red --publisher "<your registered developer name>"
```

This regenerates `dist/node-red/<platform>/node-red-fe2131art.tar.gz`
(plus `.sha256`) from the sources in `src/`. The publisher string must
match the developer name registered on the
[TOS Developer Platform](https://developer.terra-master.com).

## Support

Questions and issues about **this package** (not the upstream project):
please open an issue in this repository.

Upstream project: https://nodered.org/docs/

## License & attribution

Node-RED is developed by OpenJS Foundation and contributors and is licensed
under the **Apache License 2.0**. The full upstream license text is included in
this repository as `upstream-LICENSE.txt`; the upstream source code is
available at https://nodered.org/docs/.

This repository contains only the TOS packaging files (metadata, listing
text, icon, compose configuration and the build script), provided under
the MIT License as well. "Node-RED" is the name of the upstream
open-source project; this package is a community packaging of it for
TerraMaster TOS and is not an official Node-RED project release.
