# Wazuh VM 14-Day Retention Policy Guide

## Overview
This guide implements automated retention policies to prevent the Wazuh VM from filling up again while maintaining 14 days of searchable data.

---

## What Gets Retained

| Data Type | Retention | Location | Size Impact |
|-----------|-----------|----------|-------------|
| **OpenSearch Indices** | 14 days | `/var/lib/wazuh-indexer` | ~400MB/day |
| **Archive Logs** | 14 days | `/var/ossec/logs/archives/` | ~100MB/day |
| **Vulnerability DB** | Cleared weekly | `/var/ossec/queue/vd/` | Prevents 9GB+ bloat |
| **Splunk Data** | 90 days | Splunk VM (192.168.1.23) | Separate storage |

**Expected steady-state disk usage:** ~60-70% (28-32GB used of 48GB)

---

## Automated Retention Mechanisms

### 1. OpenSearch Index State Management (ISM)
**What it does:** Automatically deletes indices older than 14 days  
**How it works:** OpenSearch checks daily and removes old `wazuh-alerts-*` and `wazuh-archives-*` indices  
**Configuration:** ISM policy `wazuh-retention-14d`

**Verify it's working:**
```bash
# Check ISM policy exists
curl -k -u admin:$WAZUH_ADMIN_PASSWORD https://192.168.1.20:9200/_plugins/_ism/policies/wazuh-retention-14d

# List current indices (should only see last 14 days)
curl -k -u admin:$WAZUH_ADMIN_PASSWORD https://192.168.1.20:9200/_cat/indices?v | grep wazuh
```

### 2. Logrotate for Archive Files
**What it does:** Rotates and compresses archive logs daily, keeps 14 days  
**How it works:** Linux logrotate runs daily, compresses old files, deletes after 14 days  
**Configuration:** `/etc/logrotate.d/wazuh-archives`

**Verify it's working:**
```bash
# Test logrotate config
sudo logrotate -d /etc/logrotate.d/wazuh-archives

# Check archive files (should see .gz compressed files)
ls -lh /var/ossec/logs/archives/
```

### 3. Weekly Vulnerability Detection Cache Cleanup
**What it does:** Clears the VD cache every Sunday at 2 AM  
**How it works:** Cron job stops Wazuh, deletes `/var/ossec/queue/vd/*`, restarts  
**Configuration:** Root crontab

**Verify it's working:**
```bash
# Check cron job exists
sudo crontab -l | grep vd

# Check VD cache size (should be < 500MB)
sudo du -sh /var/ossec/queue/vd/
```

### 4. Daily Disk Space Monitoring
**What it does:** Checks disk usage daily at 6 AM, logs warning if > 85%  
**How it works:** Cron job runs `/usr/local/bin/check-wazuh-disk.sh`  
**Configuration:** Root crontab

**Verify it's working:**
```bash
# Manually run check
sudo /usr/local/bin/check-wazuh-disk.sh

# Check syslog for alerts
sudo grep "wazuh-disk-monitor" /var/log/syslog
```

---

## Manual Cleanup Commands

### If disk hits 90%+ again:
```bash
# Run emergency cleanup script
sudo /usr/local/bin/wazuh-emergency-cleanup.sh
```

### Delete specific date range:
```bash
# Delete all data from February 2026
curl -k -u admin:$WAZUH_ADMIN_PASSWORD -X DELETE "https://192.168.1.20:9200/wazuh-*-2026.02.*"

# Delete specific day
curl -k -u admin:$WAZUH_ADMIN_PASSWORD -X DELETE "https://192.168.1.20:9200/wazuh-*-2026.03.01"
```

### Clear VD cache manually:
```bash
sudo systemctl stop wazuh-manager
sudo rm -rf /var/ossec/queue/vd/*
sudo systemctl start wazuh-manager
```

---

## Monitoring Retention Policy Health

