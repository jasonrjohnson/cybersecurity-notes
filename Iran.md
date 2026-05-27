# Islamic Republic of Iran Cyber Threat Actor Matrix

**Classification:** Open Source Intelligence (OSINT) Reference Guide  
**Last Updated:** May 2026  
**Compiled for:** Digital Forensics and Incident Response (DFIR) Analysts

---

## 1. Executive Summary & Attribution Taxonomy

Iranian state-sponsored cyber operations are primarily divided between two competing power centers: the **Islamic Revolutionary Guard Corps (IRGC)** and the **Ministry of Intelligence and Security (MOIS)**. Private contractor front companies (e.g., ITSSec, Emennet Pasargad, Rana Intelligence Computing) are heavily utilized to obscure direct government attribution.

Iranian threat groups traditionally prioritize **espionage**, **surveillance of dissidents**, and **destructive/disruptive operations** (wiper malware). Recent years have marked an aggressive pivot toward **ransomware-for-profit** to bypass international sanctions, alongside **cyber-enabled information operations** (hack-and-leak campaigns) designed to influence foreign elections.

---

## 2. Threat Actor Cross-Reference Matrix

| Primary Threat Actor | Alternative Group Names & Industry Variants | Primary Intel Agency Alignment | Strategic Focus / Target Verticals |
| :--- | :--- | :--- | :--- |
| **MuddyWater** | APT34 (Partial overlap), Mango Sandstorm, Static Kitten, Earth Simian, TA450 | MOIS | Geopolitical Espionage, Telecommunications, Government, Oil & Gas (Middle East, US, Europe). |
| **OilRig** | APT34, Helix Kitten, Hazel Sandstorm, Crambus, Cobalt Gypsy | MOIS | Critical Infrastructure, Aviation, Government, Financial Sectors across the GCC and Western nations. |
| **Charming Kitten** | APT35, Mint Sandstorm, Phosphorus, TA453, Yellow Lenix | IRGC | Think Tanks, Academics, Journalists, Human Rights Activists, Diplomatic Corridors, High-Value Targets. |
| **Imperial Kitten** | Tortoiseshell, Yellow Lintel, Crimson Sandstorm, TA456 | IRGC | Defense Industrial Base (DIB), Maritime/Shipping, Logistics, Aerospace Supply Chains (US, Israel, GCC). |
| **Pioneer Kitten** | UNC2448, Lemon Sandstorm, Fox Kitten, Parisite | IRGC / Independent Contractor | Access Brokerage, Ransomware Deployment, Enterprise VPN Exploitation, Healthcare and Critical Infrastructure. |
| **Agrius** | Pink Sandstorm, BlackShadow | MOIS / Front Companies | Destructive Operations, Ransomware (cover for wipers), Hack-and-Leak Campaigns targeting Israel and UAE. |

---

## 3. Deep-Dive Actor Profiles & Technical TTPs

### 3.1 MuddyWater (Mango Sandstorm / Static Kitten)
* **Operational Mandate:** Long-term cyber espionage supporting Iranian foreign policy, predominantly throughout the Middle East and NATO members.
* **Target Vectors:** Telecommunications providers, government networks, energy sectors, defense entities.
* **Core Technical TTPs:**
  * **Initial Access:** Spear-phishing distributing malicious PDFs or links hosting legitimate RMM tools (e.g., ScreenConnect, Atera, AnyDesk) to bypass EDR detections.
  * **Evasion & Execution:** PowerShell scripts, obfuscated VBA macros, custom malware disguised as text/image files.
  * **Malware Frameworks:** `MuddyC3`, `Ligolo` (reverse tunneling), `PhonyC2`, `PowGoop`.
  * **Credential Harvesting:** `Mimikatz` and native `NTDS.dit` dumping once administrative access is achieved.

### 3.2 OilRig (APT34 / Hazel Sandstorm)
* **Operational Mandate:** Reconnaissance, persistent IP theft, and infrastructure mapping within regional rivals and Western strategic allies.
* **Target Vectors:** Supply chain providers, maritime shipping, aviation, financial services, government bodies.
* **Core Technical TTPs:**
  * **Initial Access:** Exploitation of web vulnerabilities (e.g., Exchange ProxyNotShell) and spear-phishing targeting HR personnel or executives.
  * **C2 Communication:** DNS Tunneling (abusing `NSLOOKUP`) and email-based C2 using compromised Exchange mailboxes with commands embedded in draft folders.
  * **Malware Frameworks:** `SideTwist`, `Saitama`, `Karkoff`, `QuadAgent`.
  * **Lateral Movement:** `WMI` and Active Directory Trust relationship abuse to jump across multi-tenant environments.

