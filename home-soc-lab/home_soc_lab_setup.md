# Home SOC & Cyber Lab Setup Guide
### Proxmox-Based Security Operations Stack on Gaming Laptop Hardware

---

## Table of Contents

1. [Hardware Overview](#hardware-overview)
2. [Architecture Overview](#architecture-overview)
3. [Phase 1 – Proxmox Installation](#phase-1--proxmox-installation)
4. [Phase 2 – Network Configuration](#phase-2--network-configuration)
5. [Phase 3 – Wazuh SIEM](#phase-3--wazuh-siem)
6. [Phase 4 – Unifi Log Integration](#phase-4--unifi-log-integration)
7. [Phase 5 – Grafana & Loki](#phase-5--grafana--loki)
8. [Phase 6 – TheHive & Cortex](#phase-6--thehive--cortex)
9. [Phase 7 – MISP Threat Intelligence](#phase-7--misp-threat-intelligence)
10. [Phase 8 – OpenCTI (Optional Alternative to MISP)](#phase-8--opencti-optional-alternative-to-misp)
11. [Phase 9 – Adversary Simulation with Atomic Red Team](#phase-9--adversary-simulation-with-atomic-red-team)
12. [Phase 10 – Local LLM with Ollama (GPU-Accelerated)](#phase-10--local-llm-with-ollama-gpu-accelerated)
13. [Phase 11 – Endpoint Agents](#phase-11--endpoint-agents)
14. [Resource Allocation Summary](#resource-allocation-summary)
15. [Storage Layout](#storage-layout)
16. [Maintenance & Upkeep](#maintenance--upkeep)
17. [References & Community Resources](#references--community-resources)

---

## Hardware Overview

| Component | Spec |
|-----------|------|
| CPU | Intel (generation TBD) |
| RAM | 32 GB |
| Storage | 3–4 TB SSD |
| GPU | NVIDIA (CUDA-capable) |
| OS Host | Proxmox VE (bare metal) |
| Form Factor | Laptop |

**Laptop-specific considerations:**
- Configure lid-close behavior to keep the system running (covered in Phase 1)
- Monitor thermals — sustained server workloads differ from gaming sessions
- Built-in battery provides natural UPS protection
- Use a laptop cooling pad for sustained operation

---

## Architecture Overview

```
┌─────────────────────────────────────────────────────────────┐
│                     PROXMOX VE HOST                         │
│                                                             │
│  ┌─────────────┐  ┌──────────────┐  ┌───────────────────┐  │
│  │   Wazuh     │  │  TheHive +   │  │   MISP or         │  │
│  │   SIEM      │  │  Cortex      │  │   OpenCTI         │  │
│  │  (8GB RAM)  │  │  (4GB RAM)   │  │   (4GB RAM)       │  │
│  └──────┬──────┘  └──────┬───────┘  └─────────┬─────────┘  │
│         │                │                     │             │
│  ┌──────▼──────────────────────────────────────▼─────────┐  │
│  │              Grafana + Loki  (2GB RAM)                │  │
│  └───────────────────────────────────────────────────────┘  │
│                                                             │
│  ┌─────────────┐  ┌──────────────┐  ┌───────────────────┐  │
│  │  Ollama LLM │  │  Windows VM  │  │  Atomic Red Team  │  │
│  │  (GPU Pass) │  │  (Endpoint)  │  │  / Caldera        │  │
│  │  (4GB RAM)  │  │  (4GB RAM)   │  │   (2GB RAM)       │  │
│  └─────────────┘  └──────────────┘  └───────────────────┘  │
└─────────────────────────────────────────────────────────────┘
                           │
                    ┌──────▼──────┐
                    │  Unifi OS   │
                    │  Syslog +   │
                    │  API Feed   │
                    └─────────────┘
```

**Total estimated RAM usage at full load:** ~28 GB (leaves ~4 GB for Proxmox host overhead)

---

## Phase 1 – Proxmox Installation

### 1.1 Download and Create Bootable USB

1. Download the latest Proxmox VE ISO from [https://www.proxmox.com/en/downloads](https://www.proxmox.com/en/downloads)
2. Flash to a USB drive (8GB minimum) using one of the following tools:
   - **Rufus** (Windows) — use DD mode when prompted
   - **Balena Etcher** (cross-platform) — straightforward, recommended
   - **dd** (Linux/macOS): `sudo dd bs=4M if=proxmox-ve_*.iso of=/dev/sdX status=progress`

### 1.2 BIOS/UEFI Configuration

Before booting the installer, enter BIOS/UEFI and configure:

- **Enable virtualization:** Intel VT-x and VT-d (required for Proxmox)
- **Enable IOMMU:** Required for GPU passthrough to Ollama VM later
- **Disable Secure Boot:** Proxmox may not boot with Secure Boot enabled
- **Set USB as primary boot device**
- **Disable Fast Boot**

### 1.3 Proxmox Installation

Boot from the USB and follow the installer:

1. Select **Install Proxmox VE (Graphical)**
2. Accept the EULA
3. **Target disk:** Select your SSD — the installer will partition it automatically. See [Storage Layout](#storage-layout) for partition recommendations.
4. **Locale/timezone:** Set appropriately
5. **Password:** Set a strong root password — this is your hypervisor root
6. **Network configuration:**
   - Hostname: something like `proxmox-lab.local` or `homelab.local`
   - IP: Assign a static IP on your home network (e.g., `192.168.1.10/24`)
   - Gateway: Your router IP (e.g., `192.168.1.1`)
   - DNS: `8.8.8.8` or your Unifi gateway IP if you use local DNS
7. Complete installation and reboot — remove USB when prompted

### 1.4 First Boot Configuration

Access the Proxmox web UI from another machine: `https://192.168.1.10:8006`

Login with `root` and the password you set. Accept the self-signed certificate warning.

**Disable the subscription nag (no-subscription repo):**

```bash
# SSH into Proxmox or use the shell in the web UI
# Remove enterprise repo
rm /etc/apt/sources.list.d/pve-enterprise.list

# Add no-subscription repo
echo "deb http://download.proxmox.com/debian/pve bookworm pve-no-subscription" \
  > /etc/apt/sources.list.d/pve-no-subscription.list

# Update
apt update && apt dist-upgrade -y
```

**Configure lid-close behavior (critical for laptop use):**

```bash
# Edit logind config
nano /etc/systemd/logind.conf

# Set the following lines (uncomment and change):
HandleLidSwitch=ignore
HandleLidSwitchExternalPower=ignore
HandleLidSwitchDocked=ignore

# Restart logind
systemctl restart systemd-logind
```

**Enable IOMMU for GPU passthrough (required for Ollama phase):**

```bash
# Edit GRUB
nano /etc/default/grub

# Change this line:
GRUB_CMDLINE_LINUX_DEFAULT="quiet"
# To:
GRUB_CMDLINE_LINUX_DEFAULT="quiet intel_iommu=on iommu=pt"

# Update GRUB
update-grub

# Add kernel modules
echo "vfio" >> /etc/modules
echo "vfio_iommu_type1" >> /etc/modules
echo "vfio_pci" >> /etc/modules
echo "vfio_virqfd" >> /etc/modules

# Rebuild initramfs
update-initramfs -u -k all

# Reboot
reboot
```

---

## Phase 2 – Network Configuration

### 2.1 Proxmox Network Bridges

Proxmox creates a default bridge (`vmbr0`) during installation. This is sufficient for basic operation. All VMs and containers will share this bridge and communicate with your physical network.

If you want an isolated internal lab network (recommended for the adversary simulation VM):

1. In the Proxmox web UI go to **Node → Network → Create → Linux Bridge**
2. Create `vmbr1` with no IP assigned — this will be an isolated internal network
3. Assign your adversary simulation VM and a target VM to `vmbr1` only so simulated attacks cannot reach your real network

### 2.2 Static IP Reservations

In your Unifi controller, assign static DHCP reservations for each VM/container IP. This makes log correlation and management much simpler.

Suggested IP scheme (adjust to your subnet):

| Service | Suggested IP |
|---------|-------------|
| Proxmox Host | 192.168.1.10 |
| Wazuh | 192.168.1.20 |
| Grafana/Loki | 192.168.1.21 |
| TheHive | 192.168.1.22 |
| Cortex | 192.168.1.23 |
| MISP / OpenCTI | 192.168.1.24 |
| Ollama | 192.168.1.25 |
| Windows VM | 192.168.1.30 |

---

## Phase 3 – Wazuh SIEM

Wazuh is the core of the stack — it handles log ingestion, parsing, correlation, alerting, and has built-in detection rules for common attack patterns. It consists of three components: the **Manager** (analysis engine), the **Indexer** (Elasticsearch-based storage), and the **Dashboard** (Kibana-based UI).

### 3.1 Deploy Wazuh Using the Official OVA

The easiest method for home lab use is the all-in-one OVA:

1. Download the Wazuh OVA from [https://documentation.wazuh.com/current/deployment-options/virtual-machine/virtual-machine.html](https://documentation.wazuh.com/current/deployment-options/virtual-machine/virtual-machine.html)
2. In Proxmox web UI: **Create VM → Import from OVA** (or use the CLI method below)

```bash
# Copy OVA to Proxmox host
scp wazuh-*.ova root@192.168.1.10:/tmp/

# Extract OVA (it's a tar archive)
cd /tmp
tar xvf wazuh-*.ova

# Convert VMDK to qcow2
qemu-img convert -f vmdk -O qcow2 wazuh-*.vmdk /var/lib/vz/images/100/wazuh.qcow2

# Create VM in Proxmox (adjust RAM/CPU as needed)
qm create 100 --name wazuh --memory 8192 --cores 4 --net0 virtio,bridge=vmbr0
qm importdisk 100 /var/lib/vz/images/100/wazuh.qcow2 local-lvm
qm set 100 --scsihw virtio-scsi-pci --scsi0 local-lvm:vm-100-disk-0
qm set 100 --boot c --bootdisk scsi0
qm start 100
```

### 3.2 Initial Wazuh Configuration

Access the Wazuh dashboard at `https://192.168.1.20` (or the IP you assigned).

Default credentials (change immediately):
- Username: `admin`
- Password: `admin` (or check the OVA documentation for the current default)

**Change default passwords:**

```bash
# SSH into Wazuh VM
ssh wazuh@192.168.1.20

# Change dashboard admin password
/usr/share/wazuh-indexer/plugins/opensearch-security/tools/wazuh-passwords-tool.sh \
  --change-all
```

### 3.3 Wazuh Tuning for Home Lab

Out of the box Wazuh is noisy. Before connecting real data sources, tune the alert thresholds:

```bash
# Edit the ossec.conf on the Wazuh manager
nano /var/ossec/etc/ossec.conf
```

Key settings to adjust:

```xml
<!-- Increase alert level threshold to reduce noise -->
<alerts>
  <log_alert_level>6</log_alert_level>  <!-- default is 3, raise to 5-7 -->
  <email_alert_level>12</email_alert_level>
</alerts>
```

**Create local rules to suppress known false positives** in `/var/ossec/etc/rules/local_rules.xml`:

```xml
<group name="local,syslog,">

  <!-- Example: suppress Unifi routine log noise -->
  <rule id="100001" level="0">
    <if_sid>5501</if_sid>
    <description>Suppress known Unifi routine events</description>
  </rule>

</group>
```

---

## Phase 4 – Unifi Log Integration

This is the primary data source for your home network visibility.

### 4.1 Enable Syslog in Unifi OS

1. Log into your Unifi OS console
2. Navigate to **Settings → System → Remote Logging**
3. Enable syslog forwarding
4. Set the remote syslog server to your Wazuh IP: `192.168.1.20`
5. Port: `514` (UDP)
6. Save and apply

### 4.2 Configure Wazuh to Receive Syslog

```bash
# Edit ossec.conf on the Wazuh manager
nano /var/ossec/etc/ossec.conf

# Add syslog listener
<remote>
  <connection>syslog</connection>
  <port>514</port>
  <protocol>udp</protocol>
  <allowed-ips>192.168.1.0/24</allowed-ips>
</remote>
```

Restart Wazuh manager:

```bash
systemctl restart wazuh-manager
```

### 4.3 Install Unifi Decoders

Community-built Unifi decoders for Wazuh are available on GitHub. These parse the Unifi log format into structured fields Wazuh can analyze.

```bash
# Search GitHub for current Unifi Wazuh decoders
# Example source: https://github.com/search?q=wazuh+unifi+decoder

# Once downloaded, place decoder XML in:
/var/ossec/etc/decoders/unifi_decoders.xml

# Place rule XML in:
/var/ossec/etc/rules/unifi_rules.xml

# Test your decoders against a sample log
/var/ossec/bin/wazuh-logtest
```

**Example Unifi log decoder structure** (you will need to tune this for your firmware version):

```xml
<decoder name="unifi">
  <prematch>^\w+ \d+ \d+:\d+:\d+ UniFi</prematch>
</decoder>

<decoder name="unifi-dhcp">
  <parent>unifi</parent>
  <prematch>DHCPACK</prematch>
  <regex>DHCPACK on (\S+) to (\S+) \((\S+)\)</regex>
  <order>srcip,dstmac,hostname</order>
</decoder>
```

### 4.4 Unifi API Integration (Optional but Recommended)

Syslog gives you events but the Unifi API gives you richer data including client information, traffic stats, and device health. Use a Python poller to supplement syslog data.

```bash
# Install Python dependencies on a small LXC container or directly on Wazuh
pip3 install requests urllib3

# Example API polling script skeleton
cat > /usr/local/bin/unifi_poll.py << 'EOF'
import requests
import json
import time
import urllib3

urllib3.disable_warnings()

UNIFI_IP = "192.168.1.1"  # Your Unifi controller IP
USERNAME = "your_readonly_user"
PASSWORD = "<CHANGEME>"  # Replace with your actual password
WAZUH_LOG = "/var/log/unifi_api.log"

session = requests.Session()

def login():
    url = f"https://{UNIFI_IP}/api/auth/login"
    payload = {"username": USERNAME, "password": PASSWORD}
    session.post(url, json=payload, verify=False)

def get_events():
    url = f"https://{UNIFI_IP}/proxy/network/api/s/default/stat/event"
    response = session.get(url, verify=False)
    return response.json().get("data", [])

def write_to_log(events):
    with open(WAZUH_LOG, "a") as f:
        for event in events:
            f.write(json.dumps(event) + "\n")

if __name__ == "__main__":
    login()
    while True:
        events = get_events()
        write_to_log(events)
        time.sleep(60)
EOF

chmod +x /usr/local/bin/unifi_poll.py
```

Configure Wazuh to monitor this log file by adding a `<localfile>` entry in `ossec.conf`:

```xml
<localfile>
  <log_format>json</log_format>
  <location>/var/log/unifi_api.log</location>
</localfile>
```

---

## Phase 5 – Grafana & Loki

Grafana provides flexible dashboarding on top of your Wazuh data and Loki provides lightweight log aggregation. Together they give you a clean visual layer that complements the Wazuh dashboard.

### 5.1 Deploy as LXC Container

In Proxmox, create an LXC container using the Ubuntu 22.04 template:

1. **Proxmox web UI → Create CT**
2. CT ID: 101, Hostname: `grafana`
3. Template: Ubuntu 22.04
4. CPU: 2 cores, RAM: 2048 MB, Storage: 20 GB
5. Network: `vmbr0`, static IP `192.168.1.21`

### 5.2 Install Grafana

```bash
# Inside the LXC container
apt update && apt upgrade -y
apt install -y apt-transport-https software-properties-common wget

# Add Grafana repo
wget -q -O - https://packages.grafana.com/gpg.key | apt-key add -
echo "deb https://packages.grafana.com/oss/deb stable main" \
  > /etc/apt/sources.list.d/grafana.list

apt update && apt install -y grafana

systemctl enable grafana-server
systemctl start grafana-server
```

Access Grafana at `http://192.168.1.21:3000` — default credentials are `admin/admin`.

### 5.3 Install Loki and Promtail

```bash
# Install Loki
mkdir -p /opt/loki
cd /opt/loki
wget https://github.com/grafana/loki/releases/latest/download/loki-linux-amd64.zip
unzip loki-linux-amd64.zip

# Basic Loki config
cat > /opt/loki/loki-config.yml << 'EOF'
auth_enabled: false
server:
  http_listen_port: 3100
ingester:
  lifecycler:
    ring:
      kvstore:
        store: inmemory
      replication_factor: 1
schema_config:
  configs:
    - from: 2024-01-01
      store: boltdb-shipper
      object_store: filesystem
      schema: v11
      index:
        prefix: index_
        period: 24h
storage_config:
  boltdb_shipper:
    active_index_directory: /opt/loki/index
    cache_location: /opt/loki/cache
  filesystem:
    directory: /opt/loki/chunks
limits_config:
  reject_old_samples: true
  reject_old_samples_max_age: 168h
EOF

# Create systemd service for Loki
cat > /etc/systemd/system/loki.service << 'EOF'
[Unit]
Description=Loki Log Aggregation
After=network.target

[Service]
ExecStart=/opt/loki/loki-linux-amd64 -config.file=/opt/loki/loki-config.yml
Restart=on-failure

[Install]
WantedBy=multi-user.target
EOF

systemctl daemon-reload
systemctl enable loki
systemctl start loki
```

### 5.4 Connect Wazuh to Grafana

Add the Wazuh OpenSearch instance as a data source in Grafana:

1. **Grafana → Configuration → Data Sources → Add data source**
2. Select **OpenSearch**
3. URL: `https://192.168.1.20:9200`
4. Auth: Basic auth with Wazuh indexer credentials
5. Index name: `wazuh-alerts-*`
6. Time field: `@timestamp`

Pre-built Wazuh dashboards for Grafana are available in the Wazuh community GitHub repos — import these as JSON to get started quickly rather than building from scratch.

---

## Phase 6 – TheHive & Cortex

TheHive is your case management platform. When Wazuh fires an alert that warrants investigation you push it into TheHive as a case and work it through to resolution. Cortex automates the analysis of IOCs attached to cases.

### 6.1 Deploy VM

Create a VM with Ubuntu 22.04:

- CT/VM ID: 102
- CPU: 4 cores
- RAM: 4096 MB
- Storage: 50 GB
- IP: `192.168.1.22`

### 6.2 Install TheHive

TheHive 5 is the current release. It requires Cassandra (database) and Elasticsearch (search index).

```bash
# Install Java
apt install -y openjdk-11-jre-headless

# Install Cassandra
wget -q -O - https://downloads.apache.org/cassandra/KEYS | apt-key add -
echo "deb https://downloads.apache.org/cassandra/debian 40x main" \
  > /etc/apt/sources.list.d/cassandra.sources.list
apt update && apt install -y cassandra

# Install Elasticsearch
wget -qO - https://artifacts.elastic.co/GPG-KEY-elasticsearch | apt-key add -
echo "deb https://artifacts.elastic.co/packages/7.x/apt stable main" \
  > /etc/apt/sources.list.d/elastic-7.x.list
apt update && apt install -y elasticsearch

# Install TheHive
wget -O- https://archives.strangebee.com/keys/strangebee.gpg | \
  gpg --dearmor -o /usr/share/keyrings/strangebee-archive-keyring.gpg
echo 'deb [arch=all signed-by=/usr/share/keyrings/strangebee-archive-keyring.gpg] \
  https://deb.strangebee.com thehive-5.x main' | \
  tee -a /etc/apt/sources.list.d/strangebee.list
apt update && apt install -y thehive

systemctl enable thehive cassandra elasticsearch
systemctl start cassandra elasticsearch
# Wait ~60 seconds for Cassandra to fully start before starting TheHive
sleep 60
systemctl start thehive
```

Access TheHive at `http://192.168.1.22:9000` — default credentials are `admin@thehive.local` with password `secret` (change immediately after first login).

### 6.3 Install Cortex

```bash
# On the same VM
apt install -y cortex

systemctl enable cortex
systemctl start cortex
```

Access Cortex at `http://192.168.1.22:9001`

### 6.4 Configure Cortex Analyzers

Cortex analyzers connect to threat intel APIs to automatically enrich IOCs. Many are free:

- **VirusTotal** — requires free API key from virustotal.com
- **Shodan** — requires free API key from shodan.io
- **AbuseIPDB** — requires free API key from abuseipdb.com
- **MalwareBazaar** — free, no key required
- **URLScan.io** — free API key available

In Cortex web UI: **Organization → Analyzers → Enable** for each service, then add your API keys.

### 6.5 Connect TheHive to Wazuh

Configure Wazuh to automatically create TheHive cases for high-severity alerts:

```bash
# Install the Wazuh-TheHive integration
nano /var/ossec/integrations/custom-thehive.py
```

The Wazuh community maintains integration scripts for TheHive on GitHub. This integration watches for alerts above a configurable severity level and automatically creates cases in TheHive with all relevant alert data attached.

---

## Phase 7 – MISP Threat Intelligence

MISP (Malware Information Sharing Platform) gives you a local threat intelligence database that you can correlate against your Wazuh alerts and TheHive cases.

### 7.1 Deploy VM

- VM ID: 103
- CPU: 4 cores
- RAM: 4096 MB
- Storage: 100 GB (MISP stores a lot of indicator data)
- IP: `192.168.1.24`

### 7.2 Install MISP

MISP has an official automated installer:

```bash
# On Ubuntu 22.04 VM
wget -O /tmp/INSTALL.sh https://raw.githubusercontent.com/MISP/MISP/2.4/INSTALL/INSTALL.sh
chmod +x /tmp/INSTALL.sh
sudo /tmp/INSTALL.sh -A  # -A for automated install
```

The installer will take 20–30 minutes. Access MISP at `https://192.168.1.24` when complete.

Default credentials: `admin@admin.test / admin` — change immediately.

### 7.3 Add Threat Intelligence Feeds

MISP has a large library of free community threat feeds. In MISP:

1. **Sync Actions → Feeds → Load default MISP feeds**
2. Enable the feeds you want (CIRCL, Abuse.ch, ThreatFox are good starting points)
3. **Fetch all feeds** to populate your local database
4. Set up a cron job to refresh feeds regularly:

```bash
# Add to crontab
crontab -e
# Add this line to refresh feeds every 6 hours
0 */6 * * * /var/www/MISP/app/Console/cake Server fetchFeed all 2>&1
```

### 7.4 Connect MISP to Wazuh

```bash
# Install PyMISP
pip3 install pymisp

# Configure Wazuh MISP integration
# Edit ossec.conf to add integration block pointing to your MISP instance
nano /var/ossec/etc/ossec.conf
```

```xml
<integration>
  <name>misp</name>
  <hook_url>https://192.168.1.24</hook_url>
  <api_key>YOUR_MISP_API_KEY</api_key>
  <alert_format>json</alert_format>
</integration>
```

---

## Phase 8 – OpenCTI (Optional Alternative to MISP)

OpenCTI offers stronger graph-based visualization of threat actor relationships and is more visually oriented than MISP. You can run both or choose one — they serve slightly different purposes. MISP is better for indicator sharing and correlation; OpenCTI is better for threat actor profiling and relationship mapping.

### 8.1 Deploy with Docker Compose

OpenCTI is most easily deployed via Docker:

```bash
# Install Docker on Ubuntu VM
apt install -y docker.io docker-compose
systemctl enable docker

# Clone OpenCTI docker config
git clone https://github.com/OpenCTI-Platform/docker.git opencti
cd opencti

# Configure .env file
cp .env.sample .env
nano .env
# Set OPENCTI_ADMIN_PASSWORD and OPENCTI_ADMIN_TOKEN
# Set MINIO_ACCESS_KEY and MINIO_SECRET_KEY
# Set RABBITMQ_DEFAULT_PASS

# Launch stack
docker-compose up -d
```

Access OpenCTI at `http://192.168.1.24:8080` — initial startup takes several minutes.

---

## Phase 9 – Adversary Simulation with Atomic Red Team

Atomic Red Team lets you run simulated ATT&CK technique executions against your own environment to verify that your Wazuh detections actually fire. This closes the loop between building detections and validating them.

### 9.1 Deploy Windows VM (Target)

- VM ID: 104
- CPU: 2 cores
- RAM: 4096 MB
- Storage: 60 GB
- OS: Windows 10/11
- Network: Assign to **both** `vmbr0` (for management) and `vmbr1` (isolated lab network)
- Install Wazuh agent on this VM so alerts feed back to your SIEM

### 9.2 Install Atomic Red Team

On the Windows VM:

```powershell
# Set execution policy
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser

# Install Atomic Red Team
IEX (IWR 'https://raw.githubusercontent.com/redcanaryco/invoke-atomicredteam/master/install-atomicredteam.ps1' -UseBasicParsing);
Install-AtomicRedTeam -getAtomics

# Import module
Import-Module "C:\AtomicRedTeam\invoke-atomicredteam\Invoke-AtomicRedTeam.psd1"
```

### 9.3 Running Test Simulations

```powershell
# List available tests for a technique
Invoke-AtomicTest T1059.001 -ShowDetailsBrief

# Run a specific technique (PowerShell execution - T1059.001)
Invoke-AtomicTest T1059.001

# Check Wazuh dashboard after each test to verify detection
# If detection doesn't fire, write a new Wazuh rule for it

# Clean up after test
Invoke-AtomicTest T1059.001 -Cleanup
```

### 9.4 Caldera (Alternative/Complement to Atomic Red Team)

Caldera provides automated adversary emulation with chained multi-step operations:

```bash
# Deploy on a small LXC container
# VM ID: 105, RAM: 2048 MB, IP: 192.168.1.26

apt install -y python3 python3-pip git
git clone https://github.com/mitre/caldera.git --recursive
cd caldera
pip3 install -r requirements.txt
python3 server.py --insecure
```

Access Caldera at `http://192.168.1.26:8888` — credentials are `admin/admin`.

---

## Phase 10 – Local LLM with Ollama (GPU-Accelerated)

Your NVIDIA GPU enables running local large language models for log analysis, alert triage, and investigation assistance. This keeps sensitive data on your network and also gives you exposure to LLM integration in security workflows — a rapidly growing area in the industry.

### 10.1 NVIDIA Driver and CUDA in Proxmox

For GPU passthrough to work properly you need to prevent Proxmox from loading the NVIDIA driver on the host:

```bash
# On Proxmox host - blacklist nouveau driver
echo "blacklist nouveau" >> /etc/modprobe.d/blacklist.conf
echo "options nouveau modeset=0" >> /etc/modprobe.d/blacklist.conf

# Bind NVIDIA GPU to VFIO
# First find your GPU PCI ID
lspci | grep NVIDIA
# Note the ID e.g. 01:00.0

# Get vendor/device ID
lspci -n -s 01:00.0
# Note output e.g. 10de:2504

# Bind to VFIO
echo "options vfio-pci ids=10de:2504" >> /etc/modprobe.d/vfio.conf
update-initramfs -u
reboot
```

### 10.2 Create Ollama VM with GPU Passthrough

- VM ID: 105
- CPU: 4 cores
- RAM: 4096 MB
- Storage: 100 GB (models are large)
- OS: Ubuntu 22.04
- IP: `192.168.1.25`

In Proxmox web UI, add PCI device to VM:
1. VM → Hardware → Add → PCI Device
2. Select your NVIDIA GPU
3. Check **All Functions**, **ROM-Bar**, **PCI-Express**

### 10.3 Install NVIDIA Drivers and Ollama in VM

```bash
# Inside the Ollama VM
apt update && apt upgrade -y

# Install NVIDIA drivers
apt install -y nvidia-driver-535 nvidia-utils-535

# Verify GPU is visible
nvidia-smi

# Install Ollama
curl -fsSL https://ollama.ai/install.sh | sh

systemctl enable ollama
systemctl start ollama

# Pull useful models for security work
ollama pull llama3          # General purpose
ollama pull mistral         # Good for analysis tasks
ollama pull codellama       # Good for script/code analysis
```

### 10.4 Integrate Ollama with Wazuh for Alert Triage

This is an emerging integration. The concept is to pipe Wazuh alerts through a local LLM for plain-English triage summaries:

```python
# Example integration script skeleton
# /usr/local/bin/wazuh_llm_triage.py

import json
import requests
import sys

OLLAMA_URL = "http://192.168.1.25:11434/api/generate"

def triage_alert(alert_json):
    prompt = f"""
You are a security analyst. Analyze this Wazuh security alert and provide:
1. A plain-English summary of what happened
2. Severity assessment (Critical/High/Medium/Low)
3. Recommended immediate action
4. Whether this is likely a true positive or false positive

Alert data:
{json.dumps(alert_json, indent=2)}
"""
    payload = {
        "model": "mistral",
        "prompt": prompt,
        "stream": False
    }
    response = requests.post(OLLAMA_URL, json=payload)
    return response.json().get("response", "")

if __name__ == "__main__":
    alert = json.loads(sys.stdin.read())
    triage = triage_alert(alert)
    print(triage)
```

---

## Phase 11 – Endpoint Agents

Deploy Wazuh agents on all machines on your network to extend visibility beyond just the Unifi logs.

### 11.1 Deploy Wazuh Agent on Linux Hosts

```bash
# Add Wazuh repo
curl -s https://packages.wazuh.com/key/GPG-KEY-WAZUH | apt-key add -
echo "deb https://packages.wazuh.com/4.x/apt/ stable main" \
  > /etc/apt/sources.list.d/wazuh.list
apt update

# Install agent
apt install -y wazuh-agent

# Configure to point to your Wazuh manager
sed -i 's/MANAGER_IP/192.168.1.20/' /var/ossec/etc/ossec.conf

# Start agent
systemctl enable wazuh-agent
systemctl start wazuh-agent
```

### 11.2 Deploy Wazuh Agent on Windows

1. Download the Windows MSI installer from `https://packages.wazuh.com/4.x/windows/wazuh-agent-4.x.x-1.msi`
2. Install with manager IP parameter:

```powershell
.\wazuh-agent-4.x.x-1.msi /q WAZUH_MANAGER="192.168.1.20"
```

Or install via GUI and set the manager IP in `C:\Program Files (x86)\ossec-agent\ossec.conf`

### 11.3 Verify Agent Enrollment

In Wazuh dashboard:
- **Agents → Manage agents** — your new agents should appear within a few minutes

---

## Resource Allocation Summary

| Service | VM/CT ID | CPU Cores | RAM | Storage | IP |
|---------|----------|-----------|-----|---------|-----|
| Proxmox Host | — | All | ~4 GB overhead | OS partition | 192.168.1.10 |
| Wazuh All-in-One | 100 | 4 | 8 GB | 100 GB | 192.168.1.20 |
| Grafana + Loki | 101 | 2 | 2 GB | 20 GB | 192.168.1.21 |
| TheHive + Cortex | 102 | 4 | 4 GB | 50 GB | 192.168.1.22 |
| MISP or OpenCTI | 103 | 4 | 4 GB | 100 GB | 192.168.1.24 |
| Ollama (GPU) | 104 | 4 | 4 GB | 100 GB | 192.168.1.25 |
| Windows VM | 105 | 2 | 4 GB | 60 GB | 192.168.1.30 |
| Caldera | 106 | 2 | 2 GB | 20 GB | 192.168.1.26 |
| **Total** | | **22 cores** | **~28 GB** | **~450 GB** | |

**32 GB RAM is sufficient.** Proxmox does not need to run all VMs simultaneously — for day-to-day monitoring run Wazuh, Grafana/Loki, and MISP/OpenCTI. Start TheHive, Cortex, and the adversary simulation stack when actively working cases or doing training exercises.

---

## Storage Layout

With 3–4 TB of SSD available, suggested Proxmox storage partitioning:

| Partition / Volume | Size | Purpose |
|-------------------|------|---------|
| Proxmox OS (`/`) | 50 GB | Proxmox system files |
| `local` (LVM) | 500 GB | VM disks and CT rootfs |
| `log-storage` (LVM or directory) | 2–3 TB | Long-term log retention, Wazuh indices, Loki chunks, MISP data |

**To create a dedicated log storage volume in Proxmox:**

```bash
# Assuming your SSD is /dev/sda and Proxmox is installed
# Create a new LVM volume group from remaining space
pvcreate /dev/sda4  # adjust partition number as needed
vgcreate log-storage /dev/sda4

# Add to Proxmox as a directory storage backend
pvesm add dir log-data --path /mnt/log-data
```

**Log retention recommendation:** Configure Wazuh index retention to keep at least 90 days of logs. With 2–3 TB dedicated to log storage this is very achievable even for a busy home network.

---

## Maintenance & Upkeep

### Regular Tasks

| Frequency | Task |
|-----------|------|
| Daily | Review Wazuh dashboard for overnight alerts |
| Weekly | Update all VMs and containers (`apt update && apt upgrade -y`) |
| Weekly | Refresh MISP feeds |
| Monthly | Review and tune Wazuh rules — suppress confirmed false positives |
| Monthly | Update Wazuh, TheHive, MISP to latest versions |
| Monthly | Pull updated Ollama models |
| Quarterly | Run Atomic Red Team exercises and validate detection coverage |

### Backup Strategy

```bash
# Proxmox has built-in VM backup (vzdump)
# Schedule in Proxmox web UI: Datacenter → Backup
# Back up to an external drive or NAS if available

# Manual backup example
vzdump 100 --dumpdir /mnt/backup --compress zstd
```

### Monitoring the Monitor

Add a simple health check to ensure your stack is running:

```bash
# Simple health check script
cat > /usr/local/bin/lab_health.sh << 'EOF'
#!/bin/bash
services=("wazuh-manager" "grafana-server" "loki" "ollama")
for svc in "${services[@]}"; do
  status=$(systemctl is-active $svc 2>/dev/null || echo "not-found")
  echo "$svc: $status"
done
EOF
chmod +x /usr/local/bin/lab_health.sh
```

---

## References & Community Resources

### Official Documentation

- **Proxmox VE:** https://pve.proxmox.com/wiki/Main_Page
- **Wazuh:** https://documentation.wazuh.com
- **TheHive:** https://docs.strangebee.com/thehive/
- **Cortex:** https://docs.strangebee.com/cortex/
- **MISP:** https://www.misp-project.org/documentation/
- **OpenCTI:** https://docs.opencti.io
- **Grafana:** https://grafana.com/docs/
- **Loki:** https://grafana.com/docs/loki/
- **Ollama:** https://ollama.ai/
- **Atomic Red Team:** https://atomicredteam.io/
- **Caldera:** https://caldera.mitre.org/

### Community Resources

- **Wazuh Community Forums:** https://groups.google.com/g/wazuh
- **DFIR Discord communities** — active communities for home lab and IR discussion
- **GitHub: socfortress/Wazuh-Rules** — community Wazuh ruleset
- **GitHub: socfortress/Wazuh-Rules-Unifi** — search for current Unifi-specific Wazuh decoders
- **r/homelab and r/netsec** — useful for home lab configuration questions

### ATT&CK Framework

- **MITRE ATT&CK:** https://attack.mitre.org/ — use this as your curriculum for which Atomic Red Team tests to run and which detections to build next

---

*Document version 1.0 — Built for Proxmox VE on gaming laptop hardware (Intel CPU, 32GB RAM, 3-4TB SSD, NVIDIA GPU)*