### Weekly Health Check (run every Monday):
```bash
# 1. Check disk usage
df -h /

# 2. Count indices (should be ~14-16)
curl -k -u admin:$WAZUH_ADMIN_PASSWORD https://192.168.1.20:9200/_cat/indices?v | grep wazuh | wc -l

# 3. Check oldest index
curl -k -u admin:$WAZUH_ADMIN_PASSWORD https://192.168.1.20:9200/_cat/indices?v | grep wazuh | sort

# 4. Check VD cache size
sudo du -sh /var/ossec/queue/vd/

# 5. Check archive files
ls -lh /var/ossec/logs/archives/ | tail -20
```

### Expected Results:
- Disk usage: 60-75%
- Number of indices: 28-32 (14 days × 2 types: alerts + archives)
- Oldest index: ~14 days old
- VD cache: < 500MB
- Archive files: 14 .json files + 14 .json.gz files

---

## Adjusting Retention Period

### To change from 14 days to 30 days:

**1. Update ISM policy:**
```bash
# Change "min_index_age": "14d" to "30d" in the policy
curl -k -u admin:$WAZUH_ADMIN_PASSWORD -X PUT "https://192.168.1.20:9200/_plugins/_ism/policies/wazuh-retention-14d" -H 'Content-Type: application/json' -d'
{
  "policy": {
    "description": "Delete Wazuh indices older than 30 days",
    "default_state": "active",
    "states": [
      {
        "name": "active",
        "actions": [],
        "transitions": [
          {
            "state_name": "delete",
            "conditions": {
              "min_index_age": "30d"
            }
          }
        ]
      },
      {
        "name": "delete",
        "actions": [{"delete": {}}],
        "transitions": []
      }
    ],
    "ism_template": [
      {
        "index_patterns": ["wazuh-alerts-*", "wazuh-archives-*"],
        "priority": 100
      }
    ]
  }
}
'
```

**2. Update logrotate:**
```bash
sudo nano /etc/logrotate.d/wazuh-archives
# Change "rotate 14" to "rotate 30"
```

**⚠️ Warning:** 30-day retention will use ~12GB more disk space. Only do this if you have 20GB+ free.

---

## Troubleshooting

### ISM policy not deleting old indices
```bash
# Check ISM is enabled
curl -k -u admin:$WAZUH_ADMIN_PASSWORD https://192.168.1.20:9200/_cluster/settings?include_defaults=true | grep ism

# Manually trigger ISM
curl -k -u admin:$WAZUH_ADMIN_PASSWORD -X POST "https://192.168.1.20:9200/_plugins/_ism/retry/wazuh-alerts-4.x-2026.02.01"
```

### Logrotate not running
```bash
# Check logrotate service
sudo systemctl status logrotate.timer

# Force run logrotate
sudo logrotate -f /etc/logrotate.d/wazuh-archives
```

### Cron jobs not executing
```bash
# Check cron service
sudo systemctl status cron

# View cron logs
sudo grep CRON /var/log/syslog | tail -20
```

---

## Splunk Retention (Separate)

Splunk on 192.168.1.23 has its own retention policy. To configure 90-day retention in Splunk:

1. Go to **Settings → Indexes → wazuh → Edit**
2. Set **Max Size**: 50GB
3. Set **Frozen Path**: (leave blank to delete)
4. Splunk will auto-delete oldest data when index hits 50GB

---

## Summary

**After implementing this retention policy:**
- ✅ Disk will never fill up again (auto-cleanup at 14 days)
- ✅ Always have 14 days of data in Wazuh for investigation
- ✅ Splunk retains 90 days for long-term analysis
- ✅ VD cache won't bloat to 9GB again
- ✅ Automated monitoring alerts you if disk hits 85%

**Next steps:**
1. Run `retention_policy_setup.sh` on Wazuh VM
2. Wait 24 hours and verify ISM deleted old indices
3. Add weekly health check to your calendar