### 3.3 Charming Kitten (APT35 / Mint Sandstorm)
* **Operational Mandate:** High-value target tracking, personal surveillance, counter-intelligence, geopolitical intelligence accumulation.
* **Target Vectors:** Political campaign staff, defense policy experts, former government officials, nuclear scientists, Iranian diaspora/dissidents.
* **Core Technical TTPs:**
  * **Initial Access:** Multi-week social engineering via WhatsApp/LinkedIn/email posing as journalists or conference organizers before delivering credential harvesting links.
  * **Bypassing MFA:** Real-time reverse proxy phishing (e.g., `Evilginx2`) to intercept session cookies, defeating SMS/authenticator MFA.
  * **Data Exfiltration:** Automated downloading of full Gmail/Outlook mailboxes via custom API extraction tool (`Hyperscrape`).
  * **Malware Frameworks:** `BellaCiao` (custom loader), `CharmPower`, malicious browser extensions to steal session tokens.

### 3.4 Pioneer Kitten (Fox Kitten / Lemon Sandstorm)
* **Operational Mandate:** Initial Access Broker (IAB) and opportunistic ransomware affiliate, dual-hatted to provide state intelligence access while self-funding through extortion.
* **Target Vectors:** Commercial enterprises, healthcare providers, educational networks, critical municipal infrastructure across US, Canada, and Israel.
* **Core Technical TTPs:**
  * **Initial Access:** Rapid scanning and automated exploitation of newly disclosed N-day CVEs in VPN gateways and firewalls (e.g., Pulse Secure, Fortinet, Citrix, F5 BIG-IP).
  * **Ransomware Operations:** Partnering with RaaS operations (LockBit, NoEscape, `ALPHV/BlackCat`) or deploying custom encryption tools.
  * **Persistence:** Web shells on compromised servers and rogue Active Directory accounts surviving after initial edge-device patches.

### 3.5 Agrius (Pink Sandstorm / BlackShadow)
* **Operational Mandate:** Cyberwarfare operations focused on maximum disruption and psychological influence operations disguised as financially motivated crime.
* **Target Vectors:** Critical infrastructure, logistics systems, technology firms, commercial databases primarily within Israel and regional neighbors.
* **Core Technical TTPs:**
  * **Initial Access:** Web application exploitation targeting unpatched public-facing software and CMS platforms.
  * **Destructive Actions:** Customized data wipers masquerading as ransomware. Decryptors are intentionally non-functional — goal is file destruction, not extortion.
  * **Information Operations:** Dedicated hack-and-leak Telegram channels and dark web repositories to weaponize stolen data.
  * **Malware Frameworks:** `Apostle` (wiper evolved into ransomware), `Deadwood` wiper, `IPStorm`.

---

## 4. Key Strategic Trends

1. **Cyber-Enabled Information Operations (CEIO):** Hack-and-leak campaigns directly integrated into Iranian cyber doctrine, weaponized via fake hacktivist personas.
2. **Abuse of Legitimate SaaS & RMM:** Living off the Cloud — using OneDrive, Mega, and commercial RMM tools to bypass perimeter defenses.
3. **MFA Interception:** Widespread AiTM (Adversary-in-the-Middle) phishing architectures to defeat traditional MFA.
4. **Opportunistic Edge-Device Exploitation:** Scanning for and exploiting critical perimeter CVEs within hours of public disclosure, outpacing corporate patch windows.

---

## 5. Reference Sources & Mappings

* CISA Joint Cybersecurity Advisories on Iranian Cyber Actor Activity
* MITRE ATT&CK Group Mapping (G0059, G0064, G0117, G0087)
* Microsoft Threat Intelligence (Sandstorm naming taxonomy)
* CrowdStrike Intelligence Falcon OverWatch (Kitten taxonomy)
* Mandiant Advanced Persistent Threat (APT) Intelligence Profiles
