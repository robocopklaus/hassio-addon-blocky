# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Home Assistant Add-on wrapping [Blocky](https://github.com/0xERR0R/blocky), a DNS proxy and ad-blocker in Go. The add-on is a containerized integration layer: shell scripts + Tempio templates that translate Home Assistant config into Blocky's native YAML. No Go compilation — pre-built binaries are downloaded during Docker build.

Blocky version is pinned via `BLOCKY_VERSION` ARG in `blocky/Dockerfile`.

## Development Commands

```bash
# Build (from repo root)
docker build --build-arg BUILD_ARCH=amd64 -t blocky-addon blocky

# Lint (matches CI)
hadolint blocky/Dockerfile
pnpm lint:shell         # ShellCheck over every shell script (rootfs + scripts/), same list as CI

# Test (from repo root)
pnpm check              # all three checks: contracts + guards + render
                        # render runs bare on Linux, auto-dispatched to Docker on macOS
pnpm check:contracts    # static three-file parity (options/schema/translations/template)
pnpm check:guards       # runtime guard functions vs committed render goldens
pnpm check:render [fixture] # real tempio+blocky render vs goldens, optionally one fixture
                        # bare on Linux, auto-dispatched to Docker on macOS
pnpm check:release-notes # release tooling: preset/writer render real notes
                         # (not part of `pnpm check` — release tooling, not the pipeline)
pnpm check:changelog    # release tooling: tests for the changelog gate (ADR-0010)
                        # (not part of `pnpm check` — release tooling, not the pipeline)
scripts/bump-smoke.sh <old-tag> <new-tag>
                        # Bump smoke for a Blocky bump review: live API, CLI, default lists,
                        # chain failure old vs new (needs Docker + internet; manual only,
                        # never in CI or `pnpm check`) — see docs/agents/blocky-bump-review.md

# Release (semantic-release via pnpm)
pnpm release:dry-run    # preview what would be released
pnpm release            # create release (CI runs this via workflow_dispatch)

# Inside a running container — test template rendering
tempio -conf /data/options.json -template /usr/share/tempio/blocky.gtpl -out /etc/blocky/config.yml
blocky validate --config /etc/blocky/config.yml
curl http://localhost:4000/api/blocking/status
```

## Architecture

```
User configures in HA UI
        ↓
blocky/config.yaml          — schema, defaults, validation rules
blocky/translations/en.yaml — UI field descriptions
        ↓
blocky/rootfs/usr/share/tempio/blocky.gtpl  — Go/Tempio template: HA options → Blocky YAML
        ↓
blocky/rootfs/etc/cont-init.d/config.sh     — runs template (or copies custom config)
blocky/rootfs/etc/services.d/blocky/run     — starts Blocky with generated config
blocky/rootfs/etc/services.d/blocky/finish  — handles crashes, prevents restart loops
        ↓
Blocky binary (DNS on :53, HTTP API on :4000)
        ↓
blocky/rootfs/etc/services.d/upstream-probe/run — Probe: queries through /api/query,
                                                  logs upstream reachability, never enforces (ADR-0012),
                                                  writes the derived state to /run/blocky-status/status.json
blocky/rootfs/etc/services.d/status-endpoint/run — darkhttpd serves that one document read-only
                                                  on :4001, in both modes (ADR-0013, ADR-0014)
```

Format-coupled guard functions live in `blocky/rootfs/usr/lib/blocky/guards.sh`, the Probe's logic in `usr/lib/blocky/upstream_probe.sh`; both are pinned by `scripts/test-guards.sh`.

### Two Configuration Modes

1. **Standard Mode**: HA UI options (defined in `blocky/config.yaml`) are rendered through `blocky.gtpl` into Blocky YAML at `/etc/blocky/config.yml`.
2. **Custom Config Mode**: User places a complete Blocky YAML in this add-on's folder under Home Assistant's `/addon_configs/` area (mounted as `/config/config.yml` inside the container). Template rendering is bypassed entirely.

### Configuration Translation (the core complexity)

The Tempio template (`blocky/rootfs/usr/share/tempio/blocky.gtpl`) is the bridge between HA's structured config and Blocky's YAML. When modifying config options, you must update three files in lockstep:

1. `blocky/config.yaml` — add/modify the schema field
2. `blocky/rootfs/usr/share/tempio/blocky.gtpl` — add template logic to emit the corresponding Blocky YAML
3. `blocky/translations/en.yaml` — add UI description

The template handles groups (upstreams, blocklists, clients), strategy enums, conditionals for optional features, and type conversions (string-to-int, booleans, structured data).

### Runtime File Locations (inside container)

- `/etc/blocky/config.yml` — runtime config (Blocky reads this)
- `/config/config.yml` — persistent custom config
- `/data/options.json` — HA injects add-on options here at startup

### Dev Addon (`blocky-dev/`)

