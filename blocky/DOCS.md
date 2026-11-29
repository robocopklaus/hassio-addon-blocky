# Blocky Add-on Documentation

This document provides detailed configuration reference and advanced usage examples for the Blocky Home Assistant Add-on. For installation instructions and basic usage, see [README.md](README.md).

## How configuration works

**You are not editing a Blocky configuration file.** The add-on options — whether you set them in the form or in Home Assistant's YAML editor — are a Home Assistant options object. On every start, the add-on renders them into Blocky's native YAML at `/etc/blocky/config.yml`, and that generated file is the only thing Blocky ever reads:

```text
add-on options                        rendered Blocky config
------------------------------------  ------------------------------------
upstreams:                            upstreams:
  groups:                               groups:
    - name: default                       "default":
      resolvers:                            - "tcp-tls:one.one.one.one"
        - tcp-tls:one.one.one.one       init:
  init_strategy: blocking                 strategy: "blocking"
```

The shape differs for two reasons. Standard Mode is a **curated** surface: it exposes the Blocky options that are understandable and broadly useful in Home Assistant, not a 1:1 mirror of Blocky's configuration format (see [ADR-0006](https://github.com/robocopklaus/hassio-addon-blocky/blob/main/docs/adr/0006-standard-mode-is-curated.md)). And Home Assistant's add-on schema is a fixed, typed key/value structure, which cannot express everything Blocky's free-form YAML can. One consequence worth knowing: **YAML anchors do not survive** in the add-on options. Home Assistant stores the parsed object, not the text you typed, so anchors expand into duplicated literals the next time the editor renders. In Custom Config Mode you write real YAML that Blocky parses directly, and anchors behave normally there.

### Standard Mode vs. Custom Config Mode

|                          | Standard Mode                              | Custom Config Mode                                 |
| ------------------------ | ------------------------------------------ | -------------------------------------------------- |
| Where you edit           | The add-on's Configuration tab             | `config.yml` in this add-on's `/addon_configs/` folder |
| Blocky coverage          | The curated subset documented below        | Everything Blocky supports                          |
| What happens to UI values | Rendered into the Blocky config on each start | Ignored entirely; rendering is bypassed          |
| Who it's for             | Most installations                         | Regex rules, per-client policies, anything uncurated |

