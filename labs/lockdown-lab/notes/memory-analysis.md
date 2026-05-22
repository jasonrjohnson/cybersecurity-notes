# Memory Analysis

**Tool:** Volatility 3 (SIFT)  
**File:** <!-- filename here -->  
**SHA256:** <!-- hash here -->  
**OS Detected:** <!-- from windows.info -->

## Process List (windows.pslist)

<!-- Paste suspicious entries or summarize -->

| PID | PPID | Process Name | Start Time | Notes |
|-----|------|-------------|------------|-------|
| | | | | |

## Suspicious Processes

| PID | Name | Why Suspicious |
|-----|------|---------------|
| | | |

## Network Connections (windows.netscan)

| PID | Process | Local Addr | Remote Addr | State | Notes |
|-----|---------|------------|-------------|-------|-------|
| | | | | | |

## Command Lines (windows.cmdline)

<!-- Paste unusual command lines here -->

```
PID   Process     Command Line
---   -------     ------------

```

## Injected Code (windows.malfind)

<!-- Suspicious memory regions with executable code -->

| PID | Process | Start VPN | Size | Notes |
|-----|---------|-----------|------|-------|
| | | | | |

## Dumped Files

| PID | Filename | SHA256 | Notes |
|-----|----------|--------|-------|
| | | | |

## Key Findings

-
-
-

## Volatility Commands Run

```bash
vol.py -f memory.img windows.info
vol.py -f memory.img windows.pslist
vol.py -f memory.img windows.pstree
vol.py -f memory.img windows.netscan
vol.py -f memory.img windows.cmdline
vol.py -f memory.img windows.malfind
```
