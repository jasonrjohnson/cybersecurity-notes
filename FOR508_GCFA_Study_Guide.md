# FOR508 / GCFA Study Guide

**Course:** SANS FOR508 — Advanced Incident Response, Threat Hunting, and Digital Forensics
**Certification:** GIAC Certified Forensic Analyst (GCFA)
**Exam format:** Proctored, open-book (printed/bound index allowed, no digital devices), ~82-115 questions, 3 hours, 71% pass mark (verify current numbers on giac.org before test day — GIAC updates these periodically).

> This guide is built from general FOR508/GCFA course structure and public DFIR knowledge. It is **not** a substitute for the official SANS courseware — cross-check against your actual books/labs since GIAC updates exam blueprints and SANS updates course content between releases. Use this as a scaffold for your own index, not the index itself.

---

## 1. How to Use This Guide + Index-Building Strategy

- GCFA is open-book. Your real preparation deliverable is a **tabbed, alphabetized personal index** — this guide should feed that index, not replace it.
- For each topic below, build index entries as: `Topic — Book#/Page# — one-line description or command`.
- Prioritize indexing: exact tool command-line syntax, registry key paths, event ID numbers, file/artifact locations, and Volatility/MemProcFS plugin names. These are the things you won't remember cold under time pressure.
- Do labs twice: once following the book, once from memory/cheatsheet only. The exam tests applied recognition, not rote recall.
- Timebox exam questions — flag and move on, GCFA has enough volume that dwelling costs you more than a skipped question.

---

## 2. Section 1 — DFIR Methodology & Enterprise Incident Response

