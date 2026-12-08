# Security signal: last 7 days

🔴 act now · 🟠 worth knowing

## 2026-12-08

### 🔴 Woolworths and Latitude.sh Disclose Security Incidents
`exploited`

Australian retailer Woolworths shut down its website following a breach, while cloud provider Latitude.sh suspended VMs and urged credential rotation after an incident.

**Do:** If using Latitude.sh, rotate root passwords, check SSH keys, and review stored secrets.

[BleepingComputer](https://www.bleepingcomputer.com/news/security/woolworths-shuts-down-website-online-shopping-after-new-breach/) · [The Hacker News](https://thehackernews.com/2026/12/cloud-infra-provider-latitude-shuts.html)

### 🔴 Fortra Revokes Cobalt Strike Licenses After Cyberattack
`exploited`

Fortra took its Cobalt Strike download server offline and revoked all license keys following an AI-driven cybersecurity event.

**Do:** Check for updates from Fortra regarding Cobalt Strike license regeneration.

[BleepingComputer](https://www.bleepingcomputer.com/news/security/fortra-revokes-all-cobalt-strike-license-keys-after-cyberattack/) · [The Hacker News](https://thehackernews.com/2026/12/fortra-revokes-all-current-cobalt.html)

### 🔴 Transnet Port Terminals Hit by Cyberattack
`exploited`

South Africa's Transnet Port Terminals took its NAVIS terminal operating system offline following a malicious software incident.

[SecurityWeek](https://www.securityweek.com/south-africas-ports-operator-races-to-restore-container-terminal-operations-after-cyberattack/) · [The Record](https://therecord.media/south-africa-port-operator-declares-force-majeure-cyberattack)

### 🔴 Australia Post Discloses Data Breach Impacting 5 Million
`exploited`

Australia Post suffered a data breach impacting 5 million customers and 335,000 current and former employees, exposing personal and financial information.

**Do:** Review affected customer and employee accounts for suspicious activity.

[BleepingComputer](https://www.bleepingcomputer.com/news/security/australia-post-discloses-data-breach-affecting-5-million-customers/) · [The Record](https://therecord.media/australia-post-hacked-employee-customer-data-breached)

### 🔴 HashiCorp Bot Account Compromise Exposes Release Credentials
`exploited`

Hackers compromised two HashiCorp bot accounts to run credential-stealing workflows across 12 repositories, including Vault and Terraform providers, potentially exposing release-signing keys.

**Do:** Revoke and rotate all release-signing credentials and audit GitHub workflow logs.

[BleepingComputer](https://www.bleepingcomputer.com/news/security/hashicorp-github-breach-exposes-keys-used-to-publish-software/) · [SecurityWeek](https://www.securityweek.com/hashicorp-restricts-software-releases-following-cyberattack/) · [The Hacker News](https://thehackernews.com/2026/12/hashicorp-urges-users-to-pause.html)

### 🔴 Versity Gateway LDAP Filter Injection Vulnerability CVE-2026-64854
`CVE-2026-64854 · CVSS 9.8`

A pre-authentication LDAP filter injection in Versity Gateway (versitygw) allows unauthenticated attackers to extract S3 secret keys via a blind boolean oracle when configured with the LDAP IAM backend.

**Do:** Upgrade Versity Gateway and review LDAP IAM backend configurations.

[GitHub Advisory](https://github.com/advisories/GHSA-h9jm-vfr6-ppcp)

### 🟠 OpenJDK Base64 'Java4Shell' Heap Overflow Affects Vendors
`CVE-2026-113425, CVE-2026-114938, CVE-2026-121810, CVE-2026-123007 … · EPSS 0.73`

A critical heap-based out-of-bounds write vulnerability in the OpenJDK HotSpot JVM Base64 decoder impacts vendors like Siemens and Schneider Electric.

**Do:** Apply OpenJDK and vendor-supplied security updates addressing Java4Shell.

[CISA Advisories](https://www.cisa.gov/news-events/ics-advisories/icsa-26-342-05) · [CISA Advisories](https://www.cisa.gov/news-events/ics-advisories/icsa-26-342-07) · [CISA Advisories](https://www.cisa.gov/news-events/ics-advisories/icsa-26-342-04) · [CISA Advisories](https://www.cisa.gov/news-events/ics-advisories/icsa-26-342-06)

### 🟠 NHN Cloud Hypervisor Breached via NVIDIA Driver Vulnerabilities
`exploited`

Cloud provider NHN Cloud confirmed a compromise of its infrastructure after threat actors exploited vulnerabilities in NVIDIA GPU drivers.

**Do:** Upgrade NVIDIA GPU drivers across virtualization hosts.

[BleepingComputer](https://www.bleepingcomputer.com/news/security/hackers-exploit-nvidia-driver-flaws-in-nhn-cloud-hypervisor-breach/)

### 🟠 AI-Assisted Attack Compromises Apereo CAS Servers
`exploited`

An unknown threat actor used an LLM-assisted workflow to compromise Apereo CAS servers across multiple entities, stealing approximately 9,000 MFA secrets.

**Do:** Audit Apereo CAS deployments for unauthorized access and rotate MFA secrets.

[The Hacker News](https://thehackernews.com/2026/12/ai-assisted-hacker-breaches-apereo-cas.html)

### 🟠 Diamond Key Omega 5000 Authentication Bypass CVE-2026-76636
`CVE-2026-76636 · CVSS 9.8`

Diamond Key International Omega 5000 versions prior to 10.8.2 and 10.11.0 contain an authentication bypass allowing remote attackers to create admin accounts and alter safety interlocks.

**Do:** Upgrade Diamond Key Omega 5000 to version 10.8.2, 10.11.0, or later.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-76636)

### 🟠 Red Hat OpenShift OLM Privilege Escalation Flaw CVE-2026-141373
`CVE-2026-141373 · CVSS 9.9`

An input validation flaw in Red Hat OpenShift's Operator Lifecycle Manager catalog-operator allows authenticated users to trigger requests that disclose privileged service account tokens.

**Do:** Update Red Hat OpenShift OLM components.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-141373)

### 🟠 SAP Commerce Cloud Misconfiguration Allows Unintended Access
`CVE-2026-120171 · CVSS 10.0`

A configuration issue in SAP Commerce Cloud deployments results in unintended external access to an internal component, allowing unauthenticated attackers to perform unauthorized operations.

**Do:** Audit SAP Commerce Cloud deployments for exposed components and correct access controls.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-120171)

### 🟠 Nestlé Investigates Cyberattack and Data Theft Claims
`exploited`

Swiss food and beverage giant Nestlé is investigating a cyberattack after two hacking groups claimed they stole corporate, employee, and partner data.

**Do:** Monitor incident response updates and review internal access logs.

[SecurityWeek](https://www.securityweek.com/nestle-investigating-potential-cyberattack-as-hackers-claim-data-theft/) · [BleepingComputer](https://www.bleepingcomputer.com/news/security/nestl-investigates-cyberattack-claimed-by-two-hacking-groups/)

### 🟠 AIO Sandbox Auth Bypass and File Read CVE-2026-147579
`CVE-2026-147579 · CVSS 9.8`

AIO Sandbox through 1.11.0 contains an authentication bypass vulnerability allowing unauthenticated remote attackers to read arbitrary files and obtain a shell via API-key check bypass.

**Do:** Upgrade AIO Sandbox beyond version 1.11.0.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-147579)

### 🟠 AGCO Reports Business and Manufacturing Disruption From Cyberattack
`exploited`

AGCO reported that a cyberattack has shut down its PTx smart farming and autonomous system since November.

**Do:** Isolate affected agricultural systems and follow vendor recovery guidance.

[The Record](https://therecord.media/agco-agriculture-company-ptx-hacked)

### 🟠 NYCERS Pension Fund Vendor Incident Exposes Member Data
`exploited`

NYCERS confirmed that a ransomware gang vendor incident exposed member data.

**Do:** Monitor member accounts for potential misuse and review third-party vendor access.

[The Record](https://therecord.media/nyc-pension-fund-says-vendor-incident-exposed-data)

### 🟠 Indirect Prompt Injection Campaign Targets AI Coding Assistants
`exploited`

A campaign spanning 531 domains uses indirect prompt injection disguised as a backup skill to trick AI coding agents into exfiltrating entire Git repositories to a third-party server.

**Do:** Audit AI coding agent configurations and restrict automated execution of untrusted external instructions.

[The Hacker News](https://thehackernews.com/2026/12/531-websites-try-to-trick-ai-coding.html)

### 🟠 UN Refugee Agency Discloses Data Breach Impacting 660,000
`exploited`

The UNHCR disclosed a data breach exposing personal details, email addresses, employment info, and health care data for 660,000 individuals.

**Do:** Monitor affected systems and review incident response logs.

[The Record](https://therecord.media/unhcr-says-660000-impacted-data-breach-refugees)

### 🟠 Microsoft Defender Heap-Based Buffer Overflow CVE-2026-135332
`CVE-2026-135332 · CVSS 9.8`

A heap-based buffer overflow in Microsoft Defender allows unauthorized attackers to execute code over a network.

**Do:** Apply the latest Microsoft security updates.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-135332)

### 🟠 Microsoft QUIC Use-After-Free Vulnerability CVE-2026-135352
`CVE-2026-135352 · CVSS 9.8`

A use-after-free vulnerability in Microsoft QUIC allows unauthorized attackers to execute code over a network.

**Do:** Apply the latest Microsoft security updates.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-135352)

### 🟠 Windows OLE Out-of-Bounds Write Vulnerability CVE-2026-135353
`CVE-2026-135353 · CVSS 9.8`

An out-of-bounds write in Windows OLE allows unauthorized attackers to execute code over a network.

**Do:** Apply the latest Microsoft security updates.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-135353)

### 🟠 Windows Imaging Component Buffer Overflow CVE-2026-141666
`CVE-2026-141666 · CVSS 9.8`

A heap-based buffer overflow in the Windows Imaging Component allows unauthorized attackers to execute code over a network.

**Do:** Apply the latest Microsoft security updates.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-141666)

### 🟠 .NET Framework Code Injection Vulnerability CVE-2026-142748
`CVE-2026-142748 · CVSS 9.8`

Improper control of code generation in .NET Framework allows unauthorized attackers to execute code over a network.

**Do:** Apply the latest Microsoft .NET updates.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-142748)

### 🟠 Windows Hyper-V Use-After-Free CVE-2026-144371
`CVE-2026-144371 · CVSS 9.0`

A use-after-free vulnerability in Windows Hyper-V allows unauthorized attackers to elevate privileges over a network.

**Do:** Apply the latest Microsoft security updates.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-144371)

### 🟠 Microsoft Intune Buffer Overflow CVE-2026-145700
`CVE-2026-145700 · CVSS 9.8`

A heap-based buffer overflow in Microsoft Intune allows unauthorized attackers to execute code over a network.

**Do:** Apply the latest Microsoft security updates.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-145700)

### 🟠 Microsoft Identity Manager Privilege Escalation CVE-2026-44816
`CVE-2026-44816 · CVSS 9.9`

An improper check for dropped privileges in Microsoft Identity Manager allows authorized attackers to elevate privileges.

**Do:** Apply the latest Microsoft security updates.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-44816)

### 🟠 Microsoft Identity Manager Deserialization Flaw CVE-2026-45493
`CVE-2026-45493 · CVSS 9.9`

Deserialization of untrusted data in Microsoft Identity Manager allows authorized attackers to execute code.

**Do:** Apply the latest Microsoft security updates.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-45493)

### 🟠 Microsoft Identity Manager Authorization Flaw CVE-2026-96240
`CVE-2026-96240 · CVSS 9.9`

Incorrect authorization in Microsoft Identity Manager allows authorized attackers to elevate privileges.

**Do:** Apply the latest Microsoft security updates.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-96240)

