# IT-Tools 2024.10.22-3 for TOS 7

TOS 7 Docker application package (four files) for [IT-Tools](https://github.com/CorentinTh/it-tools).

Documentation revision: expanded the app-center descriptions with tool
categories and client-side operation details, rewrote the important notes, and
updated the publisher to `Lesmor`. The upstream image and features are
unchanged from `2024.10.22`.

## Assets

| Architecture | File | SHA-256 |
|---|---|---|
| x86_64 | `it-tools_x86_64.tar.gz` | `f48e6cf7cb7ffb4d5e7484b0731ce170c4a9ed1922297f58719593766a68a7e9` |
| aarch64 | `it-tools_aarch64.tar.gz` | `a89b83b5fc01666b3850e51607ebb4f7956aef21ecb4a9e740f42de01c003a80` |

## Details

- Upstream image: `corentinth/it-tools:2024.10.22-7ca5933` (`linux/amd64`, `linux/arm64`)
- `application_type`: `docker`; `compose_project`: `it-tools`; `depend`: `["DockerEngine"]`
- Web UI: host port `18086` → container `8080`
- Container user: `1000:1000` (non-root). The image's root entrypoint is bypassed;
  nginx starts directly with a generated configuration in `/tmp`.
- No persistent data: the tool collection runs entirely in the browser.

## Validation

- x86_64: TOS 7.1.0498-beta, App Center 1.1.0012. Direct `docker compose`
  validation with the package above: cold start and restart both healthy, web
  UI HTTP 200, nginx master/worker running as UID 1000.
- aarch64: build and static validation only; no ARM hardware was available.

## License

Upstream IT-Tools is licensed under **GPL-3.0**. Source:
<https://github.com/CorentinTh/it-tools>. This package distributes only the TOS
integration files and does not modify the upstream application.
