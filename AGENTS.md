# Repository Guidelines

## Project Structure & Module Organization
- `docker-compose.yml` runs the Metacubex Mihomo container with host networking and mounts `./config` to `/root/.config/mihomo`.
- `config/config.yaml` is the primary runtime configuration (ports, DNS, rules, proxies).
- `config/GeoSite.dat` and `config/geoip.metadb` are GeoSite/GeoIP databases used by rules.
- `config/cache.db` is a runtime cache and can be regenerated if removed.

## Build, Test, and Development Commands
- `docker compose up -d` starts the service in the background.
- `docker compose down` stops the service and removes the container.
- `docker compose restart mihomo` reloads after changing `config/config.yaml`.
- `docker compose logs -f mihomo` tails logs for startup and config errors.
- `docker compose pull` updates the image to the latest release.

## Coding Style & Naming Conventions
- Use 2-space indentation in YAML; keep top-level keys unindented.
- Keep comments close to the settings they explain; prefer explicit `true`/`false` values.
- When adding proxy or group names, choose short, unique identifiers (avoid `test`, `new`).

## Testing Guidelines
- No automated test suite is present in this repo.
- Validate changes by starting the container and checking logs (`docker compose logs -f mihomo`).
- Optional: run `docker compose config` to sanity-check the Compose file.

## Commit & Pull Request Guidelines
- No Git history is available here, so use a clear, imperative subject line (e.g., `config: update DNS servers`).
- PRs should explain the intent, list files touched, and call out config or secret changes.
- Include before/after snippets for non-trivial `config/config.yaml` edits.

## Security & Configuration Tips
- Update `secret` in `config/config.yaml` before exposing the controller.
- `external-controller` binds to `0.0.0.0`; only do this on trusted networks or behind a firewall.
- Enabling TUN mode may require `NET_ADMIN` (already set in `docker-compose.yml`) and host OS support.
