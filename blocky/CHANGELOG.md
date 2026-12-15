# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).

## [5.5.0]

### Added

- **Upstream status endpoint**: whether your upstream resolvers still answer is now readable at `http://[HOST]:4001/status.json`, so a Home Assistant `rest` sensor can show it and automations can react to it. The upstream resolution probe previously reported this only as log lines. The documentation has a ready-made sensor recipe next to the existing blocking-control one. The state reads `unknown` rather than `healthy` when Blocky itself isn't answering, and `disabled` in Custom Config Mode. The endpoint is read-only. If you don't want another listener on your network, set the new `4001/tcp` port to null in the add-on's Network settings (#334)

## [5.4.0] - 2026-11-27

### Added

- **Ignored Clients** for the query log (`query_log.ignore_clients`, new in Blocky 0.37.0): leave chosen clients out of the query log, by IP, CIDR range or client name (with `*` / `?` wildcards). Useful when a router's keep-alive queries flood the log. Their queries are still resolved, filtered and counted in metrics; only the logging stops (#396)

### Changed

- Blocky upgraded from v0.35.0 to v0.37.0
- **DNSSEC security fixes** (upstream fix in Blocky 0.37.0; six advisories affecting released versions, GHSA-rfc7-q64c-hj2f and related). These only matter when Blocky validates DNSSEC itself (`dnssec.validate: true`), which Standard Mode never turns on. If you use Custom Config Mode with `dnssec.validate: true`, update now.
- DNS-over-TLS upstreams now share one connection for many queries instead of opening a new TLS connection per query (upstream fix in Blocky 0.36.0), so they no longer time out under heavy load. This affects the default setup, whose upstreams include `tcp-tls:one.one.one.one` and `tcp-tls:dns.google`. A DoT server that closes connections after every few queries may now fail some queries in a burst.
- Blocklists parse more entries correctly (upstream fix in Blocky 0.36.0): a list starting with a UTF-8 byte order mark no longer loses its first entry, and internationalized domain names written in hosts format (`0.0.0.0 münchen.example.de`), with uppercase letters, or as wildcards now match the way DNS clients query them. This applies to the denylists shipped by default too.
- Database query logs (`query_log.type` `sqlite`, `mysql`, `postgresql`, `timescale`) no longer drop entries while the database is slow or briefly unreachable (upstream fix in Blocky 0.37.0). A database that can't be reached at startup is now retried in the background, instead of the log switching to the console until the next restart.
- **Blocky's Go profiler is now off** on port 4000. Blocky has always served it at `/debug/pprof/*` to anyone who can reach the port, and Blocky 0.36.0 made it possible to switch off. Nothing in Home Assistant uses it. Custom configs created from now on also start with it off. An existing custom `config.yml` is never rewritten: add `pprof:` with `enable: false` to it yourself, or set `enable: true` to turn the profiler back on (#398)

## [5.3.0] - 2026-10-11

### Added

