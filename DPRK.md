# Democratic People's Republic of Korea (DPRK) Cyber Threat Actor Matrix

**Classification:** Open Source Intelligence (OSINT) Reference Guide  
**Last Updated:** May 2026  
**Compiled for:** Digital Forensics and Incident Response (DFIR) Analysts

---

## 1. Executive Summary & Attribution Taxonomy

DPRK-sponsored cyber operations are primarily directed by the **Reconnaissance General Bureau (RGB)**—North Korea's primary foreign intelligence agency—with secondary elements tied to the **Ministry of State Security (MSS)** and the **General Staff Department (GSD)**.

Tracking DPRK threat activity is notoriously complex due to overlapping infrastructure, shared codebases, tool recycling, and disparate naming conventions used by major commercial intelligence vendors and government agencies (e.g., US Cyber Command, CISA, MITRE, Mandiant, CrowdStrike, Microsoft).

---

## 2. Threat Actor Cross-Reference Matrix

| Primary Threat Actor | Alternative Group Names & Industry Variants | Primary Intel Agency Alignment | Strategic Focus / Target Verticals |
| :--- | :--- | :--- | :--- |
| **Lazarus Group** | Hidden Cobra, APT38, BeagleBoyz, Zinc, Diamond Sleet, Labyrinth Chollima | RGB (3rd Bureau / Lab 110) | Financial Institutions, Cryptocurrency Exchanges, Swift Network, Defense Industrial Base (DIB). |
| **Kimsuky** | Velvet Chollima, Black Banshee, Thallium, Emerald Sleet, APT43 | RGB (5th Bureau) | Espionage, Geopolitical Intelligence, Think Tanks, Government, Academia, Nuclear Policy (US/ROK/Japan). |
| **Andariel** | Silent Chollima, Stonefly, Onyx Sleet, DarkSeoul, BlackArts Sleet | RGB (Lab 110 / Unit 563) | Defense Industry, Aerospace, Critical Infrastructure, Healthcare (Ransomware/Extortion for funding). |
| **ScarCruft / APT37** | Reaper, Ricochet Chollima, Ruby Sleet, InkySquid | MSS / RGB | Defectors, Human Rights Orgs, ROK Government, Strategic Espionage, Mobile Malware Operations. |
| **Bluenoroff** | APT38, Stardust Chollima, Sapphire Sleet, TA444 | RGB (Sub-group of Lazarus) | Decentralized Finance (DeFi), Venture Capital, Crypto Protocols, High-value Bank Heists (SWIFT). |
| **TraderTraitor** | Jade Sleet, UNC4899, APT44 (Sub-component) | RGB (Targeted Crypto Devs) | Blockchain Developers, Web3 Platforms, Cryptocurrency Cross-Chain Bridges (Trojanized Software). |

---

## 3. Deep-Dive Actor Profiles & Technical TTPs

### 3.1 Lazarus Group (Hidden Cobra / Diamond Sleet)
* **Operational Mandate:** High-yield financial theft, cryptocurrency laundering, and destructive/disruptive operations (e.g., Sony Pictures 2014, WannaCry 2017).
* **Target Vectors:** Global enterprise supply chains, financial infrastructure, aerospace defense contractors.
* **Core Technical TTPs:**
  * **Initial Access:** Highly tailored spear-phishing via LinkedIn/WhatsApp mimicking recruiters, utilizing trojanized job applications or malicious PDF readers.
  * **Evasion & Persistence:** Bring Your Own Vulnerable Driver (BYOVD) attacks exploiting signed kernel drivers (e.g., `RTCore64.sys`).
  * **Malware Frameworks:** `Dtrack` (espionage/data collection), `NukeSped` (RAT), `VSingle`.
  * **Living off the Land (LotL):** Abuse of `certutil.exe`, `bitsadmin.exe` to download payloads and evade detection.