### Core concepts
- **Incident Response lifecycle:** Preparation → Identification → Containment → Eradication → Recovery → Lessons Learned (PICERL).
- **Kill Chain vs. Diamond Model vs. MITRE ATT&CK** — know when each is used for reporting/communication vs. analysis vs. detection engineering.
- **Order of volatility** (RFC 3227): registers/cache → routing table/ARP/process table/kernel stats → memory → temp filesystems → disk → remote logging/monitoring data → physical configuration/network topology → archival media.
- **Chain of custody** — required fields: who, what, when, where, why, hash values (MD5/SHA1/SHA256) at acquisition and each transfer.
- **Scoping a breach:** identify patient zero, establish timeline bounds, enumerate affected systems, determine data exfiltrated (scope creep is the #1 IR failure mode).

### Enterprise triage & collection
- **Live response tools:** KAPE (Kroll Artifact Parser and Extractor) — targets (collection) vs. modules (parsing). Know `--tsource`, `--tdest`, `--target`, `--module`, `--mdest` flags conceptually.
- **F-Response / remote acquisition** for enterprise-scale collection without shipping drives.
- **Velociraptor** — VQL (Velociraptor Query Language) for fleet-wide hunting/collection.
- **Triage collection order:** memory first (most volatile + most valuable for active intrusions), then targeted artifacts (registry, event logs, prefetch, MFT), then full disk if needed.

### Key artifacts (Windows)
| Artifact | Location | What it tells you |
|---|---|---|
| MFT | `$MFT` (root of volume, NTFS) | File create/modify/access/entry-change (MACB) timestamps, file size, resident data |
| USN Journal | `$Extend\$UsnJrnl` | File system change log — deletions, renames, overwrites |
| Prefetch | `C:\Windows\Prefetch\*.pf` | Program execution evidence, run count, last 8 run times (Win10+), loaded DLLs |
| Amcache | `C:\Windows\AppCompat\Programs\Amcache.hve` | Program execution/installation evidence, SHA1 hashes, first-run time |
| ShimCache (AppCompatCache) | `SYSTEM` hive | Execution *evidence of presence*, not proof of execution; order matters, no timestamps in Win8+ |
| Registry — UserAssist | `NTUSER.DAT\...\UserAssist` | GUI-launched program execution, run count, last run time (ROT13 encoded) |
| Registry — ShimCache/BAM/DAM | `SYSTEM` hive | Background Activity Moderator / Desktop Activity Moderator — per-user execution timestamps (Win10) |
| Jump Lists | `%AppData%\...\Automatic Destinations` | Recently/frequently accessed files and apps |
| LNK files | `%AppData%\...\Recent` | File access evidence, original path, MAC times, volume serial |
| Event Logs | `C:\Windows\System32\winevt\Logs\*.evtx` | See Event ID table below |
| SRUM | `C:\Windows\System32\sru\SRUDB.dat` | Network usage, app resource usage, up to ~30-60 days history |

### Key Windows Event IDs
| Event ID | Meaning |
|---|---|
| 4624 / 4625 | Successful / Failed logon |
| 4634 / 4647 | Logoff (initiated by system / by user) |
| 4672 | Special privileges assigned to new logon (admin logon) |
| 4648 | Logon using explicit credentials (RunAs, lateral movement indicator) |
| 4688 | New process created (needs command-line auditing enabled for full value) |
| 4689 | Process terminated |
| 4720 | User account created |
| 4732 / 4728 | Member added to security-enabled local/global group |
| 4776 | NTLM credential validation |
| 4768 / 4769 | Kerberos TGT / Service ticket requested (Golden/Silver ticket hunting) |
| 5140 / 5145 | Network share accessed / detailed file share access |
| 7045 | New service installed (persistence indicator) |
| 1102 | Audit log cleared (huge red flag — attacker covering tracks) |
| 4103 / 4104 | PowerShell module logging / Script block logging (obfuscated command detection) |

**Logon type cheat sheet:** 2=Interactive, 3=Network (SMB/PsExec), 4=Batch, 5=Service, 7=Unlock, 8=NetworkCleartext, 9=NewCredentials (RunAs /netonly), 10=RemoteInteractive (RDP), 11=CachedInteractive.

---

## 3. Section 2 — Memory Forensics In-Depth

### Why memory first
Malware increasingly lives fileless/in-memory (reflective DLL injection, process hollowing, PowerShell-only payloads). Memory captures the *running state* that disk forensics can miss entirely.

### Acquisition tools
- **Magnet RAM Capture, WinPmem, FTK Imager (memory capture module), DumpIt** — raw memory acquisition on live Windows hosts.
- Virtual environments: suspend VM and grab `.vmem`/`.vmsn` (VMware) or use hypervisor snapshot for memory-equivalent state.

### Volatility 3 (primary tool — know plugin names cold)
| Plugin | Purpose |
|---|---|
| `windows.info` | OS/profile identification |
| `windows.pslist` | Running processes (EPROCESS linked list — can be hidden by DKOM) |
| `windows.psscan` | Pool-tag scanning for processes — finds hidden/terminated processes pslist misses |
| `windows.pstree` | Parent-child process tree — spot suspicious parentage (e.g., `winword.exe` spawning `powershell.exe`) |
| `windows.cmdline` | Process command lines |
| `windows.dlllist` | DLLs loaded per process |
| `windows.malfind` | Detect injected/hidden code (VAD scanning for RWX regions, PE headers in private memory) |
| `windows.hollowfind` (community) | Process hollowing detection |
| `windows.netscan` | Network connections/sockets (successor to netstat, pool-scan based) |
| `windows.handles` | Open handles per process (files, registry keys, mutexes) |
| `windows.filescan` | Find file objects in memory, incl. deleted/hidden |
| `windows.registry.hivelist` / `printkey` | Registry hives resident in memory |
| `windows.svcscan` | Windows services (incl. hidden ones) |
| `windows.ssdt` | SSDT hooks (rootkit detection) |
| `windows.modscan` / `modules` | Kernel driver modules |
| `windows.dumpfiles` | Extract files/DLLs/EXEs from memory for follow-on analysis (VT/sandbox) |
| `windows.mutantscan` | Mutexes — malware family fingerprinting (unique mutex names) |
| `timeliner` | Builds timeline from all memory-resident timestamps |

### Key memory forensics concepts
- **VAD (Virtual Address Descriptor) tree** — maps process virtual memory regions; `malfind` walks this looking for anomalous protections (PAGE_EXECUTE_READWRITE) with no backing file.
- **DKOM (Direct Kernel Object Manipulation)** — unlinking EPROCESS entries to hide processes from `pslist`; caught by `psscan` (pool scanning ignores linked lists).
- **Process hollowing / PE injection / reflective DLL injection** — recognize signatures: legit process name but mismatched VAD protections, PEB image path mismatch, unbacked executable memory.
- **Rootkit detection** — SSDT hooks, IRP hooking, hidden drivers via `modscan` vs `modules` diffing.

---

## 4. Section 3 — Timeline Analysis

### Why timeline analysis
Correlating MACB timestamps across filesystem, registry, event logs, and memory into a single super-timeline is the fastest way to reconstruct "what happened when" across a large evidence set.

### Tools
- **log2timeline / Plaso** — the industry-standard super-timeline generation engine. Workflow: `log2timeline.py` (parse) → `psort.py` (sort/filter/output to CSV or Elastic).
- **Timeline Explorer (Eric Zimmerman)** — GUI CSV viewer for reviewing large timelines, supports filtering/color-coding.
- **Eric Zimmerman's tool suite** — know these by name and purpose:
  - `MFTECmd` — parse `$MFT`
  - `EvtxECmd` — parse `.evtx` event logs to CSV/timeline format
  - `RECmd` / `Registry Explorer` — registry parsing
  - `PECmd` — Prefetch parsing
  - `AmcacheParser` — Amcache.hve parsing
  - `AppCompatCacheParser` — ShimCache parsing
  - `JLECmd` / `LECmd` — Jump Lists / LNK files
  - `SBECmd` — SRUM parsing
  - `Timeline Explorer` — viewer for all the above

### Filesystem timestamp theory (NTFS)
- **MACB = Modified, Accessed, Changed (MFT metadata), Birth (created).**
- NTFS stores **two** timestamp sets per file: `$STANDARD_INFORMATION` (SI) and `$FILE_NAME` (FN). SI is user-modifiable via timestomping tools; FN is harder to alter (requires kernel-level access) — **SI/FN timestamp mismatch is a strong timestomping indicator.**
- $LogFile and $UsnJrnl retain change history even after timestomping of SI attributes — cross-reference these to catch anti-forensic tampering.

### Building a super-timeline workflow
1. Collect targeted artifacts (KAPE) or full disk image.
2. Run `log2timeline.py` against image/artifacts → Plaso storage file.
3. `psort.py` to filter by date range and output to CSV/L2T CSV.
4. Load into Timeline Explorer, filter noise (OS churn), color-code by artifact source.
5. Pivot from a known IOC (malicious file hash, IP, timestamp) outward to establish full scope.

---

## 5. Section 4 — Anti-Forensics, Rootkits & Advanced Threat Hunting

### Anti-forensic techniques to recognize
- **Timestomping** — SI/FN mismatch (see above); tools like `timestomp.exe`, PowerShell `Set-ItemProperty` on `LastWriteTime`.
- **Log clearing** — Event ID 1102 (Security log cleared), 104 (System log cleared) — the act of clearing is itself logged.
- **Log deletion via direct `.evtx` file deletion** — check `$MFT`/`$UsnJrnl` for evtx file deletion entries when the log is simply *missing* rather than cleared.
- **File wiping** — sdelete, cipher.exe `/w` — look for $MFT slack, USN journal residue, VSS (Volume Shadow Copy) remnants.
- **Alternate Data Streams (ADS)** — `dir /r` or `Get-Item -Stream *` to enumerate; malware hiding payloads in `file.txt:hidden.exe`.
- **Living-off-the-land binaries (LOLBins)** — `rundll32`, `regsvr32`, `mshta`, `certutil -urlcache`, `bitsadmin`, `wmic` used for download/execution to evade AV signature detection. Know LOLBAS project categories conceptually.
- **Fileless malware** — PowerShell reflective loading, WMI event subscriptions for persistence, registry-resident payloads (no disk artifact).

### Persistence mechanisms (hunt targets)
- Run/RunOnce registry keys (`HKLM`/`HKCU\...\Run`)
- Scheduled Tasks (`schtasks`, `C:\Windows\System32\Tasks\`)
- Services (`svcscan`, `sc query`, new-service Event ID 7045)
- WMI Event Subscriptions (`__EventFilter`, `__EventConsumer`, `__FilterToConsumerBinding`)
- Startup folder shortcuts
- DLL search-order hijacking / DLL side-loading
- Golden Ticket / Silver Ticket (Kerberos) for long-term domain persistence
- AppInit_DLLs, Image File Execution Options (IFEO) Debugger hijacking

### Threat hunting methodology
- **Hypothesis-driven hunting** — start from ATT&CK technique or threat intel, not just "look for weird stuff."
- **Stack counting / frequency analysis** — find the *rare* process name, parent-child pairing, or scheduled task across many hosts (outliers = signal).
- **Baseline deviation** — know "normal" for the environment before hunting for "abnormal."

---

## 6. Section 5 — Lateral Movement & Adversary Detection

### Common lateral movement techniques + artifacts
| Technique | Key artifacts |
|---|---|
| **PsExec / PAExec** | Event ID 7045 (service install, name pattern `PSEXESVC`), Event ID 4624 Type 3, prefetch for `psexesvc.exe` |
| **WMI (`wmic`, `Invoke-WmiMethod`)** | Event ID 4688, WMI-Activity operational log, `WmiPrvSE.exe` as parent process |
| **PowerShell Remoting (WinRM)** | Event ID 4688 for `wsmprovhost.exe`, PS event logs 4103/4104, Logon Type 3 |
| **RDP** | Event ID 4624 Type 10, `TerminalServices-RDPClient` / `LocalSessionManager` operational logs, bitmap cache artifacts |
| **SMB / Admin shares (C$, ADMIN$)** | Event ID 5140/5145, `Srvsvc` network share events |
| **Scheduled Task remote creation** | Event ID 4698, `TaskScheduler` operational log |
| **Pass-the-Hash / Pass-the-Ticket** | Event ID 4624 Type 9/3 with NTLM, Logon process anomalies, Mimikatz artifacts in memory (`sekurlsa::*`) |
| **DCSync** | Event ID 4662 with specific GUID for replication rights, Directory Service Access log |

### Domain-level hunting
- **Kerberoasting** — spike in Event ID 4769 requesting RC4 (etype 0x17) service tickets for accounts with SPNs.
- **Golden/Silver Ticket detection** — Event ID 4768/4769 anomalies (ticket lifetime, missing pre-auth 4768 for Golden Ticket forgery), KRBTGT account abuse.
- **Zerologon / Netlogon anomalies** — Event ID 5829, machine account password reset anomalies.
- **LSASS access** — Event ID 4656/4663 targeting `lsass.exe`, Sysmon Event ID 10 (ProcessAccess) — classic credential dumping indicator (Mimikatz, ProcDump abuse).

### Sysmon (if deployed — huge value-add over native logs)
- Event ID 1: Process creation (with hashes + command line)
- Event ID 3: Network connection
- Event ID 7: Image loaded (DLL loads)
- Event ID 8: CreateRemoteThread (injection indicator)
- Event ID 10: ProcessAccess (LSASS dumping indicator)
- Event ID 11: FileCreate
- Event ID 12/13/14: Registry events
- Event ID 22: DNS query

---

## 7. Section 6 — APT & Ransomware Case Studies / Capstone (CTF-style)

The final course day is typically a hands-on capstone applying every prior technique against a simulated APT and/or ransomware intrusion. There's no separate "content" to memorize here beyond synthesis — but review these ransomware-specific concepts:

- **Ransomware kill chain:** initial access → credential theft/privilege escalation → discovery/lateral movement → backup/VSS deletion (`vssadmin delete shadows`, `wmic shadowcopy delete`) → mass encryption → ransom note drop → (increasingly) data exfiltration before encryption (double extortion).
- **Pre-encryption indicators to hunt:** disabling of Windows Defender/EDR, `vssadmin`/`wbadmin` deletion commands, mass file rename/extension-change events in USN journal, spike in file write activity across shares.
- **Common ransomware persistence/staging tools:** Cobalt Strike beacons, AnyDesk/legitimate RMM tool abuse, `PsExec`/`WMI` for mass deployment.
- **Practice building a full incident narrative:** initial access vector → timeline of lateral movement → scope of affected hosts → data exfiltrated → eradication/remediation steps. GCFA scenario questions often test your ability to sequence events correctly, not just recall isolated facts.

---

## 8. Consolidated Tool Reference

| Category | Tools |
|---|---|
| Triage/Collection | KAPE, Velociraptor, F-Response, FTK Imager |
| Memory | Volatility 3, MemProcFS, WinPmem, Magnet RAM Capture |
| Timeline | log2timeline/Plaso, Timeline Explorer |
| Artifact parsing | Eric Zimmerman tools (MFTECmd, EvtxECmd, RECmd, PECmd, AmcacheParser, AppCompatCacheParser, JLECmd/LECmd, SBECmd) |
| Registry | Registry Explorer, RegRipper |
| Malware triage | strings, FLOSS, pecheck, VirusTotal, capa |
| Log analysis | Event Log Explorer, Timeline Explorer, Chainsaw |
| Threat intel/enrichment | MISP, TheHive, VirusTotal |

*(This matches your existing home-dfir-lab / home-soc-lab toolset in this repo — see [README.md](README.md) for what you already have configured, e.g. Volatility 3, MemProcFS, Wazuh, TheHive.)*

---

## 9. Exam-Day Checklist

- [ ] Printed/bound index tabbed by topic (not just alphabetical page dump — group by artifact type / tool / event ID)
- [ ] Quick-reference sheet for Event IDs and Logon Types on top of index (highest-frequency lookup)
- [ ] Volatility 3 plugin cheat sheet
- [ ] Eric Zimmerman tool-to-artifact mapping table
- [ ] NTFS timestamp (MACB, SI/FN) cheat sheet
- [ ] Practice exams completed (GIAC practice tests) with wrong answers reviewed and added to index gaps
- [ ] Confirm current GIAC exam logistics (question count, time, passing score) on giac.org — these are periodically revised

---

## 10. Suggested Study Sequence (adapt to your timeline)

1. Week 1-2: Section 1 (methodology + core Windows artifacts) — build index skeleton
2. Week 3-4: Section 2 (memory forensics) — heaviest technical section, budget extra time on Volatility plugins
3. Week 5: Section 3 (timeline analysis) — ties Sections 1-2 together, easier once artifacts are internalized
4. Week 6: Section 4 (anti-forensics/rootkits) + Section 5 (lateral movement) — pairs well since both are "attacker behavior" focused
5. Week 7: Section 6 synthesis + full practice exam + index gap-filling
6. Final days: re-run labs cold, tab/reorganize index based on where you were slow

---

*Cross-reference: [Russia.md](Russia.md), [DPRK.md](DPRK.md), [Iran.md](Iran.md) for threat actor TTPs relevant to the APT capstone section, and [home-dfir-lab/](home-dfir-lab/DFIR_Lab_Setup_Guide.md) for your existing lab environment to practice these techniques hands-on.*
