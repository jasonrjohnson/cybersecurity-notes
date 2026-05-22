# Home Security Operations Center (SOC) Lab
**Enterprise-Grade SIEM Infrastructure on Consumer Hardware**

[![Platform](https://img.shields.io/badge/Platform-Proxmox%20VE-orange)](https://www.proxmox.com/)
[![SIEM](https://img.shields.io/badge/SIEM-Wazuh%204.14.3-blue)](https://wazuh.com/)
[![AI](https://img.shields.io/badge/AI-Ollama%20%2B%20RTX%204070%20Ti-green)](https://ollama.com/)
[![License](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

---

## 🎯 Project Overview

A fully functional Security Operations Center built on repurposed consumer hardware, demonstrating enterprise-level security monitoring, threat intelligence, and AI-powered incident response capabilities.

**What makes this special:**
- Real-time threat detection across Windows and macOS endpoints
- AI-powered alert analysis using local LLM (Ollama + RTX 4070 Ti)
- Automated case management and threat intelligence correlation
- Production-ready architecture on a gaming laptop
- Complete documentation for replication

---

## 🏗️ Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                    Proxmox Hypervisor                       │
│           (ASUS ROG Laptop - 32GB RAM, 3TB SSD)            │
└─────────────────────────────────────────────────────────────┘
                            │
        ┌───────────────────┼───────────────────┐
        │                   │                   │
   ┌────▼────┐         ┌────▼────┐        ┌────▼────┐
   │ Wazuh   │         │ Grafana │        │ TheHive │
   │  SIEM   │         │  + Loki │        │  Cases  │
   │ 192...20│         │ 192...21│        │ 192...22│
   └────┬────┘         └────┬────┘        └────┬────┘
        │                   │                   │
        │              ┌────▼────┐              │
        │              │  MISP   │              │
        │              │ ThreatIntel           │
        │              │ 192...24│              │
        │              └─────────┘              │
        │                                       │
        └───────────┬───────────────────────────┘
                    │
              ┌─────▼──────┐
              │   Ollama   │
              │ AI Analysis│
              │ RTX 4070Ti │
              │ 192...49   │
              └────────────┘
```

---

## 📊 Infrastructure Specifications

### Hardware

**Proxmox Host (Repurposed Gaming Laptop)**
- CPU: Intel Core i7-8750H (6 cores, 12 threads @ 2.20GHz)
- RAM: 32 GB DDR4
- Storage: 2TB NVMe SSD + 1TB SATA SSD
- GPU: NVIDIA RTX 2070 Mobile (8GB VRAM) - *IOMMU enabled*
- Network: Gigabit Ethernet

**AI Analysis Platform (Primary Desktop)**
- CPU: Intel (High-end desktop)
- RAM: 128 GB
- Storage: 4 TB SSD
- GPU: NVIDIA RTX 4070 Ti (16GB VRAM)
- Purpose: Ollama LLM inference

### Virtual Machines & Containers

| VM/CT | Hostname | IP | vCPU | RAM | Storage | Purpose |
|-------|----------|-----|------|-----|---------|---------|
| 100 | wazuh | 192.168.1.20 | 4 | 6 GB | 100 GB | SIEM + Indexer + Dashboard |
| 101 | grafana | 192.168.1.21 | 2 | 1.5 GB | 20 GB | Visualization + Loki |
| 102 | thehive | 192.168.1.22 | 4 | 3 GB | 50 GB | Case Management |
| 103 | misp | 192.168.1.24 | 4 | 3 GB | 100 GB | Threat Intelligence |
| 104* | splunk | 192.168.1.23 | 6 | 12 GB | 200 GB | Enterprise SIEM *(planned)* |

**Total Resource Allocation:** 27.5 GB RAM / 32 GB (4.5 GB buffer)

---

## 🚀 Key Features

### 1. Real-Time Threat Detection
- **Wazuh 4.14.3** SIEM with custom rules
- **2 Active Agents:** Windows Desktop + MacBook Pro (Apple Silicon)
- **Network Monitoring:** Unifi Dream Machine syslog integration (UDP:514)
- **Vulnerability Scanning:** Automated CVE detection on endpoints
- **Log Indexing:** 200K+ events indexed in OpenSearch

### 2. AI-Powered Alert Analysis
- **Ollama** running on RTX 4070 Ti (16GB VRAM)
- **3 LLM Models:**
  - `gpt-oss:20b` - Fast analysis (5-15s response)
  - `qwen2.5-coder:32b` - Technical/code analysis
  - `mistral-large:latest` - Deep reasoning (122.6B parameters)
- **Automated Workflow:** Level 12+ alerts → AI analysis → Case creation
- **Integration:** Python script bridges Wazuh → Ollama → TheHive/MISP

### 3. Threat Intelligence Platform
- **MISP 2.5.32** with 162 taxonomies
- **Active Feeds:**
  - CIRCL OSINT Feed
  - Abuse.ch (URLhaus, Feodo Tracker, SSL Blacklist)
  - Botvrij.eu IP reputation
- **Galaxy Data:** MITRE ATT&CK, threat actors, malware families
- **Warning Lists:** False positive reduction (Google, Microsoft, RFC1918, etc.)

### 4. Incident Response & Case Management
- **TheHive 5.2** for case tracking
- **Cortex 3.1.7** for IOC analysis *(analyzer setup pending)*
- **Automated Case Creation:** AI-analyzed alerts → TheHive cases
- **Observable Tracking:** IP addresses, domains, file hashes, URLs
- **Workflow States:** New → In Progress → Closed (True/False Positive)

### 5. Custom Dashboards
- **Grafana** with Loki log aggregation
- **Data Sources:**
  - Wazuh OpenSearch (Elasticsearch API)
  - Loki (local logs)
- **Dashboards:**
  - Wazuh Summary (823+ events, real-time)
  - Network traffic visualization
  - Alert severity breakdown

---

## 📁 Repository Structure

```
home-soc-lab/
├── README.md                                  # This file
├── docs/
│   ├── home_soc_infrastructure_inventory.md   # Complete infrastructure specs
│   ├── thehive_misp_configuration_guide.md    # Setup guides
│   └── ollama_wazuh_integration_guide.md      # AI integration workflow
├── scripts/
│   └── ollama-thehive.py                      # AI analysis integration
├── configs/
│   ├── wazuh/
│   │   └── ossec.conf                         # Wazuh configuration
│   ├── grafana/
│   │   └── wazuh-dashboard.json               # Grafana dashboard
│   └── misp/
│       └── recommended-feeds.txt              # MISP feed list
└── images/
    └── architecture-diagram.png               # Visual architecture
```

---

## 🛠️ Technology Stack

### Security & Monitoring
- **Wazuh 4.14.3** - SIEM, XDR, vulnerability detection
- **OpenSearch 7.10.2** - Log indexing and correlation
- **Filebeat** - Log shipping

### Threat Intelligence
- **MISP 2.5.32** - Threat sharing platform
- **Taxonomies** - TLP, PAP, Admiralty Scale, MITRE ATT&CK
- **Feeds** - Abuse.ch, CIRCL, Botvrij.eu

### Case Management
- **TheHive 5.2** - Incident response platform
- **Cortex 3.1.7** - Observable analysis (planned)

### Visualization & Analytics
- **Grafana** - Custom dashboards
- **Loki** - Log aggregation

### AI & Automation
- **Ollama** - Local LLM inference
- **Python 3** - Integration scripting
- **requests, thehive4py** - API libraries

### Virtualization
- **Proxmox VE 8.x** - Type-1 hypervisor
- **LXC Containers** - Lightweight virtualization
- **Docker & Docker Compose** - Container orchestration

### Network
- **Unifi Dream Machine** - Gateway/firewall (192.168.1.1)
- **Unifi APs** - Wireless access points
- **VLANs** - Planned for network segmentation

---

## 📈 Metrics & Performance

### Current Data Volume
- **Indexed Events:** 200,000+ (Wazuh archives)
- **Security Alerts:** 823+ (Wazuh alerts)
- **MISP Events:** Active threat intelligence
- **Daily Ingestion:** ~50-100 MB/day (home network)

### Detection Coverage
- **Endpoints Monitored:** 2 (Windows, macOS)
- **Network Devices:** 1 (Unifi Dream Machine)
- **Log Sources:** Syslog, Windows Event Log, macOS Unified Log
- **Vulnerability Scans:** Continuous (CVE database updated daily)

### AI Analysis Performance
- **Model:** gpt-oss:20b (production)
- **Inference Time:** 5-15 seconds average
- **VRAM Usage:** ~8-10 GB
- **Accuracy:** High (validated against known threats)

---

## 🎓 Learning Outcomes

### Skills Demonstrated
✅ Enterprise SIEM deployment and tuning  
✅ Container orchestration (Docker, LXC)  
✅ Network troubleshooting and configuration  
✅ API integration and automation  
✅ Security analytics and correlation  
✅ Incident response workflows  
✅ Threat intelligence operations  
✅ GPU compute for AI inference  
✅ Python scripting for security automation  
✅ Linux system administration  

### Real-World Applications
- Detecting and responding to brute force attacks
- Vulnerability management across mixed OS environments
- Automated threat hunting using AI
- Correlation of network and endpoint telemetry
- Integration of disparate security tools

---

## 🚦 Getting Started

### Prerequisites
- Proxmox VE 8.x installed on bare metal
- 16GB+ RAM (32GB recommended)
- 500GB+ storage (1TB+ recommended)
- Network access (static IP preferred)
- Basic Linux command line knowledge

### Quick Start

1. **Clone this repository:**
```bash
git clone https://github.com/yourusername/home-soc-lab.git
cd home-soc-lab
```

2. **Follow the setup guides in order:**
   - Start with `home_soc_infrastructure_inventory.md` for specs
   - Deploy Wazuh first (SIEM foundation)
   - Add Grafana for visualization
   - Deploy MISP for threat intel
   - Configure TheHive for case management
   - Integrate Ollama for AI analysis

3. **Deploy core components:**
```bash
# SSH into Proxmox
ssh root@YOUR_PROXMOX_IP

# Create Wazuh VM (adjust IPs as needed)
qm create 100 --name wazuh --memory 6144 --cores 4 \
  --net0 virtio,bridge=vmbr0 --scsi0 local-lvm:100 \
  --cdrom local:iso/ubuntu-24.04.4-live-server-amd64.iso
```

4. **Configure integrations:**
   - Follow `ollama_wazuh_integration_guide.md` for AI setup
   - Use `thehive_misp_configuration_guide.md` for case management

---

## 📚 Documentation

All documentation is located in the `/docs` directory:

### Infrastructure Documentation
- **[Infrastructure Inventory](docs/home_soc_infrastructure_inventory.md)**
  - Complete IP addressing scheme
  - VM/container specifications
  - Hardware details and resource allocation
  - Network architecture
  - Service access URLs and credentials

### Configuration Guides
- **[TheHive & MISP Configuration](docs/thehive_misp_configuration_guide.md)**
  - Step-by-step setup for both platforms
  - Integration configuration
  - Operational workflows
  - Troubleshooting tips

- **[Ollama AI Integration](docs/ollama_wazuh_integration_guide.md)**
  - Automated alert analysis setup
  - TheHive case creation workflow
  - MISP event generation
  - Performance tuning
  - Complete Python integration script

---

## 🔧 Troubleshooting

### Common Issues

**Wazuh agents showing "Never Connected":**
```bash
# Check agent connectivity
Test-NetConnection -ComputerName 192.168.1.20 -Port 1514

# Verify agent service
Get-Service WazuhSvc  # Windows
sudo /Library/Ossec/bin/wazuh-control status  # macOS
```

**Grafana dashboards showing no data:**
```bash
# Verify OpenSearch data source
curl -k -u admin:PASSWORD https://192.168.1.20:9200/_cat/indices
# Should show wazuh-alerts-* and wazuh-archives-*
```

**Ollama connection timeout:**
```python
# Increase timeout in integration script
timeout=180  # Changed from 120
# Or switch to faster model
'model': 'gpt-oss:20b'  # Changed from mistral-large
```

**MISP feeds not updating:**
```bash
# Check disk space
df -h
# Manually trigger feed fetch
# MISP UI: Sync Actions → Fetch all feeds
```

---

## 🛣️ Roadmap

### Completed ✅
- [x] Proxmox deployment on laptop hardware
- [x] Wazuh SIEM with multi-OS agents
- [x] Grafana visualization dashboards
- [x] MISP threat intelligence platform
- [x] TheHive case management (pending license)
- [x] Ollama AI integration for alert analysis
- [x] Network log ingestion (Unifi)
- [x] Vulnerability scanning

### In Progress 🚧
- [ ] TheHive community license activation
- [ ] Splunk Enterprise deployment (dev license pending)
- [ ] Automated playbook execution
- [ ] Custom Wazuh rules for home network

### Planned 📋
- [ ] SOAR capabilities (Shuffle/n8n)
- [ ] Malware analysis sandbox (Cuckoo)
- [ ] Honeypot deployment (T-Pot)
- [ ] Red team simulation (Atomic Red Team, Caldera)
- [ ] Cloud log ingestion (AWS CloudTrail, Azure Activity)
- [ ] EDR evaluation (Velociraptor)
- [ ] Network segmentation (VLANs)
- [ ] Backup and disaster recovery automation

---

## 🤝 Contributing

This is a personal learning project, but contributions are welcome!

**Ways to contribute:**
- Report issues or bugs you encounter
- Suggest improvements to configurations
- Share your own deployment variations
- Contribute additional detection rules
- Add documentation improvements

**To contribute:**
1. Fork the repository
2. Create a feature branch (`git checkout -b feature/improvement`)
3. Commit your changes (`git commit -am 'Add new feature'`)
4. Push to the branch (`git push origin feature/improvement`)
5. Open a Pull Request

---

## 📝 Lessons Learned

### What Went Well
- Docker Compose simplified complex deployments (TheHive, MISP)
- Ollama on powerful desktop > GPU passthrough on laptop
- RAM optimization freed resources for future expansion
- Comprehensive documentation enabled knowledge retention

### Challenges Overcome
- Gaming laptop GPU passthrough limitations (Optimus design)
- TheHive 5 licensing requirements
- MISP Docker missing directory structure
- Grafana OpenSearch field name mismatches (underscores vs dots)
- Wazuh OVA conversion issues (resolved with native install)

### Key Takeaways
- Resource constraints force optimization (valuable skill)
- Documentation is as important as the build
- Integration is 80% of the work in security tooling
- AI integration adds significant value to alert triage
- Consumer hardware can run enterprise workloads

---

## 🙏 Acknowledgments

### Technologies Used
- **Wazuh Team** - Open-source SIEM platform
- **MISP Project** - Threat intelligence sharing
- **StrangeBee** - TheHive incident response platform
- **Grafana Labs** - Visualization platform
- **Ollama Team** - Local LLM inference
- **Proxmox Team** - Open-source virtualization

### Learning Resources
- Wazuh Documentation (https://documentation.wazuh.com)
- MISP Book (https://www.misp-project.org/book/)
- TheHive Documentation (https://docs.strangebee.com)
- Reddit /r/homelab and /r/cybersecurity communities

### Special Thanks
- Anthropic's Claude for extensive troubleshooting assistance
- The open-source security community for tools and knowledge

---

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

**Note:** Individual components (Wazuh, MISP, TheHive, etc.) are licensed under their respective open-source licenses.

---

## 📞 Contact & Social

**Project Maintainer:** Jason  
**Purpose:** Learning, skill development, cybersecurity practice

**Disclaimer:** This is a home lab environment for educational purposes. Not recommended for production use without proper security hardening, regular updates, and professional security review.

---

## 📊 Project Stats

![Infrastructure](https://img.shields.io/badge/VMs-4-blue)
![Containers](https://img.shields.io/badge/Containers-8-green)
![Agents](https://img.shields.io/badge/Agents-2-orange)
![Events](https://img.shields.io/badge/Events%20Indexed-200K%2B-red)
![AI Models](https://img.shields.io/badge/AI%20Models-3-purple)

**Build Duration:** 5 days  
**Total Learning Hours:** 40+  
**Lines of Code:** 500+ (integration scripts)  
**Documentation Pages:** 3 comprehensive guides  

---

## 🎯 Goals Achieved

✅ Built enterprise-grade SOC on consumer hardware  
✅ Integrated AI for automated threat analysis  
✅ Deployed complete detection → response pipeline  
✅ Documented entire architecture for replication  
✅ Demonstrated real-world security operations skills  
✅ Created foundation for continuous learning  

---

**Last Updated:** February 18, 2026  
**Status:** ✅ Operational - Ready for Splunk integration

*"Security is not a product, but a process." - Bruce Schneier*
