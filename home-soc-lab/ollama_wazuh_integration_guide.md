# Ollama AI Integration Guide
**AI-Powered Security Alert Analysis**  
**Last Updated:** February 18, 2026

---

## Overview

This guide covers integrating Ollama (running on your RTX 4070 Ti desktop) with Wazuh for automated alert analysis and creating cases in TheHive/MISP.

**Architecture:**
```
Wazuh Alert (Level 12+) 
    → Ollama AI Analysis (RTX 4070 Ti)
    → TheHive Case Creation
    → MISP Event Creation
```

---

## Ollama Configuration

### Current Setup
- **Host:** Windows Desktop (192.168.1.49)
- **GPU:** NVIDIA RTX 4070 Ti (16GB VRAM)
- **API Endpoint:** http://192.168.1.49:11434
- **Network Access:** Enabled (listening on 0.0.0.0:11434)

### Installed Models
| Model | Parameters | Best For |
|-------|------------|----------|
| **gpt-oss:20b** | 20.9B | Fast general analysis, low latency |
| **qwen2.5-coder:32b** | 32.8B | Code analysis, technical details |
| **mistral-large:latest** | 122.6B | Deep analysis, complex reasoning |

**Recommendation:** Use `gpt-oss:20b` for automated alert analysis (fastest response time)

---

## Part 1: Automated Alert Analysis (Level 12+)

### Step 1: Create Enhanced Ollama Analysis Script

SSH into Wazuh:
```bash
ssh wazuh@192.168.1.20
sudo -i
```

Create the enhanced integration script:

```bash
cat > /var/ossec/integrations/ollama-thehive.py << 'EOF'
#!/var/ossec/framework/python/bin/python3
"""
Wazuh → Ollama → TheHive/MISP Integration
Analyzes high-severity alerts with AI and creates cases
"""
import sys
import json
import requests
from datetime import datetime

# Configuration
OLLAMA_URL = "http://192.168.1.49:11434/api/generate"
OLLAMA_MODEL = "gpt-oss:20b"
THEHIVE_URL = "http://192.168.1.22:9000"
THEHIVE_API_KEY = "<INSERT_YOUR_API_KEY>"  # Get from TheHive
MISP_URL = "https://192.168.1.24"
MISP_API_KEY = "<INSERT_YOUR_API_KEY>"  # Get from MISP

# Read alert from Wazuh
alert_file = open(sys.argv[1])
alert = json.loads(alert_file.read())
alert_file.close()

# Extract key alert details
rule_desc = alert['rule']['description']
rule_level = alert['rule']['level']
rule_id = alert['rule']['id']
agent_name = alert.get('agent', {}).get('name', 'N/A')
agent_ip = alert.get('agent', {}).get('ip', 'N/A')
full_log = alert.get('full_log', 'N/A')
timestamp = alert.get('timestamp', datetime.now().isoformat())

# Extract observables
observables = []
if 'data' in alert:
    if 'srcip' in alert['data']:
        observables.append({'type': 'ip', 'value': alert['data']['srcip']})
    if 'dstip' in alert['data']:
        observables.append({'type': 'ip', 'value': alert['data']['dstip']})
    if 'url' in alert['data']:
        observables.append({'type': 'url', 'value': alert['data']['url']})
    if 'file' in alert['data']:
        observables.append({'type': 'filename', 'value': alert['data']['file']})

print(f"\n{'='*70}")
print(f"WAZUH ALERT ANALYSIS - Level {rule_level} (Critical/High Severity)")
print(f"{'='*70}")
print(f"Rule: {rule_desc}")
print(f"Agent: {agent_name} ({agent_ip})")
print(f"Time: {timestamp}")
print(f"{'='*70}\n")

# Prepare AI analysis prompt
prompt = f"""You are a security analyst. Analyze this critical security alert and provide:

1. **Threat Assessment** (1-2 sentences)
   - What is the likely threat?
   - Is this a true positive or false positive?

2. **MITRE ATT&CK Mapping** (if applicable)
   - List relevant technique IDs (e.g., T1078, T1059)

3. **Immediate Actions** (numbered list, 3-5 steps)
   - What should the SOC analyst do RIGHT NOW?

4. **Investigation Questions** (2-3 questions)
   - What additional data should be gathered?

Keep the response concise and actionable.

ALERT DETAILS:
Rule ID: {rule_id}
Description: {rule_desc}
Severity Level: {rule_level}
Affected System: {agent_name} ({agent_ip})
Timestamp: {timestamp}
Full Log: {full_log}

Observables:
{json.dumps(observables, indent=2) if observables else 'None extracted'}
"""

# Send to Ollama for AI analysis
print("🤖 Analyzing with Ollama AI (this may take 10-30 seconds)...\n")
try:
    response = requests.post(OLLAMA_URL, 
        json={
            'model': OLLAMA_MODEL,
            'prompt': prompt,
            'stream': False,
            'options': {
                'temperature': 0.3,  # Lower = more focused/deterministic
                'top_p': 0.9
            }
        },
        timeout=120
    )
    
    if response.status_code == 200:
        ai_analysis = response.json()['response']
        print("AI ANALYSIS:")
        print("-" * 70)
        print(ai_analysis)
        print("-" * 70)
    else:
        ai_analysis = f"Ollama API Error: {response.status_code}"
        print(f"⚠️  {ai_analysis}")

except Exception as e:
    ai_analysis = f"Ollama Connection Error: {str(e)}"
    print(f"⚠️  {ai_analysis}")

# Save analysis to file for TheHive integration
analysis_data = {
    'alert': alert,
    'ai_analysis': ai_analysis,
    'observables': observables,
    'timestamp': datetime.now().isoformat()
}

output_file = f"/tmp/wazuh-ai-analysis-{rule_id}-{timestamp.replace(':', '-')}.json"
with open(output_file, 'w') as f:
    json.dump(analysis_data, f, indent=2)

print(f"\n✅ Analysis saved to: {output_file}")
print(f"📊 Ready for TheHive case creation\n")

# TODO: Uncomment when TheHive license is active
# create_thehive_case(analysis_data)
# create_misp_event(analysis_data)

EOF

chmod 750 /var/ossec/integrations/ollama-thehive.py
chown root:wazuh /var/ossec/integrations/ollama-thehive.py
```

