# Wazuh Custom Dashboards

Built on Wazuh's embedded OpenSearch Dashboards UI (192.168.1.20).  
Phase 2 (Grafana) is covered in `grafana-dashboards.md`.

---

## Index Patterns Reference

| Pattern | Contains |
|---------|----------|
| `wazuh-alerts-4.x-*` | All fired rule alerts — the primary source for dashboards |
| `wazuh-archives-4.x-*` | Raw archive log (all events, even non-alerting) — requires archive logging enabled |
| `wazuh-monitoring-4.x-*` | Agent keepalive/health data |
| `wazuh-statistics-4.x-*` | Manager performance stats |

Archive logging is already enabled in this lab (`logall_json=yes` in ossec.conf).

### Verify Index Patterns Exist

1. In the Wazuh UI, click the grid icon (top-left) → **OpenSearch Dashboards** → **Stack Management**
2. Go to **Index Patterns**
3. Confirm `wazuh-alerts-4.x-*` exists with time field `timestamp`
4. If missing: **Create index pattern** → enter `wazuh-alerts-4.x-*` → select `timestamp` as the time field → **Create**
5. Repeat for `wazuh-monitoring-4.x-*` with time field `timestamp`

---

## Dashboard Overview

| # | Name | Primary Index | Purpose |
|---|------|--------------|---------|
| 1 | SOC Operations Overview | `wazuh-alerts-4.x-*` | High-level threat landscape across all agents |
| 2 | Windows Endpoint — jason_win_desktop | `wazuh-alerts-4.x-*` | Per-endpoint deep dive |
| 3 | Authentication Events | `wazuh-alerts-4.x-*` | Logon activity, failures, brute force |
| 4 | File Integrity Monitoring | `wazuh-alerts-4.x-*` | File and directory change tracking |
| 5 | Network & Unifi Firewall | `wazuh-alerts-4.x-*` | Inbound threat traffic from Dream-Wall syslog |

---

## Dashboard 1 — SOC Operations Overview

A command-center view of your entire environment. Set this as the default landing page.

### How to Create

1. OpenSearch Dashboards → **Dashboards** → **Create dashboard**
2. Set time range to **Last 24 hours** (default)
3. Add each visualization below via **Add** → **Create new visualization**

---

### Panel 1 — Total Alerts (Metric)

**Type:** Metric  
**Index:** `wazuh-alerts-4.x-*`

**Aggregations:**
- Metric: Count

**Custom label:** `Total Alerts`

---

### Panel 2 — Critical & High Alerts Today (Metric)

**Type:** Metric  
**Index:** `wazuh-alerts-4.x-*`

**Filters (KQL):**
```
rule.level >= 10
```

**Aggregations:**
- Metric: Count

**Custom label:** `Critical / High Alerts`

---

### Panel 3 — Alert Volume Over Time (Area Chart)

**Type:** Area (Aggregation-based)  
**Index:** `wazuh-alerts-4.x-*`

**Aggregations:**
- Y-axis: Count
- X-axis: Date Histogram on `timestamp`, Auto interval

**Split series:** Terms on `agent.name`, size 5

**Panel settings:** Enable stacked mode. Title: `Alert Volume by Agent`

---

### Panel 4 — Alert Severity Distribution (Donut Chart)

**Type:** Pie  
**Index:** `wazuh-alerts-4.x-*`

**Aggregations:**
- Slice size: Count
- Split slices: Terms on `rule.level`, size 10, Order by Count descending

**Tip:** In the pie chart options, enable **Donut** mode for a cleaner look.

Title: `Alert Severity Distribution`

---

### Panel 5 — Top 10 Fired Rules (Horizontal Bar)

**Type:** Horizontal Bar (Aggregation-based)  
**Index:** `wazuh-alerts-4.x-*`

**Aggregations:**
- Y-axis: Count
- X-axis: Terms on `rule.description`, size 10, Order by Count descending

Title: `Top Fired Rules`

---

### Panel 6 — Top Agents by Alert Count (Bar)

**Type:** Vertical Bar  
**Index:** `wazuh-alerts-4.x-*`

**Aggregations:**
- Y-axis: Count
- X-axis: Terms on `agent.name`, size 10, Order by Count descending

Title: `Alerts by Agent`

---

### Panel 7 — Alert Rule Groups Breakdown (Tag Cloud)

