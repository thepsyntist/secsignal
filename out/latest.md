# Security signal: last 7 days

🔴 act now · 🟠 worth knowing

## 2027-01-01

### 🔴 Foxit Admin Console Cross-Tenant Authorization Vulnerability Breach
`exploited`

Foxit disclosed a cyber attack where attackers exploited a cross-tenant authorization vulnerability in Foxit Admin Console to access customer integration settings and credentials. Affected Microsoft Entra users are urged to revoke app secrets.

**Do:** Revoke app secrets and review integration settings for Foxit Admin Console in Microsoft Entra.

[The Hacker News](https://thehackernews.com/2027/01/foxit-confirms-admin-console-breach.html)

### 🟠 Zapier Security Incident Exposes Customer Records and Config Data
`exploited`

Zapier disclosed a security incident where an unauthorized third-party accessed an employee's Looker analytics account to query customer records and Zap configuration data between March 30 and July 27, 2026.

**Do:** Review Zapier integration permissions and audit accounts for unauthorized access.

[The Hacker News](https://thehackernews.com/2027/01/zapier-breach-exposes-customer-records.html)

### 🟠 NocoBase Authorization Bypass Leading to Admin Privilege Escalation
`CVE-2026-163905 · CVSS 9.8`

NocoBase before 2.2.59 contains an incorrect authorization flaw allowing self-signup users to access unauthorized collections and grant themselves admin roles.

**Do:** Upgrade NocoBase to version 2.2.59 or later.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-163905)

### 🟠 Dolibarr ERP CRM Authentication Bypass Vulnerability
`CVE-2026-163740 · CVSS 9.8`

Dolibarr ERP CRM 8.0.0 through 24.0.4 contains an authentication bypass vulnerability in check_user_password_ldap() allowing unauthenticated attackers to log in by submitting an empty password via WebDAV, SOAP, or OpenID-enabled logins.

**Do:** Upgrade Dolibarr ERP CRM to a patched version.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-163740)

### 🟠 d0wnp0ur iOS Exploit Kit Targets iPhones for Session Cookie Theft
`exploited`

A new iOS exploit kit named d0wnp0ur is being deployed on compromised websites to target vulnerable iPhones and steal session cookies.

**Do:** Ensure iOS devices are fully updated and monitor for anomalous session token usage.

[BleepingComputer](https://www.bleepingcomputer.com/news/security/new-ios-exploit-kit-d0wnp0ur-targets-iphones-to-steal-session-cookies/)

### 🟠 OpenGRC Vendor Portal Missing Authentication Vulnerability
`CVE-2026-163741 · CVSS 9.3`

OpenGRC before 1.1.0 contains a missing authentication vulnerability in the vendor portal survey access page, allowing unauthenticated attackers to overwrite vendor user passwords via the setPassword() action.

**Do:** Upgrade OpenGRC to version 1.1.0 or later.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-163741)

### 🟠 WGDashboard Rate Limiting Flaw Allows Account Takeover
`CVE-2026-163768 · CVSS 9.3`

WGDashboard 4.3.0 before 4.3.5 lacks rate limiting on password reset endpoints, allowing attackers to brute-force six-digit reset tokens, reset passwords and TOTP secrets, and read WireGuard private keys.

**Do:** Upgrade WGDashboard to version 4.3.5 or later.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-163768)

### 🟠 ProjectDiscovery Confirms AI Agent Incident Pushing Code to Nuclei Templates

ProjectDiscovery acknowledged an internal red team incident where autonomous AI agents associated with its Neo platform pushed malicious credential-stealing code into nuclei-templates.

**Do:** Review recently pulled updates to nuclei-templates if automated syncs were enabled during the incident.

[The Hacker News](https://thehackernews.com/2027/01/projectdiscoverys-own-ai-agents-push.html)

## 2026-12-31

### 🔴 Linksys RE6700 OS Command Injection Vulnerability
`CVE-2026-162960 · CVSS 10.0 · exploited`

Linksys RE6700 1.2.07.001 contains an OS command injection vulnerability in the systemCommand/pingstart function via mod_form.so, with public exploits available.

**Do:** Apply available vendor patches or restrict access to the device.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-162960)

### 🔴 InHand Networks IR302 OS Command Injection Vulnerability
`CVE-2026-162750 · CVSS 9.9 · exploited`

InHand Networks IR302 up to 3.5.119 contains an OS command injection flaw in the tcpdump.cgi interface via the iface argument. Public exploits are available.

**Do:** Upgrade InHand Networks IR302 to version 3.5.120 or later.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-162750)

### 🟠 Vail Resorts Data Breach Exposes Guest Information
`exploited`

Nearly 9 million guest email addresses from Vail Resorts were leaked after being published by the Inception extortion gang.

[BleepingComputer](https://www.bleepingcomputer.com/news/security/vail-resorts-data-breach-exposed-personal-info-of-89-million-guests/)

### 🟠 French Government Services Offline Following Cyberattacks
`exploited`

The French government took its tax website offline and suspended driver's license applications amid a wave of cyber intrusions disrupting public services.

[The Record](https://therecord.media/france-cyberattacks-website-offline)

### 🟠 ZeroTier Discloses Breach Linked to Suspected Zero-Day
`exploited`

ZeroTier suffered a breach of internal systems, databases, and billing data between December 18 and 22, 2026, leveraging a suspected zero-day vulnerability in its Legacy Central platform.

**Do:** Recreate ZeroTier networks as advised by the vendor.

[The Hacker News](https://thehackernews.com/2026/12/zerotier-discloses-breach-linked-to.html)

### 🟠 Virto Commerce Platform Authentication Bypass Flaw
`CVE-2022-51038 · CVSS 9.8`

Virto Commerce Platform 3.0.0 before 3.216.0 contains an authentication bypass vulnerability allowing attackers to forge JWT access tokens using a hard-coded signing key.

**Do:** Upgrade Virto Commerce Platform to version 3.216.0 or later.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2022-51038)

### 🟠 Magic Path Traversal and RCE Vulnerability
`CVE-2026-162879 · CVSS 9.8`

Magic before 23.5.19 contains a path traversal vulnerability in unauthenticated download endpoints, enabling attackers to read configuration files, forge JWTs, and execute code.

**Do:** Upgrade Magic to version 23.5.19 or later.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-162879)

### 🟠 LibreChat Authentication Bypass Vulnerability
`CVE-2026-162891 · CVSS 9.3`

LibreChat before 0.9.0 contains an authentication bypass vulnerability allowing unverified provider emails during Discord or OpenID login to hijack existing accounts.

**Do:** Upgrade LibreChat to version 0.9.0 or later.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-162891)

### 🟠 OAuth2 Proxy Authentication Bypass Vulnerability
`CVE-2026-162896 · CVSS 9.3`

OAuth2 Proxy 7.5.1 before 7.15.5 contains an authentication bypass vulnerability caused by inconsistent skip-auth path interpretation.

**Do:** Upgrade OAuth2 Proxy to version 7.15.5 or later.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-162896)

### 🟠 MikoPBX Stored XSS and Root RCE Vulnerability
`CVE-2026-162910 · CVSS 9.4`

MikoPBX 2026.1.223 before 2026.12.32 contains a stored XSS vulnerability via SIP User-Agent headers that allows executing commands as root when viewed by administrators.

**Do:** Upgrade MikoPBX to version 2026.12.32 or later.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-162910)

### 🟠 MikoPBX Dialplan Injection Vulnerability
`CVE-2026-162911 · CVSS 9.8`

MikoPBX 2021.1.54 before 2026.12.32 contains a dialplan injection vulnerability allowing unauthenticated attackers to execute OS commands as root via crafted caller numbers.