---

### Step 2: Configure Wazuh to Trigger AI Analysis

Edit Wazuh configuration:

```bash
nano /var/ossec/etc/ossec.conf
```

Add this integration block inside `<ossec_config>`:

```xml
<integration>
  <name>ollama-thehive.py</name>
  <hook_url>http://192.168.1.49:11434</hook_url>
  <level>12</level>
  <alert_format>json</alert_format>
</integration>
```

**This sends all alerts level 12 and above to Ollama for AI analysis.**

Restart Wazuh:
```bash
systemctl restart wazuh-manager
```

---

### Step 3: Test the Integration

Generate a test high-severity alert:

```bash
# Simulate multiple failed authentication attempts (should trigger level 10+)
for i in {1..10}; do
  logger -p auth.warning "Failed password for invalid user test from 10.0.0.$i port 22 ssh2"
  sleep 1
done

# Or trigger a sudo usage alert
sudo su -
```

Check the integration logs:
```bash
tail -f /var/ossec/logs/integrations.log
```

You should see:
```
WAZUH ALERT ANALYSIS - Level 12 (Critical/High Severity)
=====================================
🤖 Analyzing with Ollama AI...
AI ANALYSIS:
...
✅ Analysis saved to: /tmp/wazuh-ai-analysis-...
```

---

## Part 2: TheHive Case Creation (Automated)

**Prerequisites:**
- TheHive community license activated
- TheHive API key generated

### Step 1: Get TheHive API Key

1. Log into TheHive: http://192.168.1.22:9000
2. Click your username → **API Keys**
3. Click **Create API Key**
4. Name: `Wazuh AI Integration`
5. **Copy the key** → Save in 1Password

### Step 2: Update Integration Script with TheHive

Edit the script:
```bash
nano /var/ossec/integrations/ollama-thehive.py
```

Update the API key:
```python
THEHIVE_API_KEY = "<INSERT_YOUR_API_KEY>"
```

Add TheHive case creation function (add after the analysis_data section):