**Type:** Tag Cloud  
**Index:** `wazuh-alerts-4.x-*`

**Aggregations:**
- Tags: Terms on `rule.groups`, size 20, Order by Count descending

Title: `Alert Categories`

---

### Panel 8 — Recent High-Severity Alerts (Table)

**Type:** Data Table  
**Index:** `wazuh-alerts-4.x-*`

**Filters (KQL):**
```
rule.level >= 10
```

**Aggregations:**
- Metric: Count
- Split rows (in order):
  1. Date Histogram on `timestamp` — set interval to **Per hour** (for grouping)

**Better approach — use Discover saved search:**
1. Go to **Discover** → set index to `wazuh-alerts-4.x-*`
2. KQL filter: `rule.level >= 10`
3. Add columns: `agent.name`, `rule.level`, `rule.description`, `rule.id`
4. Sort by `timestamp` descending
5. **Save** as `High Severity Alerts`
6. In the dashboard, **Add** → **Saved search** → select `High Severity Alerts`

Title: `Recent High-Severity Alerts (Level 10+)`

---

### Panel 9 — Alerts by MITRE ATT&CK Tactic (Bar)

**Type:** Vertical Bar  
**Index:** `wazuh-alerts-4.x-*`

**Filters (KQL):**
```
rule.mitre.tactic: *
```

**Aggregations:**
- Y-axis: Count
- X-axis: Terms on `rule.mitre.tactic`, size 15, Order by Count descending

Title: `MITRE ATT&CK Tactics`

---

## Dashboard 2 — Windows Endpoint: jason_win_desktop

Deep-dive into the Windows desktop agent. Pin a filter for `agent.name: jason_win_desktop` at the dashboard level.

### How to Apply Dashboard-Level Filter

1. After creating the dashboard, click **Add filter** (top left, under the search bar)
2. Field: `agent.name` | Operator: `is` | Value: `jason_win_desktop`
3. Enable **Pin across all apps** so it persists
4. All panels on this dashboard will now be pre-filtered to this agent

---

### Panel 1 — Alert Volume Over Time (Area)

**Type:** Area  
**Index:** `wazuh-alerts-4.x-*`

**Aggregations:**
- Y-axis: Count
- X-axis: Date Histogram on `timestamp`, Auto

Title: `Alert Volume Over Time`

---

### Panel 2 — Alert Severity Distribution (Donut)

**Type:** Pie  
**Index:** `wazuh-alerts-4.x-*`

**Aggregations:**
- Slice size: Count
- Split slices: Terms on `rule.level`, size 15, Order by Count descending

Title: `Severity Distribution`

---

### Panel 3 — Top Alert Types (Horizontal Bar)

**Type:** Horizontal Bar  
**Index:** `wazuh-alerts-4.x-*`

**Aggregations:**
- Y-axis: Count
- X-axis: Terms on `rule.description`, size 10, Order by Count descending

Title: `Top Alert Types`

---

### Panel 4 — Registry Changes Over Time (Line)

**Type:** Line  
**Index:** `wazuh-alerts-4.x-*`

**Filters (KQL):**
```
rule.description: "Registry*"
```

**Aggregations:**
- Y-axis: Count
- X-axis: Date Histogram on `timestamp`, interval 1h

Title: `Registry Changes Over Time`

---

### Panel 5 — Windows Event Categories (Pie)

**Type:** Pie  
**Index:** `wazuh-alerts-4.x-*`

**Aggregations:**
- Slice size: Count
- Split slices: Terms on `rule.groups`, size 15, Order by Count descending

Title: `Windows Event Categories`

---

### Panel 6 — Authentication Events Over Time (Bar)

**Type:** Vertical Bar  
**Index:** `wazuh-alerts-4.x-*`

**Filters (KQL):**
```
rule.groups: (authentication_success OR authentication_failed)
```

**Aggregations:**
- Y-axis: Count
- X-axis: Date Histogram on `timestamp`, interval 1h
- Split series: Terms on `rule.groups`, size 5

Title: `Auth Events Over Time`

---

### Panel 7 — Recent High-Severity Events (Saved Search)

1. **Discover** → filter `agent.name: jason_win_desktop AND rule.level >= 7`
2. Columns: `rule.level`, `rule.description`, `rule.id`
3. Sort by `timestamp` descending
4. Save as `Windows High Severity Events`
5. Add to dashboard via **Add** → **Saved search**