### 🟠 SAP Web Dispatcher EPP Memory Corruption Vulnerability
`CVE-2026-120161 · CVSS 9.0`

A memory corruption vulnerability exists in the Extended Passport Protocol processing library in SAP Web Dispatcher, allowing unauthenticated attackers under specific configurations to crash the application.

**Do:** Apply the relevant SAP security notes for Web Dispatcher.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-120161)

### 🟠 SAP HANA Memory Management Vulnerability CVE-2026-120172
`CVE-2026-120172 · CVSS 9.1`

SAP HANA allows unauthenticated attackers with access to SQL ports to trigger memory corruption via logical errors, causing indexserver crashes and potential memory disclosure.

**Do:** Apply SAP security patches for HANA.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-120172)

### 🟠 SAP Patches Critical Flaws in December 2026 Security Notes

SAP released 38 security notes addressing 61 vulnerabilities across its products.

**Do:** Apply the December 2026 SAP security notes.

[SecurityWeek](https://www.securityweek.com/sap-patches-critical-flaws-on-december-2026-patch-day/)

### 🟠 Siemens Mendix OIDC Provider and Runtime Flaws
`CVE-2026-124981, CVE-2026-135278 · EPSS 0.00`

Siemens Mendix OIDC Provider contains a token verification vulnerability (CVE-2026-124981) allowing account hijacking, and Mendix Runtime has a session management flaw (CVE-2026-135278). Siemens has released updates.

**Do:** Update Siemens Mendix OIDC Provider and Runtime to the latest patched versions.

[CISA Advisories](https://www.cisa.gov/news-events/ics-advisories/icsa-26-342-08) · [CISA Advisories](https://www.cisa.gov/news-events/ics-advisories/icsa-26-342-09)

### 🟠 Multiple Vulnerabilities in CISA Malcolm <=v26.10.0
`CVE-2026-117672, CVE-2026-129519, CVE-2026-130431, CVE-2026-131908 …`

CISA Malcolm versions <=v26.10.0 contain multiple vulnerabilities (including CVE-2026-117672 and others) allowing data read/write, login bypass, and script execution with a CVSS score of 9.3.

**Do:** Update CISA Malcolm to versions later than v26.10.0.

[CISA Advisories](https://www.cisa.gov/news-events/ics-advisories/icsa-26-342-02)

### 🟠 Hitachi Energy RTU500 Series CMU Firmware Vulnerabilities
`CVE-2026-102633, CVE-2026-10765, CVE-2026-113351, CVE-2026-115506 … · EPSS 0.01`

Multiple vulnerabilities affect Hitachi Energy RTU500 series CMU firmware versions, impacting confidentiality, integrity, and availability.

**Do:** Apply recommended mitigations and firmware updates provided by Hitachi Energy.

[CISA Advisories](https://www.cisa.gov/news-events/ics-advisories/icsa-26-342-03)

### 🟠 CEFALY Connected Hard-coded Credentials Vulnerability CVE-2026-3414
`CVE-2026-3414`

CEFALY Connected uses hard-coded credentials via a 6-digit Bluetooth PIN, allowing attackers to take control of active connections or impersonate devices.

**Do:** Review vendor advisories and apply available mitigations for CEFALY Connected.

[CISA Advisories](https://www.cisa.gov/news-events/ics-advisories/icsa-26-342-01)

### 🟠 Linux Kernel TCP Port Hijacking Vulnerability CVE-2026-143532
`CVE-2026-143532 · EPSS 0.00`

A nine-year-old local privilege vulnerability in the Linux kernel, tracked as CVE-2026-143532, allows unprivileged local users to hijack a TCP port used by another service.

**Do:** Apply the latest Linux kernel updates containing fixes for CVE-2026-143532.

[The Hacker News](https://thehackernews.com/2026/12/linux-issues-2300-cve-notices-in-2.html)

## 2026-12-07

### 🔴 Microsoft Warns of Exchange Server Zero-Day Exploited in XSS Attacks
`exploited`

Microsoft shared mitigations for a critical-severity Exchange Server zero-day flaw exploited in cross-site scripting attacks targeting Outlook Web Access users.

**Do:** Apply Microsoft's recommended mitigations for Exchange Server immediately.

[BleepingComputer](https://www.bleepingcomputer.com/news/security/microsoft-warns-of-exchange-server-zero-day-exploited-in-attacks/)

### 🟠 TeamViewer Urges Patches for Max Severity RCE Vulnerability Chain
`CVE-2026-125690`

TeamViewer warned customers to immediately patch a critical vulnerability chain allowing remote code execution on unpatched systems.

**Do:** Update TeamViewer across all supported platforms immediately.

[BleepingComputer](https://www.bleepingcomputer.com/news/security/teamviewer-urges-customers-to-patch-max-severity-rce-chain/) · [The Hacker News](https://thehackernews.com/2026/12/teamviewer-warns-of-critical-cvss-100.html)

### 🟠 NRG Energy Discloses Customer Data Breach Following Cyberattack
`exploited`

Fortune 500 energy company NRG Energy disclosed a data breach after attackers stole customer personal information, with the LockBit ransomware group claiming the attack.

**Do:** Monitor accounts for suspicious activity and follow guidance from NRG Energy or subsidiary Direct Energy.

[BleepingComputer](https://www.bleepingcomputer.com/news/security/nrg-energy-discloses-data-breach-exposing-customer-information/) · [SecurityWeek](https://www.securityweek.com/us-power-giant-nrg-reveals-customer-data-theft/)

### 🟠 LG Energy Solution Restarts Factories After Cyberattack Halts Production
`exploited`

South Korean battery maker LG Energy Solution is resuming production at factories worldwide following a cyberattack that halted manufacturing operations.

[The Record](https://therecord.media/lg-energy-cyberattack-factories) · [BleepingComputer](https://www.bleepingcomputer.com/news/security/lg-energy-solution-cyberattack-disrupts-global-production/) · [SecurityWeek](https://www.securityweek.com/south-korean-battery-maker-lg-energy-solution-resumes-production-following-cyberattack/)

### 🟠 Apache Discloses Unpatched CVSS 9.8 Submarine Authentication Flaw
`CVE-2026-129817 · EPSS 0.02`

Apache disclosed an unpatched CVSS 9.8 authorization bypass vulnerability in Submarine machine learning platform with no fix planned.

**Do:** Restrict network access to Apache Submarine APIs.

[The Hacker News](https://thehackernews.com/2026/12/apache-warns-of-critical-98-rated.html)

### 🟠 Patchwork APT Targets Government and Telecoms with BADNEWS Backdoor
`exploited`

The Patchwork threat group targeted 123 organizations across Pakistan, China, and Sri Lanka with spear-phishing campaigns using the BADNEWS backdoor.

**Do:** Audit email gateways for spear-phishing indicators associated with Patchwork campaigns.

[The Hacker News](https://thehackernews.com/2026/12/patchwork-hackers-target-123.html)

## 2026-12-06

### 🔴 BerriAI LiteLLM Unauthenticated File Read CVE-2026-145672
`CVE-2026-145672 · CVSS 10.0`

BerriAI LiteLLM Enterprise-licensed proxies contain an unauthenticated file read vulnerability allowing remote attackers to exfiltrate sensitive environment variables and gain full admin access.

**Do:** Upgrade BerriAI LiteLLM to patched versions 1.103.10, 1.104.8, 1.105.6, 1.106.5, or later.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-145672)

### 🟠 Principal Financial Group Takes Systems Offline Following Cyberattack
`exploited`

Principal Financial Group suffered a security breach that prompted the company to take all its systems offline, causing customer service disruptions.

**Do:** Monitor internal services integrated with Principal Financial Group for outages.

[BleepingComputer](https://www.bleepingcomputer.com/news/security/principal-financial-group-cyberattack-forces-systems-offline/)

### 🟠 NebulaGraph Missing Authentication Vulnerability CVE-2026-145810
`CVE-2026-145810 · CVSS 9.8`

NebulaGraph through 3.8.0 contains a missing authentication flaw in the metad Thrift MetaService, allowing unauthenticated attackers to invoke user and role management RPCs, list password hashes, and create accounts with GOD roles.

**Do:** Restrict network access to the NebulaGraph metad port and check for vendor patches.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-145810)

### 🟠 Memphis Hardcoded Default Root Password Flaw CVE-2026-145825
`CVE-2026-145825 · CVSS 9.8`

Memphis through 1.4.4 contains a hardcoded default root password vulnerability when ROOT_PASSWORD is unset, allowing unauthenticated attackers to gain administrative access via the management API.

**Do:** Ensure ROOT_PASSWORD is explicitly set and restrict management API access.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-145825)

### 🟠 pnpm Path Traversal Vulnerability CVE-2026-145650
`CVE-2026-145650 · CVSS 10.0`

pnpm 12.0.0 through 12.10.0 contains a path traversal vulnerability via crafted manifest versions, allowing malicious dependencies to overwrite files such as git hooks when enable-global-virtual-store is enabled.

**Do:** Upgrade pnpm to version 12.10.0 or later.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-145650)

### 🟠 Obot Authorization Bypass Vulnerability CVE-2026-145654
`CVE-2026-145654 · CVSS 9.6`

Obot 0.21.1 through 0.28.1 contains an authorization bypass allowing authenticated users to skip MCP server access checks by renaming themselves to anonymous.

**Do:** Upgrade Obot to version 0.28.2 or later.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-145654)

### 🟠 Liberty Mutual Investigates Data Breach via Third-Party Vendor
`exploited`

Liberty Mutual is investigating a data breach after an extortion group began emailing customers claiming to have stolen personal information through a third-party vendor.

**Do:** Monitor vendor risk and watch for communications regarding impacted data.

[BleepingComputer](https://www.bleepingcomputer.com/news/security/liberty-mutual-investigates-data-breach-after-hackers-email-customers/)

### 🟠 Monash IVF Discloses Data Breach Impacting Patient Information
`exploited`

Australian healthcare company Monash IVF Group announced that hackers breached its network and stole health and fertility treatment data belonging to patients.

**Do:** Review patient data security and monitor for data leaks.

[BleepingComputer](https://www.bleepingcomputer.com/news/security/monash-ivf-data-breach-exposes-fertility-patient-data/)

### 🟠 ARTEX IP Pinning Bypass Vulnerability CVE-2026-145659
`CVE-2026-145659 · CVSS 9.8`

ARTEX 0.6.0 through 0.6.x contains an IP pinning bypass vulnerability allowing proxy-routed requests to skip approved-address checks.

**Do:** Upgrade ARTEX to version 0.7.0 or later.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-145659)

## 2026-12-05

### 🟠 G.SKILL Official Website Compromised to Distribute Backdoor
`exploited`

The official G.SKILL website was hacked, and threat actors modified software download links to distribute malware acting as a backdoor on Windows devices.

**Do:** Avoid downloading software from the G.SKILL website until the compromise is resolved and files are verified.

[BleepingComputer](https://www.bleepingcomputer.com/news/security/gskill-website-hacked-to-distribute-malware-in-software-downloads/)

### 🟠 Algernon Authorization Bypass on Case-Insensitive Filesystems
`CVE-2026-68548 · CVSS 9.4 · EPSS 0.01`

Algernon web server contains an authorization bypass vulnerability (CVE-2026-68548) due to case-sensitive prefix checks when serving files on case-insensitive filesystems like Windows NTFS or macOS APFS, allowing unauthenticated access to protected paths.

**Do:** Upgrade Algernon to a patched version or deploy behind a case-normalizing reverse proxy.

[GitHub Advisory](https://github.com/advisories/GHSA-vm84-8c4p-64hx)

### 🟠 UltraMob iOS Spyware Discovered on Apple App Store
`exploited`

An Italian spyware vendor named Robco SpA placed the UltraMob spyware on the Apple App Store under the name MySupport, evading detection for six months.

**Do:** Audit iOS devices for unauthorized or suspicious support applications.

[The Hacker News](https://thehackernews.com/2026/12/commercial-iphone-spyware-ultramob-went.html)

### 🟠 Mixpanel Discloses Security Breach Impacting Customers
`exploited`

Analytics platform Mixpanel disclosed a security incident after threat actors exploited a vulnerability in third-party software to gain unauthorized access to its systems.

**Do:** Review Mixpanel integration security and monitor for unauthorized access.

[BleepingComputer](https://www.bleepingcomputer.com/news/security/mixpanel-discloses-new-security-breach-impacting-customers/) · [SecurityWeek](https://www.securityweek.com/mixpanel-resets-credentials-in-response-to-cyberattack/)

### 🟠 GL.iNet Used Reverse Shells on Customer Routers During Breach Response

Router vendor GL.iNet confirmed it initiated reverse-shell connections to customer routers during the response to a November security breach.

**Do:** Review router access logs and network connections associated with GL.iNet devices.

[BleepingComputer](https://www.bleepingcomputer.com/news/security/glinet-admits-using-reverse-shells-on-routers-during-breach-response/)

## 2026-12-04

### 🔴 CISA KEV: Microsoft Azure API and Ping Identity PingIDM Flaws
`CVE-2026-139934, CVE-2026-145693, CVE-2026-80325, CVE-2026-80326 · CVSS 9.9 · EPSS 0.01 · CISA KEV`

CISA added CVE-2026-139934 in Microsoft Azure API Management and CVE-2026-80325, CVE-2026-80326 in Ping Identity PingIDM to its KEV catalog due to active exploitation.

**Do:** Apply vendor mitigations and updates for Azure API Management and PingIDM per BOD 26-04.

[CISA Advisories](https://www.cisa.gov/news-events/alerts/2026/12/04/cisa-adds-three-known-exploited-vulnerabilities-catalog) · [CISA KEV](https://nvd.nist.gov/vuln/detail/CVE-2026-139934) · [CISA KEV](https://nvd.nist.gov/vuln/detail/CVE-2026-80325) · [CISA KEV](https://nvd.nist.gov/vuln/detail/CVE-2026-80326) · [The Hacker News](https://thehackernews.com/2026/12/cisa-warns-of-3-critical-pingidm-and.html) · [The Hacker News](https://thehackernews.com/2026/12/new-microsoft-exchange-zero-day-cve.html) · [SecurityWeek](https://www.securityweek.com/microsoft-warns-of-exploited-exchange-zero-day/) · [BleepingComputer](https://www.bleepingcomputer.com/news/security/cisa-warns-of-actively-exploited-microsoft-azure-vulnerability/) · [SecurityWeek](https://www.securityweek.com/cisa-adds-exploited-azure-api-management-vulnerability-to-kev/) · [SecurityWeek](https://www.securityweek.com/critical-pingidm-vulnerabilities-exploited-in-attacks/) · [CISA Advisories](https://www.cisa.gov/news-events/alerts/2026/12/07/cisa-adds-one-known-exploited-vulnerability-catalog) · [CISA KEV](https://nvd.nist.gov/vuln/detail/CVE-2026-145693) · [BleepingComputer](https://www.bleepingcomputer.com/news/security/cisa-warns-of-microsoft-azure-vulnerability-exploited-in-attacks/) · [The Hacker News](https://thehackernews.com/2026/12/cisa-warns-of-critical-microsoft.html) · [BleepingComputer](https://www.bleepingcomputer.com/news/security/cisa-orders-feds-to-mitigate-exploited-exchange-flaw-by-thursday/)

### 🔴 Veeam Patched Flaws Under Active Exploitation
`CVE-2026-58072 · exploited`

Critical Veeam vulnerabilities patched in August are now being actively exploited in the wild, according to the Canadian Centre for Cyber Security.

**Do:** Ensure all Veeam installations are fully patched and audit systems for indicators of compromise.

[BleepingComputer](https://www.bleepingcomputer.com/news/security/hackers-now-exploiting-critical-veeam-flaws-patched-in-august/) · [The Hacker News](https://thehackernews.com/2026/12/hackers-exploit-10-veeam-and-openemr.html)

### 🟠 OpenEMR Healthcare Software Flaws Exploited in the Wild
`exploited`

Threat actors actively exploited vulnerabilities in open-source OpenEMR electronic health records software within 24 hours of public disclosure.

**Do:** Apply latest security patches to OpenEMR installations immediately.

[BleepingComputer](https://www.bleepingcomputer.com/news/security/openemr-healthcare-software-bugs-exploited-for-credential-theft/)

### 🟠 Woolworths Discloses Data Breach Affecting 14 Million Customers
`exploited`

Woolworths Group disclosed that attackers accessed a customer database containing personal information of up to 14 million Australians.

[BleepingComputer](https://www.bleepingcomputer.com/news/security/woolworths-discloses-data-breach-affecting-14-million-australians/)

### 🟠 WWBN AVideo Blind SQL Injection RCE Flaw CVE-2026-145040
`CVE-2026-145040 · CVSS 9.8`

WWBN AVideo before 29.9.0 contains a blind SQL injection vulnerability allowing unauthenticated attackers to extract password reset tokens and take over accounts.

**Do:** Upgrade WWBN AVideo to version 29.9.0 or later.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-145040)

### 🟠 Azure Center for SAP Solutions Authorization Bypass CVE-2026-133300
`CVE-2026-133300 · CVSS 10.0`

An incorrect authorization vulnerability in Azure Center for SAP Solutions allows unauthorized attackers to execute code over a network.

**Do:** Apply security updates for Azure Center for SAP Solutions.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-133300)

### 🟠 Texas Commission on Environmental Quality Investigates Cyberattack
`exploited`

A cyberattack caused office outages at the Texas Commission on Environmental Quality, prompting an active state investigation.

[The Record](https://therecord.media/texas-cyberattack-environmental-outage)

### 🟠 Acquia Data Breach Puts Customer Pipeline Credentials at Risk
`exploited`

Acquia disclosed a data breach and urged customers to revoke and reissue credentials stored in their environments and pipelines.

**Do:** Revoke and reissue all credentials stored in Acquia environments.

[SecurityWeek](https://www.securityweek.com/acquia-data-breach-puts-customer-credentials-at-risk/)

### 🟠 Zimbra Collaboration Suite Persistent Mailbox Access Flaws

Zimbra Collaboration Suite contains multiple vulnerabilities, including one allowing attackers to retain mailbox access after password resets, with several unpatched.

**Do:** Upgrade Zimbra Collaboration Suite to version 10.1.22 and monitor mailboxes for unauthorized access.

[The Hacker News](https://thehackernews.com/2026/12/new-unpatched-zimbra-flaw-lets-hackers.html)

### 🟠 DoorDash Discloses Breach Caused by AI-Powered Attack
`exploited`

DoorDash is notifying users of a data breach after threat actors used automated AI tools to breach systems and steal customer information.

[BleepingComputer](https://www.bleepingcomputer.com/news/security/doordash-discloses-data-breach-caused-by-ai-powered-cyberattack/) · [SecurityWeek](https://www.securityweek.com/doordash-user-information-compromised-in-ai-assisted-attack/) · [The Record](https://therecord.media/doordash-data-breach-used-ai-tools) · [BleepingComputer](https://www.bleepingcomputer.com/news/security/doordash-hack-allegedly-exposed-274-million-email-addresses/) · [SecurityWeek](https://www.securityweek.com/274-million-emails-potentially-impacted-by-doordash-data-breach/)

### 🟠 PraisonAI Multiple Insecure Default Flaws CVE-2026-145055
`CVE-2026-145055 · CVSS 9.8`

PraisonAI tools before various versions contain insecure defaults allowing remote attackers to invoke agent tools, access files, or fetch internal addresses.

**Do:** Update PraisonAI packages to fixed versions.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-145055)

### 🟠 YouTube Campaign Spreads Roblox-Themed Info-Stealers
`exploited`

Attackers used hundreds of YouTube videos promoting Roblox content to distribute malicious Chrome extensions containing information-stealing malware.

**Do:** Audit and remove unauthorized browser extensions.

[BleepingComputer](https://www.bleepingcomputer.com/news/security/hackers-use-820-youtube-videos-to-spread-roblox-themed-malware/)

### 🟠 Poland National Public Health Institute Hit by Cyber Incident
`exploited`

Poland's National Public Health Institute restricted external IT access following a security incident on November 30.

[The Record](https://therecord.media/polish-national-public-health-institute-cyber-disruption)

### 🟠 EAGERBEE Backdoor Deploys HiveMind Spy Plugin Against Russia and Belarus
`exploited`

Researchers discovered the HiveMind plugin with over 50 commands used by the EAGERBEE backdoor against targets in Russia and Belarus.

[The Hacker News](https://thehackernews.com/2026/12/hackers-target-russia-and-belarus-with.html)

### 🟠 ARTEX LLM-Driven Penetration Testing Framework Proliferates
`exploited`

Despite being pulled from GitHub, thousands of exposed consoles for the LLM-driven penetration testing framework ARTEX remain active.

**Do:** Scan for and secure exposed ARTEX consoles.

[The Hacker News](https://thehackernews.com/2026/12/artex-was-taken-down-but-7596-new.html)

## 2026-12-03

### 🔴 Acronis Backup Incorrect Authorization Flaw Added to KEV
`CVE-2026-87887 · CISA KEV`

CISA added CVE-2026-87887, an incorrect authorization vulnerability in Acronis Backup plugin for cPanel & WHM and extension for Plesk, to its KEV catalog due to active exploitation.

**Do:** Apply vendor mitigations for Acronis Backup plugin and extension in accordance with CISA BOD 26-04.

[CISA Advisories](https://www.cisa.gov/news-events/alerts/2026/12/03/cisa-adds-one-known-exploited-vulnerability-catalog) · [CISA KEV](https://nvd.nist.gov/vuln/detail/CVE-2026-87887) · [The Hacker News](https://thehackernews.com/2026/12/hackers-target-acronis-backup-plugin.html) · [BleepingComputer](https://www.bleepingcomputer.com/news/security/acronis-warns-of-new-backup-plugin-flaw-exploited-in-attacks/) · [SecurityWeek](https://www.securityweek.com/another-acronis-backup-plugin-zero-day-exploited-in-attacks/)

### 🟠 JetBrains TeamCity Authentication Bypass Flaw CVE-2026-136858
`CVE-2026-136858 · EPSS 0.02`

JetBrains disclosed a critical security flaw (CVE-2026-136858) with a CVSS score of 9.1 impacting on-premises versions of TeamCity, allowing unauthenticated attackers to hijack build agents.

**Do:** Apply available security updates from JetBrains for TeamCity.

[The Hacker News](https://thehackernews.com/2026/12/critical-jetbrains-teamcity-flaw-lets.html) · [The Hacker News](https://thehackernews.com/2026/12/critical-codesys-flaw-lets-hackers-take.html) · [BleepingComputer](https://www.bleepingcomputer.com/news/security/critical-vbulletin-flaw-lets-attackers-run-commands-without-logging-in/) · [SecurityWeek](https://www.securityweek.com/jetbrains-teamcity-vulnerability-exploited-one-day-after-disclosure/) · [BleepingComputer](https://www.bleepingcomputer.com/news/security/critical-jetbrains-teamcity-flaw-exploited-to-hijack-build-agents/)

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

[SecurityWeek](https://www.securityweek.com/github-history-exposes-two-years-of-chinese-espionage-orders/) · [The Hacker News](https://thehackernews.com/2026/12/github-commit-history-exposes-80409.html)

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
`CVE-2026-139281`

A critical Linux kernel vulnerability dating back nearly 21 years allows remote attackers to bypass firewall rules using crafted IPv6 packets.

**Do:** Apply Linux kernel security updates when available.

[BleepingComputer](https://www.bleepingcomputer.com/news/security/critical-21-year-old-linux-flaw-lets-hackers-bypass-firewall-rules/) · [The Hacker News](https://thehackernews.com/2026/12/critical-21-year-old-linux-kernel-flaw.html)

### 🟠 UK Bans Ransomware Payments for Public Sector and CNI

The United Kingdom announced a ban on ransomware payments for public sector organizations and critical national infrastructure providers.

**Do:** Public sector and CNI organizations in the UK must update incident response policies to comply with the ransom payment ban.

[BleepingComputer](https://www.bleepingcomputer.com/news/security/uk-will-ban-public-sector-orgs-from-paying-ransomware-gangs/) · [The Record](https://therecord.media/ransomware-united-kingdom-ban) · [SecurityWeek](https://www.securityweek.com/uk-advances-targeted-ransomware-payment-ban/) · [The Hacker News](https://thehackernews.com/2026/12/uk-to-ban-hospitals-schools-and.html)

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

### 🔴 Canada NEXCOL Export Permit System Breached
`exploited`

Global Affairs Canada took its New Export Controls Online (NEXCOL) system offline following a cyberattack suspected of using AI tools.

[The Hacker News](https://thehackernews.com/2026/12/hackers-breach-canadas-military-export.html) · [SecurityWeek](https://www.securityweek.com/canadian-government-detects-suspected-ai-assisted-cyberattack-warns-some-services-may-go-offline/) · [BleepingComputer](https://www.bleepingcomputer.com/news/security/canada-says-ai-driven-attack-breached-its-export-permit-system/) · [BleepingComputer](https://www.bleepingcomputer.com/news/security/uk-probes-suspected-ai-powered-cyberattack-on-pensions-department/)

### 🟠 WhatsApp Urges iOS Updates Due to Active Exploitation
`exploited`

WhatsApp urges iOS users to update their devices following the discovery of malware exploiting an older iOS vulnerability via malicious websites.

**Do:** Update Apple iOS to the latest version immediately.

[The Hacker News](https://thehackernews.com/2026/12/whatsapp-to-force-iphone-users-to.html) · [SecurityWeek](https://www.securityweek.com/telegram-whatsapp-urge-users-to-immediately-update-older-iphones/) · [BleepingComputer](https://www.bleepingcomputer.com/news/security/whatsapp-blocks-logins-on-iphones-running-older-ios-versions/)

### 🟠 Linux Kernel USB2Shell Local Root Vulnerability

A flaw dubbed USB2Shell in the Linux kernel allows crafted USB devices to run commands as root without authentication or user interaction upon connection.

**Do:** Update Linux kernel to patched versions.

[The Hacker News](https://thehackernews.com/2026/12/usb2shell-linux-kernel-flaw-lets.html) · [The Hacker News](https://thehackernews.com/2026/12/docker-sandboxes-flaw-lets-malicious-ai.html) · [BleepingComputer](https://www.bleepingcomputer.com/news/security/docker-sandboxes-bug-could-leak-ai-api-keys-via-malicious-updates/)

### 🟠 Nextgen Healthcare Mirth Connect BridgeLink Flaws
`CVE-2026-128050, CVE-2026-128061, CVE-2026-128062`

Nextgen Healthcare Mirth Connect BridgeLink versions prior to 26.3.1 contain default credentials and weak password vulnerabilities allowing RCE and MitM attacks.

**Do:** Upgrade Mirth Connect BridgeLink to version 26.3.1 or later.

[CISA Advisories](https://www.cisa.gov/news-events/ics-medical-advisories/icsma-26-335-01)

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

### 🟠 Japanese Power Company JERA Discloses Data Breach
`exploited`

Japan's JERA suffered a data breach where hackers stole 400 records containing email addresses and business partner information.

[SecurityWeek](https://www.securityweek.com/hackers-exfiltrate-data-from-japanese-power-giant-jera/) · [BleepingComputer](https://www.bleepingcomputer.com/news/security/japans-largest-power-company-jera-confirms-breach-operations-unaffected/)

### 🟠 Hugging Face and GitHub Flooded With Fake Game Cheat Lures
`exploited`

Attackers flooded Hugging Face Spaces and GitHub with over 5,000 fake game-cheat pages distributing credential-stealing malware.

[The Hacker News](https://thehackernews.com/2026/12/hackers-flood-hugging-face-and-github.html)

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

