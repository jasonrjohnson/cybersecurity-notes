# Proxmox Home SOC — Security Hardening & Vulnerability Management

Covers: network exposure auditing, Proxmox hardening, VM patch management,
Wazuh vulnerability scanning, and service exposure validation.

---

## Infrastructure Reference

| Host | IP | Services |
|------|----|----------|
| Unifi Dream-Wall | 192.168.1.1 | Firewall, gateway, syslog |
| Proxmox | 192.168.1.10 | Hypervisor (web UI :8006) |
| Wazuh | 192.168.1.20 | SIEM, agents, dashboard |
| Grafana | 192.168.1.21 | Dashboards (:3000) |
| DFIR-IRIS | 192.168.1.22 | Case management (:443) |
| Splunk | 192.168.1.23 | Log analytics (:8000) |
| MISP | 192.168.1.24 | Threat intel (:443) |
| Windows Desktop | 192.168.1.49 | Endpoint + Ollama LLM |

---

## Section 1 — Network Exposure Audit (WAN-Facing Check)

**Goal:** Confirm that none of the lab services are accidentally reachable from the internet.

### 1.1 — Check Unifi Port Forwarding Rules

1. Log into the Unifi Dream-Wall web UI (`https://192.168.1.1`)
2. Go to **Settings → Firewall & Security → Port Forwarding**
3. Verify the list is **completely empty** — no port forwarding rules should exist
4. If any rules exist pointing to 192.168.1.10/20/21/22/23/24, delete them immediately

### 1.2 — Check Unifi WAN Firewall Rules

1. Go to **Settings → Firewall & Security → Firewall Rules**
2. Select the **WAN** tab
3. Verify the default rule is **Block all** inbound on WAN
4. No rules should allow inbound traffic from `0.0.0.0/0` (any) to your internal IPs

### 1.3 — External Port Scan Verification

Run an external scan against your public IP to confirm no services are exposed.

**Option A — Shodan (easiest, no setup):**
1. Go to `https://www.shodan.io`
2. Search for your public IP: type it directly into the search bar
3. If Shodan shows open ports like 8006, 3000, 8000, 443 — those are exposed and need fixing
4. A clean result shows only standard ISP-level ports (or nothing)

**Option B — nmap from a cloud VM or phone hotspot:**
```bash
# Run from a machine NOT on your home network (e.g. a VPS, or tether your phone)
nmap -sV --open -p 80,443,3000,8000,8006,8089,8443,8888,9200,9997 <your_public_ip>
```
All ports should show `filtered` or `closed`. Any `open` result needs immediate investigation.

**To find your public IP:**
```bash
# Run on any VM in your lab
curl -s https://ifconfig.me
```

---

## Section 2 — Proxmox Host Hardening

### 2.1 — Keep Proxmox Updated

SSH into the Proxmox host:
```bash
ssh root@192.168.1.10
```

Update the system:
```bash
apt update && apt full-upgrade -y
apt autoremove -y
```

Check Proxmox version:
```bash
pveversion
```

> Do this at minimum once a month. Subscribe to the Proxmox security mailing list at:
> `https://forum.proxmox.com/forums/proxmox-ve-community-support-forum.5/`

### 2.2 — Restrict Proxmox Web UI to LAN Only

The Proxmox web UI runs on port 8006. Confirm it is not reachable from WAN:

```bash
# On the Proxmox host, check what interface pvebanner is listening on
ss -tlnp | grep 8006
```

Expected output: `0.0.0.0:8006` (binds to all interfaces but should be blocked at the firewall).

Add a Proxmox datacenter firewall rule to make this explicit:

1. In Proxmox web UI: **Datacenter → Firewall → Add rule**
   - Direction: `in`
   - Action: `ACCEPT`
   - Source: `192.168.1.0/24`
   - Destination Port: `8006`
   - Comment: `Allow LAN to Proxmox web UI`
2. Add a second rule:
   - Direction: `in`
   - Action: `DROP`
   - Source: (leave blank = any)
   - Destination Port: `8006`
   - Comment: `Block all other access to web UI`
3. **Datacenter → Firewall → Options** → Set **Firewall** to `Enabled`

### 2.3 — SSH Hardening on Proxmox

```bash
# On Proxmox host
nano /etc/ssh/sshd_config
```

Ensure these values are set:
```
PermitRootLogin prohibit-password     # key-based root only (or set to 'no' and use a sudo user)
PasswordAuthentication no              # disable password login
PubkeyAuthentication yes
MaxAuthTries 3
ClientAliveInterval 300
ClientAliveCountMax 2
AllowUsers root                        # only allow specific users
```