### 3.2 Kimsuky (APT43 / Emerald Sleet)
* **Operational Mandate:** Strategic geopolitical intelligence gathering, focusing on ROK-US-Japan diplomatic relations and nuclear non-proliferation policy.
* **Target Vectors:** Government officials, policy analysts, think tanks, international journalists, academic researchers.
* **Core Technical TTPs:**
  * **Initial Access:** Complex social engineering spanning weeks, posing as prominent think tank experts to request policy papers.
  * **Credential Theft:** Highly convincing phishing pages spoofing Microsoft OneDrive, Google Login, and ProtonMail.
  * **Malware Frameworks:** `BabyShark`, `Goldbackdoor`, `KGH Spy`, custom PowerShell-based info-stealers.
  * **Infrastructure:** Compromised legitimate South Korean commercial and educational domains used as C2 proxies.

### 3.3 Andariel (Stonefly / Onyx Sleet)
* **Operational Mandate:** Military technology theft and illicit revenue generation via ransomware targeting western infrastructure.
* **Target Vectors:** Aerospace engineering, defense manufacturers, defense electronics, healthcare sector.
* **Core Technical TTPs:**
  * **Initial Access:** Aggressive exploitation of N-day vulnerabilities in internet-facing appliances (e.g., Log4j, Citrix NetScaler, VMware Horizon).
  * **Lateral Movement:** `PsExec`, `WMIC`, and RDP via stolen credentials to map internal networks rapidly.
  * **Malware Frameworks:** `Dtrack` (Lazarus variants), `Maui` Ransomware, `TigerRAT`.
  * **Data Exfiltration:** Staging sensitive IP via encrypted zip archives sent to Mega.nz or custom C2s via `plink`.

### 3.4 ScarCruft / APT37 (Ruby Sleet / Reaper)
* **Operational Mandate:** Surveillance and tracking of political dissidents, defectors, and human rights organizations.
* **Target Vectors:** North Korean defectors, unification ministries, diplomatic missions, South Korean commercial enterprises.
* **Core Technical TTPs:**
  * **Initial Access:** Malicious LNK files, weaponized Office documents with macro exploits, CHM (Compiled HTML Help) attachments.
  * **Exploitation:** Rapid integration of zero-days targeting South Korean software (e.g., Hancom/Hangul `.hwp`).
  * **Malware Frameworks:** `RokRAT` (abuses pcloud, Yandex, OneDrive for C2), `Chinotto`, `Dolphin`.

### 3.5 Bluenoroff (Sapphire Sleet / TA444)
* **Operational Mandate:** Purely financial cybercrime targeting the global cryptocurrency ecosystem and traditional banking.
* **Target Vectors:** Cryptocurrency startups, smart contract developers, DeFi liquidity pools, hot wallet operators.
* **Core Technical TTPs:**
  * **Initial Access:** Posing as VC firms offering investment, delivering malicious macro-enabled Excel (`.xlsm`) or trojanized crypto wallet apps.
  * **Social Engineering:** Deep-fakes and LinkedIn personas engaging developers in collaborative GitHub coding exercises containing malicious dependencies.
  * **Malware Frameworks:** `RustBucket` (cross-platform, macOS/Windows), `AppleJeus` (trojanized crypto trading software targeting macOS).

---

## 4. Key Strategic Trends

1. **Cross-Platform Shift (macOS/Linux):** DPRK actors have aggressively adapted to targeting DevOps and blockchain engineers who primarily run macOS and Linux.
2. **Supply Chain Compromise via Open Source:** Increased targeting of NPM, PyPI, and GitHub repositories to introduce malicious packages.
3. **BYOVD (Bring Your Own Vulnerable Driver):** Standardizing on kernel-level evasion to blind EDR agents before dropping primary payloads.
4. **Advanced Social Engineering:** Spending significant time building rapport on professional platforms before executing attack vectors via encrypted messaging channels.

---

## 5. Reference Sources & Mappings

* CISA Alert Archive (Hidden Cobra)
* MITRE ATT&CK Group Mapping (G0032, G0112, G0007, G0138)
* Microsoft Threat Intelligence (Sleet naming taxonomy)
* CrowdStrike Intelligence Falcon OverWatch (Chollima taxonomy)
* Mandiant Advanced Persistent Threat (APT) Tracking
