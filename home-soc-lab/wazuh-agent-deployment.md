# Wazuh Agent Deployment — All Lab VMs

Deploy Wazuh agents to every unmonitored VM so the Wazuh manager can collect
logs, run vulnerability scans, and monitor file integrity on each host.

**Wazuh Manager:** 192.168.1.20  
**Wazuh Version:** 4.14.3  

---

## VM Deployment Status

| VM | IP | Agent Name | Status |
|----|----|-----------|--------|
| Grafana | 192.168.1.21 | `grafana-vm` | **Done** — Agent ID 003 |
| DFIR-IRIS | 192.168.1.22 | `dfir-iris-vm` | **Done** — Agent ID 004 |
| Splunk | 192.168.1.23 | `splunk-vm` | **Done** — Agent ID 005 |
| MISP | 192.168.1.24 | `misp-vm` | **Done** — Agent ID 006 |

> Update each row to **Done** and add the agent ID shown in the Wazuh dashboard after each install.

---

## Prerequisites

Before starting, verify the Wazuh manager is healthy:
```bash
ssh wazuh@192.168.1.20
sudo systemctl status wazuh-manager --no-pager | head -5
```

Expected: `Active: active (running)`

Also verify port 1515 (agent enrollment) is listening:
```bash
ss -tlnp | grep 1515
```

Expected: a line showing `0.0.0.0:1515`

---

## How to Connect to Each VM

All VMs are accessed via the **Proxmox web console** or SSH from your local machine.

**Via Proxmox web console:**
1. Go to `https://192.168.1.10:8006`
2. Click the VM in the left panel
3. Click **Console** (top of the right panel)
4. Log in as `root`

**Via SSH (if enabled):**
```bash
ssh root@192.168.1.21   # replace IP per VM
```

> Note: Grafana VM may require Proxmox console access — SSH was unreliable in earlier sessions.

---

## VM 1 — Grafana (192.168.1.21)

### Step 1 — Connect to the VM

Open the Proxmox console for the Grafana VM, or:
```bash
ssh root@192.168.1.21
```

### Step 2 — Verify internet / manager connectivity

```bash
# Confirm the VM can reach the Wazuh manager
ping -c 3 192.168.1.20

# Confirm internet access (needed to download the package)
curl -s https://packages.wazuh.com/key/GPG-KEY-WAZUH | head -1
```

Expected: `-----BEGIN PGP PUBLIC KEY BLOCK-----`  
If no response, check DNS and gateway: `cat /etc/resolv.conf` and `ip route`

### Step 3 — Add the Wazuh GPG key

```bash
curl -s https://packages.wazuh.com/key/GPG-KEY-WAZUH | gpg --no-default-keyring \
  --keyring gnupg-ring:/usr/share/keyrings/wazuh.gpg --import \
  && chmod 644 /usr/share/keyrings/wazuh.gpg
```

Expected output: `gpg: key ....: public key "Wazuh.com (..." imported`

### Step 4 — Add the Wazuh apt repository

```bash
echo "deb [signed-by=/usr/share/keyrings/wazuh.gpg] https://packages.wazuh.com/4.x/apt/ stable main" \
  | tee /etc/apt/sources.list.d/wazuh.list
```

Expected output: the line echoed back to terminal.

### Step 5 — Update package lists

```bash
apt-get update
```

Confirm no errors. You should see `wazuh.list` appear in the update output.

### Step 6 — Install the Wazuh agent

```bash
WAZUH_MANAGER="192.168.1.20" \
WAZUH_AGENT_NAME="grafana-vm" \
apt-get install wazuh-agent -y
```

This installs the agent AND automatically registers it with the Wazuh manager.  
Wait for `Setting up wazuh-agent` to complete.

### Step 7 — Enable and start the agent

```bash
systemctl daemon-reload
systemctl enable wazuh-agent
systemctl start wazuh-agent
```

### Step 8 — Verify the agent is running

```bash
systemctl status wazuh-agent --no-pager
```

Expected: `Active: active (running)`

Also check the agent log for a successful connection:
```bash
tail -20 /var/ossec/logs/ossec.log
```