Title: `Recent High-Severity Events`

---

### Panel 8 — Process Creation Events (Metric)

**Type:** Metric  
**Index:** `wazuh-alerts-4.x-*`

**Filters (KQL):**
```
data.win.system.eventID: "4688"
```

**Aggregations:**
- Metric: Count

Title: `Process Creation Events`

---

## Dashboard 3 — Authentication Events

Tracks logon activity across all agents. Useful for spotting brute force, credential stuffing, and privilege abuse.

---

### Panel 1 — Auth Failures vs Successes Over Time (Area)

**Type:** Area  
**Index:** `wazuh-alerts-4.x-*`

**Filters (KQL):**
```
rule.groups: (authentication_failed OR authentication_success)
```

**Aggregations:**
- Y-axis: Count
- X-axis: Date Histogram on `timestamp`, Auto
- Split series: Terms on `rule.groups`, size 5 (will show `authentication_failed` vs `authentication_success`)

**Panel settings:** Stack mode ON  
Title: `Auth Failures vs Successes`

---

### Panel 2 — Failed Logins by Agent (Bar)

**Type:** Horizontal Bar  
**Index:** `wazuh-alerts-4.x-*`

**Filters (KQL):**
```
rule.groups: authentication_failed
```

**Aggregations:**
- Y-axis: Count
- X-axis: Terms on `agent.name`, size 10, Order by Count descending

Title: `Failed Logins by Agent`

---

### Panel 3 — Top Source IPs for Auth Failures (Table via Saved Search)

1. **Discover** → KQL: `rule.groups: authentication_failed`
2. Columns: `agent.name`, `rule.description`, `data.srcip`, `data.dstuser`
3. Sort by `timestamp` descending
4. Save as `Auth Failure Events`
5. Add to dashboard

Title: `Authentication Failure Events`

---

### Panel 4 — Multiple Auth Failures (High Frequency) — Metric

**Type:** Metric  
**Index:** `wazuh-alerts-4.x-*`

**Filters (KQL):**
```
rule.groups: authentication_failed AND rule.level >= 10
```

**Aggregations:**
- Metric: Count

Title: `High-Frequency Auth Failure Alerts`

---

### Panel 5 — Privilege Escalation Events Over Time (Line)

**Type:** Line  
**Index:** `wazuh-alerts-4.x-*`

**Filters (KQL):**
```
rule.description: "Special privileges assigned to new logon." OR rule.description: "Privilege Escalation*"
```

**Aggregations:**
- Y-axis: Count
- X-axis: Date Histogram on `timestamp`, interval 1h

Title: `Privilege Escalation Events`

---

### Panel 6 — Auth Events by Rule (Donut)

**Type:** Pie  
**Index:** `wazuh-alerts-4.x-*`

**Filters (KQL):**
```
rule.groups: (authentication_failed OR authentication_success OR authentication_bypass)
```

**Aggregations:**
- Slice size: Count
- Split slices: Terms on `rule.description`, size 10, Order by Count descending

Title: `Auth Events by Rule Type`

---

## Dashboard 4 — File Integrity Monitoring (FIM)

Tracks file and directory changes detected by the Wazuh syscheck module on all monitored endpoints.

**Note:** Wazuh must have FIM enabled and configured for the directories you want to monitor. Check `/var/ossec/etc/ossec.conf` on the Wazuh VM for `<syscheck>` blocks — by default it monitors system directories on Linux and `%WINDIR%` on Windows.

---

### Panel 1 — FIM Events Over Time (Area)

**Type:** Area  
**Index:** `wazuh-alerts-4.x-*`

**Filters (KQL):**
```
rule.groups: syscheck
```

**Aggregations:**
- Y-axis: Count
- X-axis: Date Histogram on `timestamp`, Auto
- Split series: Terms on `syscheck.event`, size 5

Title: `FIM Events Over Time (Added / Modified / Deleted)`

---

### Panel 2 — FIM Event Type Breakdown (Donut)

**Type:** Pie  
**Index:** `wazuh-alerts-4.x-*`

**Filters (KQL):**
```
rule.groups: syscheck AND syscheck.event: *
```

**Aggregations:**
- Slice size: Count
- Split slices: Terms on `syscheck.event`, size 5

Title: `FIM Event Types`

---

### Panel 3 — Top Modified Files (Table)

**Type:** Data Table  
**Index:** `wazuh-alerts-4.x-*`