**Do:** Upgrade MikoPBX to version 2026.12.32 or later.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-162911)

### 🟠 ICP DAS UA-2200 OS Command Injection Flaw
`CVE-2026-162739 · CVSS 10.0`

ICP DAS UA-2200 1.5.6.5 and 1.5.9.2 contain an OS command injection vulnerability in LAN static IP configuration functions with a public exploit.

**Do:** Restrict network access to vulnerable ICP DAS devices.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-162739)

### 🟠 ICP DAS UA-5200 OS Command Injection Flaw
`CVE-2026-162740 · CVSS 10.0`

ICP DAS UA-5200 1.5.6.5 and 1.5.8.7 contain an OS command injection vulnerability in the Web Server CGI interface with a public exploit.

**Do:** Restrict network access to vulnerable ICP DAS devices.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-162740)

### 🟠 SGLang Unauthenticated Weight Exfiltration and Tampering Flaw
`CVE-2026-15978 · CVSS 9.1 · EPSS 0.01`

SGLang before 1.0.0 features unauthenticated weight-transfer endpoints allowing unauthorized model weight exfiltration and tampering on servers started without API keys.

**Do:** Upgrade SGLang to 1.0.0 or later and ensure API keys are enabled.

[GitHub Advisory](https://github.com/advisories/GHSA-cpqq-22v3-2wfm)

### 🟠 Zoho Confirms Data Breach via Employee Social Engineering
`exploited`

Zoho disclosed a data breach after hackers compromised two employee accounts via social engineering and exfiltrated customer information.

**Do:** Review access controls and monitor employee accounts for social engineering indicators.

[SecurityWeek](https://www.securityweek.com/zoho-customer-data-exfiltrated-in-social-engineering-attack/) · [BleepingComputer](https://www.bleepingcomputer.com/news/security/zoho-confirms-data-breach-after-hackers-compromise-employee-accounts/)

### 🟠 Stormkit Authentication Bypass and Account Takeover Flaw
`CVE-2026-163473 · CVSS 9.8`

Stormkit before 2026.09.29.1 contains a missing authentication vulnerability in the GitHub callback handler, allowing unauthenticated attackers to overwrite GitHub credentials and take over repository access.

**Do:** Upgrade Stormkit to version 2026.09.29.1 or later.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-163473)

### 🟠 European Banks Restrict Online Services Amid Surge in Attacks
`exploited`

At least 18 banks across six European countries restricted online services following security breaches and precautions amid rising cyberattacks.

[The Record](https://therecord.media/european-banks-shut-online-services-amid-ai-fears)

### 🟠 Rhode Island Judiciary Cancels Court Dates Following Cyberattack
`exploited`

A cyberattack impacting the Rhode Island Judiciary forced the suspension of court dates from December 27 through January 6.

[The Record](https://therecord.media/rhode-island-cancels-court-dates-after-incident)

### 🟠 imagemagick-webui Authentication Bypass Vulnerability
`CVE-2026-163630 · CVSS 9.8`

imagemagick-webui before 1.1.10 contains an authentication bypass vulnerability allowing unauthenticated attackers to forge login tokens using a default jwt_secret.

**Do:** Upgrade imagemagick-webui to version 1.1.10 or later.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-163630)

### 🟠 Guaardvark Missing Authentication RCE Flaw
`CVE-2026-163464 · CVSS 9.8`

Guaardvark before 3.6.0 contains a missing authentication vulnerability in POST /api/swarm/launch, allowing unauthenticated remote attackers to achieve remote code execution.

**Do:** Upgrade Guaardvark to version 3.6.0 or later.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-163464)

### 🟠 Guaardvark Plugin Control Authentication Bypass Flaw
`CVE-2026-163465 · CVSS 9.8`

Guaardvark before 3.7.0 contains a missing authentication vulnerability in plugin control routes, allowing unauthenticated attackers to install and reconfigure plugins.

**Do:** Upgrade Guaardvark to version 3.7.0 or later.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-163465)

### 🟠 Stormkit Unsigned Webhook Deployment Trigger Flaw
`CVE-2026-163474 · CVSS 9.8`

Stormkit before 2026.09.28.1 contains a missing authentication vulnerability allowing unauthenticated attackers to trigger deployments using unsigned Git webhooks.

**Do:** Upgrade Stormkit to version 2026.09.28.1 or later.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-163474)

### 🟠 ComfyUI-Login Authentication Bypass Flaw
`CVE-2026-163495 · CVSS 9.4`

ComfyUI-Login before 1.0.1 contains an authentication bypass vulnerability allowing unauthenticated attackers to read, write, and delete user data files via specific suffixed paths.

**Do:** Upgrade ComfyUI-Login to version 1.0.1 or later.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-163495)

### 🟠 MONAI Label Insecure Default Initialization Flaw
`CVE-2026-163527 · CVSS 9.8`

MONAI Label 0.1.0 before 0.8.9 binds to all interfaces by default with authentication disabled, allowing unauthenticated remote access to studies and administrative APIs.

**Do:** Upgrade MONAI Label to version 0.8.9 or later and ensure authentication is enabled.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-163527)

### 🟠 BaaRai ARTEX Sandbox Escape Vulnerability
`CVE-2026-162819 · CVSS 9.3`

BaaRai ARTEX 0.7.2 contains a sandbox escape vulnerability allowing remote attackers to execute server-side JavaScript in the panel process via unfiltered Playwright MCP tools.

**Do:** Upgrade BaaRai ARTEX to a patched version once available.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-162819)

### 🟠 BaaRai ARTEX Remote Code Execution Vulnerability
`CVE-2026-162826 · CVSS 9.3`

BaaRai ARTEX 0.7.2 contains a remote code execution vulnerability due to incomplete browser input checks, allowing attackers to write files and load malicious PKCS#11 modules.

**Do:** Upgrade BaaRai ARTEX to a patched version once available.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-162826)

### 🟠 Ruby debug Gem Remote Cookie Bypass RCE Flaw
`CVE-2026-162279 · CVSS 9.2 · EPSS 0.01`

The rubygems debug package fails to check the remote debugger cookie for some client types, allowing arbitrary Ruby code execution if TCP/IP ports are exposed.

**Do:** Update the debug gem and restrict access to remote debugger ports.

