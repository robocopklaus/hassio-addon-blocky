# Blocky Home Assistant Add-on

A containerized integration layer that translates Home Assistant add-on options into Blocky's native YAML. The domain language here is about *that translation* — modes, rendering, and how invalid input is handled — not about DNS resolution itself (that's Blocky's domain, see the upstream Blocky docs). The add-on's output is artifacts others read: it exposes, and never pushes — it holds no outward connection and owns no state in another system's registry (ADR-0013).

## Language

### Configuration modes

**Standard Mode**:
The default, curated HA-facing configuration surface: HA UI options are rendered through the Tempio template into the runtime config on every restart. It intentionally exposes only Blocky options that are understandable and broadly useful in Home Assistant; specialist Blocky settings belong in Custom Config Mode.
_Avoid_: default mode, UI mode, full Blocky coverage

**Custom Config Mode**:
The operator supplies a complete Blocky YAML; template rendering is bypassed entirely and UI options are ignored. Generated once on first run, then preserved.
_Avoid_: manual mode, advanced mode, expert mode

### Translation pipeline

**Rendered config**:
The generated `/etc/blocky/config.yml` — the single source of truth and the actual contract with the Blocky binary. Guards validate *this*, never a re-derivation of the options.
_Avoid_: output config, generated YAML (when precision matters)

**Guard**:
A check in a `cont-init.d` script that inspects the rendered config (or prepares its on-disk dependencies) before Blocky starts, and either aborts or degrades on a problem. Distinct from the template's own conditional gating. A guard that *text-parses* the rendered config (e.g. the upstreams core guard, the query-log path guard) is **format-coupled** and runs in Standard Mode only — never against a hand-written custom config (see ADR-0004). Format-coupled detection lives in `usr/lib/blocky/guards.sh` as pure functions, single-sourced between the runtime guard and its test.
_Avoid_: validator, check

### Testing the translation (see ADR-0003)

**Render harness**:
`scripts/render-test/run.mjs` — runs the real pinned `tempio` + `blocky` binaries to render fixtures and assert the result. Crosses the same seam the add-on does at runtime (`options.json` → Rendered config → `blocky validate`). Additive to the contract checker, which guards three-file parity but never renders.
_Avoid_: test script, renderer

**Fixture**:
A test case under `scripts/render-test/fixtures/<name>/`: a tiny `override.json` deep-merged onto the defaults read live from `config.yaml`, optionally an `expect-invalid` marker. Mirrors how Home Assistant composes options (defaults + user overrides).
_Avoid_: test case, sample, scenario

**Golden**:
The committed `expected.yml` snapshot of a fixture's Rendered config. The byte-for-byte contract; regenerated only via `--update`, never by CI.
_Avoid_: snapshot, expected output, baseline

**Bump smoke**:
A manual, networked run of the old and new Blocky releases against what the **Render harness** cannot see: the consumed API, the CLI and the live default **Denylists**. It is evidence for a bump review's changelog scan, not its gate of record.
_Avoid_: smoke test, live test, e2e test, integration test

### Config migration

**Passive migration**:
The only migration lever this add-on has. Home Assistant does not auto-migrate add-on options: on a schema change it keeps persisted values for keys still in the schema and silently drops the rest. So an old config is "migrated" not by rewriting the user's stored `options.json` (HA owns that file and would clobber any rewrite) but by the schema **retaining** the deprecated key and the template **translating** its old shape into the new Rendered config on every render. The `start_verify` → `init_strategy` mapping is the reference example.
_Avoid_: config upgrade, options rewrite

**Deprecated key**:
An add-on option kept in the schema past its replacement purely so HA does not strip a user's persisted value, and translated by the template into its current equivalent. Removing it from the schema is a breaking change that silently deletes that setting for existing users.
_Avoid_: legacy option, old key

**Default pinning**:
The freezing of an option's default into an operator's own stored configuration at their first save, after which the shipped default no longer reaches them. The reason a changed default is not a way to ship a behaviour change to existing installs.
_Avoid_: sticky default, cached default