See [Custom Config Mode](#custom-config-mode) for how to enable and use it.

### What's actually required

**"Required" means the key must be present — not that you must fill it in.** An empty string, an empty list, or a zero all satisfy Home Assistant's check, so a required field you have never touched is not doing anything. What is genuinely enforced is the required keys *inside* a list entry — a denylist's `name`, a bootstrap DNS `upstream`, a Custom DNS `hostname` — because those are map keys in Blocky's own YAML. At the top level, nothing must be set.

**Deleting settings you don't use won't shrink your configuration.** Home Assistant merges this add-on's defaults back underneath your saved options every time it reads them, so a deleted key reappears — and for whole groups and lists of entries it is refused outright with `Missing option '<key>' in <group>`, because Home Assistant's schema language has no way to mark a group optional. Leave the defaults alone. If the size of the configuration is what bothers you, that is what Custom Config Mode is for.

### Finding a Blocky option in the add-on

Search the [Configuration Reference](#configuration-reference) below for the Blocky option's name — most map onto a UI field with a recognisable label. If it is not there, it was not curated into Standard Mode, and Custom Config Mode is where it belongs; [ADR-0006](https://github.com/robocopklaus/hassio-addon-blocky/blob/main/docs/adr/0006-standard-mode-is-curated.md) describes the criteria used to decide. Upstream option semantics are documented in the [Blocky configuration reference](https://0xerr0r.github.io/blocky/latest/configuration/).

## Configuration Reference

### Upstream DNS Servers

Configure external DNS resolvers that Blocky queries after checking blocks and cache.

- **Groups**: Organize resolvers into named groups (e.g., `default`, `cloudflare`, `google`)
- **Resolvers**: DNS server addresses in various formats:
  - Standard DNS: `1.1.1.1` or `tcp+udp:8.8.8.8:53`
  - DNS-over-TLS: `tcp-tls:one.one.one.one`
  - DNS-over-HTTPS: `https://cloudflare-dns.com/dns-query`
  - DNS-over-QUIC: `quic:dns.adguard.com` or `quic://dns.adguard.com`
  - DNS stamps: `sdns://...`
- **Strategy**: Query distribution method
  - `parallel_best` (default): Queries 2 random resolvers, returns fastest
  - `random`: Queries single random resolver (better privacy)
  - `strict`: Queries resolvers sequentially in order
- **Timeout**: Max wait time for upstream response (default: `2s`)
- **Init Strategy**:
  - `blocking` (default): startup waits for upstream initialization
  - `failOnError`: verifies upstreams on start and refuses to start if none are reachable (use this instead of the deprecated `start_verify`)
  - `fast`: startup continues while upstream checks run in background
- **Verify Upstreams on Start** (`start_verify`): **deprecated** — kept for backward compatibility. When enabled it is mapped to `init_strategy: failOnError`. Prefer setting Init Strategy directly.
- **QUIC Settings**: optional DoQ idle timeout and keep-alive tuning for `quic:` upstreams.

A `default` group with at least one resolver is required. If you clear it, the add-on aborts at startup with a clear error instead of running unable to resolve DNS.

If your WAN link is unreliable, consider `init_strategy: fast` to avoid startup stalls, or `init_strategy: failOnError` when you want startup to fail unless an upstream is reachable.

> **Migration note:** Blocky folded "verify upstreams on start" into the init strategy, so the separate `start_verify` option is **deprecated**. It is still accepted — existing configurations keep working unchanged, and `start_verify: true` is automatically mapped to `init_strategy: failOnError`. No action is required; switch to `init_strategy` at your convenience. `start_verify` will be removed in a future major release.

### Outgoing IP Version

Controls which IP protocol Blocky uses for outgoing network connections, including upstream DNS resolvers and downloaded blocklists.

- `dual` (default): allow both IPv4 and IPv6
- `v4`: force IPv4 outgoing connections
- `v6`: force IPv6 outgoing connections

This does not filter client DNS query types or suppress AAAA answers. To block specific DNS record types, use Filtering.

### Bootstrap DNS

Required when upstream DNS uses hostnames (e.g., `tcp-tls:dns.google`). Bootstrap resolvers are simple IP-based DNS servers that resolve those hostnames, breaking the circular dependency.

**Example:**
```yaml
bootstrap:
  dns:
    - upstream: 1.1.1.1
    - upstream: 8.8.8.8
```

### Blocking & Allowlists

Configure domain blocking with denylists and exceptions.

- **Denylists**: Named groups of blocklist sources (URLs or local files)
- **Allowlists**: Domains to unblock (whitelist exceptions)
- **Client Groups**: Assign which lists apply to which clients
- **Block Type**:
  - `zeroIp` (default): Returns 0.0.0.0 (IPv4) or :: (IPv6)
  - `nxDomain`: Returns NXDOMAIN (domain doesn't exist)
- **Block TTL**: How long clients cache blocked responses (default: `6h`)
- **Download Cache**: Persist downloaded lists to disk (`/data/cache/lists`) so they survive restarts; uses HTTP conditional requests to skip unchanged lists and keeps serving the last good copy during source outages (default: off)
- **Schedules**: Activate allowlist or denylist groups only on selected weekdays or time windows.

For schedules, set `start` and `end` together in `HH:MM` format, or leave both empty for an all-day schedule on the selected weekdays.

**Default lists include StevenBlack hosts, Disconnect.me ads & tracking.**

For local list files, enter `/config/...` paths in the add-on options or custom Blocky YAML. To create or edit those files in Home Assistant, open this add-on's folder under `/addon_configs/...`.

**Schedule example:**
```yaml
blocking:
  denylists:
    - name: social
      sources:
        - /config/lists/social.txt
  client_groups_block:
    - name: default
      lists:
        - social
  schedules:
    - name: workhours
      weekdays:
        - mon
        - tue
        - wed
        - thu
        - fri
      start: "08:00"
      end: "18:00"
  list_schedules:
    - list_name: social
      schedules:
        - workhours
```

### Custom DNS

Define local hostname-to-IP mappings without forwarding to upstream DNS. Blocky acts as authoritative DNS server for these entries.

**Features:**
- Static IP assignments for local devices
- Automatic reverse DNS (PTR records)
- Subdomain resolution (any.prefix.hostname resolves to hostname's IP)
- CNAME support (specify hostname instead of IP)

**Example:**
```yaml
custom_dns:
  mapping:
    - hostname: nas.lan
      ips: 192.168.1.100
    - hostname: printer.lan
      ips: 192.168.1.101
  custom_ttl: 1h
```

### Conditional DNS

Route specific domains to designated DNS servers (split-DNS). Unlike Custom DNS which provides direct answers, Conditional DNS forwards queries to another resolver.

**Use cases:**
- Router DHCP hostnames (e.g., `*.fritz.box` → router DNS)
- Corporate VPN domains (e.g., `*.company.internal` → VPN DNS)
- Reverse DNS lookups (e.g., `192.168.1.in-addr.arpa` → router)

**Special domain `.` matches all unqualified hostnames** (single-word names like `nas` or `printer`).

**Example:**
```yaml
conditional:
  mapping:
    - domain: fritz.box
      resolvers:
        - 192.168.178.1
    - domain: "."
      resolvers:
        - 192.168.1.1
```

### EDNS Client Subnet (ECS)

Optional ECS forwarding controls for upstream DNS requests.

- **use_as_client**: sends client subnet information to upstreams when available
- **forward**: forwards ECS received from downstream clients

ECS can improve CDN localization but may reduce privacy by sharing network location hints.

### DNS Rebinding Protection

Drop upstream answers that resolve public domains to private IP ranges (RFC 1918, link-local, loopback), returning an empty `NOERROR` response instead.

- **enable**: turn protection on (default: off)
- **allowed_domains**: domains exempt from inspection (subdomains included)

**WARNING:** this inspects answers from *upstream* resolvers, so it conflicts with Conditional DNS setups that legitimately return private IPs (e.g. forwarding `fritz.box` or your local domain to your router). If you use Conditional DNS for local devices, keep this disabled or add those domains to `allowed_domains`. Custom DNS mappings are answered locally and are unaffected.

### Caching

DNS response caching reduces upstream queries and improves performance.

- **Min/Max Time**: Override upstream TTL values (leave empty to respect upstream)
- **Prefetching**: Automatically refresh popular domains before TTL expires
- **Prefetch Threshold**: Minimum queries (within tracking window) to enable prefetch (default: 5)
- **Max Items**: Limit total cached entries (0 = unlimited)
- **Negative Cache Time**: Cache NXDOMAIN responses (default: `30m`, set `-1` to disable)
- **Exclude**: Regex patterns to exclude from cache (e.g., `/.*\.lan$/` for local domains)

### Query Logging

Record DNS queries to various backends. **WARNING:** Logs contain sensitive network activity.

**Log Types:**
- `""` (default): Disabled
- `csv`: Daily rotating CSV files
- `csv-client`: Separate CSV per client
- `console`: Output to add-on logs
- `sqlite`: Local SQLite database file (no external server required)
- `mysql`, `postgresql`, `timescale`: External databases

**Configuration:**
- **Target**: Directory for CSV files (default `/config/query_logs`) for `csv`/`csv-client`; for `sqlite`, a database file path (default `/config/querylog.db`)
- **Database**: Host, port, username, password, database name
- **Fields**: Limit logged data (clientIP, clientName, responseReason, responseAnswer, question, duration)
- **Retention**: Auto-delete logs older than X days (0 = keep forever)
- **Flush Interval**: Batch write frequency (default: `30s`)

Path note: when entering a file path in add-on options or custom Blocky YAML, use the container path `/config/...`. To create, view, or edit those files in Home Assistant, open this add-on's folder under `/addon_configs/...`; the exact folder name includes the repository identifier and add-on slug assigned by Home Assistant.

For `mysql`, `postgresql`, and `timescale` types, Blocky constructs the target connection string from `db_*` fields; `target` is not used directly.

### Redis Integration

Synchronize cache and blocking state across multiple Blocky instances.

- **Address**: Redis server endpoint (hostname:port or IP:port)
- **Username/Password**: Authentication credentials (optional)
- **Database**: Redis database number (0-15, default: 0)
- **Required**: Fail startup if Redis unavailable (default: false)

### Prometheus Metrics

Enable monitoring endpoint at `http://[HOST]:4000/metrics`. Exposes DNS query statistics, cache performance, and blocking activity.

### HTTPS, DoH, and DoH3

The add-on can start Blocky's HTTPS listener on internal port `443`. This can serve HTTPS API access and DNS-over-HTTPS. Enable **DNS-over-HTTPS over HTTP/3** to also start DoH3 on internal port `443/udp`.

Map the add-on's `443/tcp` port for HTTPS/DoH clients and `443/udp` for DoH3 clients. Both are disabled by default in Home Assistant's add-on port settings.

A certificate is **required**: configure both `https.cert_file` and `https.key_file` (for example `/ssl/fullchain.pem` and `/ssl/privkey.pem`, mounting trusted certificate files under `/ssl`). If either is missing, the add-on skips the HTTPS/DoH/DoH3 listener entirely and logs a warning rather than starting Blocky with no certificate — DNS resolution is unaffected.

### Client Lookup

Resolve client IP addresses to friendly names using reverse DNS and static mappings.

**Configuration:**
- **Upstream**: DNS server for reverse lookups (usually router IP)
- **Clients**: Static name-to-IP mappings

### Logging

- **Level**: `trace`, `debug`, `info` (default), `warn`, `error`
- **Privacy Mode**: Obfuscate domains and IPs in logs with asterisks (enabled by default). Disable only when full domain visibility is needed for debugging. Note that even with privacy mode enabled, query metadata (timing, frequency, response types) may still reveal browsing patterns.

### Custom Config Mode

Enable to use manual YAML configuration. Create or edit `config.yml` in this add-on's folder under `/addon_configs/`; Blocky reads the same file inside the add-on container as `/config/config.yml`.

**Important:** when enabled, all UI settings are ignored. The UI remains visible due to Home Assistant limitations, but values there are not applied. Treat UI fields as read-only in this mode.

Use this mode for advanced Blocky features not available in UI (regex patterns, per-client rules, etc.).

## Configuration Examples

### Basic Home Network Setup

**Goal:** Network-wide ad blocking with fast DNS resolution

```yaml
upstreams:
  groups:
    - name: default
      resolvers:
        - tcp-tls:one.one.one.one
        - tcp-tls:dns.google
  strategy: parallel_best
  timeout: 2s

blocking:
  denylists:
    - name: ads
      sources:
        - https://raw.githubusercontent.com/StevenBlack/hosts/master/hosts
  client_groups_block:
    - name: default
      lists:
        - ads
  block_type: zeroIp

caching:
  prefetching: true
  prefetch_threshold: 5
```

### Split-DNS for Local Domains

**Goal:** Route router domains to router DNS, everything else to Cloudflare

```yaml
upstreams:
  groups:
    - name: default
      resolvers:
        - https://cloudflare-dns.com/dns-query

conditional:
  mapping:
    - domain: fritz.box
      resolvers:
        - 192.168.178.1
    - domain: "."  # Unqualified hostnames
      resolvers:
        - 192.168.178.1

custom_dns:
  mapping:
    - hostname: homeassistant.lan
      ips: 192.168.1.50
    - hostname: nas.lan
      ips: 192.168.1.100
```

### Home Assistant Automation Example

The add-on gives Home Assistant two things to work with: an **observe** side, the [upstream status endpoint](#upstream-status-endpoint) on port `4001`, and a **control** side, Blocky's own [HTTP API](#http-api-reference) on port `4000`. Both recipes use `http://localhost:…`, which works because Home Assistant runs on the host network.

#### Observe: upstream reachability

One `rest` sensor reports whether your upstream resolvers still answer, with the details as attributes:

```yaml
# configuration.yaml
rest:
  - resource: "http://localhost:4001/status.json"
    scan_interval: 60
    sensor:
      - name: "Blocky upstream reachability"
        unique_id: blocky_upstream_reachability
        value_template: "{{ value_json.state }}"
        json_attributes:
          - version
          - mode
          - last_probe
          - last_probe_at
```

The sensor reads `healthy`, `failing`, `unknown` or `disabled` (see [the states](#upstream-status-endpoint)), and goes `unavailable` when the add-on is stopped. It is about your **upstream resolvers**, not about DNS as a whole: if Blocky itself stops answering, it reads `unknown`, not `failing`. Name it accordingly. Once an automation uses it, renaming it means editing that automation.

Notify when the upstreams have been failing for a while:

```yaml
# automation.yaml
- alias: "Blocky upstreams failing"
  trigger:
    platform: state
    entity_id: sensor.blocky_upstream_reachability
    to: "failing"
    for: "00:10:00"
  action:
    - service: notify.notify
      data:
        message: "Blocky can't reach any upstream DNS resolver."
```

#### Control: blocking

Control blocking via Blocky's API from Home Assistant automations:

```yaml
# automation.yaml
- alias: "Disable DNS blocking for 1 hour"
  trigger:
    platform: state
    entity_id: input_boolean.allow_all_dns
    to: "on"
  action:
    - service: rest_command.disable_blocky
      data:
        duration: "3600s"

# configuration.yaml
rest_command:
  disable_blocky:
    url: "http://localhost:4000/api/blocking/disable"
    method: GET
    payload: "duration={{ duration }}"
  enable_blocky:
    url: "http://localhost:4000/api/blocking/enable"
    method: GET
```

### Database Query Logging

**Goal:** Log all queries to MySQL for analysis

```yaml
query_log:
  type: mysql
  db_host: 192.168.1.150
  db_port: 3306
  db_username: blocky_user
  db_password: !secret mysql_password
  db_database: blocky_logs
  log_retention_days: 30
  fields:
    - clientIP
    - clientName
    - question
    - responseAnswer
```

## HTTP API Reference

Access API at `http://[HOST]:4000/api/`

> **Security warning:** Blocky's API is unauthenticated. Any host with network access to port 4000 can call control endpoints. Keep the API on trusted LAN segments only.
>
> In Standard Mode, Blocky's Go profiler endpoints (`/debug/pprof/*`) are turned off. In Custom Config Mode the `pprof.enable` setting lives in your own `config.yml`, and Blocky's default is on.

| Endpoint | Method | Parameters | Description |
|----------|--------|------------|-------------|
| `/blocking/status` | GET | - | Check if blocking is enabled |
| `/blocking/enable` | GET | - | Enable blocking |
| `/blocking/disable` | GET | `duration` (optional) | Disable blocking for duration (e.g., `30s`, `5m`, `1h`) |
| `/query` | GET | `query`, `type` | Test DNS resolution for domain |
| `/lists/refresh` | POST | - | Reload blocklists from sources |

Blocking status lives here, on Blocky's own API (`/blocking/status`). The [upstream status endpoint](#upstream-status-endpoint) does not repeat it.

**Examples:**
```bash
# Check status
curl http://homeassistant.local:4000/api/blocking/status

# Disable for 5 minutes
curl "http://homeassistant.local:4000/api/blocking/disable?duration=5m"

# Test resolution
curl "http://homeassistant.local:4000/api/query?query=example.com&type=A"
```

## Upstream Status Endpoint

The add-on serves the [upstream resolution probe](#upstream-resolution-probe)'s verdict as a small JSON document at `http://[HOST]:4001/status.json`, so Home Assistant can read it (see the [`rest` sensor recipe](#observe-upstream-reachability)):

```json
{"version":1,"state":"healthy","mode":"standard","last_probe":"resolved","last_probe_at":"2026-11-29T10:00:00Z"}
```

| Field | Values | Meaning |
|-------|--------|---------|
| `version` | `1` | The document's format version. It goes up when a field is renamed or removed, or when the set of `state` values changes. New fields can appear without it changing. |
| `state` | `healthy`, `failing`, `unknown`, `disabled` | Whether the upstream resolvers in the `default` group answer. **Automate on this field.** |
| `mode` | `standard`, `custom_config` | The configuration mode the add-on runs in. |
| `last_probe` | `resolved`, `failed`, `inconclusive`, `null` | The raw result of the most recent probe, for debugging. `null` before the first probe. |
| `last_probe_at` | ISO 8601 UTC timestamp, `null` | When that probe ran. Probes run every 5 minutes. |

What each `state` means:

- **`healthy`** — an upstream resolver answered the most recent probe, or the probe before it with only one failed probe since. A single failed probe doesn't change `healthy`, so one lost packet doesn't trigger your automations.
- **`failing`** — at least two probes in a row got no answer from any upstream resolver. The log warns at the same point.
- **`unknown`** — nothing can be said about the upstreams right now. Either no probe has finished since the add-on started, or Blocky itself didn't answer the most recent probe (it might be starting, stopped or broken; its own log entries say why). A single failed probe right after that stays `unknown`, until a second one confirms `failing` or an answer confirms `healthy`.
- **`disabled`** — the add-on runs in [Custom Config Mode](#custom-config-mode), where the probe does not run. The endpoint still answers, so this is distinguishable from a stopped add-on.

When the add-on is stopped, nothing answers on the port at all, and a `rest` sensor reads `unavailable`.

> **Security note:** the endpoint is unauthenticated, like Blocky's API on port 4000, but strictly read-only: it serves this one document and accepts no other requests. It is still another listener on your LAN. If you don't want it, open the add-on's **Network** settings and clear the `4001/tcp` port (set it to null). The endpoint is then unreachable from your network, and you go without the sensor.

## Performance Tuning

**Memory guidance:**
- Absolute minimum: ~256MB for lightweight setups
- Recommended: 512MB+ for larger blocklists, query logging, or aggressive caching

**Low-memory devices (Raspberry Pi):**
- Reduce blocklist count
- Set `max_items_count: 5000` for cache
- Disable query logging
- Disable prefetching

Home Assistant add-ons do not expose per-add-on CPU/RAM limits in this project today. Use Blocky cache and logging settings to control memory footprint.

**High-performance networks:**
- Enable prefetching with higher threshold
- Use `parallel_best` strategy
- Increase cache limits
- Use Redis for multi-instance deployments

**Privacy-focused:**
- Use `random` upstream strategy
- Enable log privacy mode
- Disable query logging
- Use DoH/DoT upstreams exclusively

## Security

### Container Privileges

The add-on currently runs as root inside the HA add-on sandbox because DNS binds to privileged port 53. This is common for DNS add-ons, but still a tradeoff.

- Prefer strict network boundaries (LAN-only access)
- Keep host and add-on updated
- Avoid exposing DNS/API ports to untrusted networks
- The read-only [upstream status endpoint](#upstream-status-endpoint) on port 4001 can be disabled in the add-on's **Network** settings if you don't use it

### DNS Amplification Prevention

This add-on exposes port 53 (TCP and UDP) for DNS resolution. While Home Assistant's container network typically provides LAN isolation, misconfigured routers or firewall rules can accidentally expose port 53 to the internet, turning Blocky into an **open DNS resolver**.

**What is a DNS amplification attack?**

DNS amplification is a type of DDoS attack where an attacker sends small DNS queries with a spoofed source IP to an open resolver. The resolver sends much larger responses to the victim's IP address, amplifying the attack traffic. A single misconfigured resolver can generate significant attack bandwidth.

**How to protect yourself:**

1. **Router firewall rules** — Block all inbound DNS traffic (port 53 TCP/UDP) from your WAN interface. Most consumer routers do this by default, but verify your configuration:
   ```
   # Example: iptables rule to block external DNS access
   iptables -A INPUT -i eth0 -p udp --dport 53 -j DROP
   iptables -A INPUT -i eth0 -p tcp --dport 53 -j DROP
   ```
   Replace `eth0` with your WAN interface name.

2. **No port forwarding** — Never create port forwarding rules for port 53 to your Home Assistant host. DNS resolution should only be available on your local network.

3. **VPN for remote access** — If you need DNS resolution remotely, use a VPN to connect to your home network rather than exposing port 53 directly.

4. **Verify your configuration** — Use an external open resolver test to confirm port 53 is not reachable from the internet:
   - [Open Resolver Project](https://openresolver.com/) — Tests if your IP is an open resolver
   - From an external network: `nslookup example.com <your-public-ip>` — should timeout or be refused

5. **Monitor DNS traffic** — Enable query logging temporarily to check for unexpected query patterns (high volumes, queries from unknown IPs) that may indicate your resolver is being abused.

**Note:** Home Assistant's Docker network architecture provides a layer of isolation, and the add-on's port mappings are typically only accessible from the local network. However, network configurations vary, and it is your responsibility to ensure port 53 is not exposed to the internet.

## Troubleshooting

### Saving options fails with a missing-option error

Home Assistant refuses to save with `Missing option '<key>' in <group>` if you delete a whole settings group, or a list of entries such as an upstream group, a denylist, or a client mapping, from the add-on's YAML editor. Its schema language has no way to mark those as optional, so every one this add-on defines must be present. Put the key back — nothing is broken. Lists of plain values, such as `query_types` or `exclude`, can be deleted without the error, though they too reappear on the next page load.

Deleting settings you don't use won't shrink your configuration in any case: Home Assistant merges the add-on's defaults back underneath your saved options every time it reads them. See [What's actually required](#whats-actually-required) for why, and [Custom Config Mode](#custom-config-mode) if a smaller configuration file is what you're after.

### Port 53 conflict (systemd-resolved)

On some Linux hosts (especially Home Assistant Supervised), `systemd-resolved` may bind to port 53.

```bash
ss -tulnp | grep :53
```

If needed, set `DNSStubListener=no` in `/etc/systemd/resolved.conf`, restart `systemd-resolved`, then restart the add-on.

### Upstreams unreachable at startup

If all upstream resolvers are unreachable, startup behavior depends on upstream init settings.

- `init_strategy: blocking` can delay readiness while checks run
- `init_strategy: fast` starts DNS sooner and resolves upstream availability in background
- `init_strategy: failOnError` fails startup when no upstream is reachable

Use `fast` for unstable WAN links and verify behavior in your environment.

### Upstream resolution probe

Every 5 minutes the add-on asks Blocky to resolve a throwaway name. A working setup stays quiet after the first line; a failing one warns, then repeats the warning about once an hour for as long as it lasts, so a log opened partway into an outage still explains itself. This exists because nothing else notices when your upstream resolvers stop answering: the add-on's startup check confirms a resolver is *configured*, not that it *replies*, and the Home Assistant watchdog polls Blocky's blocking status, which stays green with no working resolver. Without the probe, a total upstream outage looks like a healthy add-on and shows up only as clients timing out.

What you will see in the log:

- `Upstream DNS resolution verified.` once, shortly after start
- `Upstream DNS resolution is failing: …` after two failed probes in a row, so roughly 5 to 10 minutes into an outage, then again after every hour it continues
- `Upstream DNS resolution recovered.` when an upstream answers again

The warning is a report, not a fault in the add-on. Blocky keeps running and resolves again on its own as soon as an upstream replies — the add-on never restarts or stops itself over it, because an upstream that is down now is often back a minute later. If the warning persists, check this machine's internet connection first, then the resolvers under **Upstream DNS Servers → groups → default**.

Worth knowing:

- The probe queries a random name ending in `.blocky-addon-probe`, which does not exist and is answered `NXDOMAIN` by the DNS root servers. It has to be a fresh name each time, or Blocky's cache would answer it and prove nothing. If you use query logging, these entries are the probe — one per 5 minutes.
- A probe waits up to 30 seconds for its answer, so an upstream that silently drops queries instead of refusing them counts as failing rather than being waited on forever. Raising `timeout` under **Upstream DNS Servers** beyond 30 seconds does not extend this — no client on your network would wait that long for a lookup either.
- The probe's current state, not only its warnings, can be read at the [upstream status endpoint](#upstream-status-endpoint), for example as a Home Assistant sensor.
- The probe runs in Standard Mode only. In [Custom Config Mode](#custom-config-mode) you decide whether Blocky has an HTTP API and on which port, so the add-on does not assume one is there; it logs that the probe is disabled and stays out of the way, and the status endpoint answers `disabled`.

### Blocklist source freshness

Default blocklists are curated for reliability. The `sysctl.org/cameleon` source was removed because maintenance status could not be confirmed.

If custom sources stop updating, Blocky logs refresh warnings. Replace stale lists with maintained alternatives.

### Ingress note

Ingress is not enabled by default because Blocky provides an API rather than a dedicated web UI. For authenticated remote usage, prefer Home Assistant proxying/reverse proxy with auth, or VPN access.

## Upgrade and Migration Strategy

### Standard mode (UI-driven)

Schema migrations are handled by template/config updates shipped with the add-on. Upgrading the add-on regenerates the config on restart, so no manual action is required.

Home Assistant does not auto-migrate add-on options: on an upgrade it keeps your saved value for every option still in the schema and drops the rest. The add-on works with this by **retaining deprecated options** in the schema and translating them to their current equivalent on every render (for example, `start_verify: true` is mapped to `init_strategy: failOnError`). Your existing settings therefore keep working across upgrades without edits. When an option is finally removed in a future major release, it is called out in the changelog's **Deprecated**/**Removed** sections — review those before a major upgrade.

### Custom config mode

You are responsible for adapting `config.yml` in this add-on's folder under `/addon_configs/` when upstream Blocky schema changes. Blocky reads the same file inside the add-on container as `/config/config.yml`.

Recommended process:

1. Read `blocky/CHANGELOG.md` and upstream Blocky release notes before upgrading
2. Compare your custom config against the latest generated template output
3. Validate manually with `blocky validate --config /etc/blocky/config.yml`
4. Keep a backup of the last known-good custom config for rollback

### Verify Configuration

In custom config mode, validate configuration before starting:
```bash
docker exec <container> blocky validate --config /etc/blocky/config.yml
```

### Check Blocklist Loading

Monitor add-on logs during startup for blocklist download status and entry counts.

### Test DNS Resolution

```bash
# Test from another machine
nslookup example.com <home-assistant-ip>

# Test blocked domain
nslookup ads.example.com <home-assistant-ip>
```

### Debug Logging

Set log level to `debug` or `trace` for detailed diagnostics. Check logs for upstream connection errors, blocklist issues, or query processing problems.

## Support

- **Blocky Official Docs:** https://0xerr0r.github.io/blocky/
- **Blocky Configuration Reference:** https://0xerr0r.github.io/blocky/latest/configuration/
- **Add-on Issues:** Open issue in this repository
- **Home Assistant Community:** https://community.home-assistant.io/

## License

This add-on is distributed under the MIT License. See [LICENSE](LICENSE) file for details.

Blocky itself is licensed under Apache License 2.0 by [0xERR0R](https://github.com/0xERR0R/blocky).