Look for lines like:
```
wazuh-agentd: INFO: Using agent ID: <number>
wazuh-agentd: INFO: Connected to enrollment service at '192.168.1.20:1515'
```

### Step 9 — Verify in Wazuh Dashboard

1. Open `https://192.168.1.20` in your browser
2. Go to **Agents** in the left sidebar
3. Look for `grafana-vm` — it should appear within 1-2 minutes
4. Status should be **Active** (green dot)
5. Note the Agent ID shown — record it below

**Grafana VM Agent ID:** ___________  
**Date installed:** ___________

### Step 10 — Pin the agent version (prevent accidental upgrade)

```bash
echo "wazuh-agent hold" | dpkg --set-selections
```

This prevents `apt upgrade` from upgrading the agent independently of the manager.

---

## VM 2 — DFIR-IRIS (192.168.1.22)

### Step 1 — Connect to the VM

```bash
ssh root@192.168.1.22
```

Or use the Proxmox console.

### Step 2 — Verify connectivity

```bash
ping -c 3 192.168.1.20
curl -s https://packages.wazuh.com/key/GPG-KEY-WAZUH | head -1
```

### Step 3 — Add GPG key

```bash
curl -s https://packages.wazuh.com/key/GPG-KEY-WAZUH | gpg --no-default-keyring \
  --keyring gnupg-ring:/usr/share/keyrings/wazuh.gpg --import \
  && chmod 644 /usr/share/keyrings/wazuh.gpg
```

### Step 4 — Add Wazuh repository

```bash
echo "deb [signed-by=/usr/share/keyrings/wazuh.gpg] https://packages.wazuh.com/4.x/apt/ stable main" \
  | tee /etc/apt/sources.list.d/wazuh.list
```

### Step 5 — Update package lists

```bash
apt-get update
```

### Step 6 — Install the agent

```bash
WAZUH_MANAGER="192.168.1.20" \
WAZUH_AGENT_NAME="dfir-iris-vm" \
apt-get install wazuh-agent -y
```

### Step 7 — Enable and start

```bash
systemctl daemon-reload
systemctl enable wazuh-agent
systemctl start wazuh-agent
```

### Step 8 — Verify running

```bash
systemctl status wazuh-agent --no-pager
tail -20 /var/ossec/logs/ossec.log
```

### Step 9 — Add IRIS-specific FIM paths

DFIR-IRIS has application directories worth monitoring. Add these to the agent config:

```bash
nano /var/ossec/etc/ossec.conf
```

Inside the `<syscheck>` block, add:
```xml
<directories check_all="yes" realtime="yes">/etc/iris</directories>
<directories check_all="yes" realtime="yes">/opt/iris</directories>
<directories check_all="yes">/var/log/nginx</directories>
```

Save and restart the agent:
```bash
systemctl restart wazuh-agent
```

### Step 10 — Verify in Dashboard

1. Go to `https://192.168.1.20` → **Agents**
2. Confirm `dfir-iris-vm` appears as **Active**

**DFIR-IRIS Agent ID:** ___________  
**Date installed:** ___________

### Step 11 — Pin agent version

```bash
echo "wazuh-agent hold" | dpkg --set-selections
```

---

## VM 3 — Splunk (192.168.1.23)

### Step 1 — Connect to the VM

```bash
ssh root@192.168.1.23
```

Or use the Proxmox console.

### Step 2 — Verify connectivity

```bash
ping -c 3 192.168.1.20
curl -s https://packages.wazuh.com/key/GPG-KEY-WAZUH | head -1
```

### Step 3 — Add GPG key

```bash
curl -s https://packages.wazuh.com/key/GPG-KEY-WAZUH | gpg --no-default-keyring \
  --keyring gnupg-ring:/usr/share/keyrings/wazuh.gpg --import \
  && chmod 644 /usr/share/keyrings/wazuh.gpg
```

### Step 4 — Add Wazuh repository

```bash
echo "deb [signed-by=/usr/share/keyrings/wazuh.gpg] https://packages.wazuh.com/4.x/apt/ stable main" \
  | tee /etc/apt/sources.list.d/wazuh.list
```

