# Home SOC Build Documentation

A personal Security Operations Center (SOC) built on Proxmox, integrating Wazuh SIEM, Splunk, Grafana, MISP, DFIR-IRIS, and Ollama for network monitoring, threat detection, automated triage, and case management.

---

## Infrastructure Overview

| Component | IP Address | Purpose |
|-----------|-----------|---------|
| Proxmox Hypervisor | 192.168.1.10 | Host for all VMs |
| Wazuh SIEM | 192.168.1.20 | Log collection, SIEM, agent management |
| Grafana | 192.168.1.21 | Security dashboards and visualization |
| DFIR-IRIS | 192.168.1.22 | Incident response & case management (replaces TheHive) |
| Splunk Enterprise | 192.168.1.23 | Log analytics, alerting, dashboards |
| MISP | 192.168.1.24 | Threat intelligence platform |
| Ollama | 192.168.1.49 | Local LLM for alert enrichment and triage (runs on Windows desktop — RTX 4070 Ti, 128GB RAM) |
| Windows Desktop Agent | 192.168.1.49 | Wazuh monitored endpoint (jason_win_desktop) |
| Unifi Dream-Wall | 192.168.1.1 | Firewall/gateway, syslog source |

---

## Wazuh SIEM Setup

### Agents
- **Windows Desktop** (192.168.1.49) — jason_win_desktop
- **MacBook** (`dark-ma773rs-MacBook-Pro.local`) — monitored endpoint, Agent ID 002

### Syslog Configuration
Unifi Dream-Wall sends syslog to Wazuh on UDP port 514.

Verify syslog is listening:
```bash
ss -ulnp | grep 514
```

### Archive Logging
Enable archive logging in `/var/ossec/etc/ossec.conf` inside the `<global>` section:
```xml
<logall>yes</logall>
<logall_json>yes</logall_json>
```

Restart Wazuh after changes:
```bash
systemctl restart wazuh-manager
```

Verify logs are flowing:
```bash
tail -f /var/ossec/logs/archives/archives.log
tail -f /var/ossec/logs/archives/archives.json
```

---

## Splunk Enterprise Setup

### Installation
- Splunk Enterprise with 10GB/day developer license
- Installed on dedicated Proxmox VM at 192.168.1.23
- Web UI accessible at `http://192.168.1.23:8000`

### Splunk Universal Forwarder on Wazuh VM

Install the forwarder:
```bash
wget -O splunkforwarder.deb "https://download.splunk.com/products/universalforwarder/releases/9.3.2/linux/splunkforwarder-9.3.2-d8bb32809498-linux-2.6-amd64.deb"
sudo dpkg -i splunkforwarder.deb
sudo /opt/splunkforwarder/bin/splunk start --accept-license
```

Configure forwarding to Splunk:
```bash
sudo /opt/splunkforwarder/bin/splunk add forward-server 192.168.1.23:9997 -auth 'admin:YOUR_PASSWORD'
sudo /opt/splunkforwarder/bin/splunk add monitor /var/ossec/logs/archives/archives.json -index wazuh -sourcetype wazuh-archives -auth 'admin:YOUR_PASSWORD'
sudo /opt/splunkforwarder/bin/splunk restart
```

Fix permissions so splunkfwd user can read Wazuh archives:
```bash
sudo usermod -aG wazuh splunkfwd
sudo /opt/splunkforwarder/bin/splunk restart
```

Verify forwarder is connected:
```bash
sudo /opt/splunkforwarder/bin/splunk list forward-server -auth 'admin:YOUR_PASSWORD'
```

### Splunk Index Configuration
- Index name: `wazuh`
- Sourcetype: `wazuh-archives`
- Receiving port: 9997 (Settings → Forwarding and Receiving → Configure Receiving)

---

## Unifi Firewall Log Field Extraction

### Search Macro
Since Wazuh archives are JSON and `full_log` is a nested field, a search macro is used instead of props/transforms for field extraction.

Create macro at **Settings → Advanced Search → Search Macros → New Search Macro**:

- **Name:** `unifi_fields`
- **Definition:**
```
rex field=full_log "(?i)DESCR=\"(?P<rule_desc>[^\"]*)\".*IN=(?P<interface>\S+).*SRC=(?P<src_ip>\d+\.\d+\.\d+\.\d+)\s+DST=(?P<dst_ip>\d+\.\d+\.\d+\.\d+).*PROTO=(?P<protocol>\S+)\s+SPT=(?P<src_port>\d+)\s+DPT=(?P<dst_port>\d+)"
```

### Usage in Searches
```
index=wazuh sourcetype=wazuh-archives full_log="*Dream-Wall*" | `unifi_fields` | table _time src_ip dst_ip protocol src_port dst_port interface
```

---

## Unifi Firewall Monitor Dashboard

Dashboard built in Splunk at **Search & Reporting → Dashboards → Unifi Firewall Monitor**.

### Panel 1 — Top Source IPs
```
index=wazuh sourcetype=wazuh-archives full_log="*Dream-Wall*" | `unifi_fields` | stats count by src_ip | sort -count | head 10
```

### Panel 2 — Traffic by Protocol (Pie Chart)
```
index=wazuh sourcetype=wazuh-archives full_log="*Dream-Wall*" | `unifi_fields` | stats count by protocol
```

### Panel 3 — Top Destination Ports (Bar Chart)
```
index=wazuh sourcetype=wazuh-archives full_log="*Dream-Wall*" | `unifi_fields` | stats count by dst_port | sort -count | head 10
```

### Panel 4 — Traffic Volume Over Time (Line Chart)
```
index=wazuh sourcetype=wazuh-archives full_log="*Dream-Wall*" | `unifi_fields` | where isnotnull(protocol) | timechart span=5m count by protocol
```

### Panel 5 — Top Destination IPs
```
index=wazuh sourcetype=wazuh-archives full_log="*Dream-Wall*" | `unifi_fields` | where isnotnull(dst_ip) | stats count by dst_ip | sort -count | head 10
```

### Panel 6 — Source IP Geo Map (Cluster Map)
Shows where inbound firewall traffic is originating from. Circles sized by hit volume. Public IP and private ranges filtered out.
```
index=wazuh sourcetype=wazuh-archives full_log="*Dream-Wall*" | `unifi_fields` | where isnotnull(src_ip) | where !match(src_ip, "^192\.168\.") AND !match(src_ip, "^10\.") AND !match(src_ip, "^172\.(1[6-9]|2[0-9]|3[0-1])\.") AND !match(src_ip, "^224\.") AND !match(src_ip, "^239\.") AND !match(src_ip, "^127\.") AND src_ip!="72.66.71.229" | iplocation src_ip | where isnotnull(lat) AND isnotnull(lon) | geostats latfield=lat longfield=lon count globallimit=100
```

### Panel 7 — Top Source Countries (Table)
Shows countries generating the most inbound firewall traffic with unique IP counts. Use this to identify candidates for geo-blocking.
```
index=wazuh sourcetype=wazuh-archives full_log="*Dream-Wall*" | `unifi_fields` | where isnotnull(src_ip) | where !match(src_ip, "^192\.168\.") AND !match(src_ip, "^10\.") AND !match(src_ip, "^172\.(1[6-9]|2[0-9]|3[0-1])\.") AND !match(src_ip, "^224\.") AND !match(src_ip, "^239\.") AND !match(src_ip, "^127\.") AND src_ip!="72.66.71.229" | iplocation src_ip | where isnotnull(Country) | stats count as Hits dc(src_ip) as Unique_IPs by Country | sort -Hits | head 20 | rename Country as "Country" Hits as "Total Hits" Unique_IPs as "Unique Source IPs"
```

### Panel 8 — Top Targeted Ports by Country (Table)
Shows what ports each country is targeting — useful for identifying attack patterns and validating geo-block decisions.
```
index=wazuh sourcetype=wazuh-archives full_log="*Dream-Wall*" | `unifi_fields` | where isnotnull(src_ip) | where !match(src_ip, "^192\.168\.") AND !match(src_ip, "^10\.") AND !match(src_ip, "^172\.(1[6-9]|2[0-9]|3[0-1])\.") AND !match(src_ip, "^224\.") AND !match(src_ip, "^239\.") AND !match(src_ip, "^127\.") AND src_ip!="72.66.71.229" | iplocation src_ip | where isnotnull(Country) | stats count as Hits by Country dst_port protocol | sort -Hits | head 25 | rename Country as "Country" dst_port as "Target Port" protocol as "Protocol" Hits as "Hit Count"
```