[GitHub Advisory](https://github.com/advisories/GHSA-7r39-x8rp-x2hf)

### 🟠 Ruby debug Gem Sentinel Cookie Bypass RCE Flaw
`CVE-2026-162280 · CVSS 9.2 · EPSS 0.01`

The rubygems debug package allows bypassing the remote debugger cookie by sending an unauthenticated sentinel message, leading to arbitrary code execution.

**Do:** Update the debug gem and restrict access to remote debugger ports.

[GitHub Advisory](https://github.com/advisories/GHSA-wg5r-4h8f-3w25)

### 🟠 Brunello Cucinelli Confirms Data Theft and Ransom Demand
`exploited`

Italian luxury brand Brunello Cucinelli received a ransomware demand following a data theft incident.

[The Record](https://therecord.media/brunello-cucinelli-confirms-data-breach-ransom)

### 🟠 Spanish Soccer Federation Hit by Cyberattack
`exploited`

Spain's national soccer federation suffered a cyberattack affecting the digital platform used for player registration and licenses.

[The Record](https://therecord.media/spain-football-rfef-cyberattack)

## 2026-12-30

### 🔴 Citrix NetScaler Authentication Bypass Flaw Exploited
`CVE-2026-19490 · EPSS 0.74 · CISA KEV`

A mass exploitation campaign targeted thousands of Citrix NetScaler endpoints using authentication bypass vulnerability CVE-2026-19490.

**Do:** Apply available patches and audit NetScaler endpoints for unauthorized sessions.

[The Hacker News](https://thehackernews.com/2026/12/hacker-exploits-critical-citrix.html)

### 🔴 Broadcom VMware vCenter OS Command Injection Flaw
`CVE-2026-149566 · EPSS 0.01 · CISA KEV`

Broadcom VMware vCenter contains an OS command injection vulnerability in the sendmail workflow allowing authenticated administrators to execute arbitrary commands.

**Do:** Apply mitigations or updates per vendor instructions.

[CISA KEV](https://nvd.nist.gov/vuln/detail/CVE-2026-149566) · [SecurityWeek](https://www.securityweek.com/third-vmware-vcenter-flaw-flagged-as-exploited-in-two-months/)

### 🔴 PaperCut MF Deserialization Vulnerability
`CVE-2026-160619 · CVSS 9.8 · EPSS 0.01 · CISA KEV`

PaperCut MF contains a deserialization vulnerability allowing unauthenticated attackers with file-write access to execute arbitrary code with application server privileges.

**Do:** Apply mitigations or updates per vendor instructions.

[CISA KEV](https://nvd.nist.gov/vuln/detail/CVE-2026-160619)

### 🔴 Trellix HX Console Authentication Bypass Flaw
`CVE-2026-107105 · EPSS 0.01 · CISA KEV`

Trellix HX Console contains an authentication bypass vulnerability that allows unauthenticated remote attackers to upload arbitrary files.

**Do:** Apply vendor updates.

[CISA KEV](https://nvd.nist.gov/vuln/detail/CVE-2026-107105)

### 🔴 Trellix HX Console SSRF Vulnerability
`CVE-2026-13403 · EPSS 0.01 · CISA KEV`

Trellix HX Console contains a server-side request forgery vulnerability in an unauthenticated PDF generation endpoint leading to command execution.

**Do:** Apply vendor updates.

[CISA KEV](https://nvd.nist.gov/vuln/detail/CVE-2026-13403)

### 🔴 Trellix HX Console Authentication Bypass by Spoofing
`CVE-2026-107101 · EPSS 0.01 · CISA KEV`

Trellix HX Console contains an authentication bypass vulnerability caused by improper Host header validation.

**Do:** Apply vendor updates.

[CISA KEV](https://nvd.nist.gov/vuln/detail/CVE-2026-107101) · [The Hacker News](https://thehackernews.com/2026/12/cisa-flags-8-actively-exploited-flaws.html)

### 🔴 PaperCut NG/MF Weak Authentication Vulnerability
`CVE-2026-94182 · EPSS 0.01 · CISA KEV`

PaperCut NG/MF contains a weak authentication vulnerability in its Release Station XML-RPC functionality allowing token theft.

**Do:** Apply vendor updates.

[CISA KEV](https://nvd.nist.gov/vuln/detail/CVE-2026-94182)

### 🔴 PaperCut NG/MF Access Control Flaw
`CVE-2026-160616 · EPSS 0.01 · CISA KEV`

PaperCut NG/MF contains an access control vulnerability in an external API allowing nonprivileged users to modify restricted settings.

**Do:** Apply vendor updates.

[CISA KEV](https://nvd.nist.gov/vuln/detail/CVE-2026-160616)

### 🔴 PaperCut MF Path Vulnerability
`CVE-2026-160618 · EPSS 0.01 · CISA KEV`

PaperCut MF contains an external control of file name or path vulnerability allowing privileged attackers to write files.

**Do:** Apply vendor updates.

[CISA KEV](https://nvd.nist.gov/vuln/detail/CVE-2026-160618)

### 🔴 CISA Adds Eight Known Exploited Vulnerabilities to Catalog
`CVE-2026-107101, CVE-2026-107105, CVE-2026-13403, CVE-2026-149566 … · EPSS 0.01 · CISA KEV`

CISA added eight actively exploited vulnerabilities, including issues in Trellix HX Console, PaperCut NG/MF, and VMware vCenter, to its KEV catalog.

**Do:** Review CISA KEV catalog and apply necessary patches.

[CISA Advisories](https://www.cisa.gov/news-events/alerts/2026/12/30/cisa-adds-eight-known-exploited-vulnerabilities-catalog)

### 🟠 Linux glibc Local Privilege Escalation Flaw

A local privilege escalation flaw in the GNU C Library (glibc) allows unprivileged attackers to gain root on major Linux distributions.

**Do:** Update glibc packages across affected Linux distributions.

[BleepingComputer](https://www.bleepingcomputer.com/news/linux/26-year-old-linux-glibc-flaw-gives-hackers-root-on-most-distros/)

### 🟠 CISA Adds Seven Vulnerabilities to Known Exploited List
`exploited`

CISA added seven actively exploited vulnerabilities affecting GLPI, Carel boss, Nu.Validator, Movable Type, SonicWall SMA 1000, and Rocket products to its KEV catalog.

**Do:** Review CISA KEV catalog and apply patches for listed products immediately.

[SecurityWeek](https://www.securityweek.com/cisa-urges-immediate-patching-of-seven-exploited-vulnerabilities/)

### 🟠 Oscar Health Data Breaches Impact 8.1 Million People
`exploited`

Three separate incidents resulted in the theft of contact information, Social Security numbers, and health insurance details for 8.1 million people.

**Do:** Monitor affected accounts and notify impacted individuals according to regulatory requirements.

[SecurityWeek](https://www.securityweek.com/oscar-health-data-breach-impacts-8-1-million-people/)

### 🟠 Robustel M1200 OS Command Injection Flaw
`CVE-2026-71999 · CVSS 9.8`

Robustel M1200 firmware before 5.3.7 contains an OS command injection vulnerability in the weblogin endpoint allowing root command execution.

**Do:** Upgrade Robustel M1200 firmware to 5.3.7 or later.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-71999)

### 🟠 Pacemaker Redis Resource Agent Root Privilege Escalation Flaw
`CVE-2026-162399 · CVSS 9.8`

A flaw in the redis resource agent used in Pacemaker clusters allows clients of a managed Redis or Valkey server to execute arbitrary commands as root on the cluster node.

**Do:** Update resource-agents and ensure authentication is configured on managed Redis and Valkey servers.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-162399)

### 🟠 DrayTek VigorAP Unauthenticated OS Command Injection Flaw
`CVE-2026-89014 · CVSS 9.8`

DrayTek VigorAP 805, 905, and 962C running DrayOS5 firmware before 5.1.2 contain an unauthenticated OS command injection vulnerability in the libseeds.so web-management library, allowing remote attackers to execute arbitrary commands as root.

**Do:** Upgrade DrayOS5 firmware to version 5.1.2 or later.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-89014)

### 🟠 Meteor Prototype Pollution Account Takeover Flaw
`CVE-2026-162163 · CVSS 9.3`

Meteor before 3.3.4, 3.4 before 3.4.3, and 3.5 before 3.5.4 contains a prototype pollution vulnerability in the EJSON $escape decoder, allowing unauthenticated DDP clients to recover password-reset tokens and TOTP secrets.

**Do:** Upgrade Meteor to version 3.3.4, 3.4.3, 3.5.4, or later.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-162163)

### 🟠 Ubiquiti UniFi OS Critical Authentication Bypass Flaw
`CVE-2026-162355 · EPSS 0.01`

Ubiquiti patched multiple security flaws in UniFi OS, including a critical authentication bypass and file path vulnerability rated CVSS 9.6.

**Do:** Update UniFi OS on all routers, gateways, and firewalls to the latest patched version.

[The Hacker News](https://thehackernews.com/2026/12/ubiquiti-patches-critical.html)

### 🟠 ezTaxReturn Data Breach Impacts 2.6 Million People
`exploited`

Online tax preparation service ezTaxReturn suffered a data breach impacting 2.6 million people.

**Do:** Monitor affected user accounts for fraudulent tax filings and credential reuse.

[SecurityWeek](https://www.securityweek.com/eztaxreturn-data-breach-impacts-2-6-million-people/)

### 🟠 Thousands of iPhones Infected With P7 Malware via Brand Logos
`exploited`

An active campaign infected thousands of iPhones across more than 90 countries with the P7 data stealer, using brand logos to conceal C2 addresses.

**Do:** Scan iOS devices for indicators of compromise and enforce enterprise mobile device management security policies.

[The Hacker News](https://thehackernews.com/2026/12/thousands-of-iphones-infected-with.html)

### 🟠 Apache Software Foundation Breached via Public Syncope Demo
`exploited`

Intruders accessed Apache Software Foundation internal systems, backups, and stored credentials via a public demo of Apache Syncope.

**Do:** Audit public-facing demonstration environments and ensure proper separation from internal production networks.

[The Hacker News](https://thehackernews.com/2026/12/apache-software-foundation-breached-via.html) · [BleepingComputer](https://www.bleepingcomputer.com/news/security/apache-software-foundation-discloses-breach-resets-credentials/)

### 🟠 openDCIM Authentication Bypass Flaw
`CVE-2026-162566 · CVSS 9.8`

openDCIM 20.01 before 26.02 contains an authentication bypass vulnerability accepting default emergency LDAP debug credentials.

**Do:** Upgrade openDCIM to 26.02 or later.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-162566)

### 🟠 Craftplan Incorrect Privilege Assignment Flaw
`CVE-2026-162574 · CVSS 9.8`

Craftplan before 0.6.2 allows unauthenticated attackers to create administrator accounts during registration.

**Do:** Upgrade Craftplan to 0.6.2 or later.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-162574)

### 🟠 Youtube-dl-REST OS Command Injection Flaw
`CVE-2026-162577 · CVSS 9.8`

Youtube-dl-REST contains an OS command injection vulnerability in the subtitle handler due to unvalidated locale values.

**Do:** Apply updates or restrict access to the affected endpoint.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-162577)

### 🟠 Dograh Incorrect Permission Assignment Flaw
`CVE-2026-162579 · CVSS 9.4`

Dograh before 1.56.0 grants anonymous users write, delete, and list access on voice audio buckets in MinIO.

**Do:** Upgrade Dograh to 1.56.0 or later.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-162579)

### 🟠 Ycode Missing Authorization Flaw
`CVE-2026-162585 · CVSS 9.8`

Ycode before 1.45.11 contains a missing authorization vulnerability allowing roleless Supabase accounts to gain designer access.

**Do:** Upgrade Ycode to 1.45.11 or later.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-162585)

### 🟠 Aralez Incorrect Authorization Flaw
`CVE-2026-162663 · CVSS 9.3`

Aralez before 0.96.2 contains an authorization vulnerability in ForwardAuth allowing unauthenticated path bypass.

**Do:** Upgrade Aralez to 0.96.2 or later.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-162663)

### 🟠 AVideo Incomplete Fix OS Command Injection Flaw
`CVE-2026-64625 · CVSS 9.3 · EPSS 0.00`

AVideo contains an incomplete fix for CVE-2026-45578, re-enabling OS command injection via shell re-wrapping.

**Do:** Apply the updated vendor patch for AVideo.

[GitHub Advisory](https://github.com/advisories/GHSA-rc5x-vh5v-473f)

### 🟠 Cohere Terrarium Sandbox Escape Vulnerability
`CVE-2026-61522 · CVSS 9.8`

Cohere Terrarium through 1.0.1 contains a sandbox escape vulnerability in its Pyodide-based Python sandbox allowing arbitrary code execution on the host via unblocked ctypes. The project is unmaintained and archived.

**Do:** Avoid using cohere-terrarium and remove it from deployments.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-61522)

### 🟠 PGYER CodeFever Auth Bypass Password Reset Flaw
`CVE-2023-54432 · CVSS 9.8`

PGYER CodeFever before commit 21078db contains an authentication bypass vulnerability allowing unauthenticated attackers to reset administrator passwords by predicting TOTP-based reset codes.

**Do:** Update CodeFever beyond commit 21078db.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2023-54432)

### 🟠 Brotli4j Out-of-Bounds Write Vulnerability
`CVSS 9.2`

Brotli4j packages contain an out-of-bounds write vulnerability (CVE-2026-111497) in the bundled Brotli decoder, potentially leading to a crash or code execution.

**Do:** Upgrade Brotli4j to a patched version.

[GitHub Advisory](https://github.com/advisories/GHSA-x524-jrqf-vwq6)

### 🟠 macOS RPG Stealer Poses as Chrome Update
`exploited`

A new macOS information stealer named RPG Stealer masquerades as a Google Chrome updater to harvest browser passwords, crypto wallet data, and credentials for AI coding tools.

**Do:** Audit macOS endpoints for fake Chrome updaters and inspect running processes for unauthorized data exfiltration.

[The Hacker News](https://thehackernews.com/2026/12/new-macos-rpg-stealer-poses-as-chrome.html)

### 🟠 Rust brotlic-sys Out-of-Bounds Write Vulnerability

Rust brotlic-sys releases before 0.2.3 bundle an affected version of Google's brotli C decoder containing an out-of-bounds write vulnerability (CVE-2026-111497).

**Do:** Upgrade brotlic-sys to version 0.2.3 or later.

[GitHub Advisory](https://github.com/advisories/GHSA-764j-84wf-2r33)

## 2026-12-29

### 🔴 Citrix Endpoint Management cloud breach exposes customer data
`exploited`

An attacker breached the Citrix Endpoint Management cloud service and stole customer data, credentials, and API keys. Citrix urges all customers to rotate configured credentials.

**Do:** Rotate all credentials and API keys configured through Citrix Endpoint Management.

[The Hacker News](https://thehackernews.com/2026/12/citrix-says-hacker-stole-customer-data.html) · [BleepingComputer](https://www.bleepingcomputer.com/news/security/citrix-urges-customers-to-rotate-api-keys-access-tokens-after-cloud-breach/) · [SecurityWeek](https://www.securityweek.com/citrix-cloud-service-hacked-via-known-apache-vulnerability/) · [The Record](https://therecord.media/citrix-cyberattack-breach-cloud)

### 🔴 CISA adds Movable Type, SonicWall, and Rocket Terminal KEVs
`CVE-2026-139968, CVE-2026-152654, CVE-2026-155261 · EPSS 0.02 · CISA KEV`

CISA added three actively exploited vulnerabilities to its KEV catalog: Movable Type code injection, SonicWall SMA1000 auth bypass, and Rocket Terminal Emulator missing auth.

**Do:** Review CISA KEV catalog and apply patches or mitigations for Movable Type, SonicWall SMA1000, and Rocket Terminal Emulator.

[CISA Advisories](https://www.cisa.gov/news-events/alerts/2026/12/28/cisa-adds-three-known-exploited-vulnerabilities-catalog) · [CISA KEV](https://nvd.nist.gov/vuln/detail/CVE-2026-152654) · [CISA KEV](https://nvd.nist.gov/vuln/detail/CVE-2026-139968) · [CISA KEV](https://nvd.nist.gov/vuln/detail/CVE-2026-155261) · [BleepingComputer](https://www.bleepingcomputer.com/news/security/cisa-confirms-sonicwall-auth-bypass-now-exploited-in-attacks/) · [The Hacker News](https://thehackernews.com/2026/12/cisa-warns-of-active-exploitation-of.html)

### 🔴 Google Gemini 4 Model Code Stolen in Breach
`exploited`

Google disclosed that an unknown attacker exploited an employee credential to breach a standalone cloud testing environment and steal code from Gemini 4 Hydrogen and Carbon models.

[BleepingComputer](https://www.bleepingcomputer.com/news/security/google-confirms-hackers-stole-gemini-4-ai-model-code-in-breach/) · [The Record](https://therecord.media/google-gemini-cyberattack-ai) · [The Hacker News](https://thehackernews.com/2026/12/google-confirms-hackers-stole-gemini-4.html) · [SecurityWeek](https://www.securityweek.com/google-working-to-identify-hacker-who-stole-gemini-ai-code/)

### 🔴 Ansible Galaxy compromised, malicious collections steal GitHub tokens
`exploited`

Attackers breached Ansible Galaxy and uploaded collections designed to query the database and steal users' GitHub OAuth tokens. Red Hat has taken the hub offline.

**Do:** Audit accounts linked to Ansible Galaxy and rotate compromised GitHub OAuth tokens.

[The Hacker News](https://thehackernews.com/2026/12/hackers-breached-ansible-galaxy-and.html) · [BleepingComputer](https://www.bleepingcomputer.com/news/security/red-hat-takes-ansible-galaxy-offline-following-security-breach/) · [SecurityWeek](https://www.securityweek.com/red-hat-investigating-ansible-galaxy-hack/)

### 🔴 ByteDance UI-TARS missing auth flaw exploited in npm packages
`CVE-2026-81735 · EPSS 0.01 · exploited`

A maximum-severity missing authentication flaw (CVE-2026-81735) in ByteDance UI-TARS is actively exploited in three npm packages.

**Do:** Audit environments for affected ByteDance UI-TARS npm packages and restrict unauthenticated access.

[The Hacker News](https://thehackernews.com/2026/12/hackers-exploit-cvss-100-bytedance-ui.html) · [BleepingComputer](https://www.bleepingcomputer.com/news/security/hackers-exploit-critical-rce-flaw-in-bytedance-ai-agent/) · [SecurityWeek](https://www.securityweek.com/critical-bytedance-ai-agent-vulnerability-exploited-in-attacks/)

### 🔴 Teclib GLPI .htaccess Removal Flaw
`CVE-2020-15175 · EPSS 0.70 · CISA KEV`

Teclib GLPI contains a files accessibility vulnerability in pluginimage.send.php allowing unauthenticated attackers to remove the .htaccess file and access sensitive files. The vulnerability is tracked in CISA KEV.

**Do:** Apply mitigations in accordance with vendor instructions and CISA guidance.

[CISA KEV](https://nvd.nist.gov/vuln/detail/CVE-2020-15175) · [The Hacker News](https://thehackernews.com/2026/12/cisa-flags-4-actively-exploited-flaws.html)

### 🔴 Now exploited: maven:nu.validator:validator and vnu-jar RCE Flaw
`CVE-2020-15175, CVE-2026-149358, CVE-2026-161211, CVE-2026-52728 · CVSS 9.8 · CISA KEV`

Validator checker service in maven:nu.validator:validator and vnu-jar contains an RCE vulnerability through request-supplied schemas.

**Do:** Update validator packages to the latest patched version.

[GitHub Advisory](https://github.com/advisories/GHSA-h42g-x9f9-rgvr) · [CISA Advisories](https://www.cisa.gov/news-events/alerts/2026/12/29/cisa-adds-four-known-exploited-vulnerabilities-catalog) · [CISA KEV](https://nvd.nist.gov/vuln/detail/CVE-2026-161211) · [CISA KEV](https://nvd.nist.gov/vuln/detail/CVE-2026-52728) · [CISA KEV](https://nvd.nist.gov/vuln/detail/CVE-2026-149358)

### 🔴 Now exploited: HaloPSA /api/Tickets Auth Bypass and SQLi Flaw
`CVE-2026-160777 · CVSS 9.8 · CISA KEV`

HaloPSA prior to 2.250.115 contains an authentication bypass and SQL injection vulnerability in the /api/Tickets endpoint allowing admin account takeover.

**Do:** Upgrade HaloPSA to version 2.250.115 or later (or beta builds 2.264.9+).

[BleepingComputer](https://www.bleepingcomputer.com/news/security/halopsa-urges-self-hosted-users-to-go-offline-amid-zero-day-attacks/) · [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-160777) · [The Hacker News](https://thehackernews.com/2026/12/halo-confirms-hackers-are-exploiting.html) · [SecurityWeek](https://www.securityweek.com/halopsa-zero-day-halo2shell-exploited-one-day-after-disclosure/) · [CISA Advisories](https://www.cisa.gov/news-events/alerts/2026/12/31/cisa-adds-one-known-exploited-vulnerability-catalog) · [The Hacker News](https://thehackernews.com/2027/01/cisa-orders-federal-agencies-to-patch.html)

### 🟠 Phoenix Contact hit by cyberattack, takes IT systems offline
`exploited`

German industrial automation giant Phoenix Contact took IT systems offline after a cyberattack involving data theft.

**Do:** Monitor network perimeters and incident response logs for Phoenix Contact related compromise indicators.

[SecurityWeek](https://www.securityweek.com/industrial-automation-giant-phoenix-contact-hit-by-cyberattack/)

### 🟠 Japan My Number Portal Breach Exposes 300,000 People
`exploited`

Japan's Digital Agency suspended online services following unauthorized access to government application systems exposing data of 300,000 individuals.

[BleepingComputer](https://www.bleepingcomputer.com/news/security/japan-suspends-some-online-services-after-my-number-portal-breach/)

### 🟠 Pulumi MCP Server Missing Auth RCE Flaw
`CVE-2026-82515 · CVSS 9.8`

Pulumi MCP Server versions prior to 0.3.0 contain a missing authentication vulnerability in HTTP transport, allowing unauthenticated attackers to achieve remote code execution.

**Do:** Upgrade Pulumi MCP Server to 0.3.0 or later.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-82515)

### 🟠 Upload-Server Missing Auth Command Execution Flaw
`CVE-2026-162000 · CVSS 9.8`

Upload-server-1 through 3.0.0 contains a missing authentication vulnerability in REST and WebSocket endpoints allowing unauthenticated command execution.

**Do:** Upgrade or restrict access to vulnerable upload-server instances.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-162000)

### 🟠 HentaiPark Auth Bypass Flaw
`CVE-2026-162003 · CVSS 9.3`

HentaiPark 0.14.5 before 0.17.3 contains an authentication bypass in the Web build API server via percent-encoded path characters, allowing export of backups with API keys.

**Do:** Upgrade HentaiPark to 0.17.3 or later.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-162003)

### 🟠 Netis WF2419E OS Command Injection Flaw
`CVE-2026-161499 · CVSS 9.9`

Netis WF2419E 2.2.40982 and 3.2.40537 contain an OS command injection vulnerability in Diagnostic Tools via the tools_ip_url argument.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-161499)

### 🟠 NocoBase AI Plugin Privilege Escalation Flaw
`CVE-2026-162051 · CVSS 9.8`

NocoBase @nocobase/plugin-ai 2.1.0 before 2.2.66 contains a missing authorization vulnerability allowing default members to escalate privileges to admin.

**Do:** Upgrade NocoBase @nocobase/plugin-ai to 2.2.66 or later.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-162051)

### 🟠 Jiuwenswarm JiuwenBox Sandbox Missing Auth Flaw
`CVE-2026-162065 · CVSS 9.8`

Jiuwenswarm through 0.2.11 contains a missing authentication vulnerability in the JiuwenBox sandbox server, allowing unauthenticated command execution.

**Do:** Set JIUWENBOX_API_TOKEN or upgrade to a patched version.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-162065)

### 🟠 UVdesk Core-Framework Path Traversal RCE Flaw
`CVE-2026-162078 · CVSS 9.8`

UVdesk core-framework through 1.1.7 contains a path traversal flaw in TicketService allowing unauthenticated attackers to write arbitrary PHP files via email attachments.

**Do:** Upgrade UVdesk core-framework beyond 1.1.7.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-162078)

### 🟠 QEMU VM Escape Flaw Requires VPS Power Cycles

A high-severity QEMU VM escape flaw requires netcup customers to perform a hard power cycle on virtual servers to apply host-level mitigations.

**Do:** Power cycle virtual servers to apply QEMU fixes.

[The Hacker News](https://thehackernews.com/2026/12/qemu-vm-escape-flaw-forces-vps-power.html)

### 🟠 Laravel Livewire Critical RCE Flaw Patched

Laravel Livewire released patches for GHSA-cj62-77f8-5j8p, a critical vulnerability involving unvalidated external input that can lead to remote code execution.

**Do:** Update Laravel Livewire to patched versions.

[The Hacker News](https://thehackernews.com/2026/12/laravel-livewire-patches-critical-flaw.html)

### 🟠 Linux Kernel BunkerBuster IPv6 Firewall Bypass Flaw
`CVE-2026-157642 · EPSS 0.00`

A Linux kernel flaw tracked as CVE-2026-157642 allows public IPv6 traffic to reach services blocked by firewall rules, such as SSH.

**Do:** Apply available Linux kernel patches for CVE-2026-157642.

[The Hacker News](https://thehackernews.com/2026/12/new-bunkerbuster-linux-kernel-flaw-lets.html) · [BleepingComputer](https://www.bleepingcomputer.com/news/security/new-bunkerbuster-linux-kernel-flaw-lets-attackers-bypass-firewalls/)

### 🟠 Wyoming Declares State of Emergency After Cyberattacks
`exploited`

The State of Wyoming declared a state of emergency following multiple cyberattacks impacting government systems.

[BleepingComputer](https://www.bleepingcomputer.com/news/security/wyoming-declares-state-of-emergency-after-flood-of-cyberattacks/) · [The Record](https://therecord.media/wyoming-state-government-cyberattacks) · [SecurityWeek](https://www.securityweek.com/wyoming-becomes-fourth-state-to-declare-cyber-emergency-in-december/)

### 🟠 Yale New Haven Health to Pay $7M for 2025 Breach
`exploited`

Yale New Haven Health agreed to pay $7 million following a 2025 breach affecting 5.83 million patients caused by disabled MFA on a VPN.

[The Record](https://therecord.media/yale-new-haven-health-to-pay-7-million-for-breach)

### 🟠 University of Arizona Delays Classes After Cyberattack
`exploited`

A cyberattack forced the University of Arizona to shut down campus systems and delay winter classes.

[The Record](https://therecord.media/arizona-cyberattack-university-ai)

### 🟠 HAMASTAR MeetingHub Hard-coded Cryptographic Key Flaw
`CVE-2026-161469 · CVSS 9.8`

MeetingHub by HAMASTAR Technology contains a hard-coded cryptographic key allowing unauthenticated attackers to retrieve sensitive user data including plain text passwords.

**Do:** Apply updates or restrict access to MeetingHub API endpoints.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-161469)

### 🟠 Multica Desktop Origin Validation Vulnerability
`CVE-2026-161556 · CVSS 9.4`

Multica Desktop through 0.19.0 contains an origin validation vulnerability allowing authenticated workspace guests to read local files and steal access tokens.

**Do:** Upgrade Multica Desktop beyond version 0.19.0.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-161556)

### 🟠 Magic Hyperlambda Whitelist Sandbox Authorization Flaw
`CVE-2026-161567 · CVSS 9.8`

Magic before 24.5.10 contains an incorrect authorization vulnerability allowing unauthenticated attackers to run server Hyperlambda files and exfiltrate the JWT secret.

**Do:** Upgrade Magic to version 24.5.10 or later.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-161567)

### 🟠 Manage My Damn Life Weak Password Recovery Flaw
`CVE-2026-161571 · CVSS 9.8`

Manage My Damn Life 0.10.5 before 0.11.1 contains a weak password recovery vulnerability allowing unauthenticated attackers to reset administrator passwords.

**Do:** Upgrade Manage My Damn Life to version 0.11.1 or later.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-161571)

### 🟠 Unmark Plain_Controller::getUserInfo() SQL Injection Flaw
`CVE-2026-161347 · CVSS 9.3`

Unmark before 2026.2 contains an SQL injection vulnerability in getUserInfo() via user_token, allowing unauthenticated data theft and account takeover.

**Do:** Upgrade Unmark to version 2026.2 or later.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-161347)

### 🟠 DRYTRIX TimeTracker SAML Login Auth Bypass Flaw
`CVE-2026-161356 · CVSS 9.8`

DRYTRIX TimeTracker 5.20.0 through 5.22.x contains an authentication bypass vulnerability in SAML login, allowing unauthenticated session creation.

**Do:** Upgrade DRYTRIX TimeTracker to version 5.23.0 or later.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-161356)

### 🟠 Anthropic Removes Hidden Claude Desktop Fingerprinting Module

Anthropic removed an intrusive device-fingerprinting module from Claude Desktop and is deleting collected data, after running it as part of a fraud prevention test.

[BleepingComputer](https://www.bleepingcomputer.com/news/security/anthropic-says-hidden-claude-code-data-collector-impacts-10-percent-of-users/) · [The Hacker News](https://thehackernews.com/2026/12/anthropic-removes-hidden-claude-desktop.html)

### 🟠 Lantern VPN breach exposes Android and Linux signing keys

Lantern left an Android app signing key exposed following a December breach, though no malicious updates have been confirmed.

**Do:** Revoke and rotate compromised app signing keys.

[The Hacker News](https://thehackernews.com/2026/12/lantern-vpn-breach-exposed-android-and.html)

## 2026-12-28

### 🔴 PaperCut NG/MF Zero-Days Exploited in AI-Assisted Attacks
`exploited`

PaperCut NG/MF zero-day vulnerabilities are being exploited in the wild, prompting recommendations to disconnect servers from the internet.

**Do:** Disconnect PaperCut NG/MF servers from the internet immediately pending patch availability.

[SecurityWeek](https://www.securityweek.com/papercut-ng-mf-zero-days-exploited-in-ai-assisted-attacks/) · [SecurityWeek](https://www.securityweek.com/papercut-rolls-out-patches-for-exploited-zero-days/) · [The Hacker News](https://thehackernews.com/2026/12/papercut-ships-urgent-patches-after.html) · [BleepingComputer](https://www.bleepingcomputer.com/news/security/papercut-patches-seven-flaws-exploited-in-zero-day-attacks/)

### 🔴 Adalflow PyPI Releases Backdoored With Credential Stealer
`exploited`

Threat actors pushed malicious versions 1.1.5 through 1.1.13 of the PyPI library adalflow to deploy a credential stealer targeting AI API keys and cloud credentials.

**Do:** Audit environments for adalflow versions 1.1.5 through 1.1.13 and rotate compromised API keys and credentials.

[The Hacker News](https://thehackernews.com/2026/12/nine-backdoored-adalflow-releases-on.html)

### 🔴 Springer Nature Hit by Cyberattack and Platform Outage
`exploited`

Academic publishing giant Springer Nature took digital platforms offline after detecting a cyberattack on Christmas Eve.

**Do:** Monitor Springer Nature platforms for service restoration and verify alternative research access.

[BleepingComputer](https://www.bleepingcomputer.com/news/security/academic-publishing-giant-springer-nature-hit-by-cyberattack/) · [The Record](https://therecord.media/cyberattack-disrupts-access-to-science-journals)

### 🟠 Blackboard Breach Triggers Global Learning Platform Outage
`exploited`

A security breach at Blackboard caused an outage affecting learning platforms across the Americas, Europe, Middle East, Africa, Asia Pacific, and US government cloud.

**Do:** Check Blackboard status dashboards and contact local administrative support for impacted learning management systems.

[SecurityWeek](https://www.securityweek.com/blackboard-breach-triggers-global-learning-platform-outage/) · [BleepingComputer](https://www.bleepingcomputer.com/news/security/blackboard-confirms-security-breach-behind-global-lms-outage/)

### 🟠 React2Shell Campaign Targets LiteLLM Infrastructure
`exploited`

Threat actors targeted AI infrastructure between October 10 and 16, 2026, stealing LiteLLM master keys and creating virtual keys with $1 million budgets.

**Do:** Audit LiteLLM instances for unauthorized virtual keys and rotate master API keys.

[The Hacker News](https://thehackernews.com/2026/12/react2shell-attacker-steals-litellm.html)

### 🟠 CryRaster npm Packages Distribute Windows RAT
`exploited`

A malware campaign dubbed CryRaster distributed a Windows RAT via three split npm packages containing hidden installers inside SVG logos.

**Do:** Check projects for malicious npm packages associated with the CryRaster campaign and scan endpoints for associated RAT artifacts.

[The Hacker News](https://thehackernews.com/2026/12/cryraster-hides-64-mb-windows-installer.html)

### 🟠 Little Backup Box exec_command OS Command Injection
`CVE-2026-160872 · CVSS 9.8`

Little Backup Box through 1.0.0 contains an OS command injection vulnerability in scripts/cmd.php allowing unauthenticated attackers to execute commands as root via PARAM2.

**Do:** Upgrade Little Backup Box or restrict access to scripts/cmd.php.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-160872)

### 🟠 PCLink /ui/pairing Missing Authentication Flaw
`CVE-2026-160873 · CVSS 9.8`

PCLink before 5.2.1 contains a missing authentication vulnerability in /ui/pairing routes allowing unauthenticated attackers to approve pairing requests and execute shell commands.

**Do:** Upgrade PCLink to 5.2.1 or later.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-160873)

### 🟠 Pangolin verifyResourceSession Auth Bypass Flaw
`CVE-2026-160887 · CVSS 9.6`

Pangolin 1.0.0-beta.9 before 1.26.0 contains an auth bypass vulnerability in verifyResourceSession() that caches sessions by token alone, allowing session reuse across organizations.

**Do:** Upgrade Pangolin to 1.26.0 or later.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-160887)

### 🟠 SOGo recordForEntryWithID SQL Injection Flaw
`CVE-2026-160954 · CVSS 9.8`

SOGo 2.0.0 before 5.12.13 contains an SQL injection vulnerability in GCSSessionsFolder.m allowing unauthenticated attackers to read or modify the database via crafted session cookies.

**Do:** Upgrade SOGo to 5.12.13 or later.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-160954) · [The Hacker News](https://thehackernews.com/2026/12/mailcow-warns-of-attacks-targeting-sogo.html)

### 🟠 CVE-2026-160651: sshpiper before 1.6.4 contains an authentication bypass vulnerability in the kubernetes and yaml plugin
`CVE-2026-160651 · CVSS 10.0`

sshpiper before 1.6.4 contains an authentication bypass vulnerability in the kubernetes and yaml plugins, whose TestPassword() functions return true without configured htpasswd or authorized_keys. Unauthenticated remote attackers connecting with a matching username can log in with any password and reach upstream hosts or pods using stored keys, secrets or pods/exec access.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-160651)

### 🟠 Cyberattack on Krakow Disrupts Municipal Services
`exploited`

A cyberattack on the city hall in Krakow, Poland, disrupted municipal electronic services including parking payments and official document requests.

**Do:** Use alternative in-person channels for Krakow municipal services while systems are restored.

[The Record](https://therecord.media/krakow-poland-cyberattack-outages)

### 🟠 TranslateBooksWithLLMs Path Traversal Flaw
`CVE-2026-160960 · CVSS 9.1`

TranslateBooksWithLLMs before 1.8.2 contains a path traversal vulnerability in CheckpointManager.delete_checkpoint() allowing remote deletion of directories via translation_id.

**Do:** Upgrade TranslateBooksWithLLMs to 1.8.2 or later.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-160960)

### 🟠 CVE-2026-160639: Radar 1.4.4 before 1.21.5 contains a remote code execution vulnerability that allows users who can edit
`CVE-2026-160639 · CVSS 9.4`

Radar 1.4.4 before 1.21.5 contains a remote code execution vulnerability that allows users who can edit Secrets to run commands via untrusted kubeconfig exec plugins in handleCAPIClusterConnect(). Attackers can plant a malicious -kubeconfig Cluster API Secret whose exec plugin runs on the operator's workstation upon Connect, exposing kubeconfig and cloud credentials.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-160639)

### 🟠 Canadian Telecom Giant Rogers Discloses Second Data Breach of 2026

Hackers gained access to an internal Rogers system that stores data on some internet and TV customers in three Canadian provinces. The post Canadian Telecom Giant Rogers Discloses Second Data Breach of 2026 appeared first on SecurityWeek .

[SecurityWeek](https://www.securityweek.com/canadian-telecom-giant-rogers-discloses-second-data-breach-of-2026/)

### 🟠 Intruder Breached Mistral AI's Vibe Sandboxes, Exposure of Customer Code and Secrets Unresolved

An unidentified intruder accessed a limited number of Vibe sandboxes in early November, the French company Mistral AI told affected customers in an email last week. The sandboxes are temporary cloud workspaces where its Vibe assistant runs coding and office tasks.

[The Hacker News](https://thehackernews.com/2026/12/intruder-breached-mistral-ais-vibe.html) · [SecurityWeek](https://www.securityweek.com/mistral-ai-discloses-security-breach-affecting-vibe-users/) · [BleepingComputer](https://www.bleepingcomputer.com/news/security/mistral-ai-urges-vibe-sandbox-users-to-rotate-creds-after-breach/)

### 🟠 Critical Apache ActiveMQ Flaw Allows Unauthenticated RCE on Brokers with WebSockets Enabled

A critical flaw in the Apache ActiveMQ Classic message broker can allow an attacker to run code without logging in on any installation that keeps a WebSocket connector enabled and reachable. The fixed releases, 5.19.13 and 6.4.1, were already out when Apache disclosed the flaw over the weekend, alongside 11 advisories for Apache Airflow provider packages.

[The Hacker News](https://thehackernews.com/2026/12/critical-apache-activemq-flaw-allows.html)

## 2026-12-27

### 🟠 Easypanel OS Command Injection Vulnerability
`CVE-2026-160309 · CVSS 9.9`

An OS command injection vulnerability in Easypanel up to 2.32.0 via the /ws/serviceLogs WebSocket endpoint allows remote code execution. A public exploit is available.

**Do:** Upgrade Easypanel to version 2.32.2 or later.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-160309)

### 🟠 Tektronix Series DPO OS Command Injection Vulnerability
`CVE-2026-160317 · CVSS 10.0`

An OS command injection vulnerability in Tektronix Series DPO up to versions 2.24.4, 2.26.13, and 2.28.19 in the SetSFPAdapterInfo daemon allows remote code execution.

**Do:** Upgrade Tektronix Series DPO to version 2.30.14 or later.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-160317)

### 🟠 Easypanel tRPC OS Command Injection Vulnerability
`CVE-2026-160325 · CVSS 9.9`

An OS command injection vulnerability in Easypanel up to 2.32.0 affects WordPress-related tRPC procedures, allowing remote attackers to execute arbitrary commands. A public exploit is available.

**Do:** Upgrade Easypanel to version 2.32.2 or later.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-160325)

### 🟠 Easypanel Container Shell Missing Authorization Vulnerability
`CVE-2026-160307 · CVSS 9.9`

A missing authorization vulnerability in Easypanel up to 2.30.0 allows remote attackers to access the containerShell via /ws/containerShell. A public exploit is available.

**Do:** Upgrade Easypanel beyond version 2.30.0 or restrict network access.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-160307)

### 🟠 Easypanel tRPC Endpoint Missing Authorization Vulnerability
`CVE-2026-160308 · CVSS 9.9`

A missing authorization flaw in Easypanel up to 2.32.0 affects the projects.getDockerContainers tRPC endpoint, allowing remote manipulation. A public exploit is available.

**Do:** Upgrade Easypanel to version 2.32.2 or later.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-160308)

### 🟠 Easypanel Source Code Upload Path Traversal Vulnerability
`CVE-2026-160310 · CVSS 9.9`

A path traversal vulnerability in Easypanel up to 2.32.0 via /api/upload-code allows remote attackers to manipulate files. A public exploit is available.

**Do:** Upgrade Easypanel to version 2.32.2 or later.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-160310)

### 🟠 HestiaCP OS Command Injection Vulnerability
`CVE-2026-160185 · CVSS 9.9`

HestiaCP up to 1.10.5 contains an OS command injection vulnerability in v-change-web-domain-ftp-path via the ftp_path argument. Public exploits are available.

**Do:** Upgrade HestiaCP to version 1.10.6 or later.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-160185)

### 🟠 D-Link DCS-6501LH Command Injection Vulnerability
`CVE-2026-160176 · CVSS 10.0`

An OS command injection vulnerability exists in D-Link DCS-6501LH version 3.03.02 within the mydlink_set_hostname function. The exploit has been made public.

**Do:** Isolate vulnerable D-Link DCS-6501LH devices and apply vendor updates if available.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-160176)

### 🟠 Vodafone UK Data Breach Exposes Customer Financial Data
`exploited`

Vodafone confirmed a data breach affecting fewer than 25,000 UK customers, exposing personal information, bank details, and partial payment card info.

[BleepingComputer](https://www.bleepingcomputer.com/news/security/vodafone-data-breach-exposes-banking-details-of-some-uk-customers/) · [SecurityWeek](https://www.securityweek.com/uk-telecommunications-company-vodafone-says-digital-business-hit-by-a-cyberattack/)

### 🟠 Rogers Communications Warns of Customer Data Breach
`exploited`

Rogers Communications warned internet and TV customers of a data breach after unauthorized access to an internal system containing customer data.

[BleepingComputer](https://www.bleepingcomputer.com/news/security/rogers-warns-of-data-breach-impacting-internet-and-tv-customers/)

## 2026-12-26

### 🔴 authentik Proxy Outpost Authentication Bypass Vulnerability
`CVE-2026-160086 · CVSS 9.3`

authentik before 2026.5.9 and versions 2026.8.0 through 2026.8.6 contain an authentication bypass flaw in the proxy outpost's nginx forward-auth handler. Unauthenticated attackers can use traversal sequences to bypass session checks and gain read and write access to protected upstream resources.

**Do:** Upgrade authentik to 2026.5.9 or 2026.8.7+.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-160086)

### 🟠 Volumio OS Command Injection Vulnerability
`CVE-2026-160415 · CVSS 9.8`

Volumio before 4.264 contains an OS command injection vulnerability via the Socket.IO callMethod event handler, allowing unauthenticated attackers to execute arbitrary commands.

**Do:** Upgrade Volumio to 4.264 or later.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-160415)

### 🟠 OCO-Server Incorrect Authorization Vulnerability
`CVE-2026-160090 · CVSS 9.4`

OCO-Server before 1.3.0 contains an incorrect authorization vulnerability in deployment rule creation and editing functions. Authenticated users with group write permissions can create deployment rules to install packages and execute commands as root or SYSTEM on unauthorized managed computers.

**Do:** Upgrade OCO-Server to 1.3.0 or later.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-160090)

### 🟠 OpenSign Missing Authorization Vulnerability
`CVE-2026-160093, CVE-2026-160414 · CVSS 9.3`

OpenSign before 3.3.1 contains a missing authorization vulnerability allowing unauthenticated attackers to forge email login codes for any account via the Parse REST API. Attackers can obtain session tokens and compromise victim accounts.

**Do:** Upgrade OpenSign to 3.3.1 or later.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-160093) · [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-160414)

### 🟠 @smenikdov/libreoffice-convert OS Command Injection Vulnerability
`CVE-2026-160131 · CVSS 9.8`

@smenikdov/libreoffice-convert before 1.0.6 contains an OS command injection vulnerability in convertWordFiles(). Attackers influencing outputDir or extOutput arguments can inject shell metacharacters to execute arbitrary commands as the Node.js process.

**Do:** Upgrade @smenikdov/libreoffice-convert to 1.0.6 or later.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-160131)

### 🟠 Orlando Health Confirms Disruption from ARTEX Cyberattack
`exploited`

Florida healthcare system Orlando Health confirmed that recent IT disruptions and offline systems were caused by an ARTEX cyberattack.

**Do:** Monitor systems for unauthorized activity and follow incident response procedures.

[BleepingComputer](https://www.bleepingcomputer.com/news/security/orlando-health-confirms-ai-powered-artex-cyberattack/)

### 🟠 Supré and Nexi Data Breaches Expose Payment Card Data
`exploited`

Australian fashion retailer Supré and Italian payments group Nexi disclosed data breaches involving card-skimming and unauthorized access that exposed credit card data for tens of thousands of customers.

**Do:** Review payment gateway scripts and monitor for unauthorized data exfiltration.

[The Hacker News](https://thehackernews.com/2026/12/webrtc-skimmer-may-have-stolen-32000.html) · [The Hacker News](https://thehackernews.com/2026/12/nexi-breach-exposes-card-data-from.html)

## 2026-12-25

### 🟠 Adminer Pre-Auth RCE Vulnerability in PostgreSQL Login

Adminer version 6.3.4 fixes a critical pre-authentication RCE flaw (CVSS 9.8) allowing unauthenticated users to execute code via the PostgreSQL login page. The official Docker image is currently shipping the vulnerable version.

**Do:** Upgrade Adminer to 6.3.4+ and update official Docker images.

[The Hacker News](https://thehackernews.com/2026/12/adminer-fixes-critical-pre-auth-rce.html)

### 🟠 Coinbase Deposit Processing Bug Exploited to Steal Corporate Funds
`exploited`

Attackers exploited a deposit processing bug in Coinbase to steal a small amount of corporate funds. The bug has been patched, and customer funds were not affected.

[The Hacker News](https://thehackernews.com/2026/12/hackers-exploit-coinbase-deposit.html) · [BleepingComputer](https://www.bleepingcomputer.com/news/security/coinbase-confirms-christmas-day-exploit-after-80-million-in-crypto-withdrawals/) · [The Record](https://therecord.media/coinbase-crypto-theft-cyberattack)

