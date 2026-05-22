# TheHive and MISP Configuration Guide
**For Home SOC Lab**  
**Last Updated:** February 17, 2026

---

## Table of Contents
1. [TheHive Initial Configuration](#thehive-initial-configuration)
2. [MISP Initial Configuration](#misp-initial-configuration)
3. [Integration: TheHive ↔ MISP](#integration-thehive--misp)
4. [Integration: Wazuh → TheHive](#integration-wazuh--thehive)
5. [Operational Workflows](#operational-workflows)

---

## TheHive Initial Configuration

### Access TheHive
- URL: http://192.168.1.22:9000
- Username: `admin@thehive.local`
- Password: (stored in 1Password)

---

### Step 1: Create Your Organization

1. Click **Platform Management** (hamburger menu top left)
2. Click **Organizations**
3. Click **Add Organization**
4. Fill in:
   - **Name:** `Home SOC` (or your preferred name)
   - **Description:** `Personal Security Operations Center`
5. Click **Confirm**

---

### Step 2: Create Additional Users

1. Go to **Platform Management → Users**
2. Click **Add User**
3. Create users as needed:

**Example Analyst User:**
- **Login:** `analyst@homesoc.local`
- **Name:** `SOC Analyst`
- **Organization:** `Home SOC`
- **Profile:** `analyst` (can create/edit cases)
- **Password:** Set a strong password

**Profile Types:**
- **admin:** Full administrative access
- **analyst:** Can create and manage cases
- **read-only:** View-only access

---

### Step 3: Configure Case Templates

Case templates speed up incident creation by pre-populating fields.

1. Go to **Platform Management → Case Templates**
2. Click **Add Case Template**

**Example Template: Malware Infection**
```
Name: Malware Infection
Display Name: Malware Infection Response
Title Prefix: MAL
Description Template:
---
## Initial Detection
- **Alert Source:** [Wazuh/EDR/User Report]
- **Affected System:** [Hostname/IP]
- **Detection Time:** [Timestamp]

## Indicators
- **File Hash:** 
- **IP Address:**
- **Domain:**

## Initial Actions Taken
- [ ] System isolated from network
- [ ] Memory dump captured
- [ ] Disk image acquired
- [ ] User account disabled

## Investigation Notes
[Add detailed notes here]
---

Severity: Medium
TLP: AMBER
PAP: AMBER
Tags: malware, incident-response

Tasks:
1. Isolate affected system
2. Capture volatile memory
3. Collect disk image
4. Analyze malware sample
5. Check for lateral movement
6. Remediate and restore
7. Document lessons learned
```

**Other Recommended Templates:**
- Phishing Investigation
- Unauthorized Access
- Data Exfiltration
- Vulnerability Management
- False Positive Review

---

### Step 4: Configure Observables Types

Observables are IOCs (Indicators of Compromise) you track in cases.

TheHive comes with standard types pre-configured:
- IP addresses
- Domains
- File hashes (MD5, SHA1, SHA256)
- URLs
- Email addresses
- Filenames
- User accounts

**To add custom observable types:**
1. Go to **Platform Management → Observable Types**
2. Click **Add Observable Type**
3. Example: `bitcoin-address`, `ssh-key`, `certificate-hash`

---

### Step 5: Configure Tags

Tags help categorize and search cases.

**Recommended Tag Structure:**

**Threat Type:**
- `malware`
- `phishing`
- `ransomware`
- `insider-threat`
- `ddos`
- `brute-force`
- `web-attack`

**Source:**
- `wazuh-alert`
- `user-report`
- `threat-intel`
- `vulnerability-scan`

**Status:**
- `investigating`
- `contained`
- `remediated`
- `false-positive`

**Severity:**
- `critical`
- `high`
- `medium`
- `low`
- `info`

---

### Step 6: Configure Custom Fields (Optional)

Custom fields add metadata to cases beyond the standard fields.

1. Go to **Platform Management → Custom Fields**
2. Click **Add Custom Field**

**Example Custom Fields:**
- `Estimated Cost` (number)
- `Business Unit Affected` (string)
- `Compliance Impact` (boolean)
- `Recovery Time` (date)

---

### Step 7: Test Case Creation

1. Click **Cases** in the left menu
2. Click **New Case**
3. Fill in:
   - **Title:** `Test Incident - Phishing Email`
   - **Severity:** Medium
   - **TLP:** AMBER
   - **Description:** Test case for workflow validation
4. Click **Confirm**

**Add Tasks:**
1. Open the case
2. Click **Tasks** tab
3. Click **Add Task**
4. Example tasks:
   - `Analyze email headers`
   - `Check URL reputation`
   - `Search for similar emails`

**Add Observables:**
1. Click **Observables** tab
2. Click **Add Observable**
3. Add test IOCs:
   - Type: `domain`, Value: `malicious-test.example.com`
   - Type: `ip`, Value: `1.2.3.4`
   - Type: `hash`, Value: `d41d8cd98f00b204e9800998ecf8427e`

---

## MISP Initial Configuration

### Access MISP
- URL: https://192.168.1.24
- Username: `admin@admin.test`
- Password: (stored in 1Password)

---

### Step 1: Complete Initial Setup Wizard

On first login after changing password:

1. **Accept Terms of Use** (if prompted)
2. **Set Organization Details:**
   - Click **Administration → List Organizations**
   - Edit the default `ORGNAME` organization:
     - **Name:** `Home SOC`
     - **Description:** `Personal Security Operations Center`
     - **Nationality:** Select your country
     - **Sector:** Individual/Home
     - **UUID:** (auto-generated, leave as is)
   - Click **Submit**

---

### Step 2: Configure MISP Settings

1. Click **Administration → Server Settings & Maintenance**
2. Click **MISP Settings**

**Critical Settings to Configure:**

**MISP.baseurl**
- Current value: `https://192.168.1.24`
- ✅ Already configured correctly

**MISP.host_org_id**
- Set to: `1` (your Home SOC organization)

**MISP.email**
- Set to: Your email (e.g., `admin@homesoc.local`)

**MISP.contact**
- Set to: Your email

**MISP.live**
- Set to: `true` (enables the instance)

**GnuPG Settings** (Optional - for encrypted sharing)
- `GnuPG.email`: Your GPG email
- `GnuPG.homedir`: `/var/www/MISP/.gnupg` (default)
- `GnuPG.password`: Your GPG key password (if using)

**Search Settings:**
- `MISP.background_jobs`: `true` (better performance)
- `MISP.cached_attachments`: `true` (faster downloads)

---

### Step 3: Enable and Update Feeds

Feeds provide threat intelligence from external sources.

1. Click **Sync Actions → List Feeds**
2. Enable recommended feeds by clicking the **Enable** icon:

**Essential Free Feeds:**
- ✅ **CIRCL OSINT Feed** - General threat intel
- ✅ **Abuse.ch URLhaus** - Malicious URLs
- ✅ **Abuse.ch Feodo Tracker** - Botnet C2 servers
- ✅ **Abuse.ch SSL Blacklist** - Malicious SSL certificates
- ✅ **AlienVault OTX** - Community threat intel
- ✅ **Botvrij.eu** - IP reputation
- ✅ **Emerging Threats** - IDS/IPS rules

**To Enable a Feed:**
1. Click the feed name
2. Click **Edit Feed**
3. Check **Enabled**
4. Click **Submit**

**To Fetch Feed Data:**
1. Click **Sync Actions → List Feeds**
2. Click **Fetch and store all feed data** at the top
3. Wait for feeds to download (can take 10-30 minutes first time)

**Schedule Automatic Updates:**
1. Go to **Administration → Scheduled Tasks**
2. Enable `fetch_feeds` task
3. Set to run daily at a time that works for you (e.g., 3:00 AM)

---

### Step 4: Configure Taxonomies

Taxonomies are classification schemes for events.

1. Click **Event Actions → List Taxonomies**
2. Enable essential taxonomies:

**Essential Taxonomies:**
- ✅ **admiralty-scale** - Source reliability
- ✅ **tlp** - Traffic Light Protocol (sharing restrictions)
- ✅ **misp-galaxy** - Advanced threat actors and tools
- ✅ **kill-chain** - Attack lifecycle phases
- ✅ **workflow** - Event state tracking
- ✅ **PAP** - Permissible Actions Protocol
- ✅ **malware_classification** - Malware categories

**To Enable:**
1. Click the **Enable** icon next to each taxonomy
2. Once enabled, click **Update** to get latest definitions

---

### Step 5: Enable Galaxies

Galaxies provide contextual information about threats (APT groups, tools, techniques).

1. Click **Galaxies**
2. Click **Update Galaxies** at the top
3. Wait for update to complete

**Key Galaxy Clusters:**
- **Threat Actor** - APT groups and nation-state actors
- **Tool** - Malware and hacking tools
- **MITRE ATT&CK** - Adversary tactics and techniques
- **Ransomware** - Known ransomware families
- **Exploit-Kit** - Exploit delivery frameworks

These are automatically available after update.

---

### Step 6: Configure Warning Lists

Warning lists help reduce false positives by filtering known-good indicators.

1. Click **Warning Lists**
2. Enable lists to exclude from correlation:

**Recommended Warning Lists:**
- ✅ **List of known IPv4 public DNS resolvers** (Google DNS, Cloudflare, etc.)
- ✅ **List of known microsoft domains**
- ✅ **List of known google domains**
- ✅ **Top 10K websites from Cisco Umbrella**
- ✅ **List of known CDN domains**
- ✅ **RFC1918 Private IP addresses**

**To Enable:**
- Click **Enable** next to each list
- Click **Update** to get latest data

---

### Step 7: Create Your First Event

Test the system by creating a sample threat event.

1. Click **Event Actions → Add Event**
2. Fill in:

**Example Phishing Event:**
```
Distribution: Your organization only
Threat Level: Low
Analysis: Initial
Event Info: Test Phishing Campaign - Fake Microsoft Login
Date: [Today]
Tags: 
  - tlp:amber
  - phishing
  - credential-harvesting
```

3. Click **Submit**

**Add Attributes (IOCs):**
1. Click **Add Attribute**
2. Add test indicators:
   - **Category:** Network activity
   - **Type:** domain
   - **Value:** `fake-microsoft-login.example.com`
   - **Comment:** Phishing domain impersonating Microsoft
   - **IDS Flag:** Yes (to use in detection rules)
   
3. Add more attributes:
   - Type: `ip-dst`, Value: `203.0.113.10` (example IP)
   - Type: `email-src`, Value: `noreply@fakemicrosoft.com`
   - Type: `url`, Value: `https://fake-microsoft-login.example.com/login`

**Add MITRE ATT&CK Tags:**
1. Click **Add Tag**
2. Search for: `misp-galaxy:mitre-attack-pattern`
3. Select relevant techniques:
   - `Phishing - T1566`
   - `Credential Access - TA0006`

**Publish the Event:**
1. Click **Publish Event** at the top
2. This makes it available for correlation and sharing

---

### Step 8: Set Up Attribute Correlation

MISP automatically correlates indicators across events.

**Enable Correlation:**
1. Go to **Administration → Server Settings → MISP Settings**
2. Find `MISP.background_jobs`
3. Set to `true`
4. Click **Save**

**View Correlations:**
1. Open any event with attributes
2. Click on an attribute
3. If correlations exist, you'll see **Related Events** showing where else this indicator appears

---

## Integration: TheHive ↔ MISP

Connecting TheHive and MISP allows you to:
- Import threat intelligence from MISP into TheHive cases
- Export IOCs from TheHive cases to MISP events
- Automatically enrich observables with MISP context

---

### Step 1: Generate MISP API Key

1. Log into MISP (https://192.168.1.24)
2. Click **My Account** (top right, click your email)
3. Scroll to **Auth Keys** section
4. Click **Add authentication key**
5. Fill in:
   - **Comment:** `TheHive Integration`
   - **Allowed IPs:** (leave blank for no restriction)
6. Click **Submit**
7. **Copy the API key** immediately - it won't be shown again
8. Save the key in 1Password as `MISP API Key - TheHive`

---

### Step 2: Configure MISP Connection in TheHive

1. Log into TheHive (http://192.168.1.22:9000)
2. Click **Platform Management**
3. Click **Connectors** (or **MISP Servers** if available)
4. Click **Add MISP Connection**

**Configuration:**
```
Name: Home MISP
URL: https://192.168.1.24
Authentication Key: [Paste the MISP API key]
Certificate Check: Disabled (we're using self-signed cert)
Purpose: ImportAndExport
Max Attributes: 1000
Max Age: 365 days
Tags: [leave empty or add filtering tags]
```

5. Click **Save**
6. Click **Test Connection** to verify

**If test fails:**
- Verify MISP is accessible from TheHive VM:
  ```bash
  # SSH into TheHive
  curl -k https://192.168.1.24
  ```
- Check the API key is correct
- Ensure MISP baseurl is set to `https://192.168.1.24`

---

### Step 3: Import MISP Events into TheHive

**Manual Import:**
1. In TheHive, go to a case
2. Click **Observables** tab
3. Click **Import from MISP**
4. Search for MISP event by:
   - Event ID
   - Tag
   - Date range
5. Select the event
6. Choose which attributes to import
7. Click **Import**

**Automatic Import:**
1. Set up synchronization rules in **Platform Management → Connectors**
2. Configure to automatically import events with specific tags
3. Example: Auto-import any MISP event tagged `thehive:import=true`

---

### Step 4: Export TheHive Cases to MISP

**Manual Export:**
1. Open a case in TheHive
2. Click **Export to MISP**
3. Configure:
   - **Distribution:** Your organization only
   - **Threat Level:** Based on case severity
   - **Analysis:** Ongoing/Completed
4. Click **Export**
5. Case observables become MISP event attributes

**Automatic Export:**
Configure in case templates to auto-export when case is closed.

---

## Integration: Wazuh → TheHive

Connect Wazuh alerts directly to TheHive to automatically create cases from security events.

---

### Step 1: Generate TheHive API Key

1. Log into TheHive
2. Click your username (top right)
3. Click **API Keys**
4. Click **Create API Key**
5. Fill in:
   - **Name:** `Wazuh Integration`
   - **User:** `admin@thehive.local` (or create dedicated service account)
6. Click **Create**
7. **Copy the API key** and save in 1Password as `TheHive API Key - Wazuh`

---

### Step 2: Install TheHive Integration on Wazuh

SSH into the Wazuh server:

```bash
ssh wazuh@192.168.1.20
sudo -i
```

**Install Python dependencies:**
```bash
/var/ossec/framework/python/bin/pip3 install thehive4py requests
```

**Create integration script:**
```bash
cat > /var/ossec/integrations/custom-thehive.py << 'EOF'
#!/var/ossec/framework/python/bin/python3
import sys
import json
import requests
from thehive4py.api import TheHiveApi
from thehive4py.models import Alert

# Configuration
THEHIVE_URL = "http://192.168.1.22:9000"
THEHIVE_API_KEY = "<INSERT_YOUR_API_KEY>"  # Replace with your actual key from TheHive

# Read alert from stdin
alert_file = open(sys.argv[1])
alert = json.loads(alert_file.read())
alert_file.close()

# Connect to TheHive
api = TheHiveApi(THEHIVE_URL, THEHIVE_API_KEY, cert=False)

# Create alert
title = f"Wazuh Alert: {alert['rule']['description']}"
description = f"""
## Wazuh Alert Details

**Rule ID:** {alert['rule']['id']}
**Level:** {alert['rule']['level']}
**Description:** {alert['rule']['description']}

**Agent:** {alert.get('agent', {}).get('name', 'N/A')}
**Location:** {alert.get('location', 'N/A')}

**Full Log:**
```
{alert.get('full_log', 'N/A')}
```
"""

severity_map = {
    range(0, 4): 1,    # Low
    range(4, 8): 2,    # Medium
    range(8, 12): 3,   # High
    range(12, 16): 4   # Critical
}

rule_level = alert['rule']['level']
severity = next((v for k, v in severity_map.items() if rule_level in k), 2)

thehive_alert = Alert(
    title=title,
    tlp=2,  # AMBER
    tags=['wazuh', f"rule:{alert['rule']['id']}"],
    description=description,
    type='wazuh-alert',
    source='Wazuh',
    sourceRef=alert['id'],
    severity=severity,
    artifacts=[]
)

# Add observables
if 'data' in alert:
    if 'srcip' in alert['data']:
        thehive_alert.artifacts.append({'dataType': 'ip', 'data': alert['data']['srcip']})
    if 'dstip' in alert['data']:
        thehive_alert.artifacts.append({'dataType': 'ip', 'data': alert['data']['dstip']})

# Send to TheHive
response = api.create_alert(thehive_alert)
print(json.dumps(response.json(), indent=2))
EOF
```

**Replace the API key:**
```bash
nano /var/ossec/integrations/custom-thehive.py
# Update the line: THEHIVE_API_KEY = "<INSERT_YOUR_API_KEY>"
# Save and exit
```

**Make script executable:**
```bash
chmod 750 /var/ossec/integrations/custom-thehive.py
chown root:wazuh /var/ossec/integrations/custom-thehive.py
```

---

### Step 3: Configure Wazuh to Send Alerts

Edit Wazuh configuration:

```bash
nano /var/ossec/etc/ossec.conf
```

Add this integration block inside `<ossec_config>`:

```xml
<integration>
  <name>custom-thehive.py</name>
  <hook_url>http://192.168.1.22:9000</hook_url>
  <level>7</level>
  <alert_format>json</alert_format>
</integration>
```

This sends all alerts level 7 and above to TheHive.

**Restart Wazuh:**
```bash
systemctl restart wazuh-manager
```

---

### Step 4: Test the Integration

**Trigger a test alert in Wazuh:**

```bash
# On Wazuh server
logger -p auth.alert "TEST: Multiple authentication failures from 10.0.0.1"
```

**Check TheHive:**
1. Go to http://192.168.1.22:9000
2. Click **Alerts** in left menu
3. You should see a new alert from Wazuh
4. Click **Import** to create a case from the alert

**Check Wazuh logs for errors:**
```bash
tail -f /var/ossec/logs/integrations.log
```

---

## Operational Workflows

### Workflow 1: Phishing Email Investigation

**Detection (Wazuh/User Report):**
1. User reports suspicious email
2. Create case in TheHive from template: "Phishing Investigation"

**Analysis (TheHive):**
1. Add email observables:
   - Sender email address
   - Reply-to address
   - URLs in email
   - Attachment hashes
2. Check observables against MISP:
   - Click each observable
   - Click "Search in MISP"
   - Review any matches
3. Add tasks:
   - Analyze email headers
   - Check URL reputation
   - Scan attachment (if safe to do so)
   - Search mailboxes for similar emails

**Enrichment (MISP):**
1. If URLs/domains are malicious, create MISP event
2. Tag with `phishing`, `tlp:amber`, relevant ATT&CK techniques
3. Add to relevant feeds for sharing

**Response:**
1. Block sender domain at email gateway
2. Add IOCs to Wazuh rules for future detection
3. Update case with remediation steps
4. Close case and export to MISP

---

### Workflow 2: Malware Detection

**Detection (Wazuh):**
1. Wazuh alerts on suspicious file execution
2. Alert auto-creates TheHive case via integration

**Containment (TheHive):**
1. Add task: "Isolate affected system"
2. Add observable: File hash
3. Check hash against MISP and VirusTotal
4. Document containment actions

**Investigation:**
1. If hash is known malware:
   - Check MISP for related campaigns
   - Search Wazuh for other affected systems
2. If hash is unknown:
   - Upload to hybrid-analysis or similar
   - Create MISP event with analysis results

**Recovery:**
1. Rebuild or clean affected system
2. Update antivirus signatures
3. Add detection rule to Wazuh
4. Close case

---

### Workflow 3: Threat Hunting

**Weekly Threat Hunt:**
1. Review MISP feeds for new IOCs
2. Search Wazuh archives for historical matches:
   ```
   # In Grafana or Wazuh dashboard
   Search for: [IOC from MISP]
   Time range: Last 30 days
   ```
3. If matches found:
   - Create TheHive case
   - Investigate scope
   - Remediate if needed

**Proactive Hunt:**
1. Create hunt hypothesis (e.g., "Are there signs of data exfiltration?")
2. Define search criteria in Wazuh
3. Create TheHive case to track hunt
4. Document findings
5. If threats found, escalate to incident

---

### Workflow 4: Vulnerability Management

**Detection (Wazuh Vulnerability Scanner):**
1. Wazuh detects vulnerable packages on endpoints
2. Review in Wazuh dashboard under Vulnerabilities

**Tracking (TheHive):**
1. Create case: "Vulnerability Remediation - [CVE-XXXX-XXXX]"
2. Add affected systems as observables
3. Create tasks:
   - Test patch in dev environment
   - Schedule maintenance window
   - Deploy patch
   - Verify remediation

**Intelligence (MISP):**
1. Check MISP for exploit activity related to CVE
2. If active exploitation observed, prioritize patching
3. Share remediation status with threat intel community

---

## Best Practices

### TheHive
- ✅ Create case templates for common incident types
- ✅ Use consistent tagging for better searching
- ✅ Close cases promptly with detailed resolution notes
- ✅ Review metrics weekly (case volume, MTTR, etc.)
- ✅ Export significant cases to MISP for community benefit

### MISP
- ✅ Update feeds daily or at minimum weekly
- ✅ Set appropriate TLP levels (AMBER for internal, WHITE for shareable)
- ✅ Use taxonomies consistently for classification
- ✅ Tag events with MITRE ATT&CK techniques
- ✅ Regularly review and prune old events (>1 year with no activity)

### Integration
- ✅ Don't auto-create cases for every Wazuh alert - filter by severity (level 7+)
- ✅ Deduplicate similar alerts before case creation
- ✅ Use MISP warning lists to reduce false positives
- ✅ Regularly review integration logs for errors

---

## Troubleshooting

### TheHive Issues

**Can't log in after password change:**
```bash
# SSH to TheHive VM
docker exec -it thehive /opt/thehive/bin/thehive admin:create newadmin@thehive.local password AdminUser Admins
```

**Cortex connection fails:**
- Verify Cortex is running: `docker ps | grep cortex`
- Check API key is correct
- Test connection: `curl http://localhost:9001/api/status`

### MISP Issues

**Feeds won't update:**
- Check disk space: `df -h`
- Check Redis is running: `docker ps | grep redis`
- Check logs: `docker logs misp-docker-misp-core-1`

**Attribute correlation not working:**
- Ensure background jobs are enabled in MISP settings
- Check Redis connectivity
- Manually trigger correlation: MISP → Administration → Diagnostic → Correlations

**Can't access from browser:**
- Verify base URL is set correctly: https://192.168.1.24
- Check iptables rules allow Docker forwarding
- Test from MISP VM: `curl -k https://localhost`

### Integration Issues

**TheHive can't reach MISP:**
```bash
# From TheHive VM
curl -k https://192.168.1.24
# Should return HTML or redirect
```

**Wazuh integration not creating alerts:**
```bash
# Check integration logs
tail -f /var/ossec/logs/integrations.log

# Test script manually
/var/ossec/integrations/custom-thehive.py /tmp/test-alert.json
```

---

## Next Steps

Once TheHive and MISP are configured:

1. **Populate MISP with threat intelligence:**
   - Enable and fetch all recommended feeds
   - Create events for known threats in your environment
   - Import industry-specific threat intel

2. **Create TheHive playbooks:**
   - Document response procedures for each incident type
   - Create automated tasks that trigger on specific alert types
   - Build metrics dashboards to track MTTR and case volumes

3. **Integrate with Wazuh:**
   - Configure alert forwarding for high-severity events
   - Create custom Wazuh rules based on MISP IOCs
   - Set up automatic observable enrichment

4. **Train on the platform:**
   - Run tabletop exercises using TheHive
   - Practice threat hunting with MISP intelligence
   - Document lessons learned in TheHive cases

---

*This completes the initial configuration for TheHive and MISP. Both platforms are now ready for operational use in your home SOC environment.*