```python
def create_thehive_case(analysis_data):
    """Create a case in TheHive with AI analysis"""
    alert = analysis_data['alert']
    ai_analysis = analysis_data['ai_analysis']
    
    case_title = f"[AI-Analyzed] {alert['rule']['description']}"
    
    case_description = f"""
## Wazuh Alert - AI Analysis

**Rule:** {alert['rule']['id']} - {alert['rule']['description']}
**Severity:** Level {alert['rule']['level']}
**Agent:** {alert.get('agent', {}).get('name', 'N/A')}
**Timestamp:** {alert.get('timestamp', 'N/A')}

---

## AI Analysis (Ollama - {OLLAMA_MODEL})

{ai_analysis}

---

## Full Alert Data

```json
{json.dumps(alert, indent=2)}
```
"""
    
    # Create case via TheHive API
    case_data = {
        "title": case_title,
        "description": case_description,
        "severity": 3 if alert['rule']['level'] >= 12 else 2,  # High/Critical
        "tlp": 2,  # AMBER
        "pap": 2,  # AMBER
        "tags": [
            "wazuh",
            "ai-analyzed",
            f"rule:{alert['rule']['id']}",
            f"level:{alert['rule']['level']}"
        ],
        "customFields": {}
    }
    
    try:
        headers = {
            'Authorization': f'Bearer {THEHIVE_API_KEY}',
            'Content-Type': 'application/json'
        }
        
        response = requests.post(
            f"{THEHIVE_URL}/api/v1/case",
            json=case_data,
            headers=headers,
            timeout=30
        )
        
        if response.status_code == 201:
            case = response.json()
            case_id = case.get('_id', 'unknown')
            print(f"✅ TheHive case created: {case_id}")
            
            # Add observables to the case
            for obs in analysis_data['observables']:
                add_observable_to_case(case_id, obs)
            
            return case_id
        else:
            print(f"⚠️  TheHive case creation failed: {response.status_code}")
            print(response.text)
            
    except Exception as e:
        print(f"⚠️  TheHive error: {e}")
    
    return None

def add_observable_to_case(case_id, observable):
    """Add an observable to TheHive case"""
    obs_data = {
        "dataType": observable['type'],
        "data": observable['value'],
        "tlp": 2,
        "ioc": True,
        "tags": ["wazuh-extracted"]
    }
    
    try:
        headers = {
            'Authorization': f'Bearer {THEHIVE_API_KEY}',
            'Content-Type': 'application/json'
        }
        
        response = requests.post(
            f"{THEHIVE_URL}/api/v1/case/{case_id}/artifact",
            json=obs_data,
            headers=headers,
            timeout=30
        )
        
        if response.status_code == 201:
            print(f"  ↳ Added observable: {observable['type']} = {observable['value']}")
    except Exception as e:
        print(f"  ↳ Observable add failed: {e}")
```

Then uncomment the function call at the bottom:
```python
# Uncomment these when ready:
create_thehive_case(analysis_data)
# create_misp_event(analysis_data)  # Part 3
```

Save and test!

---

## Part 3: MISP Event Creation (Automated)

### Step 1: Get MISP API Key

1. Log into MISP: https://192.168.1.24
2. Click **My Account** (top right)
3. Scroll to **Auth Keys**
4. Click **Add authentication key**
5. Comment: `Wazuh AI Integration`
6. Click **Submit**
7. **Copy the key** → Save in 1Password

### Step 2: Update Integration Script with MISP

Edit the script:
```bash
nano /var/ossec/integrations/ollama-thehive.py
```

Update the MISP API key:
```python
MISP_API_KEY = "<INSERT_YOUR_API_KEY>"
```

Add MISP event creation function:

```python
def create_misp_event(analysis_data):
    """Create a threat event in MISP"""
    alert = analysis_data['alert']
    ai_analysis = analysis_data['ai_analysis']
    
    event_info = f"Wazuh Alert: {alert['rule']['description']}"
    
    event_data = {
        "Event": {
            "info": event_info,
            "distribution": "1",  # Your organization only
            "threat_level_id": "2",  # Medium (adjust based on level)
            "analysis": "1",  # Initial
            "published": False,
            "Attribute": []
        }
    }
    
    # Add observables as MISP attributes
    for obs in analysis_data['observables']:
        attribute = {
            "category": "Network activity",
            "type": obs['type'],
            "value": obs['value'],
            "to_ids": True,
            "comment": f"Extracted from Wazuh alert {alert['rule']['id']}"
        }
        event_data["Event"]["Attribute"].append(attribute)
    
    # Add AI analysis as internal comment
    event_data["Event"]["Attribute"].append({
        "category": "Internal reference",
        "type": "comment",
        "value": f"AI Analysis:\n{ai_analysis}",
        "to_ids": False
    })
    
    try:
        headers = {
            'Authorization': MISP_API_KEY,
            'Content-Type': 'application/json',
            'Accept': 'application/json'
        }
        
        response = requests.post(
            f"{MISP_URL}/events/add",
            json=event_data,
            headers=headers,
            verify=False,  # Self-signed cert
            timeout=30
        )
        
        if response.status_code == 200:
            event = response.json()
            event_id = event.get('Event', {}).get('id', 'unknown')
            print(f"✅ MISP event created: {event_id}")
            
            # Add tags
            add_misp_tags(event_id, alert)
            
            return event_id
        else:
            print(f"⚠️  MISP event creation failed: {response.status_code}")
            
    except Exception as e:
        print(f"⚠️  MISP error: {e}")
    
    return None

def add_misp_tags(event_id, alert):
    """Add taxonomies to MISP event"""
    tags = [
        "tlp:amber",
        "workflow:state=\"incomplete\"",
        f"wazuh:rule-id=\"{alert['rule']['id']}\""
    ]
    
    for tag in tags:
        try:
            headers = {
                'Authorization': MISP_API_KEY,
                'Content-Type': 'application/json'
            }
            
            requests.post(
                f"{MISP_URL}/tags/attachTagToObject",
                json={"uuid": event_id, "tag": tag},
                headers=headers,
                verify=False,
                timeout=10
            )
        except:
            pass  # Tags are optional
```

Uncomment the function call:
```python
create_thehive_case(analysis_data)
create_misp_event(analysis_data)
```

Save the script!

---

## Part 4: Complete Workflow Testing

### Test the Full Pipeline

1. **Generate a critical alert:**
```bash
# On Wazuh server
logger -p auth.alert "CRITICAL: Multiple failed root login attempts from 203.0.113.100"
```

2. **Watch the magic happen:**
```bash
tail -f /var/ossec/logs/integrations.log
```

**Expected output:**
```
WAZUH ALERT ANALYSIS - Level 12
=====================================
🤖 Analyzing with Ollama AI...
AI ANALYSIS:
[Detailed threat analysis]
✅ Analysis saved
✅ TheHive case created: case_12345
  ↳ Added observable: ip = 203.0.113.100
✅ MISP event created: 42
```

3. **Verify in TheHive:**
   - Go to http://192.168.1.22:9000
   - Check **Cases** → Should see new AI-analyzed case
   - Open it → Should contain AI analysis and observables

4. **Verify in MISP:**
   - Go to https://192.168.1.24
   - Check **Event Actions → List Events**
   - Should see new event with observables and tags

---

## Workflow Diagram

```
┌─────────────────┐
│  Wazuh Alert    │
│  (Level 12+)    │
└────────┬────────┘
         │
         ▼
┌─────────────────────────────┐
│  Ollama AI Analysis         │
│  RTX 4070 Ti (20B model)    │
│  • Threat assessment        │
│  • MITRE ATT&CK mapping     │
│  • Immediate actions        │
│  • Investigation questions  │
└────────┬────────────────────┘
         │
         ├──────────────────┬──────────────────┐
         ▼                  ▼                  ▼
┌────────────────┐  ┌──────────────┐  ┌──────────────┐
│  TheHive Case  │  │  MISP Event  │  │  Analysis    │
│  • AI summary  │  │  • IOCs      │  │  JSON File   │
│  • Observables │  │  • Tags      │  │  (Archive)   │
│  • Tasks       │  │  • AI notes  │  └──────────────┘
└────────────────┘  └──────────────┘
         │                  │
         └─────────┬────────┘
                   ▼
         ┌──────────────────┐
         │  SOC Analyst     │
         │  Reviews & Acts  │
         └──────────────────┘
```

---

## Performance Tuning

### Ollama Model Selection

| Scenario | Recommended Model | Reason |
|----------|-------------------|---------|
| **Production (24/7)** | `gpt-oss:20b` | Fastest inference, low VRAM, good accuracy |
| **Deep Analysis** | `qwen2.5-coder:32b` | Technical details, code analysis |
| **Complex Threats** | `mistral-large:latest` | Best reasoning, highest accuracy |

### Response Time Optimization