**Filters (KQL):**
```
rule.groups: syscheck AND syscheck.event: modified
```

**Aggregations:**
- Metric: Count
- Split rows: Terms on `syscheck.path`, size 20, Order by Count descending

Title: `Top Modified Files`

---

### Panel 4 — FIM Events by Agent (Bar)

**Type:** Vertical Bar  
**Index:** `wazuh-alerts-4.x-*`

**Filters (KQL):**
```
rule.groups: syscheck
```

**Aggregations:**
- Y-axis: Count
- X-axis: Terms on `agent.name`, size 10, Order by Count descending
- Split series: Terms on `syscheck.event`, size 5

Title: `FIM Events by Agent`

---

### Panel 5 — High-Severity FIM Alerts (Saved Search)

1. **Discover** → KQL: `rule.groups: syscheck AND rule.level >= 7`
2. Columns: `agent.name`, `syscheck.path`, `syscheck.event`, `rule.description`, `rule.level`
3. Sort by `timestamp` descending
4. Save as `FIM High Severity`
5. Add to dashboard

Title: `High-Severity FIM Alerts`

---

### Panel 6 — Newly Added Files (Metric)

**Type:** Metric  
**Index:** `wazuh-alerts-4.x-*`

**Filters (KQL):**
```
rule.groups: syscheck AND syscheck.event: added
```

**Aggregations:**
- Metric: Count

Title: `New Files Detected`

---

## Dashboard 5 — Network & Unifi Firewall

Visualizes inbound threat traffic from the Unifi Dream-Wall syslog piped into Wazuh.

**Note:** These panels query the `wazuh-archives-4.x-*` index if you want all firewall events (including non-alerting ones), or `wazuh-alerts-4.x-*` filtered by Unifi location for alerting events. Use `wazuh-alerts-4.x-*` to start — switch to archives if you need more granular traffic data.

---

### Panel 1 — Firewall Events Over Time (Line)

**Type:** Line  
**Index:** `wazuh-alerts-4.x-*`

**Filters (KQL):**
```
location: "Dream-Wall" OR full_log: "*Dream-Wall*"
```

**Aggregations:**
- Y-axis: Count
- X-axis: Date Histogram on `timestamp`, Auto

Title: `Firewall Events Over Time`

---

### Panel 2 — Top Source IPs (Bar)

**Type:** Horizontal Bar  
**Index:** `wazuh-alerts-4.x-*`

**Filters (KQL):**
```
full_log: "*Dream-Wall*" AND data.srcip: *
```

**Aggregations:**
- Y-axis: Count
- X-axis: Terms on `data.srcip`, size 15, Order by Count descending

Title: `Top Source IPs`

---

### Panel 3 — Top Targeted Ports (Bar)

**Type:** Horizontal Bar  
**Index:** `wazuh-alerts-4.x-*`

**Filters (KQL):**
```
full_log: "*Dream-Wall*"
```

**Aggregations:**
- Y-axis: Count
- X-axis: Terms on `data.dstport`, size 15, Order by Count descending

Title: `Top Targeted Ports`

---

### Panel 4 — Protocol Distribution (Donut)

**Type:** Pie  
**Index:** `wazuh-alerts-4.x-*`

**Filters (KQL):**
```
full_log: "*Dream-Wall*" AND data.proto: *
```

**Aggregations:**
- Slice size: Count
- Split slices: Terms on `data.proto`, size 10

Title: `Protocol Distribution`

---

### Panel 5 — Source Country Breakdown (Bar)

**Type:** Horizontal Bar  
**Index:** `wazuh-alerts-4.x-*`

**Filters (KQL):**
```
full_log: "*Dream-Wall*" AND GeoLocation.country_name: *
```

**Aggregations:**
- Y-axis: Count
- X-axis: Terms on `GeoLocation.country_name`, size 20, Order by Count descending

**Note:** Wazuh has a built-in GeoIP lookup that enriches alerts with `GeoLocation.*` fields when it detects a public IP in the log. If these fields are empty, enable GeoIP enrichment in `/var/ossec/etc/ossec.conf`:

```xml
<geoipdb>
  <database>/var/ossec/etc/GeoLite2-City.mmdb</database>
</geoipdb>
```

Then download the MaxMind GeoLite2 database and place it at that path.

Title: `Source Country Breakdown`

---