### Step 5 — Update package lists

```bash
apt-get update
```

### Step 6 — Install the agent

```bash
WAZUH_MANAGER="192.168.1.20" \
WAZUH_AGENT_NAME="splunk-vm" \
apt-get install wazuh-agent -y
```

### Step 7 — Enable and start

```bash
systemctl daemon-reload
systemctl enable wazuh-agent
systemctl start wazuh-agent
```

### Step 8 — Verify running

```bash
systemctl status wazuh-agent --no-pager
tail -20 /var/ossec/logs/ossec.log
```

### Step 9 — Add Splunk-specific FIM paths

Splunk has critical directories worth monitoring for tampering:

```bash
nano /var/ossec/etc/ossec.conf
```

Inside the `<syscheck>` block, add:
```xml
<directories check_all="yes" realtime="yes">/opt/splunk/etc/system/local</directories>
<directories check_all="yes" realtime="yes">/opt/splunk/etc/apps</directories>
<directories check_all="yes">/opt/splunk/var/log/splunk</directories>
```

Save and restart:
```bash
systemctl restart wazuh-agent
```

### Step 10 — Verify in Dashboard

1. Go to `https://192.168.1.20` → **Agents**
2. Confirm `splunk-vm` appears as **Active**

**Splunk Agent ID:** ___________  
**Date installed:** ___________

### Step 11 — Pin agent version

```bash
echo "wazuh-agent hold" | dpkg --set-selections
```

---

## VM 4 — MISP (192.168.1.24)

### Step 1 — Connect to the VM

```bash
ssh root@192.168.1.24
```

Or use the Proxmox console.

### Step 2 — Verify connectivity

```bash
ping -c 3 192.168.1.20
curl -s https://packages.wazuh.com/key/GPG-KEY-WAZUH | head -1
```

### Step 3 — Add GPG key

```bash
curl -s https://packages.wazuh.com/key/GPG-KEY-WAZUH | gpg --no-default-keyring \
  --keyring gnupg-ring:/usr/share/keyrings/wazuh.gpg --import \
  && chmod 644 /usr/share/keyrings/wazuh.gpg
```

### Step 4 — Add Wazuh repository

```bash
echo "deb [signed-by=/usr/share/keyrings/wazuh.gpg] https://packages.wazuh.com/4.x/apt/ stable main" \
  | tee /etc/apt/sources.list.d/wazuh.list
```

### Step 5 — Update package lists

```bash
apt-get update
```

### Step 6 — Install the agent

```bash
WAZUH_MANAGER="192.168.1.20" \
WAZUH_AGENT_NAME="misp-vm" \
apt-get install wazuh-agent -y
```

### Step 7 — Enable and start

```bash
systemctl daemon-reload
systemctl enable wazuh-agent
systemctl start wazuh-agent
```

### Step 8 — Verify running

```bash
systemctl status wazuh-agent --no-pager
tail -20 /var/ossec/logs/ossec.log
```

### Step 9 — Add MISP-specific FIM paths

MISP stores threat intel data and config worth monitoring:

```bash
nano /var/ossec/etc/ossec.conf
```

Inside the `<syscheck>` block, add:
```xml
<directories check_all="yes" realtime="yes">/var/www/MISP/app/Config</directories>
<directories check_all="yes" realtime="yes">/etc/apache2</directories>
<directories check_all="yes">/var/www/MISP/app/tmp/logs</directories>
```

Save and restart:
```bash
systemctl restart wazuh-agent
```

### Step 10 — Verify in Dashboard

1. Go to `https://192.168.1.20` → **Agents**
2. Confirm `misp-vm` appears as **Active**

**MISP Agent ID:** ___________  
**Date installed:** ___________

### Step 11 — Pin agent version

```bash
echo "wazuh-agent hold" | dpkg --set-selections
```

---

## Post-Deployment Verification

After all 4 agents are installed, run this verification checklist:

### All agents visible in dashboard

1. Go to `https://192.168.1.20` → **Agents**
2. You should see all agents listed — confirm all show **Active** status:

| Agent Name | IP | Agent ID | Status |
|-----------|-----|---------|--------|
| `wazuh` (manager) | 192.168.1.20 | 000 | Active |
| `jason_win_desktop` | 192.168.1.49 | 001 | Active |
| `dark-ma773rs-MacBook-Pro.local` | — | 002 | Active |
| `grafana-vm` | 192.168.1.21 | 003 | Active |
| `dfir-iris-vm` | 192.168.1.22 | 004 | Active |
| `splunk-vm` | 192.168.1.23 | 005 | Active |
| `misp-vm` | 192.168.1.24 | 006 | Active |

### Enable Vulnerability Detector on Wazuh Manager

Now that all agents are enrolled, enable the vulnerability scanner:

```bash
ssh wazuh@192.168.1.20
sudo nano /var/ossec/etc/ossec.conf
```

Find (or add) the `<vulnerability-detection>` block:
```xml
<vulnerability-detection>
  <enabled>yes</enabled>
  <index-status>yes</index-status>
  <feed-update-interval>60m</feed-update-interval>
</vulnerability-detection>
```

Restart the manager:
```bash
sudo systemctl restart wazuh-manager
```

Wait 5–10 minutes, then go to:
**Wazuh Dashboard → Endpoint Security → Vulnerability Detection**

Select each agent from the dropdown — CVEs will begin populating.

### Confirm FIM baseline is captured

After agents are running for the first time, Wazuh performs an initial FIM scan
(baseline). You can verify it ran:

```bash
# On Wazuh manager — check FIM events for a specific agent
sudo grep "syscheck" /var/ossec/logs/ossec.log | tail -10
```

Or in the dashboard: **Endpoint Security → File Integrity Monitoring → select agent**

### Confirm SCA policies are running

**Wazuh Dashboard → Endpoint Security → Configuration Assessment → select agent**

The first SCA scan runs within a few minutes of agent enrollment. You will see
a CIS benchmark score (0–100%) for each VM. Aim for above 70%.

---

## Troubleshooting

### Agent shows "Never connected" in dashboard

The agent installed but never reached the manager. Check:

```bash
# On the agent VM
tail -30 /var/ossec/logs/ossec.log
```

Common causes:
- Firewall blocking port 1514 or 1515 between VM and Wazuh
- Wrong WAZUH_MANAGER IP used at install time

Fix wrong manager IP:
```bash
nano /var/ossec/etc/ossec.conf
```

Find `<server>` block and set:
```xml
<server>
  <address>192.168.1.20</address>
  <port>1514</port>
  <protocol>tcp</protocol>
</server>
```

Restart agent:
```bash
systemctl restart wazuh-agent
```

### Agent shows "Disconnected"

Agent was connected but lost contact. Check:
```bash
# On the agent VM
systemctl status wazuh-agent
ping -c 3 192.168.1.20
```

If the service stopped, restart it:
```bash
systemctl start wazuh-agent
```

### "GPG error: The following signatures couldn't be verified"

The GPG key step failed. Re-run Step 3 manually and confirm the key file exists:
```bash
ls -la /usr/share/keyrings/wazuh.gpg
```

If missing, re-run the curl command from Step 3.

### Package not found after apt-get update

The repo line wasn't added correctly. Check:
```bash
cat /etc/apt/sources.list.d/wazuh.list
```

Expected:
```
deb [signed-by=/usr/share/keyrings/wazuh.gpg] https://packages.wazuh.com/4.x/apt/ stable main
```

If the file is empty or wrong, re-run Step 4 and then `apt-get update` again.

---

## Completion Log

| VM | Agent Name | Agent ID | Date | Installed By |
|----|-----------|---------|------|-------------|
| Grafana (192.168.1.21) | `grafana-vm` | 003 | Feb 23, 2026 | admin |
| DFIR-IRIS (192.168.1.22) | `dfir-iris-vm` | 004 | Feb 23, 2026 | admin |
| Splunk (192.168.1.23) | `splunk-vm` | 005 | Feb 23, 2026 | admin |
| MISP (192.168.1.24) | `misp-vm` | 006 | Feb 23, 2026 | admin |