### Unifi Geo Blocks Active
Currently blocking inbound traffic from: Iran, Belarus, Iraq, Russia, Ukraine, Syria, Bulgaria, Vietnam, China, Seychelles, Romania, Netherlands, Hong Kong, Egypt, Bolivia, Czech Republic

---

## Windows Endpoint Monitor Dashboard

Dashboard built in Splunk at **Search & Reporting → Dashboards → Windows Endpoint Monitor**.

### Panel 1 — Top Alert Types (Bar Chart)
```
index=wazuh sourcetype=wazuh-archives | spath "agent.name" | search "agent.name"="jason_win_desktop" | spath "rule.description" | stats count by "rule.description" | sort -count | head 10
```

### Panel 2 — Alert Volume Over Time (Line Chart)
```
index=wazuh sourcetype=wazuh-archives | spath "agent.name" | search "agent.name"="jason_win_desktop" | timechart span=1h count
```

### Panel 3 — Registry Changes Over Time (Line Chart)
```
index=wazuh sourcetype=wazuh-archives | spath "agent.name" | search "agent.name"="jason_win_desktop" | spath "rule.description" | search "rule.description"="Registry*" | timechart span=1h count
```

### Panel 4 — Alert Severity Distribution (Pie Chart)
```
index=wazuh sourcetype=wazuh-archives | spath "agent.name" | search "agent.name"="jason_win_desktop" | spath "rule.level" | stats count by "rule.level" | sort "rule.level"
```

### Panel 5 — Recent High Severity Events (Table)
```
index=wazuh sourcetype=wazuh-archives | spath "agent.name" | search "agent.name"="jason_win_desktop" | spath "rule.level" | where 'rule.level' >= 7 | spath "rule.description" | table _time "rule.level" "rule.description" | sort -_time | head 20
```

---

## Splunk Alerts

### Alert 1 — Suspicious Port Traffic Detected
Fires in real-time when traffic hits ports 23 (Telnet), 445 (SMB), or 3389 (RDP).

**Type:** Real-time, Per-Result  
**Severity:** High

**Search:**
```
index=wazuh sourcetype=wazuh-archives full_log="*Dream-Wall*" | `unifi_fields` | where isnotnull(dst_port) | where dst_port IN ("23", "445", "3389") | table _time src_ip dst_ip dst_port protocol
```

### Alert 2 — High Volume Traffic Spike
Fires when a single source IP generates more than 100 connections in a 5 minute window.

**Type:** Scheduled, every 5 minutes  
**Trigger:** Number of results > 0

**Search:**
```
index=wazuh sourcetype=wazuh-archives full_log="*Dream-Wall*" | `unifi_fields` | where isnotnull(src_ip) | bucket _time span=5m | stats count by _time src_ip | where count > 100
```

### Alert 3 — New External IP Detected
Fires hourly when public IPs are seen hitting the firewall.

**Type:** Scheduled, every 1 hour  
**Trigger:** Number of results > 0

**Search:**
```
index=wazuh sourcetype=wazuh-archives full_log="*Dream-Wall*" | `unifi_fields` | where isnotnull(src_ip) | where !match(src_ip, "^192\.168\.") AND !match(src_ip, "^10\.") AND !match(src_ip, "^172\.(1[6-9]|2[0-9]|3[0-1])\.") AND !match(src_ip, "^224\.") AND !match(src_ip, "^239\.") AND !match(src_ip, "^127\.") | iplocation src_ip | table _time src_ip Country City
```

### Alert 5 — Windows Privilege Escalation Detected
Fires when special privileges are assigned to a new logon more than 3 times in 15 minutes on the Windows endpoint.

**Type:** Scheduled, every 15 minutes (`*/15 * * * *`)
**Trigger:** Number of results > 3
**Severity:** High

**Search:**
```
index=wazuh sourcetype=wazuh-archives | spath "agent.name" | search "agent.name"="jason_win_desktop" | spath "rule.description" | search "rule.description"="Special privileges assigned to new logon." | spath "rule.level" | table _time "agent.name" "rule.description" "rule.level"
```

### Alert 6 — Windows Non-Standard Service Account Logon
Fires when a service logon is registered from a non-standard account more than twice in 15 minutes.