Restart SSH:
```bash
systemctl restart sshd
```

> If you haven't set up SSH keys yet, do so before disabling password auth or you will lock yourself out.

### 2.4 — Enable 2FA on Proxmox Web UI

1. Log into Proxmox web UI
2. Go to **Datacenter → Users → select your user**
3. Click **More → Two-Factor**
4. Enable **TOTP** using an authenticator app (Google Authenticator, Authy, etc.)

### 2.5 — Disable Proxmox Subscription Nag (Optional)

This has no security impact but the nag popup can obscure security warnings:
```bash
sed -i.bak "s/data.status !== 'Active'/false/g" /usr/share/javascript/proxmox-widget-toolkit/proxmoxlib.js
systemctl restart pveproxy
```

---

## Section 3 — VM Patch Management

Run these on each VM: Wazuh (192.168.1.20), Grafana (192.168.1.21),
DFIR-IRIS (192.168.1.22), Splunk (192.168.1.23), MISP (192.168.1.24).

### 3.1 — Enable Automatic Security Updates (Ubuntu VMs)

SSH into each VM and run:

```bash
apt install unattended-upgrades -y
dpkg-reconfigure -plow unattended-upgrades
# Select "Yes" when prompted
```

Verify the configuration:
```bash
cat /etc/apt/apt.conf.d/20auto-upgrades
```

Expected output:
```
APT::Periodic::Update-Package-Lists "1";
APT::Periodic::Unattended-Upgrade "1";
```

Configure what gets auto-upgraded:
```bash
nano /etc/apt/apt.conf.d/50unattended-upgrades
```

Ensure these lines are uncommented:
```
"${distro_id}:${distro_codename}-security";
"${distro_id}ESMApps:${distro_codename}-apps-security";
```

Enable email notifications on upgrade (optional):
```
Unattended-Upgrade::Mail "root";
Unattended-Upgrade::MailReport "on-change";
```

### 3.2 — Manual Monthly Update Procedure

Run on each VM at least once a month:
```bash
apt update && apt upgrade -y && apt autoremove -y
reboot
```

Check if a reboot is required:
```bash
cat /var/run/reboot-required 2>/dev/null && echo "REBOOT NEEDED" || echo "No reboot needed"
```

### 3.3 — Track VM Versions

| VM | OS | Last Updated | Next Update Due |
|----|----|----|---|
| Wazuh | Ubuntu 22.04 | - | Monthly |
| Grafana | Ubuntu 22.04 | - | Monthly |
| DFIR-IRIS | Ubuntu 22.04 | - | Monthly |
| Splunk | Ubuntu 22.04 | - | Monthly |
| MISP | Ubuntu 22.04 | - | Monthly |

> Update this table in this document after each patching session.

---

## Section 4 — Vulnerability Scanning with Wazuh

Wazuh has a built-in **Vulnerability Detector** that cross-references installed packages
against the NVD (National Vulnerability Database) and OS vendor feeds.

### 4.1 — Enable Vulnerability Detector on Wazuh Manager

SSH into the Wazuh server (192.168.1.20):
```bash
ssh wazuh@192.168.1.20
sudo nano /var/ossec/etc/ossec.conf
```

Find the `<vulnerability-detection>` section and set it to enabled:
```xml
<vulnerability-detection>
  <enabled>yes</enabled>
  <index-status>yes</index-status>
  <feed-update-interval>60m</feed-update-interval>
</vulnerability-detection>
```

Restart Wazuh manager:
```bash
sudo systemctl restart wazuh-manager
```

Verify it started scanning:
```bash
sudo tail -f /var/ossec/logs/ossec.log | grep -i vuln
```

### 4.2 — Install Wazuh Agents on All VMs

Every lab VM should have a Wazuh agent so the vulnerability detector can scan their
installed packages. Currently only Windows Desktop and Wazuh itself are monitored.

**For each unmonitored VM (Grafana, DFIR-IRIS, Splunk, MISP):**

SSH into the VM, then run:
```bash
# Add Wazuh repo
curl -s https://packages.wazuh.com/key/GPG-KEY-WAZUH | gpg --no-default-keyring \
  --keyring gnupg-ring:/usr/share/keyrings/wazuh.gpg --import \
  && chmod 644 /usr/share/keyrings/wazuh.gpg

echo "deb [signed-by=/usr/share/keyrings/wazuh.gpg] https://packages.wazuh.com/4.x/apt/ stable main" \
  | tee /etc/apt/sources.list.d/wazuh.list

apt update

# Install the agent — replace MANAGER_IP with 192.168.1.20
WAZUH_MANAGER="192.168.1.20" apt install wazuh-agent -y

# Enable and start
systemctl daemon-reload
systemctl enable wazuh-agent
systemctl start wazuh-agent
```