### Panel 6 — Firewall Alerts Table (Saved Search)

1. **Discover** → index `wazuh-alerts-4.x-*` → KQL: `full_log: "*Dream-Wall*"`
2. Columns: `rule.description`, `data.srcip`, `data.dstport`, `data.proto`, `GeoLocation.country_name`
3. Sort by `timestamp` descending
4. Save as `Unifi Firewall Events`
5. Add to dashboard

Title: `Firewall Alert Events`

---

## Importing Dashboards via NDJSON

Instead of clicking through every panel, you can import all dashboards at once using the saved objects export below.

### How to Import

1. Go to **OpenSearch Dashboards** → **Stack Management** → **Saved Objects**
2. Click **Import**
3. Upload the NDJSON file(s) from `home-soc-lab/wazuh-dashboard-exports/`
4. Select **Automatically overwrite conflicts** → **Import**

The NDJSON export files are in `wazuh-dashboard-exports/` — see that folder for the importable files.

---

## Dashboard Settings & Polish

### Set Default Time Range

For each dashboard:
1. Click the time picker (top right) → set to **Last 24 hours**
2. Click **Save** → enable **Store time with dashboard**

### Add Dashboard Descriptions

1. In each dashboard, click **Edit** → click the pencil icon next to the dashboard name
2. Add a description, e.g.: `"SOC command center view — all agents, last 24h"`

### Create a Wazuh Landing Page

1. OpenSearch Dashboards → **Stack Management** → **Advanced Settings**
2. Set `defaultRoute` to `/app/dashboards#/view/<your-soc-overview-dashboard-id>`
3. Now the Wazuh UI defaults to your SOC Overview dashboard on login

### Color Conventions (for consistency)

| Severity | Color |
|---------|-------|
| Critical (Level 12+) | Red (`#D32F2F`) |
| High (Level 10-11) | Orange (`#F57C00`) |
| Medium (Level 7-9) | Yellow (`#FBC02D`) |
| Low (Level 1-6) | Green (`#388E3C`) |

Apply these in each chart's **Colors** panel settings for consistent visual language across all dashboards.

---

## Field Reference for KQL Queries

| Field | Example Value | Notes |
|-------|-------------|-------|
| `rule.level` | `7`, `10`, `12` | Severity: 1-6 low, 7-9 medium, 10-11 high, 12+ critical |
| `rule.description` | `"Authentication failure"` | Human-readable rule name |
| `rule.id` | `5710` | Numeric rule ID |
| `rule.groups` | `authentication_failed` | Category tags, comma separated |
| `rule.mitre.tactic` | `"Credential Access"` | MITRE ATT&CK tactic if mapped |
| `rule.mitre.technique` | `"T1110"` | MITRE technique ID |
| `agent.name` | `jason_win_desktop` | Hostname of monitored endpoint |
| `agent.ip` | `192.168.1.49` | Agent IP |
| `syscheck.path` | `/etc/passwd` | FIM: file path changed |
| `syscheck.event` | `added`, `modified`, `deleted` | FIM: change type |
| `data.srcip` | `1.2.3.4` | Source IP from log |
| `data.dstport` | `22` | Destination port |
| `data.proto` | `TCP` | Protocol |
| `GeoLocation.country_name` | `Russia` | Geo-enriched country |
| `full_log` | `"*Dream-Wall*"` | Raw log line (use wildcards) |
| `location` | `/var/log/syslog` | Log file source |

---

## Unifi Dream-Wall Decoder

The Network & Unifi Firewall dashboard requires a custom Wazuh decoder to parse firewall log fields (`data.srcip`, `data.dstip`, `data.protocol`, `data.srcport`, `data.dstport`) from raw syslog entries. Without it, only the event timeline and raw log table will populate.

### Wazuh OS_Regex Constraints (lessons learned)

- **No `.+` wildcards** — Wazuh's OS_Regex engine fails to span variable-length content with `.+`
- **No grandchild decoders** — Wazuh only supports one level of parent → child chaining; a child cannot itself be a parent
- **No multiple `<regex>` per decoder** — multiple `offset="after_regex"` elements cause a "Duplicated offsets" error
- **Parent fields are dropped when child matches** — only the final (child) decoder's `<order>` fields are kept; the parent cannot contribute extracted fields
- **No `data.` prefix in `<order>`** — Wazuh automatically wraps all extracted fields in a `data` object; writing `data.srcip` in order creates `data.data.srcip` (double-nested)
- **`^` with `offset="after_prematch"` anchors to start of full string** — omit `^` so the regex searches forward from the prematch offset position