**Type:** Scheduled, every 15 minutes (`*/15 * * * *`)
**Trigger:** Number of results > 2
**Severity:** Medium

**Search:**
```
index=wazuh sourcetype=wazuh-archives | spath "agent.name" | search "agent.name"="jason_win_desktop" | spath "rule.description" | search "rule.description"="Service logon event registered from non standard service account." | spath "rule.level" | table _time "agent.name" "rule.description" "rule.level"
```

### Alert 7 — Windows Excessive Registry Changes
Fires when more than 50 registry changes occur in a 15 minute window — potential tampering or malware activity.

**Type:** Scheduled, every 15 minutes (`*/15 * * * *`)
**Trigger:** Number of results > 0
**Severity:** High

**Search:**
```
index=wazuh sourcetype=wazuh-archives | spath "agent.name" | search "agent.name"="jason_win_desktop" | spath "rule.description" | search "rule.description"="Registry Value Integrity Checksum Changed" OR "rule.description"="Registry Key Integrity Checksum Changed" | bucket _time span=15m | stats count by _time | where count > 50
```

### Alert 4 — Wazuh High Severity Alert (Level 12+)
Fires for high severity Wazuh security events.

**Type:** Scheduled, every 5 minutes  
**Search:**
```
index=wazuh sourcetype=wazuh-archives rule.level>=12
```

### Disabling Email on Alerts
All alerts were originally configured with Send Email actions. To disable email on any alert:

1. Go to **Settings → Searches, Reports, and Alerts**
2. Filter by type **Alert**
3. Click **Edit → Edit Alert** on the target alert
4. Under **Trigger Actions**, click the **X** next to **Send Email**
5. Save

Alerts will still appear under **Activity → Triggered Alerts** without sending email.

Alternatively, on the Splunk VM, set `action.email = 0` in each alert stanza in `/opt/splunk/etc/apps/search/local/savedsearches.conf` and restart Splunk.

---

## Email Alerting Configuration

Splunk email alerts via Gmail SMTP. Configure in `/opt/splunk/etc/system/local/alert_actions.conf`:

```ini
[email]
mailserver = smtp.gmail.com:587
use_tls = 1
from = your_email@gmail.com
auth_username = your_email@gmail.com
```

**Note:** Do not store the Gmail App Password in the conf file. Set it through the Splunk UI at **Settings → Server Settings → Email Settings** so it is stored encrypted in Splunk's credential store.

Generate a Gmail App Password at: `https://myaccount.google.com/apppasswords`

---

## Geo IP Lookup — Public IP Filter

Use this filter in any search to exclude private/multicast addresses and only analyze public routable IPs:

```
where !match(dst_ip, "^192\.168\.") AND !match(dst_ip, "^10\.") AND !match(dst_ip, "^172\.(1[6-9]|2[0-9]|3[0-1])\.") AND !match(dst_ip, "^224\.") AND !match(dst_ip, "^239\.") AND !match(dst_ip, "^255\.") AND !match(dst_ip, "^127\.")
```

---

## DFIR-IRIS — Incident Response & Case Management

DFIR-IRIS replaces TheHive as the case management platform. It is 100% open source (created by Airbus Cybersecurity), requires no license, and has native MISP integration built in.

- Web UI: `https://192.168.1.22`
- API base: `https://192.168.1.22/api`

### Installation (on 192.168.1.22 VM)

**Prerequisites:** Docker and Docker Compose installed on the VM.

```bash
git clone https://github.com/dfir-iris/iris-web.git
cd iris-web
git checkout v2.4.27
cp .env.model .env
```

Edit `.env` to set a strong admin password and configure the host IP:
```bash
nano .env
# Set: IRIS_ADM_PASSWORD=YourStrongPassword
# Set: INTERFACE_HTTPS_PORT=443
```

Pull images and start:
```bash
docker compose pull
docker compose up -d
```

On first start, retrieve the generated admin password from logs if not set via env:
```bash
docker compose logs app | grep "create_safe_admin"
```

IRIS runs five containers: `nginx` (reverse proxy), `app` (core), `worker` (job handler), `rabbitmq` (job queue), `db` (PostgreSQL).

### Getting the IRIS API Key

