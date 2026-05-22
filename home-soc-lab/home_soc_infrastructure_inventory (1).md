# Home SOC Infrastructure Inventory
**Last Updated:** February 17, 2026  
**Lab Name:** Home Security Operations Center

---

## Network Architecture

### Physical Infrastructure
- **Primary Network:** 192.168.1.0/24
- **Gateway/Router:** Unifi Dream Machine at 192.168.1.1
- **DNS:** 192.168.1.1 (Unifi) / 8.8.8.8 (Google fallback)
- **Internet:** Verizon FiOS 1Gbps fiber

### Hypervisor
| Component | Details |
|-----------|---------|
| **Platform** | Proxmox VE (bare metal) |
| **IP Address** | 192.168.1.10 |
| **Web UI** | https://192.168.1.10:8006 |
| **Hostname** | proxmox.homelab.local |
| **Hardware** | ASUS ROG Strix GL504GW Gaming Laptop |
| **CPU** | Intel Core i7-8750H (6 cores, 12 threads @ 2.20GHz) |
| **RAM** | 32 GB |
| **Storage** | 2TB NVMe SSD (local-lvm) + 1TB SATA SSD (log-storage) |
| **GPU** | NVIDIA RTX 2070 Mobile (CUDA-capable, IOMMU enabled) |
| **Network** | Wired Cat6 to Unifi switch |
| **Default Credentials** | Username: root / Password: (stored in 1Password) |

---

## Virtual Machines & Containers

### VM 100 - Wazuh SIEM
| Attribute | Value |
|-----------|-------|
| **Type** | VM (Ubuntu 24.04) |
| **IP Address** | 192.168.1.20 |
| **Web UI** | https://192.168.1.20 |
| **Hostname** | wazuh |
| **CPU** | 4 cores |
| **RAM** | 8 GB |
| **Storage** | 100 GB (local-lvm) |
| **Purpose** | Security Information and Event Management |
| **Components** | Wazuh Manager 4.14.3, Wazuh Indexer (OpenSearch 7.10.2), Wazuh Dashboard |
| **Admin User** | admin |
| **Admin Password** | (stored in 1Password) |
| **SSH User** | wazuh |
| **SSH Password** | (stored in 1Password) |
| **Active Agents** | 2 (Windows Desktop, MacBook Pro) |
| **Log Sources** | Unifi Dream Machine syslog (192.168.1.1:514 UDP) |
| **Indices** | wazuh-alerts-*, wazuh-archives-* |

**Agent Details:**
- **jason_win_desktop** - Windows 10/11 at 192.168.1.49
- **jason_macbookpro_personal** - macOS (Apple Silicon) at variable IP

---