After installing, verify agent appears in Wazuh dashboard:
1. Go to `https://192.168.1.20` → **Agents**
2. The new VM should appear within a few minutes

**Agent naming convention:**

| VM | Agent Name |
|----|-----------|
| 192.168.1.21 | `grafana-vm` |
| 192.168.1.22 | `dfir-iris-vm` |
| 192.168.1.23 | `splunk-vm` |
| 192.168.1.24 | `misp-vm` |

### 4.3 — Enable File Integrity Monitoring on Each Agent

On each VM, edit the Wazuh agent config to monitor critical directories:
```bash
sudo nano /var/ossec/etc/ossec.conf
```

Add inside the `<syscheck>` block:
```xml
<syscheck>
  <disabled>no</disabled>
  <frequency>43200</frequency>

  <!-- Monitor system binaries and configs -->
  <directories check_all="yes" realtime="yes">/usr/bin,/usr/sbin</directories>
  <directories check_all="yes" realtime="yes">/etc</directories>
  <directories check_all="yes" realtime="yes">/boot</directories>

  <!-- Monitor app-specific config dirs -->
  <directories check_all="yes">/var/ossec/etc</directories>

  <!-- Ignore noisy dirs -->
  <ignore>/etc/mtab</ignore>
  <ignore>/etc/hosts.deny</ignore>
  <ignore>/etc/mail/statistics</ignore>
  <ignore>/etc/random-seed</ignore>
  <ignore>/etc/adjtime</ignore>
  <ignore>/etc/httpd/logs</ignore>
</syscheck>
```

Restart the agent:
```bash
sudo systemctl restart wazuh-agent
```

### 4.4 — View Vulnerability Scan Results in Wazuh Dashboard

1. Log into Wazuh (`https://192.168.1.20`)
2. Go to **Endpoint Security → Vulnerability Detection**
3. Select each agent from the dropdown
4. Review **Critical** and **High** severity CVEs first
5. For each vulnerability:
   - Check if a patch is available (`apt upgrade <package>`)
   - If no patch: check if the service is exposed and consider mitigating controls

### 4.5 — Security Configuration Assessment (SCA)

Wazuh runs CIS Benchmark checks automatically. View results:

1. Go to **Endpoint Security → Configuration Assessment**
2. Select an agent
3. Review failed checks — focus on score below 70%
4. Each failed check has a remediation description — click it for details

Common quick wins:
- Disable unused services (`systemctl disable <service>`)
- Set password policies in `/etc/security/pwquality.conf`
- Enable auditd (`apt install auditd && systemctl enable auditd`)

---

## Section 5 — Service Port Exposure Audit

Verify each VM is only listening on expected ports — nothing extra should be open.

### 5.1 — Expected Listening Ports Per VM

| VM | Expected Ports | Purpose |
|----|---------------|---------|
| Proxmox (192.168.1.10) | 8006/tcp, 22/tcp, 3128/tcp, 5900-5999/tcp | Web UI, SSH, SPICE proxy, VNC/SPICE |
| Wazuh (192.168.1.20) | 443/tcp, 1514/udp, 1515/tcp, 55000/tcp, 514/udp, 22/tcp | Dashboard, agents, enrollment, API, syslog, SSH |
| Grafana (192.168.1.21) | 3000/tcp, 22/tcp | Dashboard, SSH |
| DFIR-IRIS (192.168.1.22) | 443/tcp, 22/tcp | Web UI, SSH |
| Splunk (192.168.1.23) | 8000/tcp, 8089/tcp, 9997/tcp, 22/tcp | Web, management, forwarder, SSH |
| MISP (192.168.1.24) | 443/tcp, 22/tcp | Web UI, SSH |

### 5.2 — Audit Commands (Run on Each VM)

SSH into each VM and run:
```bash
# Show all listening TCP and UDP ports
ss -tlnup

# Show only external-facing (non-loopback) listeners
ss -tlnup | grep -v '127.0.0.1\|::1'

# List processes behind each port
ss -tlnup | awk 'NR>1 {print $5, $7}'
```

Compare the output to the expected ports table above.

**Any unexpected port = investigate immediately:**
```bash
# Find what process owns an unexpected port (e.g. port 9999)
ss -tlnup | grep :9999
lsof -i :9999
```

### 5.3 — Nmap Scan from Wazuh (Internal Scan)