`blocky-dev/` is **CI-generated** — do not edit manually. The `Deploy Dev` workflow (`.github/workflows/deploy-dev.yml`) syncs `blocky/` into `blocky-dev/` on every push to main that touches `blocky/**`. It patches `config.yaml` to use a different slug (`blocky_dev`), name (`Blocky (Dev)`), version (`dev-<SHA>`), and removes the `image` field so HA builds locally from the Dockerfile. Ports are the same as stable (53, 4000) — only one addon can run at a time.

### Shell Script Conventions

- Shebang: `#!/usr/bin/with-contenv bashio`
- Use `bashio` library for logging (`bashio::log.info`) and config access
- Validate file existence, readability, and non-empty content before using

## CI/CD & Release Pipeline

- **Linting** (`.github/workflows/lint.yml`): Hadolint on `blocky/Dockerfile`, ShellCheck via `scripts/lint-shell.sh` (rootfs + `scripts/`) — runs on push/PR to main
- **Release** (`.github/workflows/release.yml`): manual trigger (`workflow_dispatch`) → semantic-release → multi-arch Docker build (amd64, aarch64) → push to GHCR
- **Versioning**: `scripts/update-addon-version.mjs` is called by semantic-release to stamp the version into `blocky/config.yaml`
- **Changelog gate**: `blocky/CHANGELOG.md` is hand-curated (ADR-0010). semantic-release runs `scripts/changelog-release.mjs verify` before tagging, which aborts unless the top section is an undated `## [<computed version>]` with entries and every older section is dated and has its `[X]:` compare link. Its `stamp` step then dates the heading and adds the heading's compare link. Write entries under the concrete next-version heading, leave it undated, and add no link for it.
- **Commits**: conventional commits (`feat:` → minor, `fix:` → patch, `feat(deps):` for Blocky updates, `fix(deps):` for Tempio)
- **Dev Deploy** (`.github/workflows/deploy-dev.yml`): push to main touching `blocky/**` → syncs `blocky-dev/` with patched config → commits back to main with `[skip ci]`
- **Renovate** (`renovate.json`): auto-updates Blocky, Tempio, base images, and semantic-release packages. Patches auto-merge; Blocky bumps require manual review — see `docs/agents/blocky-bump-review.md` for what that review is.

## Testing

Automated checks guard the translation pipeline — run all three with `pnpm check` (see Development Commands):

- **Config contract** (`scripts/check-config-contract.mjs`) — static three-file parity: every top-level option exists in the schema and translations and is referenced by the template, every schema field (`<section>.<field>`) has a translation entry and vice versa, enum defaults are valid, and the deprecation registry holds (ADR-0005).
- **Render harness** (`scripts/render-test/run.mjs`) — renders fixtures through the real pinned `tempio` + `blocky` and diffs against committed goldens, plus `blocky validate` per fixture (ADR-0003). Its binaries are Linux-only; off Linux `pnpm check` and `pnpm check:render` dispatch it into a throwaway Docker container (`scripts/render-test/render.mjs`).
- **Guard test** (`scripts/test-guards.sh`) — runs the runtime guard functions against those same goldens (ADR-0004), and the Probe module's functions against recorded API responses (ADR-0012).

Separately, the **release-notes smoke test** (`scripts/check-release-notes.mjs`, `pnpm check:release-notes`, CI job `Release Notes`) renders synthetic commits through the real release-notes-generator + conventionalcommits preset, catching a preset major that outpaces the bundled writer (#272, #274). It guards release tooling, so it stays outside the `pnpm check` aggregate (ADR-0008 scope). The same holds for `pnpm check:changelog`, the tests of the changelog gate semantic-release runs at release (ADR-0010), which runs in the same CI job.

`pnpm check` runs contracts + guards always and gates render on their success; it exits non-zero if render *cannot* run (e.g. Docker down off-Linux) so a green result never hides an unverified render. CI (`lint.yml`) runs the three as parallel jobs rather than the aggregate — see ADR-0008.

Beyond the automated checks, end-to-end verification is still manual: install in Home Assistant, configure, check logs, verify DNS resolution, and test the API at `http://[HOST]:4000/api/blocking/status`.

## External Documentation

Always consult upstream Blocky docs as the source of truth for config options:

- **Blocky Configuration Reference**: https://0xerr0r.github.io/blocky/latest/configuration/ (permitted for WebFetch)
- **Blocky Official Docs**: https://0xerr0r.github.io/blocky/
- **Home Assistant Add-on Development**: https://developers.home-assistant.io/docs/add-ons/

## Agent skills

### Issue tracker

Issues live in this repo's GitHub Issues, managed via the `gh` CLI. External PRs are not a triage surface. See `docs/agents/issue-tracker.md`.

### Triage labels

Five canonical triage roles, using the default label strings (`needs-triage`, `needs-info`, `ready-for-agent`, `ready-for-human`, `wontfix`). See `docs/agents/triage-labels.md`.

### Domain docs

Single-context: `GLOSSARY.md` + `docs/adr/` at the repo root. See `docs/agents/domain.md`.