**Value owner** (see ADR-0011):
Who decides an option's effective value once the operator leaves it alone — the **operator** (the shipped value is theirs from the first save onward and final), **Blocky** (the option ships empty and the key is left out, so upstream decides), or the **add-on** (the option ships empty and we supply the value, so we can still change it). Chosen when the option is introduced; not revisable afterwards.
_Avoid_: default strategy, sentinel

### Failure policy (see ADR-0002)

**Core feature**:
A feature without which Blocky cannot resolve DNS at all (e.g. `upstreams`, `bootstrap`). A broken core feature is fail-fast: the add-on logs a clear error and aborts.
_Avoid_: required feature, essential feature

**Side feature**:
A feature DNS resolution survives without (e.g. `https`/DoH, `prometheus`, `redis`, `query_log`, `blocking`). A broken side feature degrades: the template omits it so the rendered YAML stays valid, and a guard warns.
_Avoid_: optional feature, secondary feature

**Probe** (see ADR-0012):
The running check that the configured upstreams still *answer* — a periodic query through Blocky's `/api/query`, reported in the log and, as a derived state, on the **Status endpoint**. Distinct from a Guard in both layer and authority: a guard reads the rendered config before start and may abort, a probe observes the live system afterwards and may only report. Reachability is observed, never enforced. What the probe has told the log — its *level* — freezes when a probe is inconclusive, because the log is read next to Blocky's own errors; that level is therefore not a Runtime fact and must never be published as one.
_Avoid_: health check, upstream guard, monitor

### Runtime surface (see ADR-0013)

**Runtime fact**:
A fact about the add-on's own running state that no rendered config can express — whether the configured upstreams still answer. The add-on's obligation is to make it *readable* and ends there; consuming it — as a Home Assistant entity, an automation trigger, an alert — belongs to whoever reads it. A Runtime fact is published as a derived state, never as a mirror of an internal variable: a reader that cannot see the add-on log must not be told `healthy` when the truth is *unknown*.
_Avoid_: metric, telemetry, sensor, status

**Status endpoint**:
The add-on's read-only HTTP listener (container port `4001`) that serves the Runtime fact as one JSON document, `status.json`, which the probe rewrites atomically every cycle. Runs in both configuration modes and answers `disabled` in Custom Config Mode. Its field names, `state` vocabulary (`healthy` / `failing` / `unknown` / `disabled`) and integer `version` are a compatibility surface (ADR-0013, ADR-0014).
_Avoid_: health endpoint, status API, sensor endpoint

### Distribution

**Add-on repository**:
The Git repository operators add to Home Assistant's add-on store by URL (`repository.yaml`) — the only channel through which this add-on reaches an installation. There is no central catalog for third-party add-ons to be listed in.
_Avoid_: marketplace listing, store entry

**Marketplace**:
Home Assistant's built-in catalog for community integrations, dashboard cards, themes and templates. It never carries an add-on, so this add-on is not in it; Blocky appears there only as the **Blocky integration**.
_Avoid_: add-on store, app store, HACS (when meaning the built-in catalog)

**Blocky integration**:
The Home Assistant integration, in its own repository with its own releases, that turns a Blocky instance into entities. A consumer of what the add-on exposes, never part of the add-on: it speaks to any Blocky instance, and reads the add-on's **Runtime fact** only where the add-on serves it.
_Avoid_: companion integration, HACS integration, add-on integration

### Blocking vocabulary

**Denylist** / **Allowlist**:
Named groups of block/exception sources. The add-on standardizes on these terms throughout schema, UI, and template.
_Avoid_: blacklist, whitelist, blocklist

**Allowlist-only group**:
A client group that holds allowlists but no denylist. It turns its allowlists from exceptions into the only domains a client may resolve — but only when every group assigned to that client is allowlist-only. A client mixing it with denylist groups gets ordinary blocking, with the allowlists acting as exceptions.
_Avoid_: whitelist mode, allow-only client
