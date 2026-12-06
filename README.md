# IT-Tools for TOS 7 · Docker application

TOS 7 Docker application package for [IT-Tools](https://github.com/CorentinTh/it-tools)
(package version `2024.10.22-1`). App Center installs it through DockerEngine and
runs the upstream `corentinth/it-tools:2024.10.22-7ca5933` image.

## Package

```text
it-tools_<arch>.tar.gz
├── config.ini
├── it-tools.lang
├── it-tools.svg
└── docker-compose.yml
```

- `application_type`: `docker`
- `compose_project`: `it-tools`
- `depend`: `["DockerEngine"]`
- Web UI: `x-app-meta.web` port `18086`, protocol `http`
- Web: host `18086` → container `8080`
- Data: none (the tool collection is client-side; nothing is persisted)
- Container user: `1000:1000` (non-root)

## Non-root implementation

The upstream image is an nginx image whose entrypoint starts nginx as root on
port 80. This package does not modify the image; the compose file overrides the
entrypoint and starts nginx directly as UID/GID `1000:1000`, with a generated
configuration in `/tmp` that listens on port `8080`, omits the `user` directive,
and writes logs to stdout/stderr. No host directories need to be writable.

## Requirements

- TOS 7.1, x86_64 (`amd64`) or aarch64 (`arm64`)
- DockerEngine installed and enabled in App Center
- Host port `18086` free

## Build

```bash
./build.sh x86_64
./build.sh aarch64
```

## Install

Docker applications are installed by App Center from the online package; the
local `/app/install/manual` path does not support Docker applications. For
local functional validation, extract the package and run `docker compose up -d`.

## Validation

- x86_64: validated on TOS 7.1.0498-beta / App Center 1.1.0012 at the lab NAS
  with the final package SHA-256; container healthy, web UI returns HTTP 200,
  process runs as UID 1000.
- aarch64: build and static validation only; no ARM hardware was available.

## Notes

- IT-Tools runs entirely in the browser; there is no account, login or data
  directory.
- Upstream source: <https://github.com/CorentinTh/it-tools>

## License

Upstream IT-Tools is licensed under **GPL-3.0**. The full license text is in
`LICENSE`; the corresponding source is
<https://github.com/CorentinTh/it-tools>. This repository distributes only the
TOS integration files (compose/config metadata) and does not modify the
upstream application.
