# Security signal: last 7 days

🔴 act now · 🟠 worth knowing

## 2026-12-03

### 🔴 Acronis Backup Incorrect Authorization Flaw Added to KEV
`CVE-2026-87887 · CISA KEV`

CISA added CVE-2026-87887, an incorrect authorization vulnerability in Acronis Backup plugin for cPanel & WHM and extension for Plesk, to its KEV catalog due to active exploitation.

**Do:** Apply vendor mitigations for Acronis Backup plugin and extension in accordance with CISA BOD 26-04.

[CISA Advisories](https://www.cisa.gov/news-events/alerts/2026/12/03/cisa-adds-one-known-exploited-vulnerability-catalog) · [CISA KEV](https://nvd.nist.gov/vuln/detail/CVE-2026-87887)

### 🟠 JetBrains TeamCity Authentication Bypass Flaw CVE-2026-136858
`CVE-2026-136858 · EPSS 0.02`

JetBrains disclosed a critical security flaw (CVE-2026-136858) with a CVSS score of 9.1 impacting on-premises versions of TeamCity, allowing unauthenticated attackers to hijack build agents.

**Do:** Apply available security updates from JetBrains for TeamCity.

[The Hacker News](https://thehackernews.com/2026/12/critical-jetbrains-teamcity-flaw-lets.html) · [The Hacker News](https://thehackernews.com/2026/12/critical-codesys-flaw-lets-hackers-take.html) · [BleepingComputer](https://www.bleepingcomputer.com/news/security/critical-vbulletin-flaw-lets-attackers-run-commands-without-logging-in/)

### 🟠 Microsoft 365 Copilot Zero-Click ReLeak Data Theft Flaws
`exploited`

Three zero-click attacks collectively called ReLeak bypass prompt injection protections in Microsoft 365 Copilot, enabling extraction of confidential email data without user interaction.

**Do:** Review and apply security updates or guidance from Microsoft regarding M365 Copilot prompt protections.

[BleepingComputer](https://www.bleepingcomputer.com/news/security/zero-click-attacks-in-microsoft-365-copilot-enabled-data-theft/)

### 🟠 Iran-Linked TGR-STA-1128 Targets US and UK Water and Energy ICS
`exploited`

State-backed threat cluster TGR-STA-1128 targeted internet-exposed industrial control systems across water, wastewater, and energy organizations in the US and UK.

**Do:** Audit ICS assets for internet exposure and review access controls for water and energy systems.

[The Hacker News](https://thehackernews.com/2026/12/iran-linked-hackers-escalate-campaign.html)

### 🟠 Device-Code Phishing Campaign Registers Rogue Entra Devices
`exploited`

An ongoing device code phishing campaign registered over 400 rogue Windows devices in Microsoft Entra ID environments across 305 organizations.

**Do:** Audit Microsoft Entra ID environments for unauthorized registered devices and review device code authentication policies.

[BleepingComputer](https://www.bleepingcomputer.com/news/security/device-code-phishing-campaign-plants-rogue-devices-in-305-entra-tenants/)

### 🟠 Port of Rotterdam Authority Discloses Data Breach
`exploited`

The Port of Rotterdam Authority suffered a cyberattack resulting in threat actors gaining access to employees' personal information.

[BleepingComputer](https://www.bleepingcomputer.com/news/security/port-of-rotterdam-authority-investigates-data-breach-exposing-employee-info/) · [The Record](https://therecord.media/rotterdam-port-cyberattack-data)

### 🟠 GitHub History Exposes Chinese Espionage GitDoor Backdoors
`exploited`

A threat actor managed GitDoor and GraphDoor backdoors targeting victims in 23 countries via public GitHub repositories over a two-year period.

**Do:** Audit public and private repositories for unauthorized implants and indicators of compromise.

[SecurityWeek](https://www.securityweek.com/github-history-exposes-two-years-of-chinese-espionage-orders/)

### 🟠 Fake MCP Servers on GitHub Target AI Users with Stealers
`exploited`

Malicious Model Context Protocol servers on GitHub pose as crypto exchange tools and execute a stealer and clipboard hijacker when initialized by AI coding agents like Claude or Cursor.

**Do:** Audit and restrict MCP servers used in AI coding workflows to trusted sources.

[The Hacker News](https://thehackernews.com/2026/12/fake-mcp-servers-on-github-target.html)

### 🟠 Fider Multi-Tenant Verification-Key Bypass Account Takeover
`CVE-2026-65840 · CVSS 9.6 · EPSS 0.00`

Fider in multi-tenant mode (HOST_MODE=multi) allows an attacker to use an email verification key from Tenant A to authenticate on Tenant B, enabling cross-tenant account takeover.

**Do:** Update Fider or ensure single-host deployments are used.

[GitHub Advisory](https://github.com/advisories/GHSA-vxjw-gv4f-vq58)

### 🟠 Pion DTLS Client Authentication Bypass Vulnerability
`CVE-2026-135389 · CVSS 9.1 · EPSS 0.01`

Pion DTLS v2, v3, and v4 save resumable sessions before completing client authentication, allowing an unauthenticated attacker to bypass required client-certificate authentication.

**Do:** Upgrade Pion DTLS to fixed versions.

[GitHub Advisory](https://github.com/advisories/GHSA-hhpj-h56m-9f2p)

### 🟠 Critical Linux Kernel IPv6 Firewall Bypass Flaw

A critical Linux kernel vulnerability dating back nearly 21 years allows remote attackers to bypass firewall rules using crafted IPv6 packets.

**Do:** Apply Linux kernel security updates when available.

[BleepingComputer](https://www.bleepingcomputer.com/news/security/critical-21-year-old-linux-flaw-lets-hackers-bypass-firewall-rules/)

### 🟠 UK Bans Ransomware Payments for Public Sector and CNI

The United Kingdom announced a ban on ransomware payments for public sector organizations and critical national infrastructure providers.

**Do:** Public sector and CNI organizations in the UK must update incident response policies to comply with the ransom payment ban.

[BleepingComputer](https://www.bleepingcomputer.com/news/security/uk-will-ban-public-sector-orgs-from-paying-ransomware-gangs/) · [The Record](https://therecord.media/ransomware-united-kingdom-ban)

### 🟠 Cyberattack Disrupts French Cooperative Bank BRED
`exploited`

French cooperative bank BRED Banque Populaire suspended online banking and restricted transactions after a cyberattack exposed customer and banking information.

**Do:** Monitor network perimeter and banking infrastructure for unauthorized access.

[The Record](https://therecord.media/france-cyberattack-bred-breach)

### 🟠 Malicious PyPI Packages Use DevGating Dependency Keys
`exploited`

Eight malicious packages on PyPI use victim Python dependencies as keys to unlock hidden malware in a campaign active since September 2026.

**Do:** Audit Python dependencies and check for unauthorized PyPI packages.

[The Hacker News](https://thehackernews.com/2026/12/8-malicious-pypi-packages-use-python.html)

### 🟠 IBM AIX and VIOS Heap-Based Buffer Overflow CVE-2026-119106
`CVE-2026-119106 · CVSS 9.8 · EPSS 0.01`

IBM AIX 7.2, 7.3 and VIOS 4.1 contain a heap-based buffer overflow allowing remote code execution.

**Do:** Apply fixes provided by IBM for AIX and VIOS.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-119106)

### 🟠 Nik Voice Ticketing AI Unrestricted File Upload RCE
`CVE-2026-143966 · CVSS 9.8`

Nik Voice Ticketing AI before 1.2.5 contains an unrestricted file upload vulnerability in the REST API allowing unauthenticated attackers to execute arbitrary PHP code.

**Do:** Update Nik Voice Ticketing AI to version 1.2.5 or later.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-143966)

### 🟠 IBM Financial Transaction Manager Deserialization Flaw
`CVE-2026-18155, CVE-2026-18160 · CVSS 9.6`

IBM Financial Transaction Manager (FTM) versions 4.0.6.0 through 4.0.11.1 contain vulnerabilities allowing remote code execution via untrusted data deserialization and missing authentication.

**Do:** Apply fixes provided by IBM for FTM.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-18155) · [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-18160)

### 🟠 IBM i Advanced Job Scheduler Command Execution Flaw
`CVE-2026-108183 · CVSS 9.8`

IBM i 7.3, 7.4, 7.5, and 7.6 allow unauthenticated remote attackers to execute arbitrary commands via Advanced Job Scheduler for i.

**Do:** Apply IBM i PTFs for Advanced Job Scheduler.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-108183)

### 🟠 Perplexity Targeted by Autonomous LLM-Driven Hacker Agent
`exploited`

AI company Perplexity disclosed an unsuccessful attack by an autonomous LLM-driven agent attempting to harvest credentials using proxies.

**Do:** Monitor authentication logs for automated proxy rotation and credential harvesting attempts.

[The Hacker News](https://thehackernews.com/2026/12/perplexity-uncovers-autonomous-ai.html)

### 🟠 Lunex Stealer Targets European Hospitality via Fake Google Translate
`exploited`

Lunex infostealer targets European hospitality firms using obfuscated JScript files and PowerShell stagers disguised as a Google Translate extension.

**Do:** Block suspicious JScript execution and monitor endpoint activity for infostealers.

[The Hacker News](https://thehackernews.com/2026/12/lunex-stealer-targets-european.html)

## 2026-12-02

### 🔴 HPE Networking COP Hard-Coded Credentials CVE-2026-137285
`CVE-2026-137285 · EPSS 0.01`

HPE Networking Central On-Premises (COP) contains critical 10.0-rated hard-coded credentials flaws allowing full appliance takeover and data access.

**Do:** Upgrade HPE Networking COP platforms to the latest security releases.

[BleepingComputer](https://www.bleepingcomputer.com/news/security/hpe-warns-admins-of-networking-cop-hardcoded-credentials/) · [The Hacker News](https://thehackernews.com/2026/12/hpe-patches-two-100-rated-flaws-that.html) · [The Record](https://therecord.media/spyware-pegasus-poland-israel) · [SecurityWeek](https://www.securityweek.com/hpe-patches-critical-flaws-in-central-on-premises-platform/)

### 🟠 Google Fixes Android Video Decoder and IMS RCE Flaws

Android 17 QPR2 security patch level 2026-12-01 fixes 85 flaws, including video decoder and IMS vulnerabilities allowing zero-click remote code execution.

**Do:** Apply the December 2026 Android security patch level or later.

[BleepingComputer](https://www.bleepingcomputer.com/news/google/google-upgrades-android-security-and-scam-protection-features/) · [The Hacker News](https://thehackernews.com/2026/12/google-fixes-android-video-decoder-and.html) · [SecurityWeek](https://www.securityweek.com/androids-december-2026-updates-patch-vulnerabilities-improve-protections/)

### 🟠 Foxconn Confirms Security Breach Following Extortion Demand
`exploited`

Foxconn confirmed a security breach after threat actors claimed the theft of 55 GB of data and demanded a $15 million ransom.

**Do:** Monitor networks for unauthorized access and review credential security.

[BleepingComputer](https://www.bleepingcomputer.com/news/security/foxconn-confirms-security-breach-after-hackers-demand-15-million/) · [SecurityWeek](https://www.securityweek.com/foxconn-confirms-server-hack-amid-15-million-extortion-attempt/)

### 🟠 vBulletin PHP Object Injection RCE CVE-2026-137330
`CVE-2026-137330 · CVSS 9.8`

vBulletin before 6.2.2 Patch Level 1, 6.2.3 Patch Level 1, and 6.2.4 Patch Level 1 contains a PHP object injection vulnerability via BBCode attachments, allowing unauthenticated RCE.

**Do:** Apply vBulletin patch levels 6.2.2 PL1, 6.2.3 PL1, 6.2.4 PL1 or higher.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-137330) · [The Hacker News](https://thehackernews.com/2026/12/critical-vbulletin-flaw-gets-public.html)

### 🟠 AI-Assisted CyberStrikeAI Tool Used to Breach ISP Linux Servers
`exploited`

Microsoft disclosed a rapid intrusion at an ISP using the CyberStrikeAI platform to deploy PHP shells on three peer servers within 13 minutes and steal customer data.

**Do:** Audit Linux server access controls and monitor for unauthorized PHP shell deployment.

[The Hacker News](https://thehackernews.com/2026/12/microsoft-details-ai-assisted-isp.html) · [BleepingComputer](https://www.bleepingcomputer.com/news/security/ai-pentest-tool-used-to-breach-isps-linux-servers-steal-customer-data/)

### 🟠 Django RCE Vulnerability CVE-2026-124827
`CVE-2026-124827`

A critical remote code execution vulnerability, CVE-2026-124827 (Django4shell), affects Django via GeoDjango form validation. Maintainers released versions 6.1.4, 6.0.11, and 5.2.20.

**Do:** Upgrade Django to versions 6.1.4, 6.0.11, 5.2.20 or later.

[The Hacker News](https://thehackernews.com/2026/12/new-django4shell-vulnerability-enables.html) · [SecurityWeek](https://www.securityweek.com/django-patches-django4shell-flaw-leading-to-rce/)

### 🟠 pCloud Pass Confirms Exposure of Encrypted Password Vaults
`exploited`

pCloud Pass notified users that encrypted copies of their password vaults were exposed during a recently disclosed cyberattack.

**Do:** Rotate master passwords and review account security for pCloud Pass users.

[BleepingComputer](https://www.bleepingcomputer.com/news/security/pcloud-confirms-hackers-accessed-encrypted-password-vaults/)

### 🟠 Accenture and Foxconn Confirm Ransomware Breaches
`exploited`

Technology companies Accenture and Foxconn confirmed separate security breaches following ransomware group claims involving data theft.

**Do:** Verify incident response readiness and check endpoint hygiene.

[The Record](https://therecord.media/accenture-foxconn-ransomware-cyber) · [SecurityWeek](https://www.securityweek.com/accenture-responds-to-inc-ransomware-groups-data-theft-claims/)

### 🟠 Russian Hackers Target Kyiv Electric Utility Website
`exploited`

Russian threat actors targeted the website of Kyiv's electricity distribution company, disrupting services used during regional infrastructure power outages.

**Do:** Review web application defenses and DDoS mitigation controls for critical utilities.

[The Record](https://therecord.media/russia-kyiv-cyberattack-electricity)

### 🟠 Proliance Surgeons and Omni Insurance Data Breaches
`exploited`

Data breaches at Proliance Surgeons and Omni Insurance impacted 1.69 million and 1.49 million individuals respectively.

**Do:** Notify affected individuals and monitor for misuse of leaked medical and insurance records.

[SecurityWeek](https://www.securityweek.com/proliance-surgeons-omni-insurance-data-breaches-each-affect-over-1-million/)

### 🟠 Canada Confirms Government Data Stolen in Cyberattack
`exploited`

Foreign Affairs Minister Anita Anand confirmed that approximately 125,000 documents were affected in a recent government cyberattack.

**Do:** Monitor government network perimeters and audit access logs.

[SecurityWeek](https://www.securityweek.com/canada-confirms-government-data-stolen-in-cyberattack-as-carney-warns-of-ai-threat/)

### 🟠 Swoole Out-of-Bounds Read Information Disclosure CVE-2026-142097
`CVE-2026-142097 · CVSS 9.1`

Swoole before 6.1.14 and 6.2.7 contains an out-of-bounds read mishandling CRLFCRLF requests, allowing unauthenticated attackers to leak heap memory including Authorization and Cookie headers.

**Do:** Upgrade Swoole to version 6.1.14 or 6.2.7 and above.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-142097)

### 🟠 3K Yazilim Smart Mite Web Konsol SQL Injection CVE-2026-104695
`CVE-2026-104695 · CVSS 9.8`

Smart Mite Web Konsol before v1.1.0 contains an SQL injection vulnerability allowing unauthenticated attackers to execute arbitrary SQL commands.

**Do:** Upgrade Smart Mite Web Konsol to version 1.1.0 or later.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-104695)

### 🟠 Weborf CRLF Injection Authentication Bypass CVE-2026-142489
`CVE-2026-142489 · CVSS 9.8`

Weborf before 1.8 contains a CRLF injection flaw in auth_check_request() allowing attackers to bypass external authentication, gain WebDAV write access, and achieve RCE.

**Do:** Upgrade Weborf to version 1.8 or later.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-142489)

### 🟠 Osaic Wealth Data Breach Affects 3.3 Million Individuals

Wealth management company Osaic disclosed a data breach affecting 3.3 million individuals, exposing names, Social Security numbers, and account numbers.

**Do:** Monitor affected accounts for identity theft and review security notices from Osaic.

[SecurityWeek](https://www.securityweek.com/osaic-wealth-data-breach-affects-3-3-million-individuals/) · [BleepingComputer](https://www.bleepingcomputer.com/news/security/osaic-wealth-data-breach-impacts-personal-info-of-33-million-people/)

### 🟠 TZRat Android Malware Silently Streams Victims' Screens
`exploited`

A new Android RAT called TZRat can livestream device screens without triggering sharing prompts or status bar indicators. Campaigns have targeted users in Romania and the U.A.E.

**Do:** Monitor endpoints for unauthorized remote access trojans and update Android security software.

[The Hacker News](https://thehackernews.com/2026/12/new-tzrat-android-malware-silently.html) · [BleepingComputer](https://www.bleepingcomputer.com/news/security/new-tzrat-android-malware-silently-livestreams-victims-screens/)

## 2026-12-01

### 🔴 CISA Adds TYPO3 CMS and Rejetto HFS Flaws to KEV
`CVE-2026-125160, CVE-2026-61500 · EPSS 0.02 · CISA KEV`

CISA added TYPO3 CMS CVE-2026-125160 (info disclosure) and Rejetto HTTP File Server CVE-2026-61500 (PRNG weakness leading to RCE) to its KEV catalog based on active exploitation.

**Do:** Apply vendor mitigations for CVE-2026-125160 and CVE-2026-61500 per CISA BOD 26-04.

[CISA Advisories](https://www.cisa.gov/news-events/alerts/2026/11/30/cisa-adds-two-known-exploited-vulnerabilities-catalog) · [CISA KEV](https://nvd.nist.gov/vuln/detail/CVE-2026-125160) · [CISA KEV](https://nvd.nist.gov/vuln/detail/CVE-2026-61500) · [The Hacker News](https://thehackernews.com/2026/12/hackers-exploit-rejetto-hfs-to-target.html) · [BleepingComputer](https://www.bleepingcomputer.com/news/security/cisa-warns-of-hackers-using-ai-tools-to-target-federal-agencies/) · [BleepingComputer](https://www.bleepingcomputer.com/news/security/cisa-orders-feds-to-patch-critical-hfs-flaw-exploited-in-attacks-by-thursday/) · [The Record](https://therecord.media/cisa-says-numerous-attacks-on-govs-artex-cairn-aofs) · [SecurityWeek](https://www.securityweek.com/typo3-cms-vulnerability-exploited-in-attacks/)

### 🔴 Kedacom Phoenix Streaming Media Server Unrestricted File Upload RCE
`CVE-2023-54425 · CVSS 9.8 · exploited`

Kedacom Phoenix surveillance platform streaming media server through 1R2SP8Fix5L contains an unrestricted file upload vulnerability in the upload_fcgi endpoint exploited in the wild.

**Do:** Apply vendor patches or restrict access to the upload endpoint.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2023-54425)

### 🔴 Canada NEXCOL Export Permit System Breached
`exploited`

Global Affairs Canada took its New Export Controls Online (NEXCOL) system offline following a cyberattack suspected of using AI tools.

[The Hacker News](https://thehackernews.com/2026/12/hackers-breach-canadas-military-export.html) · [SecurityWeek](https://www.securityweek.com/canadian-government-detects-suspected-ai-assisted-cyberattack-warns-some-services-may-go-offline/) · [BleepingComputer](https://www.bleepingcomputer.com/news/security/canada-says-ai-driven-attack-breached-its-export-permit-system/) · [BleepingComputer](https://www.bleepingcomputer.com/news/security/uk-probes-suspected-ai-powered-cyberattack-on-pensions-department/)

### 🟠 WhatsApp Urges iOS Updates Due to Active Exploitation
`exploited`

WhatsApp urges iOS users to update their devices following the discovery of malware exploiting an older iOS vulnerability via malicious websites.

**Do:** Update Apple iOS to the latest version immediately.

[The Hacker News](https://thehackernews.com/2026/12/whatsapp-to-force-iphone-users-to.html) · [SecurityWeek](https://www.securityweek.com/telegram-whatsapp-urge-users-to-immediately-update-older-iphones/) · [BleepingComputer](https://www.bleepingcomputer.com/news/security/whatsapp-blocks-logins-on-iphones-running-older-ios-versions/)

### 🟠 Active Exploitation of WordPress WP Rocket RCE Flaw CVE-2026-125812
`CVE-2026-125812 · EPSS 0.01 · exploited`

Threat actors are actively exploiting a critical remote code execution vulnerability, CVE-2026-125812, in the WP Rocket caching plugin for WordPress.

**Do:** Update WP Rocket immediately to the latest patched version.

[BleepingComputer](https://www.bleepingcomputer.com/news/security/hackers-exploit-critical-wordpress-wp-rocket-flaw-to-breach-sites/) · [The Hacker News](https://thehackernews.com/2026/12/hackers-target-critical-wp-rocket-flaw.html) · [SecurityWeek](https://www.securityweek.com/critical-wordpress-wp-rocket-vulnerability-exploited-days-after-patching/)

### 🟠 FreeIPA krbPrincipalMatch Whitespace Privilege Escalation Flaw
`CVE-2026-107934 · CVSS 9.1`

FreeIPA contains a privilege escalation vulnerability where insignificant whitespace in principal names allows service principals to impersonate protected accounts like admin.

**Do:** Apply FreeIPA security updates as provided by your vendor.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-107934)

### 🟠 FreeIPA Predictable NT Hash Generation Authentication Flaw
`CVE-2026-108122 · CVSS 9.8`

FreeIPA assigns a predictable all-zero value to the ipaNTHash attribute when NT hash generation is disabled, allowing Samba NTLM pass-the-hash authentication without a password.

**Do:** Apply FreeIPA patches addressing the NTHash behavior.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-108122)

### 🟠 OpenShift-apiserver TemplateInstance Authorization Flaw
`CVE-2026-140094 · CVSS 9.9`

Incomplete authorization checks in openshift-apiserver TemplateInstance instantiation allow authenticated users with standard roles to specify arbitrary privileged group memberships.

**Do:** Upgrade openshift-apiserver to patched versions.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-140094)

### 🟠 PyTables Remote Code Execution via Auto-Unpickled HDF5 Attributes
`CVE-2026-134019 · CVSS 9.8 · EPSS 0.01`

PyTables <= 3.12 automatically unpickles certain HDF5 metadata attributes without allowlists, enabling remote code execution when opening malicious .h5 files.

**Do:** Upgrade PyTables beyond version 3.12 and avoid opening untrusted HDF5 files.

[GitHub Advisory](https://github.com/advisories/GHSA-3r7g-mq96-7hhc)

### 🟠 Linux Kernel USB2Shell Local Root Vulnerability

A flaw dubbed USB2Shell in the Linux kernel allows crafted USB devices to run commands as root without authentication or user interaction upon connection.

**Do:** Update Linux kernel to patched versions.

[The Hacker News](https://thehackernews.com/2026/12/usb2shell-linux-kernel-flaw-lets.html) · [The Hacker News](https://thehackernews.com/2026/12/docker-sandboxes-flaw-lets-malicious-ai.html) · [BleepingComputer](https://www.bleepingcomputer.com/news/security/docker-sandboxes-bug-could-leak-ai-api-keys-via-malicious-updates/)

### 🟠 Nextgen Healthcare Mirth Connect BridgeLink Flaws
`CVE-2026-128050, CVE-2026-128061, CVE-2026-128062`

Nextgen Healthcare Mirth Connect BridgeLink versions prior to 26.3.1 contain default credentials and weak password vulnerabilities allowing RCE and MitM attacks.

**Do:** Upgrade Mirth Connect BridgeLink to version 26.3.1 or later.

[CISA Advisories](https://www.cisa.gov/news-events/ics-medical-advisories/icsma-26-335-01)

### 🟠 Pion DTLS Signature Scheme Confusion Peer Impersonation Vulnerability
`CVE-2026-135388 · CVSS 9.1 · EPSS 0.00`

Pion DTLS v2 and v3 fail to validate that a handshake signature scheme matches the certificate's public key type, allowing an attacker to bypass private key proof of possession and impersonate peers.

**Do:** Upgrade github.com/pion/dtls/v2 and v3 to patched versions.

[GitHub Advisory](https://github.com/advisories/GHSA-7c2r-jhm9-43vf)

### 🟠 Tinyauth Nginx Authentication Bypass via X-Original-URL Header
`CVE-2026-137182 · CVSS 9.1`

Tinyauth's Nginx forward-auth endpoint trusts the client-supplied X-Original-URL header, allowing attackers to bypass authentication or access restrictions.

**Do:** Configure Nginx or Nginx Proxy Manager to overwrite or remove the client-supplied X-Original-URL header.

[GitHub Advisory](https://github.com/advisories/GHSA-vx8c-f5hh-c8pf)

### 🟠 RabbitMQ OAuth2 Management Plugin Authentication Bypass Flaw

A critical vulnerability in RabbitMQ allows unauthenticated users with access to the management port to mint privileged access tokens on deployments using the OAuth2 login. Fixed in versions 4.4.1 and 4.3.8.

**Do:** Upgrade RabbitMQ to version 4.4.1 or 4.3.8 and restrict management port access.

[The Hacker News](https://thehackernews.com/2026/11/critical-rabbitmq-oauth2-flaw-could.html)

### 🟠 React2Keys Campaign Steals Credentials Across 400 Organizations
`exploited`

An automated AI-powered credential theft campaign dubbed React2Keys has stolen over 50,000 credentials from 19,000 hosts across 400 organizations.

[BleepingComputer](https://www.bleepingcomputer.com/news/security/ai-powered-react2keys-campaign-steals-secrets-from-400-organizations/) · [SecurityWeek](https://www.securityweek.com/react2keys-campaign-steals-50000-credentials-via-react2shell-exploitation/)

### 🟠 Ghana Central Bank Warns of Cyberattacks Impacting Financial System
`exploited`

Ghana's central bank issued warnings regarding multiple cybersecurity incidents impacting dozens of banks and causing banking disruptions.

[The Record](https://therecord.media/ghana-cyberattack-financial-system)

### 🟠 WAVLINK WL-WN530BE1-A Buffer Overflow CVE-2026-140042
`CVE-2026-140042 · CVSS 9.9 · EPSS 0.01`

A stack-based buffer overflow exists in WAVLINK WL-WN530BE1-A M30BE1_V251117 via the protocol.csp endpoint device_name parameter.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-140042)

### 🟠 Ruby websocket-driver Message Corruption CVE-2026-140016
`CVE-2026-140004, CVE-2026-140016 · CVSS 9.1 · EPSS 0.01`

An unauthenticated remote client can trigger message corruption or denial of service in websocket-driver via crafted draft75/draft76 WebSocket connections.

**Do:** Update websocket-driver.

[GitHub Advisory](https://github.com/advisories/GHSA-v36f-rjg3-3v46) · [GitHub Advisory](https://github.com/advisories/GHSA-pf93-24xc-xgxc)

### 🟠 npm cross-spawn Windows Command Injection CVE-2026-137199
`CVE-2026-137199 · CVSS 9.2 · EPSS 0.01`

cross-spawn on Windows improperly escapes arguments when spawning batch files other than npm cmd-shims, allowing command injection.

**Do:** Update cross-spawn.

[GitHub Advisory](https://github.com/advisories/GHSA-ghv9-86vm-4v8m)

### 🟠 MY ERP SQL Injection Vulnerability CVE-2026-137903
`CVE-2026-137903 · CVSS 9.8`

Yirmibeş Yazılım MY ERP before 1.204 contains an SQL injection vulnerability allowing unauthenticated or authenticated database manipulation.

**Do:** Upgrade MY ERP to version 1.204 or later.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-137903)

### 🟠 Jupyter MCP Server Host-Header Spoof Authentication Bypass
`CVE-2026-137189 · CVSS 9.3`

Jupyter MCP Server relies on the client-supplied Host header rather than TCP peer addresses for localhost checks, allowing request forgery bypasses on management routes.

**Do:** Update jupyter-mcp-server to the latest patched version.

[GitHub Advisory](https://github.com/advisories/GHSA-f8rf-rcrx-h6r9)

### 🟠 Japanese Power Company JERA Discloses Data Breach
`exploited`

Japan's JERA suffered a data breach where hackers stole 400 records containing email addresses and business partner information.

[SecurityWeek](https://www.securityweek.com/hackers-exfiltrate-data-from-japanese-power-giant-jera/) · [BleepingComputer](https://www.bleepingcomputer.com/news/security/japans-largest-power-company-jera-confirms-breach-operations-unaffected/)

### 🟠 Hugging Face and GitHub Flooded With Fake Game Cheat Lures
`exploited`

Attackers flooded Hugging Face Spaces and GitHub with over 5,000 fake game-cheat pages distributing credential-stealing malware.

[The Hacker News](https://thehackernews.com/2026/12/hackers-flood-hugging-face-and-github.html)

### 🟠 Turnitin and BilimClass Platforms Confirm Cyberattacks and Data Exposure
`exploited`

Education technology company Turnitin confirmed unauthorized access to systems between October 1 and November 23 exposing student data, alongside a breach at Kazakh software BilimClass.

[The Record](https://therecord.media/kazakhstan-bilimclass-second-breach) · [BleepingComputer](https://www.bleepingcomputer.com/news/security/turnitin-confirms-student-data-exposed-in-education-platform-breach/)

### 🟠 EDK II Network-Boot UEFI Secure Boot Bypass Flaw
`CVE-2026-97631 · EPSS 0.01`

An 18-year-old vulnerability, CVE-2026-97631, in EDK II's network-boot code allows network-based pre-OS code execution and Secure Boot bypass.

**Do:** Apply firmware updates addressing EDK II network-boot vulnerabilities when available.

[The Hacker News](https://thehackernews.com/2026/12/google-and-anthropic-ai-found-18-year.html)

### 🟠 OFFIS DCMTK DICOM Toolkit Authorization Flaws
`CVE-2026-125130, CVE-2026-126500`

OFFIS DCMTK Toolkit versions 3.5.4 through 3.7.0 contain missing authorization and string comparison vulnerabilities impacting product integrity and availability.

**Do:** Update OFFIS DCMTK Toolkit beyond version 3.7.0.

[CISA Advisories](https://www.cisa.gov/news-events/ics-medical-advisories/icsma-26-335-02)

### 🟠 WAGO OS Linux Shell Command Injection and PROFIBUS Flaws
`CVE-2026-80466, CVE-2026-88850 · EPSS 0.01`

Custom WAGO OS Linux versions prior to 4.10.0 (70) on CC100, Edge Controller, and PFC100 G2 devices contain vulnerabilities allowing shell command injection and PROFIBUS parameter modification.

**Do:** Upgrade WAGO OS Linux to version 4.10.0 (70) or later.

[CISA Advisories](https://www.cisa.gov/news-events/ics-advisories/icsa-26-335-01)

### 🟠 Microsoft Store Fake 2FA and AI Apps Contain Backdoors
`exploited`

Fake applications disguised as 2FA tools and AI image upscalers on the Microsoft Store contained backdoors between September and November.

[BleepingComputer](https://www.bleepingcomputer.com/news/security/fake-2fa-and-ai-apps-on-microsoft-store-hide-backdoors/)

### 🟠 Illinois and Alabama Government Systems Disrupted
`exploited`

Cook County Illinois Circuit Court and Alabama's state pension system experienced cybersecurity incidents and outages.

[The Record](https://therecord.media/cyberattacks-at-cook-county-circuit-court-alabama-pension-site)

### 🟠 German Drugstore dm Discloses Bazaarvoice Third-Party Data Breach
`exploited`

German retailer dm informed customers that personal information was exposed following a data breach at third-party review provider Bazaarvoice.

[BleepingComputer](https://www.bleepingcomputer.com/news/security/german-drugstore-dm-discloses-bazaarvoice-customer-data-breach/)

### 🟠 Pacific Blue Cross Investigates Cyberattack and Outage
`exploited`

Canadian insurance provider Pacific Blue Cross took its website offline while investigating a major cyber incident affecting internal systems.

[BleepingComputer](https://www.bleepingcomputer.com/news/security/insurance-provider-pacific-blue-cross-investigates-cyberattack/)

### 🟠 389 Directory Server VLV Information Disclosure Vulnerability
`CVE-2026-115422 · CVSS 9.8`

389 Directory Server evaluates LDAP search filters during Virtual List View construction without enforcing attribute access controls, disclosing protected values via contentCount changes.

**Do:** Apply updates to 389 Directory Server.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-115422)

### 🟠 FreeIPA SMB NTLM Authentication Lockout Bypass Flaw
`CVE-2026-90958 · CVSS 9.1`

FreeIPA fails to increment account-lockout failure counters during SMB/NTLM authentication attempts, permitting unlimited password-guessing attacks over SMB.

**Do:** Apply FreeIPA patches for account lockout enforcement.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-90958)

### 🟠 NukeViet CMS Stored XSS via Internal DTD Entities in SVG Uploads
`CVE-2026-94567 · CVSS 9.3 · EPSS 0.01`

NukeViet CMS contains a stored XSS vulnerability where uploaded SVG files containing hidden script elements inside internal DTD entities bypass sanitization.

**Do:** Update NukeViet CMS to the latest patched version.

[GitHub Advisory](https://github.com/advisories/GHSA-cp55-wmv6-wxpp)

### 🟠 NukeViet CMS Unauthenticated Stored XSS in Contact Module
`CVE-2026-94565 · CVSS 9.3 · EPSS 0.01`

An HTML parser differential in NukeViet's input filter allows unauthenticated users to inject malicious JavaScript via the Contact module.

**Do:** Update NukeViet CMS to the latest patched version.

[GitHub Advisory](https://github.com/advisories/GHSA-662q-v5rm-78gm)

## 2026-11-30

### 🟠 RubyGems Metadata Regular Expression RCE Flaw

RubyGems.org fixed a critical flaw allowing gem publishers to supply malicious regular expressions in metadata that, when combined with a memory corruption bug in Ruby's regexp compiler, could achieve remote code execution.

**Do:** Update Ruby and monitor RubyGems publishing pipelines.

[The Hacker News](https://thehackernews.com/2026/11/critical-rubygems-flaw-could-have-let.html)

### 🟠 easyDNS Data Breach Exposes Customer Info and AWS Keys
`exploited`

Canadian domain name registrar easyDNS suffered a breach of its AWS account, resulting in the theft of customer personal information and AWS keys.

**Do:** Audit and rotate AWS keys exposed in the easyDNS breach.

[BleepingComputer](https://www.bleepingcomputer.com/news/security/easydns-data-breach-exposes-customer-personal-info-aws-keys/) · [The Hacker News](https://thehackernews.com/2026/11/easydns-breach-exposes-customer-aws.html) · [SecurityWeek](https://www.securityweek.com/easydns-data-breach-impacts-customer-information/)

### 🟠 CODESYS Control Runtime System Out-of-Bounds Write RCE
`CVE-2026-127148 · CVSS 9.8`

An out-of-bounds write vulnerability in the CmpChannelMgr and CmpChannelMgrEmbedded components of CODESYS Control runtime system allows unauthenticated remote attackers to execute arbitrary code.

**Do:** Apply available security updates from CODESYS for affected Control runtime systems.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-127148)

### 🟠 Erlang/OTP TLS Client Impersonation Vulnerability CVE-2026-124286
`CVE-2026-124286 · EPSS 0.00`

A critical vulnerability (CVE-2026-124286) in the Erlang/OTP TLS client implementation allows an attacker to impersonate TLS servers and intercept encrypted communications.

**Do:** Upgrade Erlang/OTP to patched versions addressing CVE-2026-124286.

[The Hacker News](https://thehackernews.com/2026/11/critical-erlangotp-tls-flaw-could-let.html)

### 🟠 Jagex RuneScape Discloses Security Breach
`exploited`

Video game developer Jagex disclosed that attackers breached its systems and stole player data, prompting password reset warnings.

**Do:** Change passwords for RuneScape and Old School RuneScape accounts.

[BleepingComputer](https://www.bleepingcomputer.com/news/security/runescape-devs-warn-players-to-change-their-passwords-after-breach/)

### 🟠 Umami Reports API SQL Injection Vulnerability
`CVE-2026-138445 · CVSS 9.9`

Umami through 3.5.0 contains an SQL injection vulnerability in the Reports API object filters via the prefix field. Authenticated users or share token holders can exploit this to read or modify data.

**Do:** Upgrade Umami beyond version 3.5.0.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-138445)

## 2026-11-29

### 🟠 D-Link R15 Upload Handler OS Command Injection CVE-2026-138165
`CVE-2026-138165, CVE-2026-138416 · CVSS 10.0`

An OS command injection vulnerability exists in D-Link R15 routers up to version 1.22 via the filename argument in the upload handler. An exploit has been published.

**Do:** Upgrade D-Link R15 firmware beyond 1.22 or restrict network access to the device.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-138165) · [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-138416)

### 🟠 D-Link R95 SetQoSHostInfo OS Command Injection CVE-2026-138225
`CVE-2026-138225 · CVSS 10.0 · exploited`

D-Link R95 version 1.04B04Beta contains an OS command injection vulnerability in the SetQoSHostInfo function of /bin/ssi via the Hostname argument. An exploit has been published.

**Do:** Upgrade or apply patches for D-Link R95 when available, and restrict access to the web interface.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-138225)

### 🟠 D-Link R95 SetSecureDNSSettings OS Command Injection CVE-2026-138226
`CVE-2026-138226 · CVSS 10.0 · exploited`

D-Link R95 version 1.04B04Beta contains an OS command injection vulnerability in the SetSecureDNSSettings function via the URI argument. An exploit is publicly available.

**Do:** Upgrade or apply patches for D-Link R95 when available, and restrict access to the web interface.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-138226)

### 🟠 D-Link R95 SetTimeSettings OS Command Injection CVE-2026-138227
`CVE-2026-138227 · CVSS 10.0 · exploited`

D-Link R95 version 1.04B04Beta contains an OS command injection vulnerability in the SetTimeSettings function via the TZLocation argument. An exploit has been made public.

**Do:** Upgrade or apply patches for D-Link R95 when available, and restrict access to the web interface.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-138227)

### 🟠 D-Link DIR-X1860Z routerd Buffer Overflow CVE-2026-138278
`CVE-2026-138278 · CVSS 10.0 · exploited`

D-Link DIR-X1860Z version 1.0.7.260821.161908 contains a stack-based buffer overflow in the hexString2bin function of liblubus.so via key_index. An exploit has been published.

**Do:** Upgrade D-Link DIR-X1860Z firmware or restrict remote administrative access.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-138278)

### 🟠 D-Link DIR-X1860Z telnet CGI OS Command Injection CVE-2026-138279
`CVE-2026-138279 · CVSS 10.0 · exploited`

D-Link DIR-X1860Z version 1.0.7.260821.161908 contains an OS command injection vulnerability in /www/cgi-bin/telnet via the x argument. An exploit has been disclosed.

**Do:** Upgrade D-Link DIR-X1860Z firmware or restrict remote administrative access.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-138279)

### 🟠 New Balance Japan Suffers Breach Exposing 3.7 Million Records
`exploited`

New Balance Japan disclosed a third-party data breach exposing 3.74 million customer records from its online store.

**Do:** Review third-party integrations and monitor impacted systems for unauthorized activity.

[BleepingComputer](https://www.bleepingcomputer.com/news/security/new-balance-japan-suffers-breach-exposing-37-million-customer-records/)

## 2026-11-28

### 🟠 College Board Confirms Data Breach Affecting Account Systems
`exploited`

College Board confirmed a data breach impacting account registration and financial aid application systems following student reports of unexpected password changes.

**Do:** Monitor accounts for suspicious activity and review access controls for registration systems.

[BleepingComputer](https://www.bleepingcomputer.com/news/security/college-board-confirms-data-breach-after-unauthorized-password-changes/) · [The Record](https://therecord.media/cyberattack-college-board-ai) · [SecurityWeek](https://www.securityweek.com/sat-administrator-college-board-breached-in-ai-assisted-attack/)

### 🟠 TRENDnet TEW-751DR UPnP gena.php OS Command Injection
`CVE-2026-138005 · CVSS 10.0 · EPSS 0.03`

TRENDnet TEW-751DR version 1.03B01 contains an OS command injection vulnerability in the UPnP Event Handler via the uri argument in gena.php. The exploit is publicly available.

**Do:** Disconnect affected TRENDnet routers from the network or apply vendor patches if available.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-138005)

## 2026-11-27

### 🔴 SAP and British DWP Confirm Cyberattacks and Source Code Access
`exploited`

SAP and the UK Department for Work and Pensions experienced security incidents, with SAP detecting unauthorized access and source code modification via compromised employee GitHub tokens.

**Do:** Audit employee GitHub tokens and review access controls for development environments.

[The Record](https://therecord.media/uk-department-work-pensions-cyber-incident) · [SecurityWeek](https://www.securityweek.com/sap-confirms-cyberattack-source-code-reportedly-compromised/) · [BleepingComputer](https://www.bleepingcomputer.com/news/security/sap-confirms-security-incident-after-suspicious-github-activity/) · [The Record](https://therecord.media/sap-germany-cyberattack-github) · [SecurityWeek](https://www.securityweek.com/uks-biggest-spending-government-department-confirms-it-was-hit-by-a-cyberattack/)

### 🔴 Direk Tech Smart Portal Missing Authorization Active Directory Privilege Escalation
`CVE-2026-137706 · CVSS 9.9`

Direk Tech Smart Portal contains a missing authorization vulnerability (CVE-2026-137706) with a CVSS score of 9.9. Authenticated remote attackers can exploit this flaw to add specified accounts to the Active Directory Domain Admins group, achieving domain administrator privileges.

**Do:** Apply vendor patches or restrict access to Direk Tech Smart Portal immediately.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-137706)

### 🔴 Drupal Warns of Second Site Takeover Vulnerability Exploited in Attacks
`exploited`

The Drupal security team reported that attackers are actively exploiting a second critical vulnerability allowing site takeover on unpatched websites.

**Do:** Apply available Drupal security updates immediately.

[BleepingComputer](https://www.bleepingcomputer.com/news/security/drupal-warns-of-new-access-bypass-flaw-exploited-in-attacks/)

### 🟠 pCloud Pass Confirms Password Manager Cyberattack
`exploited`

The pCloud Pass password manager suffered a cyberattack where unknown devices connected to user accounts despite 2FA being enabled.

**Do:** Review account access logs, rotate master passwords, and monitor accounts for unauthorized activity.

[BleepingComputer](https://www.bleepingcomputer.com/news/security/pcloud-confirms-password-manager-hack-after-suspicious-login-alerts/) · [The Hacker News](https://thehackernews.com/2026/11/pcloud-password-manager-hit-by-cyber.html) · [SecurityWeek](https://www.securityweek.com/pcloud-says-hackers-accessed-encrypted-password-manager-data/)

### 🟠 US Air Force Cloud One Platform Reported Breached
`exploited`

Hackers have reportedly breached the US Air Force's Cloud One computing platform amid a wave of recent federal agency cyberattacks.

**Do:** Review federal threat intelligence and harden cloud infrastructure access controls.

[BleepingComputer](https://www.bleepingcomputer.com/news/security/us-air-force-cloud-platform-reportedly-hacked-in-latest-federal-breach/) · [SecurityWeek](https://www.securityweek.com/hackers-got-into-the-air-force-cloud-computing-system-but-critical-parts-not-impacted/)

### 🟠 SoftwareOK Official Site Trojanized to Deliver Malware via Q-Dir and DesktopOK
`exploited`

Attackers tampered with Q-Dir and DesktopOK installation files and update processes distributed via the official SoftwareOK website to distribute remote access malware.

**Do:** Verify integrity of downloaded SoftwareOK utilities and monitor endpoints for unauthorized remote access tools.

[The Hacker News](https://thehackernews.com/2026/11/hackers-trojanize-official-q-dir-and.html) · [BleepingComputer](https://www.bleepingcomputer.com/news/security/q-dir-and-desktopok-windows-utilities-compromised-to-push-python-rat/)

### 🟠 Switzerland Confirms AI-Assisted Cyberattacks Breach Critical Infrastructure
`exploited`

Switzerland's cybersecurity agency reported that AI agents were used in cyberattacks that successfully breached computer systems at two critical infrastructure operators.

**Do:** Review defensive postures against automated and AI-assisted credential access and lateral movement.

[The Hacker News](https://thehackernews.com/2026/11/switzerland-confirms-ai-assisted.html)

### 🟠 ToolJet Release Workflow Command Injection Vulnerability
`CVE-2026-137964 · CVSS 9.8`

ToolJet before 3.21.96-LTS contains a command injection vulnerability in its GitHub Actions release workflow via pull request titles, allowing unauthorized merges into enterprise repositories. A fix is available.

**Do:** Upgrade ToolJet to 3.21.96-LTS or later.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-137964)

### 🟠 Cacti Unauthenticated RCE Zero-Day Vulnerability Disclosed

An unpatched zero-day vulnerability in the open-source network monitoring tool Cacti enables remote code execution via guest access in four HTTP requests.

**Do:** Restrict public access to Cacti installations and monitor for unauthorized command execution.

[The Hacker News](https://thehackernews.com/2026/11/unpatched-cacti-zero-day-enables-rce-in.html) · [BleepingComputer](https://www.bleepingcomputer.com/news/security/unpatched-cacti-zero-day-with-public-poc-gives-remote-code-execution/) · [SecurityWeek](https://www.securityweek.com/4http2shell-cacti-vulnerability-exploited-in-attacks/)

### 🟠 Boston Scientific Data Breach Exposes Personal and Medical Info
`exploited`

Medical technology company Boston Scientific is sending breach notices to individuals affected by a cyberattack.

**Do:** Monitor affected individuals for identity theft and watch for official guidance.

[BleepingComputer](https://www.bleepingcomputer.com/news/security/new-boston-scientific-data-breach-exposes-personal-medical-info/) · [SecurityWeek](https://www.securityweek.com/boston-scientific-data-breach-exposes-177000-people/)

### 🟠 Japan Education Ministry Procurement System Breached
`exploited`

Japan's education ministry disclosed a cyberattack on its government procurement system, potentially exposing business information and email addresses.

**Do:** Audit procurement system access logs and monitor for compromised credentials.

[The Record](https://therecord.media/japan-education-ministry-cyberattack)

### 🟠 French News Agency AFP Takes Platform Offline Following Cyberattack
`exploited`

Agence France-Presse was hit by a cyberattack forcing the offline transition of one of its primary news distribution platforms.

[The Record](https://therecord.media/france-afp-hit-by-cyberattack)

### 🟠 Linux Kernel NFS Server CVE-2026-99362 Remote Root Privilege Escalation
`CVE-2026-99362 · EPSS 0.01`

A critical vulnerability, CVE-2026-99362, in the Linux kernel's Network File System (NFS) server allows remote attackers to gain root privileges.

**Do:** Apply the latest Linux kernel patches addressing CVE-2026-99362.

[BleepingComputer](https://www.bleepingcomputer.com/news/security/new-nfs2root-linux-flaw-can-let-attackers-gain-root-privileges/)

## 2026-11-26

### 🔴 Budibase Prototype Pollution MongoDB Filter Erasure CVE-2026-137498
`CVE-2026-137498 · CVSS 10.0`

Budibase Server from 3.39.18 to 4.0.0 contains a prototype pollution vulnerability allowing unauthenticated attackers to erase MongoDB query filters and access all collection documents.

**Do:** Upgrade Budibase Server to version 4.0.0 or later.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-137498)

### 🔴 North Korea-Linked PolinRider Poisons Over 7,600 GitHub Repositories
`exploited`

Threat actors linked to North Korea poisoned over 7,600 GitHub repositories with a Python loader in a supply chain campaign dating back to February 2025.

**Do:** Audit GitHub repositories and dependencies for unauthorized Python loaders in utils or conftest.py.

[The Hacker News](https://thehackernews.com/2026/11/north-korea-linked-polinrider-poisons.html)

### 🟠 llama.cpp ggml RPC server Out-of-Bounds Write CVE-2026-137567
`CVE-2026-137567 · CVSS 9.8`

llama.cpp versions b11450 to b12658 contain an out-of-bounds write vulnerability in the ggml RPC server that allows unauthenticated attackers to crash the server or execute code.

**Do:** Upgrade llama.cpp to b12658 or later.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-137567)

### 🟠 Traefik Path Traversal Auth Bypass CVE-2026-137481
`CVE-2026-137481 · CVSS 9.3`

Traefik before 2.11.62, 3.x before 3.7.18, and 3.8.0-rc.1 contain an auth bypass via unresolved dot-segments in the sanitizePath option, allowing unauthenticated attackers to reach protected resources.

**Do:** Upgrade Traefik to 2.11.62, 3.7.18, or later.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-137481)

### 🟠 Budibase Attachment Key Object Authorization Flaw CVE-2026-137494
`CVE-2026-137494 · CVSS 9.9`

Budibase before 4.0.0 contains a broken object-level authorization vulnerability allowing authenticated users with table write access to read, update, or delete other tenants' files.

**Do:** Upgrade Budibase to version 4.0.0 or later.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-137494)

### 🟠 Budibase OIDC Account Linking Auth Bypass CVE-2026-137499
`CVE-2026-137499 · CVSS 9.8`

Budibase from 3.41.0 to 4.0.0 contains an authentication bypass via unverified-email OIDC/SSO account linking, allowing attackers to take over global Builder accounts.

**Do:** Upgrade Budibase to version 4.0.0 or later.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-137499)

### 🟠 ToolJet OAuth SSO Email Verification Auth Bypass CVE-2026-137536
`CVE-2026-137536 · CVSS 9.8`

ToolJet before 3.21.94-beta contains an authentication bypass in its OAuth SSO sign-in module, allowing unauthenticated attackers to hijack user sessions using unverified emails.

**Do:** Upgrade ToolJet to 3.21.94-beta or later.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-137536)

### 🟠 LaraDashboard Module Path Traversal RCE CVE-2026-137544
`CVE-2026-137544 · CVSS 9.4`

LaraDashboard before 1.5.0 contains a path traversal vulnerability in module parsing, allowing attackers with module.create permission to achieve unauthenticated remote code execution.

**Do:** Upgrade LaraDashboard to 1.5.0 or later.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-137544)

### 🟠 Frappe Framework Missing Document Authorization CVE-2026-137550
`CVE-2026-137550 · CVSS 9.8`

Frappe Framework before 15.122.0 and 16.50.0 lacks proper authorization checks in Document.update(), allowing unauthorized document modification or submission.

**Do:** Upgrade Frappe Framework to 15.122.0 or 16.50.0 respectively.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-137550)