1. Log in at `https://192.168.1.22`
2. Click your username (top right) → **My Settings**
3. Under **API Key**, click **Generate** and copy the key — this is used by all integrations

### IRIS → MISP Integration

IRIS ships with the MISP module pre-installed. To configure it:

1. Go to **Advanced → Modules → IrisMISP**
2. Set the MISP configuration JSON:
```json
{
  "name": "Home_MISP",
  "type": "public",
  "url": ["https://192.168.1.24"],
  "key": ["YOUR_MISP_API_KEY"],
  "ssl": [false]
}
```
3. Enable **Automatic triggers** → on IOC creation
4. Save

With this enabled, any IOC (IP, domain, hash) added to an IRIS case or alert will automatically be looked up against your local MISP instance.

### MISP Daily Feed Refresh

Feeds are automatically refreshed daily at 2am via cron job on the MISP VM (192.168.1.24):

```bash
# Set up with: sudo crontab -e
0 2 * * * docker exec misp-docker-misp-core-1 /var/www/MISP/app/Console/cake Server fetchFeed 1 all >> /var/log/misp-feed-fetch.log 2>&1
```

To manually trigger a feed refresh at any time:
```bash
sudo docker exec misp-docker-misp-core-1 /var/www/MISP/app/Console/cake Server fetchFeed 1 all
```

---

## Ollama — Local LLM for Alert Triage

Ollama runs on the Windows desktop (192.168.1.49) with an RTX 4070 Ti GPU, 128GB RAM, and 24-core Intel CPU. This provides far better performance than running on a VM. All data stays on-premises.

**Active model:** `gpt-oss:20b` — averages ~16 seconds per alert triage. Also available: `mistral-large:latest` (122.6B, slower but more thorough), `qwen2.5-coder:32b`.

### Ollama Network Configuration (Windows Desktop)

Ollama must be configured to accept connections from the network (not just localhost). Set this environment variable on the Windows machine:

- **Variable name:** `OLLAMA_HOST`
- **Variable value:** `0.0.0.0:11434`

Set via: Win+R → `sysdm.cpl` → Environment Variables → System Variables → New. Restart Ollama after setting.

Verify from Wazuh VM:
```bash
curl http://192.168.1.49:11434/api/tags
```

---

## Automated Workflow: Wazuh → Ollama → IRIS → MISP

### Architecture

```
Wazuh Alert (level >= 7)
        │
        ▼
custom-iris.py (Wazuh integration script)
        │
        ├─► Ollama (llama3.1) — enriches alert with:
        │       • Severity classification
        │       • Plain-English triage summary
        │       • Extracted IOCs (IPs, domains, hashes)
        │       • Recommended response actions
        │
        ▼
DFIR-IRIS (creates alert via REST API)
        │
        ▼
IrisMISP Module — auto-enriches IOCs against MISP (192.168.1.24)
```

### Step 1 — Deploy the Integration Script

On the **Wazuh VM (192.168.1.20)**, install the Python dependency and deploy the script:

```bash
pip3 install requests
```

Create the integration script at `/var/ossec/integrations/custom-iris.py`:

