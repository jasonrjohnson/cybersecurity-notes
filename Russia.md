# Russian Cyber Threat Actors Reference Matrix

A factual, unified cross-reference mapping Russian Advanced Persistent Threat (APT) groups,
threat intelligence naming conventions, associated military/federal units, and operational focus areas.

---

## Intelligence Agency Cross-Reference Matrix

| Intelligence Service | Known Military/Federal Units | Mandiant / MITRE Name | Mandiant UNC Clusters | Microsoft Name | CrowdStrike Name | Primary Operational Focus |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **GRU** *(Main Intelligence Directorate - Military)* | Unit 26165 / GTsSS<br>Unit 74455 / GTsST<br>Unit 29155 | **APT28** (Fancy Bear)<br>**Sandworm Team**<br>— | **UNC1151** (Ghostwriter)<br>**UNC2589** / **UNC3810**<br>**UNC5812** | Forest Blizzard<br>Iridium<br>Cadet Blizzard | **FANCY BEAR**<br>**VOODOO BEAR**<br>— | Cyber espionage, political disruption (hack-and-leak), supply chain attacks, and destructive wiper malware (e.g., NotPetya, WhisperGate). |
| **SVR** *(Foreign Intelligence Service - Foreign Espionage)* | Directorate MS / "The Dukes" | **APT29** (Cozy Bear) | **UNC2452** (SolarWinds)<br>**UNC3524**<br>**UNC4393** | Midnight Blizzard *(formerly Nobelium)* | **COZY BEAR** | Long-term, highly stealthy cyber espionage targeting foreign governments, NATO diplomatic channels, think tanks, and technology providers. |
| **FSB** *(Federal Security Service - Domestic & Near-Abroad)* | Center 16 / Unit 71330<br>Center 18<br>18th Center | **Turla**<br>**Gamaredon**<br>— | **UNC4210** (Snake Malware)<br>**UNC2465**<br>**UNC4034** (ColdRiver / Callisto) | Secret Blizzard<br>Aqua Blizzard<br>River Blizzard | **VENOMOUS BEAR**<br>**PRIMITIVE BEAR**<br>— | Intellectual property theft, strategic proxy campaigns, tactical battlefield espionage, and phishing sweeps focused on Ukraine and regional targets. |

---

## Industry Naming Conventions Cheat Sheet

| Vendor | Suffix | Russia Indicator | Examples |
|--------|--------|-----------------|---------|
| CrowdStrike | `... BEAR` | BEAR = Russian state actor | Fancy Bear, Cozy Bear, Venomous Bear |
| Microsoft | `... BLIZZARD` | BLIZZARD = Russia | Midnight Blizzard, Forest Blizzard, Secret Blizzard |
| Mandiant / MITRE | `APT##` | Sequential, confirmed state-sponsored | APT28, APT29 |

---

## Mandiant UNC Designations

- **UNC (Uncategorized):** Temporary identifiers for newly isolated or shifting activity clusters tracked before formal attribution.
- **Graduation Process:** When attribution is confirmed, the UNC number is deprecated and merged into the master APT moniker. Example: **UNC2452** (SolarWinds tracking cluster) → formally merged into **APT29**.
- **UNC1151 / Ghostwriter:** Officially tied to Belarusian military cyber operations, but Western intelligence widely attributes its influence campaigns to **GRU** strategic direction.