Average inference times on RTX 4070 Ti:
- `gpt-oss:20b`: 5-15 seconds
- `qwen2.5-coder:32b`: 15-30 seconds  
- `mistral-large:latest`: 30-60 seconds

**Recommendation:** Use `gpt-oss:20b` for automated analysis to keep alert processing fast.

---

## Troubleshooting

### Ollama Connection Timeout

**Problem:** `Read timed out (read timeout=120)`

**Solutions:**
1. Increase timeout in script to 180 seconds
2. Switch to a smaller/faster model (`gpt-oss:20b`)
3. Check GPU utilization: Task Manager → Performance → GPU
4. Ensure no other applications are using the GPU heavily

### TheHive Case Not Created

**Problem:** API returns 401 Unauthorized

**Solutions:**
1. Verify API key is correct
2. Check TheHive license is active
3. Ensure user has permission to create cases
4. Test API manually:
```bash
curl -H "Authorization: Bearer YOUR_KEY" http://192.168.1.22:9000/api/v1/user/current
```

### MISP Event Not Created

**Problem:** API returns 403 Forbidden

**Solutions:**
1. Verify MISP API key is correct
2. Check MISP user has permission to create events
3. Ensure MISP is accessible from Wazuh:
```bash
curl -k https://192.168.1.24
```

### No AI Analysis in Logs

**Problem:** Integration script runs but no AI output

**Solutions:**
1. Check Ollama is running on desktop
2. Verify desktop firewall allows port 11434
3. Test Ollama from Wazuh:
```bash
curl http://192.168.1.49:11434/api/tags
```
4. Check integration logs:
```bash
tail -100 /var/ossec/logs/integrations.log
```

---

## Maintenance

### Daily Tasks
- Monitor integration logs for errors
- Review AI-analyzed cases in TheHive
- Validate MISP events created

### Weekly Tasks
- Update Ollama models if new versions available
- Review and tune AI analysis prompts
- Check Ollama desktop GPU utilization

### Monthly Tasks
- Archive old analysis JSON files from /tmp
- Review false positive rate in AI analyses
- Update integration script with improvements

---

## Security Considerations

### API Keys
- Store TheHive and MISP API keys securely
- Rotate API keys quarterly
- Use dedicated service accounts, not admin accounts
- Limit API key permissions to minimum required

### Network Security
- Ollama API (11434) is unauthenticated - ensure firewall restricts to trusted IPs
- Consider adding API authentication to Ollama
- Use HTTPS for TheHive/MISP API calls in production

### Data Privacy
- AI analysis may contain sensitive information
- Archive analysis files are stored in /tmp (world-readable)
- Consider encrypting analysis archives
- Set retention policy for old analyses

---

## Future Enhancements

### Planned Features
1. **Feedback Loop:** Allow analysts to rate AI analysis accuracy
2. **Model Fine-Tuning:** Train custom model on your environment
3. **Multi-Model Consensus:** Use 2+ models and compare analyses
4. **Automated Response:** AI suggests and executes containment actions
5. **Slack/Teams Integration:** Send AI analysis to chat channels
6. **Dashboard:** Grafana panel showing AI analysis metrics

### Advanced Use Cases
- **Threat Hunting:** Feed Wazuh archives to Ollama for pattern detection
- **Incident Reports:** Auto-generate incident reports with AI
- **Playbook Generation:** AI creates custom response playbooks
- **Alert Correlation:** AI identifies related alerts across time

---

## Example AI Analysis Output

**Alert:** Multiple Failed SSH Logins (Level 12)

**AI Analysis:**
```
1. Threat Assessment
This is likely a brute-force SSH attack targeting the Wazuh agent. 
True positive - unauthorized access attempt in progress.

2. MITRE ATT&CK Mapping
- T1110.001: Brute Force (Password Guessing)
- T1078: Valid Accounts (if successful)

3. Immediate Actions
1. Block source IP 203.0.113.100 at firewall immediately
2. Check if any login attempts succeeded: grep "Accepted" /var/log/auth.log
3. Review other systems for same source IP in logs
4. Enable fail2ban if not already active
5. Force password reset for targeted account if compromised

4. Investigation Questions
- Is this IP known to the organization or a third party?
- Have there been failed attempts from this IP before?
- What user accounts are being targeted?
```

---

*This completes the Ollama AI integration setup. Your SOC now has automated AI-powered alert analysis with case/event creation in TheHive and MISP.*