### Deploy the Decoder

On the **Wazuh VM (192.168.1.20)**:

```bash
sudo nano /var/ossec/etc/decoders/unifi-dream-wall.xml
```

```xml
<!-- Unifi Dream-Wall firewall log decoder -->
<!-- 6 independent decoders — each self-contained, no parent-child -->
<!-- prematch anchors at ' SRC='; regex matches exact field sequence per packet type -->
<!-- No .+ wildcards; no ^ anchor (searches forward from offset position) -->
<!-- Wazuh auto-wraps extracted fields in data.* — no data. prefix needed in <order> -->

<!-- IPv6 with ports: LEN TC HOPLIMIT FLOWLBL between DST and PROTO -->
<decoder name="unifi-fw-ipv6-ports">
  <prematch> SRC=</prematch>
  <regex offset="after_prematch">(\S+) DST=(\S+) LEN=\d+ TC=\d+ HOPLIMIT=\d+ FLOWLBL=\d+ PROTO=(\S+) SPT=(\d+) DPT=(\d+)</regex>
  <order>srcip,dstip,protocol,srcport,dstport</order>
</decoder>

<!-- IPv4 with ports + DF flag -->
<decoder name="unifi-fw-ipv4-df-ports">
  <prematch> SRC=</prematch>
  <regex offset="after_prematch">(\S+) DST=(\S+) LEN=\d+ TOS=\S+ PREC=\S+ TTL=\d+ ID=\d+ DF PROTO=(\S+) SPT=(\d+) DPT=(\d+)</regex>
  <order>srcip,dstip,protocol,srcport,dstport</order>
</decoder>

<!-- IPv4 with ports, no DF flag -->
<decoder name="unifi-fw-ipv4-ports">
  <prematch> SRC=</prematch>
  <regex offset="after_prematch">(\S+) DST=(\S+) LEN=\d+ TOS=\S+ PREC=\S+ TTL=\d+ ID=\d+ PROTO=(\S+) SPT=(\d+) DPT=(\d+)</regex>
  <order>srcip,dstip,protocol,srcport,dstport</order>
</decoder>

<!-- IPv6 without ports (ICMPv6 etc.) -->
<decoder name="unifi-fw-ipv6-no-ports">
  <prematch> SRC=</prematch>
  <regex offset="after_prematch">(\S+) DST=(\S+) LEN=\d+ TC=\d+ HOPLIMIT=\d+ FLOWLBL=\d+ PROTO=(\S+)</regex>
  <order>srcip,dstip,protocol</order>
</decoder>

<!-- IPv4 without ports + DF flag -->
<decoder name="unifi-fw-ipv4-df-no-ports">
  <prematch> SRC=</prematch>
  <regex offset="after_prematch">(\S+) DST=(\S+) LEN=\d+ TOS=\S+ PREC=\S+ TTL=\d+ ID=\d+ DF PROTO=(\S+)</regex>
  <order>srcip,dstip,protocol</order>
</decoder>

<!-- IPv4 without ports, no DF flag -->
<decoder name="unifi-fw-ipv4-no-ports">
  <prematch> SRC=</prematch>
  <regex offset="after_prematch">(\S+) DST=(\S+) LEN=\d+ TOS=\S+ PREC=\S+ TTL=\d+ ID=\d+ PROTO=(\S+)</regex>
  <order>srcip,dstip,protocol</order>
</decoder>
```

Test and apply:
```bash
# Test against a live log sample — confirm all 5 fields appear before restarting
sudo /var/ossec/bin/wazuh-logtest

# Restart to load the decoder
sudo systemctl restart wazuh-manager
```

Expected `wazuh-logtest` output for an IPv6 UDP log:
```
**Phase 2: Completed decoding.
        name: 'unifi-fw-ipv6-ports'
        srcip:    'fe80::...'
        dstip:    'ff02::fb'
        protocol: 'UDP'
        srcport:  '5353'
        dstport:  '5353'
```

After restart, new Dream-Wall syslog events will be stored with parsed fields in `wazuh-archives-4.x-*`. The Top Source IPs, Top Targeted Ports, and Protocol Distribution panels will start populating within minutes.