```python
#!/usr/bin/env python3
"""
Wazuh → Ollama → DFIR-IRIS integration script.
Place at /var/ossec/integrations/custom-iris.py
chmod 750, chown root:wazuh
"""

import sys
import json
import requests
import logging
from datetime import datetime

# ── Configuration ─────────────────────────────────────────────────────────────
IRIS_URL     = "https://192.168.1.22"
IRIS_API_KEY = "YOUR_IRIS_API_KEY"       # from IRIS My Settings → API Key
IRIS_CUST_ID = 1                          # from IRIS Advanced → Customers

OLLAMA_URL   = "http://192.168.1.49:11434"
OLLAMA_MODEL = "gpt-oss:20b"             # ~16s per alert. Switch to mistral-large:latest for deeper analysis

LOG_FILE     = "/var/ossec/logs/integrations/iris.log"
MIN_LEVEL    = 7                          # only process alerts at this level+
# ──────────────────────────────────────────────────────────────────────────────

logging.basicConfig(
    filename=LOG_FILE,
    level=logging.DEBUG,
    format="%(asctime)s %(levelname)s %(message)s"
)


def read_alert(alert_file: str) -> dict:
    with open(alert_file) as f:
        return json.load(f)


def enrich_with_ollama(alert: dict) -> dict:
    """Send the alert to Ollama and return structured enrichment."""
    rule      = alert.get("rule", {})
    agent     = alert.get("agent", {})
    timestamp = alert.get("timestamp", "")
    full_log  = alert.get("full_log", alert.get("data", {}).get("full_log", ""))

    prompt = f"""You are a SOC analyst. Analyze this Wazuh security alert and respond with ONLY valid JSON.

Alert:
- Time: {timestamp}
- Rule: {rule.get('description', 'N/A')} (ID: {rule.get('id', 'N/A')}, Level: {rule.get('level', 'N/A')})
- Agent: {agent.get('name', 'N/A')} ({agent.get('ip', 'N/A')})
- Log: {str(full_log)[:800]}

Respond with this exact JSON structure:
{{
  "severity": "Critical|High|Medium|Low",
  "summary": "One sentence plain-English description of what happened",
  "iocs": {{"ips": [], "domains": [], "hashes": []}},
  "response": ["action 1", "action 2", "action 3"]
}}"""

    try:
        resp = requests.post(
            f"{OLLAMA_URL}/api/generate",
            json={"model": OLLAMA_MODEL, "prompt": prompt, "stream": False},
            timeout=60
        )
        resp.raise_for_status()
        raw = resp.json().get("response", "{}")
        # Extract JSON block in case model wraps it in markdown
        if "```" in raw:
            raw = raw.split("```")[1].lstrip("json").strip()
        return json.loads(raw)
    except Exception as e:
        logging.warning(f"Ollama enrichment failed: {e}")
        return {
            "severity": "Medium",
            "summary": rule.get("description", "Wazuh alert"),
            "iocs": {"ips": [], "domains": [], "hashes": []},
            "response": ["Investigate manually"]
        }


def severity_to_int(severity: str) -> int:
    return {"critical": 1, "high": 2, "medium": 3, "low": 4}.get(severity.lower(), 3)


def post_to_iris(alert: dict, enrichment: dict) -> bool:
    """Create an alert in DFIR-IRIS via REST API."""
    rule  = alert.get("rule", {})
    agent = alert.get("agent", {})

    ioc_summary = ""
    iocs = enrichment.get("iocs", {})
    if any(iocs.values()):
        parts = []
        if iocs.get("ips"):
            parts.append("IPs: " + ", ".join(iocs["ips"]))
        if iocs.get("domains"):
            parts.append("Domains: " + ", ".join(iocs["domains"]))
        if iocs.get("hashes"):
            parts.append("Hashes: " + ", ".join(iocs["hashes"]))
        ioc_summary = "\n\n**Extracted IOCs:**\n" + "\n".join(parts)

    response_steps = "\n".join(f"- {s}" for s in enrichment.get("response", []))

    description = (
        f"**Wazuh Rule:** {rule.get('description', 'N/A')} "
        f"(ID: {rule.get('id', 'N/A')}, Level: {rule.get('level', 'N/A')})\n"
        f"**Agent:** {agent.get('name', 'N/A')} ({agent.get('ip', 'N/A')})\n\n"
        f"**AI Triage Summary:**\n{enrichment.get('summary', '')}\n\n"
        f"**Recommended Actions:**\n{response_steps}"
        f"{ioc_summary}"
    )

    payload = {
        "alert_title":       f"[{enrichment.get('severity','?')}] {rule.get('description', 'Wazuh Alert')}",
        "alert_description": description,
        "alert_source":      "Wazuh",
        "alert_source_ref":  f"wazuh-rule-{rule.get('id', '0')}",
        "alert_source_link": f"http://192.168.1.20/app/wazuh",
        "alert_severity_id": severity_to_int(enrichment.get("severity", "Medium")),
        "alert_status_id":   2,   # 2 = New
        "alert_customer_id": IRIS_CUST_ID,
        "alert_tags":        f"wazuh,level-{rule.get('level','?')},{agent.get('name','unknown')}",
        "alert_source_event_time": alert.get("timestamp", datetime.utcnow().isoformat()),
    }

    try:
        resp = requests.post(
            IRIS_URL + "/alerts/add",
            headers={
                "Authorization": f"Bearer {IRIS_API_KEY}",
                "Content-Type":  "application/json"
            },
            json=payload,
            timeout=30,
            verify=False
        )
        if resp.status_code in (200, 201):
            logging.info(f"Alert created in IRIS: {resp.json().get('data', {}).get('alert_id')}")
            return True
        else:
            logging.error(f"IRIS API error {resp.status_code}: {resp.text}")
            return False
    except Exception as e:
        logging.error(f"Failed to post to IRIS: {e}")
        return False


