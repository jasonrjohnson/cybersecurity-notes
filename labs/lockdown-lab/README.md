# Lockdown Lab — CyberDefenders

**Platform:** CyberDefenders  
**Category:** Network Forensics  
**Difficulty:** Easy  
**Estimated Time:** 1 hour  
**Points:** 25 (11 questions)  
**Rating:** 4.5 / 5  
**Zip Password:** `cyberdefenders.org`

## Scenario

TechNova Systems' SOC detected suspicious outbound traffic from a public-facing IIS server
in its cloud platform — activity suggestive of a web-shell drop and covert connections to
an unknown host. Three artifacts are provided:

| Artifact | Type | Purpose |
|----------|------|---------|
| `*.pcap` | Network capture | Initial traffic, C2 comms |
| `*.mem` / `*.raw` | Memory image | Running processes, network connections, injected code |
| Malware sample | Windows PE / webshell | Dropped payload from disk |

## MITRE ATT&CK Tactics Covered

- Execution
- Persistence
- Privilege Escalation
- Defense Evasion
- Discovery
- Lateral Movement
- Command and Control

## Tools

| Tool | Purpose |
|------|---------|
| Wireshark | PCAP analysis |
| Volatility 3 | Memory forensics |
| MemProcFS | Memory forensics (Windows) |
| FLOSS / strings | Static malware analysis |
| VirusTotal | Threat intel (hash lookup) |

---

## Lab Environment Setup

### VMs Available

| VM | OS | Best For |
|----|----|---------|
| REMnux Noble (amd64) | Ubuntu 24.04 | PCAP analysis, static malware analysis |
| SIFT Workstation | Ubuntu | Memory forensics with Volatility 3 |
| FlareVM | Windows 10 | MemProcFS, dynamic analysis (if needed) |

### Pre-Lab Checklist

- [ ] All VM network adapters set to **Host-Only** (no internet)
- [ ] Snapshots taken on all three VMs before unzipping artifacts
- [ ] Artifacts unzipped **inside the VM only** (never on host)

```bash
# Snapshot commands (VMware Workstation Pro)
vmrun snapshot "C:\path\to\REMnux.vmx" "pre-lab-clean"
vmrun snapshot "C:\path\to\SIFT.vmx" "pre-lab-clean"
vmrun snapshot "C:\path\to\FlareVM.vmx" "pre-lab-clean"
```

> Update the `.vmx` paths above to match where your VMs are stored.  
> Or use the GUI: VM menu → Snapshot → Take Snapshot.

### Safety Rules

| Rule | Reason |
|------|--------|
| Host-Only network on all VMs | Prevents malware from beaconing out |
| Snapshot before opening any file | One-click rollback |
| Never double-click the malware sample | Use FLOSS/strings/hex editor only unless doing controlled dynamic analysis |
| VirusTotal: hash lookup only | Uploads are public; fine for lab samples |
| Disable shared clipboard and shared folders | Prevents host escape vectors |

---

## Recommended Workflow

### Step 1 — SIFT: Unzip and Triage Artifacts

```bash
unzip -P cyberdefenders.org lockdown.zip -d ~/lab/lockdown/
ls -lh ~/lab/lockdown/
sha256sum *   # record hashes before touching anything
```

### Step 2 — REMnux: PCAP Analysis (Wireshark)

Focus areas:
- HTTP POST requests to IIS (webshell interaction)
- Unusual outbound connections (C2 beaconing)
- DNS queries to unknown hosts
- Data exfiltration patterns

```bash
wireshark lockdown.pcap
# Filters to start with:
# http.request.method == "POST"
# tcp.flags.syn == 1 && tcp.flags.ack == 0   (new connections)
# dns
```

### Step 3 — SIFT: Memory Forensics (Volatility 3)

```bash
# Profile / OS detection
vol.py -f memory.img windows.info

# Running processes
vol.py -f memory.img windows.pslist
vol.py -f memory.img windows.pstree

# Network connections
vol.py -f memory.img windows.netscan

# Command line arguments (catch webshell execution)
vol.py -f memory.img windows.cmdline

# Injected/suspicious code regions
vol.py -f memory.img windows.malfind

# Loaded DLLs for a suspicious PID
vol.py -f memory.img windows.dlllist --pid <PID>

# Dump a suspicious process
vol.py -f memory.img windows.dumpfiles --pid <PID>
```

### Step 4 — REMnux: Static Malware Analysis

```bash
# Hashes
sha256sum malware.exe
md5sum malware.exe

# Strings and obfuscated strings
strings -n 8 malware.exe
floss malware.exe

# PE header info
pecheck malware.exe
# or
python3 -c "import pefile; pe = pefile.PE('malware.exe'); pe.print_info()"

# Check imports/exports
readpe --imports malware.exe
```

### Step 5 — Threat Intel

```bash
# Look up hash on VirusTotal (don't upload the file)
# https://www.virustotal.com/gui/search/<sha256>
```

### Step 6 — FlareVM (only if dynamic analysis needed)

- IIS scenario → malware is likely a Windows PE
- Ensure Host-Only network, FakeNet-NG running to capture C2 traffic
- ProcMon + ProcDOT for behavior tracing

---

## MITRE ATT&CK Mapping Template

| Finding | Technique ID | Technique Name | Notes |
|---------|-------------|----------------|-------|
| | | | |
| | | | |
| | | | |

---

## Notes

See the [notes/](notes/) directory for findings as the lab is worked through.

- [notes/pcap-analysis.md](notes/pcap-analysis.md)
- [notes/memory-analysis.md](notes/memory-analysis.md)
- [notes/malware-analysis.md](notes/malware-analysis.md)
- [notes/mitre-mapping.md](notes/mitre-mapping.md)
- [notes/answers.md](notes/answers.md)
