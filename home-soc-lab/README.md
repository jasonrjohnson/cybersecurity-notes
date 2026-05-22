# Home SOC Lab - Diagnostic & Maintenance Scripts

This directory contains documentation, diagnostic tools, and maintenance scripts for the home Security Operations Center (SOC) lab.

## 📁 Directory Structure

### Core Documentation
- **`home-soc-documentation.md`** - Complete SOC build documentation with all configurations
- **`README_homelab.md`** - Project overview and architecture
- **`home_soc_infrastructure_inventory.md`** - Infrastructure specs and IP addressing

### Setup Guides
- **`home_soc_lab_setup.md`** - Initial lab setup instructions
- **`wazuh-agent-deployment.md`** - Agent deployment procedures
- **`thehive_misp_configuration_guide.md`** - Case management and threat intel setup
- **`ollama_wazuh_integration_guide.md`** - AI-powered alert analysis integration
- **`ollama_guide.md`** - Detailed Ollama configuration

### Dashboard Configurations
- **`wazuh-dashboards.md`** - Wazuh native dashboard configurations
- **`grafana-dashboards.md`** - Grafana dashboard setup
- **`wazuh-dashboard-exports/`** - Exportable dashboard configurations

### Diagnostic Scripts (Created March 18, 2026)
- **`diagnose_data_flow.ps1`** - Windows agent diagnostic script
- **`diagnose_wazuh_vm.sh`** - Wazuh VM health check script
- **`wazuh_cleanup_commands.sh`** - Space analysis commands
- **`splunk_data_gap_queries.txt`** - Splunk queries for data flow analysis

### Maintenance & Retention
- **`retention_policy_setup.sh`** - Automated 14-day retention policy setup
- **`RETENTION_POLICY_GUIDE.md`** - Comprehensive retention policy documentation
- **`final_cleanup_commands.sh`** - One-time cleanup commands
- **`cleanup_plan.md`** - Cleanup strategy documentation
- **`DATA_FLOW_RESTORATION_SUMMARY.md`** - March 18, 2026 incident resolution

### Security & Hardening
- **`proxmox-security.md`** - Proxmox security hardening guide
- **`patch-iris.py`** - IRIS integration patches

---

## 🚨 March 18, 2026 - Data Flow Incident

### Issue
Data stopped flowing from Windows agent → Wazuh → Splunk on March 17, 2026.

### Root Cause
Wazuh VM disk reached 100% capacity (48GB total):
- `/var/ossec/queue/vd/`: 9.4GB (vulnerability detection cache bloat)
- `/var/ossec/queue/indexer/`: 1.7GB (backlog)
- OpenSearch indices: 60+ days of data (~10GB)

### Resolution
1. Freed 11GB of disk space (97% → 73% usage)
2. Implemented automated 14-day retention policy
3. Restored data flow to Splunk

### Prevention
Automated retention mechanisms now in place:
- OpenSearch ISM: Auto-delete indices > 14 days
- Logrotate: Daily archive rotation
- Weekly VD cache cleanup (Sundays 2 AM)
- Daily disk monitoring (alerts at 85%)

**Full details**: See `DATA_FLOW_RESTORATION_SUMMARY.md`

---

## 🔧 Quick Reference Commands

### Check System Health
```bash
# Wazuh VM disk usage
df -h /

# Wazuh Manager status
systemctl status wazuh-manager

# Splunk forwarder status
sudo /opt/splunkforwarder/bin/splunk status

# Windows agent status (PowerShell)
Get-Service WazuhSvc
```

### Run Diagnostics
```bash
# On Wazuh VM
bash diagnose_wazuh_vm.sh

# On Windows desktop
powershell -ExecutionPolicy Bypass -File diagnose_data_flow.ps1
```

### Manual Cleanup (if needed)
```bash
# Emergency cleanup script
sudo /usr/local/bin/wazuh-emergency-cleanup.sh

# Check retention policy status
sudo crontab -l
cat /etc/logrotate.d/wazuh-archives
```

---

## 📊 Data Retention Summary

| Location | Retention | Purpose |
|----------|-----------|---------|
| Wazuh OpenSearch | 14 days | Real-time investigation |
| Wazuh Archives | 14 days | Raw log backup |
| Splunk | 90 days | Long-term analysis |

---

## 🔗 Infrastructure Overview

| Component | IP | Purpose |
|-----------|-----|---------|
| Proxmox Hypervisor | 192.168.1.10 | Host for all VMs |
| Wazuh SIEM | 192.168.1.20 | Log collection, SIEM |
| Grafana | 192.168.1.21 | Dashboards |
| DFIR-IRIS | 192.168.1.22 | Incident response |
| Splunk Enterprise | 192.168.1.23 | Log analytics |
| MISP | 192.168.1.24 | Threat intelligence |
| Windows Desktop | 192.168.1.49 | Monitored endpoint + Ollama |
| Unifi Dream-Wall | 192.168.1.1 | Firewall/gateway |

---

## 📝 Recent Updates

**March 18, 2026**
- Added diagnostic scripts for Windows and Wazuh VM
- Implemented 14-day retention policy
- Resolved disk full issue causing data flow stoppage
- Created comprehensive troubleshooting documentation

---

## 📚 Additional Resources

- Wazuh Documentation: https://documentation.wazuh.com
- Splunk Documentation: https://docs.splunk.com
- DFIR-IRIS Documentation: https://docs.dfir-iris.org
- MISP Documentation: https://www.misp-project.org/documentation

---

**Last Updated**: March 18, 2026  
**Status**: ✅ Operational - Data flow restored, retention policy active
