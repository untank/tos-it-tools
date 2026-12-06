# IT-Tools 2024.10.22-2 for TOS 7

TOS 7 Docker application package (four files) for [IT-Tools](https://github.com/CorentinTh/it-tools).

This revision updates the package publisher metadata to `Lesmor`.

## Assets

| Architecture | File | SHA-256 |
|---|---|---|
| x86_64 | `it-tools_x86_64.tar.gz` | `9a000e9de373c08e8a5a6f6ccb2c046bf23aa7e0755757f3c518f721fc123721` |
| aarch64 | `it-tools_aarch64.tar.gz` | `7b2d33806dbbff932c2a488554ec6d02120e1ad95741a0d4b23dc6abd126184c` |

## Details

- Upstream image: `corentinth/it-tools:2024.10.22-7ca5933` (`linux/amd64`, `linux/arm64`)
- `application_type`: `docker`; `compose_project`: `it-tools`; `depend`: `["DockerEngine"]`
- Web UI: host port `18086` → container `8080`
- Container user: `1000:1000` (non-root). The image's root entrypoint is bypassed;
  nginx starts directly with a generated configuration in `/tmp`.
- No persistent data: the tool collection runs entirely in the browser.

## Validation

- x86_64: TOS 7.1.0498-beta, App Center 1.1.0012. Direct `docker compose`
  validation with the package above: cold start healthy, web UI HTTP 200,
  nginx master/worker running as UID 1000, restart healthy.
- aarch64: build and static validation only; no ARM hardware was available.

## License

Upstream IT-Tools is licensed under **GPL-3.0**. Source:
<https://github.com/CorentinTh/it-tools>. This package distributes only the TOS
integration files and does not modify the upstream application.