Run from the Wazuh VM to scan all lab hosts internally:
```bash
sudo apt install nmap -y

# Scan all lab hosts for open ports
nmap -sV -p 1-65535 --open 192.168.1.10 192.168.1.20 192.168.1.21 \
  192.168.1.22 192.168.1.23 192.168.1.24 -oN /tmp/lab-port-scan.txt

# View results
cat /tmp/lab-port-scan.txt
```

Compare results against the expected ports table. Flag anything not listed.

### 5.4 — Disable Unnecessary Services on Each VM

```bash
# List all enabled services
systemctl list-unit-files --state=enabled

# Common services to disable if not needed
systemctl disable --now cups          # printing
systemctl disable --now avahi-daemon  # mDNS/Bonjour
systemctl disable --now bluetooth
systemctl disable --now snapd         # if not using snap packages
```

---

## Section 6 — Ongoing Security Monitoring

### 6.1 — Wazuh Alerts to Watch For

These Wazuh rule IDs are critical for lab security:

| Rule ID | Description | Action |
|---------|-------------|--------|
| 5710 | SSH authentication failure | Monitor for brute force |
| 5720 | Multiple SSH auth failures | Block source IP |
| 591 | New process or service installed | Verify it was intentional |
| 550 | File integrity change in /etc | Verify change was authorized |
| 554 | New file created in monitored dir | Verify source |
| 80792 | Vulnerability detected (critical) | Patch immediately |
| 80700 | Vulnerability detected (high) | Patch within 7 days |

### 6.2 — Monthly Security Checklist

Run through this checklist once a month:

**Network:**
- [ ] Check Unifi port forwarding — should be empty
- [ ] Run external scan (Shodan or nmap from external IP)
- [ ] Review Unifi firewall logs for unusual WAN inbound attempts

**Proxmox:**
- [ ] `apt update && apt full-upgrade` on Proxmox host
- [ ] Review Proxmox audit log: **Datacenter → Tasks**
- [ ] Verify no new VMs or containers were created unexpectedly

**VMs:**
- [ ] `apt update && apt upgrade` on all 5 VMs
- [ ] Check for reboot-required on each VM
- [ ] Verify all Wazuh agents are active and connected

**Wazuh:**
- [ ] Review Vulnerability Detection dashboard — patch Criticals
- [ ] Review SCA scores — address any new failures
- [ ] Check Wazuh alerts for rule 550/554 (FIM) changes
- [ ] Verify archive log rotation is healthy: `du -sh /var/ossec/logs/archives/`

**Credentials:**
- [ ] Rotate any API keys older than 90 days (IRIS API key, Wazuh API)
- [ ] Review user accounts on each VM: `cat /etc/passwd | grep -v nologin`
- [ ] Verify no unauthorized SSH keys: `cat ~/.ssh/authorized_keys`

### 6.3 — Log Retention Check

Ensure logs aren't filling disks:
```bash
# Check disk usage on Wazuh (archives can grow large)
df -h
du -sh /var/ossec/logs/archives/

# Check Wazuh log rotation config
cat /etc/logrotate.d/wazuh

# Check Splunk index sizes
# In Splunk UI: Settings → Indexes → review Size column
```

---

## Section 7 — Incident Response — If Something Looks Exposed

If you discover a service is reachable from the internet:

### Immediate Steps:
1. **Block at firewall first** — add a WAN DROP rule in Unifi immediately
2. **Check access logs** for that service to see if anyone connected:
   ```bash
   # For nginx-based services (IRIS, MISP)
   tail -200 /var/log/nginx/access.log | grep -v "192.168."

   # For Grafana
   journalctl -u grafana-server --since "7 days ago" | grep -v "192.168."

   # For Splunk
   tail -200 /opt/splunk/var/log/splunk/web_access.log | grep -v "192.168."
   ```
3. **Check Wazuh alerts** for the affected VM for the past 7 days
4. **Create a case in DFIR-IRIS** to track the investigation
5. **Rotate all credentials** for the exposed service
6. **Snapshot the VM** in Proxmox before making changes (preserves forensic state)
   - Proxmox web UI → select VM → Snapshots → Take Snapshot
7. After securing, run an nmap scan to verify port is no longer accessible

---

## Next Steps

- [ ] Install Wazuh agents on Grafana, DFIR-IRIS, Splunk, MISP VMs
- [ ] Enable Vulnerability Detector in Wazuh manager config
- [ ] Run first internal nmap scan and compare against expected ports table
- [ ] Run external scan against public IP (Shodan)
- [ ] Enable unattended-upgrades on all VMs
- [ ] Enable Proxmox datacenter firewall
- [ ] Add Proxmox 2FA