### CT 101 - Grafana
| Attribute | Value |
|-----------|-------|
| **Type** | LXC Container (Ubuntu 22.04) |
| **IP Address** | 192.168.1.21 |
| **Web UI** | http://192.168.1.21:3000 |
| **Hostname** | grafana |
| **CPU** | 2 cores |
| **RAM** | 2 GB |
| **Storage** | 20 GB (local-lvm) |
| **Purpose** | Custom dashboards and log aggregation |
| **Components** | Grafana OSS, Loki (log aggregation) |
| **Admin User** | admin |
| **Admin Password** | (stored in 1Password - changed from default) |
| **Root Password** | (stored in 1Password) |
| **Data Sources** | Loki (http://192.168.1.21:3100), OpenSearch/Wazuh (https://192.168.1.20:9200) |

**Grafana Dashboards:**
- WAZUH SUMMARY - Fixed Wazuh dashboard with 823 events indexed

---

### VM 102 - TheHive
| Attribute | Value |
|-----------|-------|
| **Type** | VM (Ubuntu 24.04) with Docker |
| **IP Address** | 192.168.1.22 |
| **Web UI** | http://192.168.1.22:9000 |
| **Hostname** | thehive |
| **CPU** | 4 cores |
| **RAM** | 4 GB |
| **Storage** | 50 GB (local-lvm) |
| **Purpose** | Security incident case management |
| **Deployment** | Docker Compose |
| **Components** | TheHive 5.2, Cassandra 4.0, Elasticsearch 7.17.9, Cortex 3.1.7 |
| **Admin User** | admin@thehive.local |
| **Admin Password** | (stored in 1Password - changed from default 'secret') |
| **SSH User** | thehive |
| **SSH Password** | (stored in 1Password) |
| **Cortex URL** | http://192.168.1.22:9001 |
| **Cortex Status** | Connected (cortex0) |

**Docker Containers:**
- cassandra
- elasticsearch  
- thehive
- cortex

---

### VM 103 - MISP
| Attribute | Value |
|-----------|-------|
| **Type** | VM (Ubuntu 24.04) with Docker |
| **IP Address** | 192.168.1.24 |
| **Web UI** | https://192.168.1.24 |
| **Hostname** | misp |
| **CPU** | 4 cores |
| **RAM** | 4 GB |
| **Storage** | 100 GB (local-lvm) |
| **Purpose** | Threat intelligence platform and indicator sharing |
| **Deployment** | Docker Compose (misp-docker) |
| **MISP Version** | 2.5.32 |
| **Components** | MISP Core, MariaDB 10.11, Redis (Valkey 7.2), MISP Modules |
| **Admin User** | admin@admin.test |
| **Admin Password** | (stored in 1Password - changed from default 'admin') |
| **SSH User** | misp |
| **SSH Password** | (stored in 1Password) |
| **Base URL** | https://192.168.1.24 |

**Docker Containers:**
- misp-docker-misp-core-1 (ports 80, 443)
- misp-docker-db-1 (MariaDB)
- misp-docker-redis-1 (Valkey/Redis)
- misp-docker-misp-modules-1
- misp-docker-mail-1

---

## Monitored Endpoints

### Windows Desktop
| Attribute | Value |
|-----------|-------|
| **Hostname** | JASON_DESKTOP |
| **IP Address** | 192.168.1.49 |
| **OS** | Windows 10/11 |
| **Wazuh Agent** | jason_win_desktop (Active) |
| **Agent Version** | 4.14.3 |
| **Vulnerabilities** | 7 high (Python packages - updated) |

### MacBook Pro (Personal)
| Attribute | Value |
|-----------|-------|
| **Hostname** | jason_macbookpro_personal |
| **IP Address** | Dynamic DHCP |
| **OS** | macOS (Apple Silicon M-series) |
| **Wazuh Agent** | jason_macbookpro_personal (Active) |
| **Agent Version** | 4.14.3 |
| **Vulnerabilities** | 10 high (Python packages - updated) |

---

## Data Flow Architecture

```
Unifi Dream Machine (192.168.1.1)
    ↓ syslog UDP:514
Wazuh Manager (192.168.1.20)
    ↓ indexed to
Wazuh Indexer (OpenSearch)
    ↓ queried by
Grafana (192.168.1.21) ← Visualizes security events
    ↑
TheHive (192.168.1.22) ← Case management for incidents
    ↑
MISP (192.168.1.24) ← Threat intelligence correlation
```

**Agent Flow:**
```
Windows Desktop (192.168.1.49) ──┐
                                  ├──> Wazuh Manager (192.168.1.20:1514)
MacBook Pro (DHCP) ──────────────┘
```

---

## Storage Allocation

### Proxmox Host
| Volume | Size | Usage | Purpose |
|--------|------|-------|---------|
| Proxmox OS (/) | 50 GB | System | Proxmox VE installation |
| local-lvm | ~2 TB | VM disks | All VM virtual disks |
| log-storage | 916 GB | Logs | Wazuh indices, MISP data, long-term log retention |

### Per-VM Storage
| VM/CT | Allocated | Used For |
|-------|-----------|----------|
| Wazuh (100) | 100 GB | OS + Wazuh indices + archives |
| Grafana (101) | 20 GB | OS + Loki chunks + Grafana DB |
| TheHive (102) | 50 GB | OS + Docker volumes (Cassandra + Elasticsearch) |
| MISP (103) | 100 GB | OS + Docker volumes (MariaDB + attachments) |
| Splunk (104) | 200 GB | OS + Splunk installation + indexed data |

### RAM Allocation Summary
| Component | Allocated RAM |
|-----------|---------------|
| Proxmox Host OS | 2 GB (reserved) |
| Wazuh VM | 8 GB |
| Grafana Container | 2 GB |
| TheHive VM | 4 GB |
| MISP VM | 4 GB |
| Splunk VM | 12 GB |
| **Total** | **32 GB** |

---

## Network Services & Ports

### Proxmox Host (192.168.1.10)
| Port | Service | Access |
|------|---------|--------|
| 8006 | Proxmox Web UI (HTTPS) | https://192.168.1.10:8006 |
| 22 | SSH | Internal only |

### Wazuh (192.168.1.20)
| Port | Service | Access |
|------|---------|--------|
| 443 | Wazuh Dashboard (HTTPS) | https://192.168.1.20 |
| 1514 | Wazuh Agent Enrollment (TCP) | Agents |
| 514 | Syslog (UDP) | Unifi gateway |
| 9200 | OpenSearch API (HTTPS) | Grafana data source |
| 22 | SSH | Internal only |

### Grafana (192.168.1.21)
| Port | Service | Access |
|------|---------|--------|
| 3000 | Grafana Web UI (HTTP) | http://192.168.1.21:3000 |
| 3100 | Loki API (HTTP) | Internal (Grafana queries) |
| 22 | SSH (via container exec) | Internal only |

### TheHive (192.168.1.22)
| Port | Service | Access |
|------|---------|--------|
| 9000 | TheHive Web UI (HTTP) | http://192.168.1.22:9000 |
| 9001 | Cortex Web UI (HTTP) | http://192.168.1.22:9001 |
| 22 | SSH | Internal only |

### MISP (192.168.1.24)
| Port | Service | Access |
|------|---------|--------|
| 80 | MISP Web UI (HTTP) | http://192.168.1.24 (redirects to HTTPS) |
| 443 | MISP Web UI (HTTPS) | https://192.168.1.24 |
| 22 | SSH | Internal only |

---

## Security Configurations

### SSL/TLS Certificates
- **Proxmox:** Self-signed certificate (browser warning expected)
- **Wazuh:** Self-signed certificate (browser warning expected)
- **Grafana:** HTTP only (no SSL)
- **TheHive:** HTTP only (no SSL)
- **MISP:** Self-signed certificate (browser warning expected)

### Firewall Rules
- **Proxmox host:** No firewall (trusted home network)
- **Wazuh VM:** No firewall (accepts syslog from 192.168.1.0/24)
- **Grafana container:** No firewall
- **TheHive VM:** No firewall
- **MISP VM:** Docker iptables rules (configured for container access)

### Network Isolation
- All services on same trusted network (192.168.1.0/24)
- No DMZ or network segmentation currently implemented
- Docker containers use internal bridge networks (172.18.0.0/16 for MISP, 172.17.0.0/16 for TheHive)

---

## Backup & Recovery

### Current Backup Strategy
**Status:** Not yet implemented

**Recommended Approach:**
1. **Proxmox Backup:**
   - Schedule: Weekly automated backups via Proxmox web UI (Datacenter → Backup)
   - Target: External USB drive or NAS
   - Command: `vzdump <VMID> --dumpdir /mnt/backup --compress zstd`

2. **Configuration Backups:**
   - Wazuh rules and decoders: `/var/ossec/etc/rules/`, `/var/ossec/etc/decoders/`
   - Grafana dashboards: Export as JSON from web UI
   - TheHive/MISP: Docker volume backups

3. **Credential Backup:**
   - All passwords stored in 1Password
   - API keys documented in this inventory

---

## Maintenance Schedule

### Daily Tasks
- Review Wazuh dashboard for alerts (automated via email once configured)
- Check Grafana for anomalies

### Weekly Tasks
- Update all VMs: `apt update && apt upgrade -y`
- Review vulnerability scan results on endpoints
- Update MISP threat feeds

### Monthly Tasks
- Update Wazuh, TheHive, MISP to latest versions
- Review and tune Wazuh detection rules
- Run Atomic Red Team exercises (when implemented)
- Pull updated Ollama models (when implemented)

### Quarterly Tasks
- Full backup verification and restore test
- Security configuration review
- Capacity planning review

---

## Remaining Components (Not Yet Implemented)

### Splunk Enterprise
- **Planned VM ID:** 104
- **IP:** 192.168.1.23
- **Hostname:** splunk
- **CPU:** 6 cores
- **RAM:** 12 GB
- **Storage:** 200 GB (100GB OS/Splunk + 100GB indexed data)
- **Purpose:** Enterprise SIEM for correlation, alerting, and analytics
- **License:** Developer License (10GB/day, 6 months renewable)
- **Planned Data Sources:** Wazuh alerts, Unifi logs, Windows/Mac endpoints, Linux VMs
- **Status:** License requested (2-3 days), ready for deployment

### Ollama (GPU-Accelerated LLM)
- **Platform:** Windows Desktop (primary workstation)
- **IP:** 192.168.1.49
- **API Endpoint:** http://192.168.1.49:11434
- **GPU:** NVIDIA RTX 4070 Ti (16GB VRAM)
- **CPU:** Intel (high-end desktop processor)
- **RAM:** 128 GB
- **Storage:** 4 TB SSD
- **Purpose:** AI-powered alert analysis and threat intelligence enrichment
- **Installed Models:**
  - mistral-large:latest (122.6B parameters)
  - gpt-oss:20b (20.9B parameters) 
  - qwen2.5-coder:32b (32.8B parameters)
- **Integration:** Connected to Wazuh for automatic alert analysis
- **Status:** ✅ Deployed and operational

### Windows VM for Red Team Testing
- **Planned VM ID:** 105
- **IP:** 192.168.1.30
- **Purpose:** Atomic Red Team adversary simulation target
- **Status:** Not deployed

### Caldera
- **Planned Deployment:** LXC container
- **IP:** 192.168.1.26
- **Purpose:** Automated adversary emulation
- **Status:** Not deployed

---

## Known Issues & Workarounds

### Wazuh
- ✅ **Resolved:** Archives indexing was disabled by default - enabled in filebeat.yml
- ✅ **Resolved:** Ceph enterprise repo 401 errors - switched to no-subscription repo

### Grafana
- ✅ **Resolved:** OpenSearch data source required plugin installation
- ✅ **Resolved:** Dashboard field names used underscores instead of dots - manually fixed in JSON

### TheHive
- ⚠️ **Known:** Cortex analyzers not showing - requires Neuron worker installation (skipped for now)
- ⚠️ **Known:** Password reset via web UI failed after restart - resolved by recreating admin user

### MISP
- ✅ **Resolved:** Docker compose missing multiple required directories - manually created
- ✅ **Resolved:** Base URL configured as localhost - updated to 192.168.1.24 in .env file
- ✅ **Resolved:** Docker iptables blocking external access - added DOCKER-USER rules

---

## Access Summary (Quick Reference)

| Service | URL | Username | Password Location |
|---------|-----|----------|-------------------|
| Proxmox | https://192.168.1.10:8006 | root | 1Password |
| Wazuh | https://192.168.1.20 | admin | 1Password |
| Grafana | http://192.168.1.21:3000 | admin | 1Password |
| TheHive | http://192.168.1.22:9000 | admin@thehive.local | 1Password |
| Cortex | http://192.168.1.22:9001 | admin | 1Password |
| MISP | https://192.168.1.24 | admin@admin.test | 1Password |

---

## Build Timeline

- **Day 1:** Proxmox installation, WiFi configuration challenges, network troubleshooting
- **Day 2:** Wazuh installation and configuration, Unifi log integration, agent deployment
- **Day 3:** Grafana and Loki deployment, OpenSearch data source integration, dashboard fixes
- **Day 4:** TheHive and Cortex deployment via Docker, MISP deployment challenges and resolution
- **Day 5:** MISP full configuration (feeds, taxonomies, galaxies), RAM optimizations, Ollama AI integration

**Total Build Time:** ~5 days with extensive troubleshooting and learning

**Latest Achievement:** Integrated Ollama (RTX 4070 Ti) for AI-powered alert analysis with automated case creation pipeline

---

*This infrastructure represents a fully functional home Security Operations Center with detection (Wazuh), visualization (Grafana), case management (TheHive), and threat intelligence (MISP) capabilities.*