def main():
    if len(sys.argv) < 3:
        logging.error("Usage: custom-iris.py <alert_file> <api_key> [hook_url]")
        sys.exit(1)

    alert_file = sys.argv[1]

    try:
        alert = read_alert(alert_file)
    except Exception as e:
        logging.error(f"Could not read alert file {alert_file}: {e}")
        sys.exit(1)

    level = int(alert.get("rule", {}).get("level", 0))
    if level < MIN_LEVEL:
        sys.exit(0)

    logging.info(f"Processing alert: rule {alert.get('rule',{}).get('id')} level {level}")

    enrichment = enrich_with_ollama(alert)
    logging.info(f"Ollama enrichment: severity={enrichment.get('severity')}")

    post_to_iris(alert, enrichment)


if __name__ == "__main__":
    main()
```

Set correct permissions:
```bash
chmod 750 /var/ossec/integrations/custom-iris.py
chown root:wazuh /var/ossec/integrations/custom-iris.py
mkdir -p /var/ossec/logs/integrations
chown -R wazuh:wazuh /var/ossec/logs/integrations
```

### Step 2 — Configure Wazuh to Call the Script

Add the integration block to `/var/ossec/etc/ossec.conf` (before the closing `</ossec_config>` tag):

```xml
<!-- DFIR-IRIS Integration via Ollama Enrichment -->
<integration>
    <name>custom-iris.py</name>
    <hook_url>http://192.168.1.22/api/v2/alerts</hook_url>
    <level>7</level>
    <api_key>YOUR_IRIS_API_KEY</api_key>
    <alert_format>json</alert_format>
</integration>
```

Restart Wazuh manager:
```bash
systemctl restart wazuh-manager
```

### Step 3 — Verify the Pipeline

Monitor the integration log in real time:
```bash
tail -f /var/ossec/logs/integrations/iris.log
```

Trigger a test alert to confirm end-to-end flow:
```bash
# On the Wazuh VM — generates a test authentication failure alert
su - nobody -s /bin/bash -c "echo test" 2>/dev/null || true
```

In IRIS, alerts should appear under **Alerts** with the AI triage summary, severity, and recommended actions pre-populated. IOCs will automatically trigger the MISP enrichment module.

### Step 4 — Configure IRIS to Auto-Escalate to Cases

For high and critical severity alerts, configure IRIS to auto-create a case:

1. Go to **Advanced → Alert Correlation Rules → New Rule**
2. Set condition: **Alert Severity = Critical OR High**
3. Action: **Escalate to case automatically**
4. Assign to your user and set the default case template

---

## Useful Diagnostic Commands

### Wazuh VM (192.168.1.20)
```bash
# Check Wazuh manager status
systemctl status wazuh-manager

# Verify syslog port is listening
ss -ulnp | grep 514

# Check Unifi logs are being received
tcpdump -i any port 514

# Tail archive logs
tail -f /var/ossec/logs/archives/archives.log
tail -f /var/ossec/logs/archives/archives.json

# Check forwarder status
sudo /opt/splunkforwarder/bin/splunk status
sudo /opt/splunkforwarder/bin/splunk list forward-server -auth 'admin:YOUR_PASSWORD'

# Monitor IRIS integration
tail -f /var/ossec/logs/integrations/iris.log

# Check Ollama
systemctl status ollama
ollama list
curl http://localhost:11434/api/tags
```

### Splunk VM (192.168.1.23)
```bash
# Check Splunk status
sudo /opt/splunk/bin/splunk status

# Check email/alert errors
sudo grep -i "email\|smtp\|535\|sendemail" /opt/splunk/var/log/splunk/splunkd.log | tail -20

# Verify props config
sudo /opt/splunk/bin/splunk btool props list wazuh-archives --debug