- Upstream resolution probe: the add-on now warns in its log when the upstream resolvers stop answering, and says so again when they recover. Previously a total upstream outage looked like a healthy add-on and showed up only as clients timing out. It only reports — the add-on never restarts or stops itself over a failing upstream. Standard Mode only (#310)

### Changed

- Blocky upgraded from v0.34.0 to v0.35.0
- **Allowlist-only groups are now scoped to the whole client** (upstream fix in Blocky 0.35.0). Previously, assigning a client a group that holds only allowlists blocked *everything* else for that client — even when the same client was also assigned denylist groups. Now that exclusive "allow nothing else" behaviour only applies when *every* group assigned to the client is allowlist-only; a client with a mix of allowlist-only and denylist groups gets ordinary blocking (denylists apply, allowlists are exceptions). If you relied on the old behaviour to lock a device down to an allowlist, remove its denylist groups from **Client Group Assignments** so that all of its groups are allowlist-only.
- `conditional.fallback_upstream` works again (upstream fix in Blocky 0.35.0). It had silently had no effect since an earlier Blocky release; with it enabled, a rewritten query that finds no conditional answer is now sent upstream under its original name, as documented.

## [5.2.1] - 2026-08-02

### Added

- A **How configuration works** section at the top of the add-on documentation: how the options form maps onto Blocky's YAML, Standard Mode vs. Custom Config Mode, which options are genuinely required, and how to find a given Blocky option in the add-on (#304)

### Fixed

- **Outgoing IP Version** now appears at the top of the add-on configuration form instead of sitting unlabelled between the **Upstream DNS Servers** and **Bootstrap DNS** groups, where it read as part of neither (#299)
- Seven optional list options are no longer marked required in the configuration schema, so clearing them in the YAML editor is no longer refused with `Missing option '<key>' in <group>`: `filtering.query_types`, `dns64.prefixes`, `dns64.exclusion_set`, `rebinding_protection.allowed_domains`, `caching.exclude`, `client_lookup.single_name_order` and `query_log.fields`. Home Assistant still re-merges the defaults on the next page load, so a cleared key reappears there (#308)

## [5.2.0] - 2026-07-31

### Changed

- Blocky upgraded from v0.33.0 to v0.34.0
- Bootstrap DNS now tries the remaining resolved addresses when a connection attempt fails, instead of giving up after the first one (upstream fix in Blocky 0.34.0). No configuration change is needed; this affects every setup, since `bootstrap.dns` ships with defaults.
- A single `/` line in a downloaded blocklist no longer crashes Blocky (upstream fix in Blocky 0.34.0). This also covers the denylists shipped by default.

## [5.1.0] - 2026-07-04

### Added

- Outgoing connection IP version control: `connect_ip_version` (`dual`/`v4`/`v6`) restricts whether Blocky uses IPv4, IPv6, or both when connecting to upstream resolvers (#256)

### Changed

- Blocky upgraded from v0.32.1 to v0.33.0
- ECS `use_as_client` now applies before caching and client-name lookup (upstream fix in Blocky 0.33.0). No configuration change is needed; this only affects setups that have `ecs.use_as_client: true`.

## [5.0.0] - 2026-06-25

Bundles all changes since 4.1.1 (the previously documented 4.2.0 was never released; its contents ship here).

### Changed

- Blocky upgraded from v0.29.0 to v0.32.1

### Added

- DNS rebinding protection: `rebinding_protection.enable` and `rebinding_protection.allowed_domains` drop upstream answers that resolve public domains to private IP ranges (conflicts with Conditional DNS for local domains — allowlist them or keep it disabled)
- SQLite query log: `query_log.type: sqlite` writes to a single database file, defaulting to `/config/querylog.db` (no external database required)
- On-disk block-list download cache: `blocking.download_cache` persists downloaded lists under `/data/cache/lists` for faster restarts and resilience during source outages
- DNS-over-QUIC (DoQ) upstreams: `quic:` / `quic://` resolvers plus optional `upstreams.quic.max_idle_timeout` and `upstreams.quic.keep_alive_period` tuning
- Schedule-based blocking: `blocking.schedules` and `blocking.list_schedules` to activate allowlist or denylist groups only on selected weekdays or time windows
- HTTPS/DoH listener on internal port 443 (`https.enable`). Requires both `https.cert_file` and `https.key_file`; when either is missing the listener is skipped and a warning is logged rather than starting Blocky with no certificate
- DNS-over-HTTPS over HTTP/3 (DoH3) via `http3.enable` on internal port 443/udp
- Optional add-on ports `443/tcp` and `443/udp` (disabled by default in Home Assistant's port settings)

### Deprecated

- `upstreams.start_verify` is deprecated. Blocky folded the underlying `startVerifyUpstream` setting into the init strategy. The option is **still accepted** so existing configurations keep working unchanged, and `start_verify: true` is automatically mapped to `init_strategy: failOnError`. Switch to `init_strategy` at your convenience; `start_verify` will be removed in a future major release.

### Fixed

- The add-on now fails fast with a clear error when the rendered config has no default upstream group with a resolver — previously it would start and then silently fail to resolve DNS (Standard Mode only; custom configurations are left to Blocky's own validation)
- Enabling HTTPS/DoH (`https.enable`) or DoH3 (`http3.enable`) without a certificate no longer opens port 443 with no cert and crashes Blocky — the listener is now skipped and a warning is logged when TLS is requested but no `cert_file`/`key_file` is set (DNS resolution is unaffected)
- The query-log path guard now reads the effective `target:` straight from the rendered config instead of a separately-defined default, so it can no longer validate a different path than the one Blocky actually writes to
- `custom_dns.custom_ttl` is now emitted only when set — clearing the field previously produced an empty `customTTL` that Blocky rejects
- `client_lookup.single_name_order` now logs a warning when it is ignored (it only orders reverse-DNS lookups, so it has no effect unless a client-lookup upstream is configured)

### Added (Upstream Blocky)

- DNS rebinding protection
- SQLite query-log target
- Opt-in on-disk list download cache with HTTP conditional revalidation
- Per-client DNS rate limiting
- In-memory statistics subsystem with `/api/stats` REST endpoint
- Sharded result cache to remove the single-lock read ceiling
- DNS-over-QUIC upstream support (RFC 9250)
- Serve DoH over HTTP/3 (DoH3, RFC 9114)
- Schedule-based blocking for deny/allowlist groups
- DDR handling for the `resolver.arpa` zone (RFC 9462)
- Validation of allow/denylist references in `clientGroupsBlock`

### Fixed (Upstream Blocky)

- DNSSEC validation bypass & cache-scope pollution (GHSA-x845-2f78-7v36)
- DNSSEC: no longer caches transient Indeterminate results; only validates public-upstream answers
- Recursive RLock deadlock in blocking group resolution
- Browser CORS preflight handling for custom headers and Private Network Access
- `/api/query` response is no longer obfuscated when `log.privacy` is enabled
- DNS bootstrapping now uses IPs from DNS stamps
- RFC 4034 canonical DNS name ordering for NSEC coverage checks

## [4.1.1] - 2026-02-28

### Fixed

- Caching section now renders when only `cache_time_negative`, `prefetch_expires`, or `prefetch_threshold` is set by the user — previously these fields had non-empty defaults that were stripped from the gate condition, silently dropping user config
- Default values for `prefetch_expires` (was `2h`), `prefetch_threshold` (was `5`), and `cache_time_negative` (was `30m`) changed to empty/zero so Blocky's own defaults apply when the user hasn't configured them (no behavior change for existing installs)
- `block_type` now validates against allowed values: `zeroIp`, `nxDomain`, IPv4 address, or IPv6 address — previously accepted any arbitrary string

## [4.1.0] - 2026-02-28

### Changed

- Blocky upgraded from v0.28.2 to v0.29.0

### Added

- DNS64 support for IPv6/IPv4 address translation:
  - `dns64.enable`: Activate DNS64 AAAA record synthesis
  - `dns64.prefixes`: Custom IPv6 prefixes for synthesis (default: 64:ff9b::/96)
  - `dns64.exclusion_set`: IPv6 ranges excluded from synthesis

### Added (Upstream Blocky)

- RFC 7239 Forwarded header support for improved client IP parsing
- Enhanced X-Forwarded-For IP address extraction

### Fixed (Upstream Blocky)

- Incorrect rate data shown on Grafana dashboards
- TimescaleDB auto-migration issues

## [4.0.0] - 2026-02-22

### Removed

- Architecture support for `armv7` and `armhf` — Home Assistant base images are no longer published for these platforms

## [3.2.0] - 2026-02-22

### Added

- EDNS Client Subnet (ECS) support for improved CDN geolocation:
  - `ecs.use_as_client`: Send client subnet to upstream resolvers
  - `ecs.forward`: Forward ECS data from downstream clients
- `upstreams.start_verify` option to verify upstream DNS reachability on startup

### Changed

- Query logging privacy mode (`log.privacy`) now **enabled by default** — client IPs and domain names are anonymized unless explicitly disabled

### Fixed

- YAML injection via user-supplied values in template (all values now properly quoted)
- Directory traversal in `query_log.target` path (validated to stay under `/config/`)
- Generated config is now validated with `blocky validate` before persisting and before service startup
- Exit code 256 treated as abnormal exit to prevent restart loops on application errors
- Numeric config fields (`max_items_count`, `prefetch_threshold`, `connection_attempts`, etc.) now enforce min/max bounds
- Caching `min_time`/`max_time` defaults corrected from `0m` to empty string to respect Blocky's own defaults
- Database port `0` now accepted as "use default port" sentinel value
- Container image hardened with architecture-specific SHA256 checksums and restrictive file permissions

## [3.1.0] - 2025-12-31

### Changed

- Blocky upgraded from v0.27.0 to v0.28.2

### Added (Upstream Blocky)

- DNSSEC validation for cryptographic verification of DNS responses
- DNS Stamp upstream format support
- SOA records in NXDOMAIN responses (RFC 2308 compliance)
- NO_COLOR environment variable support
- MIPS architecture support

## [3.0.0] - 2025-11-04

### Added

- Complete query logging system with multiple backend options:
  - CSV file logging with daily rotation
  - CSV-per-client logging (separate file per client)
  - Console logging (to add-on logs)
  - MySQL/MariaDB database logging
  - PostgreSQL database logging
  - Timescale database logging
- Query logging configuration: retention days, selectable log fields, flush intervals
- Structured bootstrap DNS configuration with optional IP overrides for DoT/DoH
- Advanced caching controls:
  - `max_items_count`: Limit total cached entries
  - Prefetch tuning: expires window, threshold, max items
  - Domain exclusion patterns (regex)
- Enhanced default blocklists (disconnect.me, sysctl.org for ads/tracking/malware)
- Watchdog health check at `/api/blocking/status` endpoint
- Comprehensive documentation improvements (README, DOCS, translations)

### Changed

- Bootstrap DNS format now uses structured objects instead of simple strings
- Configuration template reorganized for better logical flow

### Removed

- Automatic v1.0.0 to v2.0.0 migration code (no longer needed)

### Breaking Changes

**Bootstrap DNS format change**:
- Old format: `bootstrap: {dns: ["1.1.1.1", "8.8.8.8"]}`
- New format: `bootstrap: {dns: [{upstream: "1.1.1.1"}, {upstream: "8.8.8.8"}]}`
- Users with custom bootstrap DNS configurations must update to structured object format

## [2.0.0] - 2025-11-04

### Added

- Nested configuration schema for better organization and alignment with Blocky upstream
- Upstream DNS groups with multiple resolution strategies (parallel_best, random, strict)
- Configurable upstream init strategy (blocking, failOnError, fast) and timeout
- Query filtering support (drop specific DNS query types like AAAA)
- FQDN-only mode to restrict resolution to fully qualified domain names
- Custom DNS with static hostname-to-IP mappings and domain rewriting
- Redis integration for distributed cache synchronization
- Allowlists (whitelist functionality) for blocking exceptions
- Enhanced logging controls (levels, timestamp, privacy mode)
- Prometheus endpoint controls (enable/disable, custom path)
- Configurable block type (zeroIp, nxDomain) and TTL
- Client lookup enhancements (name ordering, static mappings)
- Conditional DNS fallback behavior and rewriting support

### Changed

- Caching defaults changed to disabled (was enabled in v1.0.0)
  - **Migration**: v1.0.0 users' cache settings are automatically preserved
- Configuration option naming restructured to nested format

### Breaking Changes

**Automatic migration from v1.0.0**: The add-on automatically converts v1.0.0 configurations to v2.0.0 format during startup. No manual migration required.

Configuration changes (all automatically migrated):
- `upstream_dns` → `upstreams.groups` (nested structure)
- `bootstrap_dns` → `bootstrap.dns`
- `deny_lists` → `blocking.denylists` (nested under `blocking`)
- `deny_lists[].group` → `blocking.denylists[].name`
- `deny_lists[].entries` → `blocking.denylists[].sources`
- `client_groups_block` → `blocking.client_groups_block`
- `client_groups_block[].client` → `blocking.client_groups_block[].name`
- `client_groups_block[].groups` → `blocking.client_groups_block[].lists`
- `conditional_mapping` → `conditional.mapping`
- `client_lookup_upstream` → `client_lookup.upstream`

## [1.0.0] - 2025-11-02

### Added

- Custom configuration mode for direct Blocky YAML editing
- DNS caching enabled by default (5-30 minutes with prefetching)
- "tracking" deny list group in defaults
- Bootstrap DNS defaults (1.1.1.1, 8.8.8.8)
- Persistent configuration file at `/addon_configs/.../config.yml` in Home Assistant
- Health checks for monitoring
- Complete English translations with detailed descriptions

### Changed

- Blocky upgraded to v0.27.0
- Expanded documentation with installation and troubleshooting

### Removed

- AppArmor profile (now runs with standard security)
- i386 architecture support
- Prometheus UI configuration options (metrics always enabled, external port configurable)

### Fixed

- License metadata corrected to MIT (was Apache License 2.0)

### Breaking Changes

Configuration schema changed from camelCase to snake_case (manual migration required):
- `router` → `client_lookup_upstream`
- `defaultUpstreamResolvers` → `upstream_dns`
- `bootstrapDns` → `bootstrap_dns` (structure changed: simple IP array)
- `conditionalMapping` → `conditional_mapping` (structure changed: `ip` → `resolvers` array)
- `blackLists` → `deny_lists`
- `clientGroupsBlock` → `client_groups_block`
- All caching options renamed to snake_case

Additional breaking changes:
- Configuration file location: `/etc/blocky.yaml` → `/etc/blocky/config.yml`
- Container image path: `ghcr.io/robocopklaus/hassio-addon-blocky-{arch}` → `ghcr.io/robocopklaus/hassio-addon-blocky/{arch}`
- i386 architecture no longer supported

## 0.3.0 and earlier

See [git history](https://github.com/robocopklaus/hassio-addon-blocky/commits) for previous releases.

[5.4.0]: https://github.com/robocopklaus/hassio-addon-blocky/compare/v5.3.0...v5.4.0
[5.3.0]: https://github.com/robocopklaus/hassio-addon-blocky/compare/v5.2.1...v5.3.0
[5.2.1]: https://github.com/robocopklaus/hassio-addon-blocky/compare/v5.2.0...v5.2.1
[5.2.0]: https://github.com/robocopklaus/hassio-addon-blocky/compare/v5.1.0...v5.2.0
[5.1.0]: https://github.com/robocopklaus/hassio-addon-blocky/compare/v5.0.0...v5.1.0
[5.0.0]: https://github.com/robocopklaus/hassio-addon-blocky/compare/v4.1.1...v5.0.0
[4.1.1]: https://github.com/robocopklaus/hassio-addon-blocky/compare/v4.1.0...v4.1.1
[4.1.0]: https://github.com/robocopklaus/hassio-addon-blocky/compare/v4.0.0...v4.1.0
[4.0.0]: https://github.com/robocopklaus/hassio-addon-blocky/compare/v3.2.0...v4.0.0
[3.2.0]: https://github.com/robocopklaus/hassio-addon-blocky/compare/v3.1.0...v3.2.0
[3.1.0]: https://github.com/robocopklaus/hassio-addon-blocky/compare/v3.0.0...v3.1.0
[3.0.0]: https://github.com/robocopklaus/hassio-addon-blocky/compare/v2.0.0...v3.0.0
[2.0.0]: https://github.com/robocopklaus/hassio-addon-blocky/compare/v1.0.0...v2.0.0
[1.0.0]: https://github.com/robocopklaus/hassio-addon-blocky/releases/tag/v1.0.0