Verify in archives after ~90 seconds:
```bash
grep "unifi-fw-ipv" /var/ossec/logs/archives/archives.json | tail -1 | python3 -m json.tool
```

### Dashboard Index Pattern

The Network & Unifi Firewall dashboard uses the **`wazuh-archives-*`** index pattern (UUID: `de2d21c0-0ac9-11f1-8ab3-0deeefaed6e0`), not the alerts index. Events are filtered by `predecoder.hostname: Dream-Wall`.

---

## CoreDNS Ad-Block Decoder

The Unifi Dream-Wall also sends CoreDNS DNS ad-block events via syslog. These are JSON payloads embedded in the log line and contain blocked domain, category, and client IP.

### Log Format

```
Feb 21 22:36:51 Dream-Wall Dream-Wall coredns[6700]: {"timestamp":"...","type":"dnsAdBlock","category":"ADVERTISEMENT","domain":"firebaselogging-pa.googleapis.com","src_ip":"192.168.1.245","src_port":49447,"dst_ip":"127.0.0.1","dst_port":1053,"protocol":"udp"}
```

### Deploy the Decoder

Create `/var/ossec/etc/decoders/coredns-adblock.xml` on the **Wazuh VM**:

```xml
<!-- CoreDNS ad-block decoder for Unifi Dream-Wall -->
<!-- Parent matches the coredns process line; child parses the embedded JSON payload -->
<!-- JSON_Decoder extracts all fields automatically: data.domain, data.category, data.src_ip, etc. -->

<decoder name="coredns-adblock">
  <prematch>coredns</prematch>
</decoder>

<decoder name="coredns-adblock-json">
  <parent>coredns-adblock</parent>
  <prematch offset="after_parent">]: </prematch>
  <plugin_decoder offset="after_prematch">JSON_Decoder</plugin_decoder>
</decoder>
```

Test with `wazuh-logtest`, then restart:
```bash
sudo systemctl restart wazuh-manager
```

### Extracted Fields

| Field | Example | Description |
|-------|---------|-------------|
| `data.type` | `dnsAdBlock` | Event type — filter on this to isolate DNS blocks |
| `data.category` | `ADVERTISEMENT` | Block category (ADVERTISEMENT, TRACKING, MALWARE, etc.) |
| `data.domain` | `firebaselogging-pa.googleapis.com` | Blocked domain |
| `data.src_ip` | `192.168.1.245` | Client device that made the request |
| `data.src_port` | `49447` | Client source port |
| `data.protocol` | `udp` | Protocol |

### Dashboard Panels Added

Two panels added to the **Network & Unifi Firewall** dashboard (`05-network-firewall.ndjson`):

| Panel | Type | Field | Filter |
|-------|------|-------|--------|
| Top Blocked Domains | Horizontal bar | `data.domain` | `data.domain: *` |
| DNS Block Categories | Donut | `data.category` | `data.category: *` |

After deploying the decoder and re-importing `05-network-firewall.ndjson`, refresh the `wazuh-archives-4.x-*` index pattern field list to surface `data.domain` and `data.category`.

Verify in archives:
```bash
grep "coredns-adblock" /var/ossec/logs/archives/archives.json | tail -1 | python3 -m json.tool
```

---

## Troubleshooting

### No data showing in panels

- Check the time range (top right) — expand to **Last 7 days** to confirm data exists
- Verify the index pattern matches: **Stack Management → Index Patterns** should show recent documents
- Run this in **Dev Tools** to check index health:
  ```
  GET wazuh-alerts-4.x-*/_count
  ```
- Confirm archives are flowing: `tail -f /var/ossec/logs/archives/archives.json` on the Wazuh VM

### Fields not appearing in field selector

- Go to **Stack Management → Index Patterns** → click `wazuh-alerts-4.x-*` → click **Refresh field list** (circular arrow icon)
- New fields only appear after the index pattern is refreshed

### `syscheck.*` fields are empty

- FIM may not be producing alert-level events — check if syscheck is configured and performing its first scan
- Run: `tail -f /var/ossec/logs/alerts/alerts.json | grep syscheck` on the Wazuh VM

### `GeoLocation.*` fields are empty

- Wazuh's GeoIP module must be enabled and the MaxMind database must be present
- Check: `ls /var/ossec/etc/*.mmdb`
- Wazuh 4.x includes GeoIP enrichment for IPs found in alerts by default if the database is present