# Verify transforms config
sudo /opt/splunk/bin/splunk btool transforms list unifi_firewall_fields --debug
```

### DFIR-IRIS VM (192.168.1.22)
```bash
# Check all containers are healthy
cd ~/iris-web && docker compose ps

# View IRIS app logs
docker compose logs -f app

# Restart IRIS
docker compose restart

# Check IRIS is reachable
curl -sk https://192.168.1.22/api/ping
```

---

## Next Steps / Roadmap

- [x] Wazuh SIEM with agents (Windows Desktop, MacBook)
- [x] Unifi Dream-Wall syslog → Wazuh
- [x] Splunk with wazuh index and Unifi Firewall Monitor dashboard
- [x] Splunk alert rules (port scan, traffic spike, new external IP, high severity)
- [x] MISP threat intelligence platform
- [x] DFIR-IRIS deployment (replaced TheHive — no license required, Docker Compose on 192.168.1.22)
- [x] Wazuh → Ollama → IRIS automated triage pipeline (gpt-oss:20b, ~16s per alert)
- [x] End-to-end test confirmed — brute force alerts auto-created in IRIS with AI triage summary and IOC extraction
- [x] MISP module configured in IRIS — auto-enriches IOCs against local MISP instance (use https://192.168.1.24)
- [x] MISP feeds enabled and fetched (CIRCL OSINT, Feodo IP Blocklist, URLHaus, abuse.ch SSL IPBL)
- [x] IrisMISP module patched for PyMISP 2.5+ compatibility (mispclient.py __clean method)
- [x] End-to-end IRIS → MISP enrichment confirmed — Feodo botnet IP returned live threat intel
- [x] Splunk alert email actions removed — alerts log to Triggered Alerts UI only
- [x] IRIS API key rotated after initial setup
- [x] IRIS personal admin account created — do not use default administrator account day-to-day
- [x] IRIS demo case (case_id=1) must remain — it is hardcoded into IRIS startup sequence
- [x] Build Windows Endpoint Monitor dashboard in Splunk (5 panels — alert types, volume, registry changes, severity, high severity table)
- [x] Add Windows endpoint Splunk alerts (privilege escalation, non-standard service logon, excessive registry changes)
- [ ] Integrate MacBook agent data into Splunk dashboards
- [x] Schedule automatic daily MISP feed refresh (cron job at 2am on 192.168.1.24, logs to /var/log/misp-feed-fetch.log)
- [x] Tune Ollama prompt per alert rule category (auth, registry, network, file integrity, privilege escalation) — patch-iris.py in home-soc-lab/
- [x] Harden Grafana — bound to 192.168.1.21 only via http_addr in /etc/grafana/grafana.ini (not exposed to WAN)
- [ ] Build Grafana panels pulling from IRIS API to visualize open cases over time
- [x] Geo map updated — source IP focused, public IP filtered, solid circles instead of pie charts
- [x] Grafana hardened — bound to 192.168.1.21 LAN only via http_addr in /etc/grafana/grafana.ini
- [x] IoT VLAN (192.168.20.0/24) and IoT WiFi created in Unifi with network isolation enabled
- [x] Move Eufy cameras to IoT WiFi (HomeIoT, 192.168.20.x) — isolated from main LAN, internet access confirmed
- [ ] MacBook agent Splunk dashboard — revisit when Mac is online
- [ ] Build Grafana panels pulling from IRIS API to visualize open cases over time
- [ ] Geo map will populate more as external traffic data accumulates over time
- [ ] Build Wazuh native dashboards in OpenSearch Dashboards (see home-soc-lab/wazuh-dashboards.md):
  - [ ] Dashboard 1 — SOC Operations Overview (import: wazuh-dashboard-exports/01-soc-overview.ndjson)
  - [ ] Dashboard 2 — Windows Endpoint: jason_win_desktop (import: 02-windows-endpoint.ndjson)
  - [ ] Dashboard 3 — Authentication Events (import: 03-authentication-events.ndjson)
  - [ ] Dashboard 4 — File Integrity Monitoring (import: 04-file-integrity-monitoring.ndjson)
  - [ ] Dashboard 5 — Network & Unifi Firewall (import: 05-network-firewall.ndjson)
- [ ] Build Grafana dashboards — Phase 2 (see grafana-dashboards.md when created)
