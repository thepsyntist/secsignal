# Security signal: last 7 days

🔴 act now · 🟠 worth knowing

## 2026-12-01

### 🔴 CISA Adds TYPO3 CMS and Rejetto HFS Flaws to KEV
`CVE-2026-125160, CVE-2026-61500 · EPSS 0.02 · CISA KEV`

CISA added TYPO3 CMS CVE-2026-125160 (info disclosure) and Rejetto HTTP File Server CVE-2026-61500 (PRNG weakness leading to RCE) to its KEV catalog based on active exploitation.

**Do:** Apply vendor mitigations for CVE-2026-125160 and CVE-2026-61500 per CISA BOD 26-04.

[CISA Advisories](https://www.cisa.gov/news-events/alerts/2026/11/30/cisa-adds-two-known-exploited-vulnerabilities-catalog) · [CISA KEV](https://nvd.nist.gov/vuln/detail/CVE-2026-125160) · [CISA KEV](https://nvd.nist.gov/vuln/detail/CVE-2026-61500)

### 🔴 Kedacom Phoenix Streaming Media Server Unrestricted File Upload RCE
`CVE-2023-54425 · CVSS 9.8 · exploited`

Kedacom Phoenix surveillance platform streaming media server through 1R2SP8Fix5L contains an unrestricted file upload vulnerability in the upload_fcgi endpoint exploited in the wild.

**Do:** Apply vendor patches or restrict access to the upload endpoint.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2023-54425)

### 🟠 Active Exploitation of WordPress WP Rocket RCE Flaw CVE-2026-125812
`CVE-2026-125812 · EPSS 0.01 · exploited`

Threat actors are actively exploiting a critical remote code execution vulnerability, CVE-2026-125812, in the WP Rocket caching plugin for WordPress.

**Do:** Update WP Rocket immediately to the latest patched version.

[BleepingComputer](https://www.bleepingcomputer.com/news/security/hackers-exploit-critical-wordpress-wp-rocket-flaw-to-breach-sites/)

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

[BleepingComputer](https://www.bleepingcomputer.com/news/security/ai-powered-react2keys-campaign-steals-secrets-from-400-organizations/)

### 🟠 Ghana Central Bank Warns of Cyberattacks Impacting Financial System
`exploited`

Ghana's central bank issued warnings regarding multiple cybersecurity incidents impacting dozens of banks and causing banking disruptions.

[The Record](https://therecord.media/ghana-cyberattack-financial-system)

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

### 🟠 Turnitin and BilimClass Platforms Confirm Cyberattacks and Data Exposure
`exploited`

Education technology company Turnitin confirmed unauthorized access to systems between October 1 and November 23 exposing student data, alongside a breach at Kazakh software BilimClass.

[The Record](https://therecord.media/kazakhstan-bilimclass-second-breach) · [BleepingComputer](https://www.bleepingcomputer.com/news/security/turnitin-confirms-student-data-exposed-in-education-platform-breach/)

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

[BleepingComputer](https://www.bleepingcomputer.com/news/security/easydns-data-breach-exposes-customer-personal-info-aws-keys/) · [The Hacker News](https://thehackernews.com/2026/11/easydns-breach-exposes-customer-aws.html)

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

### 🔴 HPE Juniper Session Smart Conductor/Router RCE CVE-2026-103406
`CVE-2026-103406 · EPSS 0.01 · CISA KEV`

HPE Juniper Session Smart Conductor and Session Smart Router contain an OS command injection vulnerability allowing unauthenticated remote command execution as root via a crafted salt minion ID.

**Do:** Apply mitigations or updates per vendor instructions in accordance with CISA BOD 26-04.

[CISA KEV](https://nvd.nist.gov/vuln/detail/CVE-2026-103406) · [SecurityWeek](https://www.securityweek.com/critical-juniper-session-smart-conductor-flaw-exploited-in-attacks/)

### 🔴 Mitel MiCollab AWV Auth Bypass CVE-2026-133324
`CVE-2026-133324 · EPSS 0.00 · CISA KEV`

Mitel MiCollab Audio, Web and Video Conferencing component fails securely, allowing unauthenticated attackers to bypass authentication and perform unauthorized actions.

**Do:** Apply vendor mitigations per CISA KEV instructions.

[CISA KEV](https://nvd.nist.gov/vuln/detail/CVE-2026-133324) · [SecurityWeek](https://www.securityweek.com/mitel-micollab-zero-days-exploited-in-suspected-ai-assisted-attacks/)

### 🔴 Mitel MiCollab AWV Unrestricted File Upload CVE-2026-133275
`CVE-2026-133275 · EPSS 0.00 · CISA KEV`

Mitel MiCollab Audio, Web and Video Conferencing component suffers from insufficient file type validation, enabling arbitrary file uploads by unauthenticated attackers.

**Do:** Apply vendor mitigations per CISA KEV instructions.

[CISA KEV](https://nvd.nist.gov/vuln/detail/CVE-2026-133275) · [The Hacker News](https://thehackernews.com/2026/11/hackers-exploit-10-vulnerabilities.html)

### 🔴 Mitel MiCollab AWV Weak Authentication CVE-2026-133311
`CVE-2026-133311 · EPSS 0.00 · CISA KEV`

Mitel MiCollab Audio, Web and Video Conferencing component contains a weak authentication flaw allowing unauthenticated access to sensitive information via specific identifiers.

**Do:** Apply vendor mitigations per CISA KEV instructions.

[CISA KEV](https://nvd.nist.gov/vuln/detail/CVE-2026-133311)

### 🔴 Mitel MiCollab AWV XML Injection CVE-2026-133303
`CVE-2026-133303 · EPSS 0.01 · CISA KEV`

Mitel MiCollab Audio, Web and Video Conferencing component contains an XML injection vulnerability allowing unauthenticated command execution using pre-staged content.

**Do:** Apply vendor mitigations per CISA KEV instructions.

[CISA KEV](https://nvd.nist.gov/vuln/detail/CVE-2026-133303)

### 🔴 Mitel MiCollab AWV OS Command Injection CVE-2026-133323
`CVE-2026-133323 · EPSS 0.03 · CISA KEV`

Mitel MiCollab Audio, Web and Video Conferencing component contains an OS command injection vulnerability allowing unauthenticated attackers to execute arbitrary system commands.

**Do:** Apply vendor mitigations per CISA KEV instructions.

[CISA KEV](https://nvd.nist.gov/vuln/detail/CVE-2026-133323)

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

### 🔴 1Password Discloses Customer Data Breach via GitHub Account Compromise
`exploited`

1Password suffered a data breach after an employee's corporate GitHub account was compromised and used to deploy malicious code to backend services, stealing customer data.

**Do:** Review internal GitHub access controls, tokens, and monitor for unauthorized backend modifications.

[BleepingComputer](https://www.bleepingcomputer.com/news/security/1password-customer-data-stolen-after-employee-github-account-breach/)

### 🔴 D-Link R32 TZLocation OS Command Injection CVE-2026-136821
`CVE-2026-136821 · CVSS 9.9 · exploited`

D-Link R32 1.10B02 contains an OS command injection vulnerability in the SetTimeSettings function of the DHMAPI Action Handler via the TZLocation argument with public exploits available.

**Do:** Discontinue use or apply vendor patches if available.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-136821)

### 🔴 D-Link R32 SetDeviceSettings OS Command Injection CVE-2026-136822
`CVE-2026-136822 · CVSS 9.9 · exploited`

D-Link R32 1.10B02 contains an OS command injection vulnerability in SetDeviceSettings via the TZLocation argument with public exploits available.

**Do:** Discontinue use or apply vendor patches if available.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-136822)

### 🔴 D-Link R32 httpd fpath OS Command Injection CVE-2026-136823
`CVE-2026-136823 · CVSS 10.0 · exploited`

D-Link R32 1.10B02 contains an OS command injection vulnerability in /usr/bin/httpd via the fpath argument with public exploits available.

**Do:** Discontinue use or apply vendor patches if available.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-136823)

### 🔴 Danfoss AK-SM 800A Series Auth Bypass CVE-2025-41450
`CVE-2025-41450 · EPSS 0.01 · CISA KEV`

Danfoss AK-SM 800A Series controllers contain an improper authentication vulnerability allowing attackers to generate web reports exposing sensitive internal data.

**Do:** Apply vendor mitigations and follow CISA KEV guidance.

[CISA KEV](https://nvd.nist.gov/vuln/detail/CVE-2025-41450)

### 🔴 Danfoss AK-SM 800A Series Path Traversal CVE-2023-25914
`CVE-2023-25914 · EPSS 0.01 · CISA KEV`

Danfoss AK-SM 800A Series contains a path traversal vulnerability in the XML interface allowing attackers to read server system files.

**Do:** Apply vendor mitigations and follow CISA KEV guidance.

[CISA KEV](https://nvd.nist.gov/vuln/detail/CVE-2023-25914)

### 🔴 Danfoss AK-SM 800A Series Input Validation Flaw CVE-2023-25915
`CVE-2023-25915 · EPSS 0.01 · CISA KEV`

Danfoss AK-SM 800A Series contains an input validation vulnerability allowing remote attackers to run arbitrary commands.

**Do:** Apply vendor mitigations and follow CISA KEV guidance.

[CISA KEV](https://nvd.nist.gov/vuln/detail/CVE-2023-25915)

### 🟠 France blames Iranian cyber unit for sabotaging supermarket freezers
`exploited`

France attributes cyber sabotage of hundreds of supermarket freezers to an Iranian cyber unit, disrupting operations.

**Do:** Review industrial control system and refrigeration network segmentation and monitoring.

[Ars Technica](https://arstechnica.com/security/2026/11/a-familiar-iranian-hacking-group-has-found-a-new-way-to-cause-chaos/)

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

### 🟠 openIMIS Report Module Unauthenticated RCE CVE-2026-82489
`CVE-2026-82489 · CVSS 9.8`

openIMIS before 2026-10 contains an unauthenticated RCE and file read vulnerability in the report module via preview printIf expressions and key parameters, leading to root command execution.

**Do:** Upgrade openIMIS to 2026-10 or later.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-82489)

### 🟠 1Password Hacked, Customer Data and Source Code Stolen in GitHub Account Breach

Popular password management software 1Password on Wednesday disclosed a security incident involving its backend systems that led to the unauthorized access of some customer information, but emphasized that customer password vaults and other secrets were not accessed. "While we took immediate steps to contain the incident, the attacker gained access to some of our backend systems and accessed a

[The Hacker News](https://thehackernews.com/2026/11/1password-hacked-customer-data-and.html) · [SecurityWeek](https://www.securityweek.com/1password-breach-exposes-customer-data-internal-source-code/)

### 🟠 Frappe Framework Missing Document Authorization CVE-2026-137550
`CVE-2026-137550 · CVSS 9.8`

Frappe Framework before 15.122.0 and 16.50.0 lacks proper authorization checks in Document.update(), allowing unauthorized document modification or submission.

**Do:** Upgrade Frappe Framework to 15.122.0 or 16.50.0 respectively.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-137550)

### 🟠 build-git-clone OS Command Injection CVE-2026-137090
`CVE-2026-137090 · CVSS 9.8`

build-git-clone before 1.0.4 contains an OS command injection vulnerability in the clone() function via crafted repository URLs containing shell metacharacters.

**Do:** Upgrade build-git-clone to version 1.0.4 or higher.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-137090)

### 🟠 TastyIgniter Media Manager Unrestricted File Upload RCE CVE-2026-69179
`CVE-2026-69179 · CVSS 9.1`

TastyIgniter Media Manager accepts .htaccess uploads, allowing authenticated admin users to achieve remote code execution.

**Do:** Restrict file upload types in Media Manager and upgrade when patches are available.

[GitHub Advisory](https://github.com/advisories/GHSA-7wwv-x6mc-pxqx)

### 🟠 TastyIgniter Mail Template Editor SSTI RCE CVE-2026-69178
`CVE-2026-69178 · CVSS 9.1`

TastyIgniter mail template editor suffers from server-side template injection allowing authenticated admins with proper permissions to achieve arbitrary PHP execution.

**Do:** Audit admin mail template permissions and restrict access.

[GitHub Advisory](https://github.com/advisories/GHSA-743w-g9pf-8p94)

### 🟠 CISA Warns of Critical Flaws in Danfoss Refrigeration Controllers

CISA issued a warning regarding critical unpatched vulnerabilities in Danfoss AK-SM 8xxA Series commercial refrigeration controllers.

**Do:** Review CISA advisories and isolate affected controllers from the internet.

[BleepingComputer](https://www.bleepingcomputer.com/news/security/cisa-warns-of-critical-unpatched-flaw-in-danfoss-refrigeration-controllers/)

### 🟠 FIFA Discloses Cyberattack Accessing Personal and Business Data
`exploited`

FIFA announced it is investigating a recent cyberattack that provided hackers access to a limited set of personal and business information.

**Do:** Monitor internal alerts and investigate any unusual activity related to FIFA networks.

[The Record](https://therecord.media/fifa-data-breach-limited) · [SecurityWeek](https://www.securityweek.com/fifa-says-it-has-been-victim-of-a-cyberattack-accessing-personal-and-business-information/)

### 🟠 @waline/client Stored XSS Privilege Escalation CVE-2026-64670
`CVE-2026-64670 · CVSS 9.3 · EPSS 0.00`

@waline/client renders un-sanitized comment edits via v-html, allowing unauthenticated commenters to achieve stored XSS against moderators who click Edit.

**Do:** Upgrade @waline/client to a patched version.

[GitHub Advisory](https://github.com/advisories/GHSA-crj3-q72p-ggqm)

## 2026-11-25

### 🔴 Palo Alto Networks patches Fragnesia flaw used to root firewalls
`exploited`

A China-linked hacking group chained PHP2Shell with the Fragnesia vulnerability in AI-assisted attacks targeting firewall servers.

**Do:** Apply the latest patches from Palo Alto Networks immediately.

[SecurityWeek](https://www.securityweek.com/palo-alto-networks-patches-fragnesia-flaw-used-to-root-firewalls/) · [BleepingComputer](https://www.bleepingcomputer.com/news/security/palo-alto-networks-warns-of-fragnesia-flaw-exploited-in-pan-os-attacks/)

### 🔴 US Treasury FinCEN takes systems offline after cyber incident
`exploited`

The U.S. Treasury Department's Financial Crimes Enforcement Network experienced unauthorized access to a subset of systems and took them offline.

**Do:** Review reporting deadlines and follow FinCEN guidance for BSA filings.

[The Record](https://therecord.media/treasury-fincen-takes-systems-offline-after-cyber-incident) · [The Hacker News](https://thehackernews.com/2026/11/us-treasurys-fincen-takes-some-systems.html) · [SecurityWeek](https://www.securityweek.com/us-treasurys-fincen-disconnects-systems-following-cyber-incident/)

### 🔴 CISA adds Drupal flaw found by Anthropic scanner to KEV
`exploited`

A Drupal vulnerability discovered by an AI scanner is actively exploited in attacks, leading to a CISA emergency directive.

**Do:** Patch Drupal installations per CISA KEV timeline.

[SecurityWeek](https://www.securityweek.com/drupal-flaw-found-by-anthropic-scanner-exploited-in-attacks/)

### 🔴 Now exploited: GeoServer RCE flaws CVE-2026-120705 and CVE-2026-129243 exploited
`CVE-2026-120705, CVE-2026-129243, CVE-2026-136716 · CISA KEV`

Threat actors are actively exploiting arbitrary file read and RCE vulnerabilities in GeoServer (CVE-2026-120705 and CVE-2026-129243).

**Do:** Upgrade GeoServer to patched versions immediately.

[The Hacker News](https://thehackernews.com/2026/11/hackers-exploit-two-geoserver-flaws-as.html) · [SecurityWeek](https://www.securityweek.com/two-newly-disclosed-geoserver-vulnerabilities-under-attack/) · [CISA Advisories](https://www.cisa.gov/news-events/alerts/2026/11/27/cisa-adds-three-known-exploited-vulnerabilities-catalog) · [CISA KEV](https://nvd.nist.gov/vuln/detail/CVE-2026-120705) · [CISA KEV](https://nvd.nist.gov/vuln/detail/CVE-2026-129243) · [CISA KEV](https://nvd.nist.gov/vuln/detail/CVE-2026-136716)

### 🔴 npm:ruflo MCP bridge unauthenticated RCE vulnerability
`CVE-2026-59726 · CVSS 10.0 · EPSS 0.06`

The ruflo MCP bridge shipping in ruflo/docker-compose.yml exposes an unauthenticated POST /mcp endpoint, allowing remote attackers to achieve remote code execution and steal provider API keys.

**Do:** Update ruflo and ensure Docker Compose configurations do not bind management ports to all network interfaces.

[GitHub Advisory](https://github.com/advisories/GHSA-c4hm-4h84-2cf3)

### 🟠 Ransomware attack disrupts Guadeloupe hospital operations
`exploited`

A suspected ransomware attack impaired the University Hospital of Guadeloupe, forcing the postponement of surgeries and suspension of cancer treatments.

**Do:** Ensure robust backup and incident response protocols are active.

[The Record](https://therecord.media/guadeloupe-ransomware-hospital-cyber)

### 🟠 Check Point and Hex.pm servers targeted in AI-driven attacks
`exploited`

Attackers compromised Check Point management servers and Hex.pm package registry servers using automated tooling and unauthenticated flaws.

**Do:** Audit Check Point management servers and update dependencies securely.

[The Hacker News](https://thehackernews.com/2026/11/hackers-compromise-24-check-point.html) · [The Hacker News](https://thehackernews.com/2026/11/hackers-exploited-cvss-100-hexpm-rce.html) · [SecurityWeek](https://www.securityweek.com/hex-package-manager-warns-of-potential-data-breach/)

### 🟠 WordPress blocks six backdoored WP Connect plugins
`exploited`

WordPress proactively removed six plugins developed by WP Connect after their developer accounts were compromised to inject RCE backdoors.

**Do:** Verify plugin integrity and remove any unauthorized or compromised versions.

[The Hacker News](https://thehackernews.com/2026/11/wordpress-blocks-six-backdoored-wp.html)

### 🟠 Rackspace Shuts Down Spot Cloud After Security Breach
`exploited`

Rackspace is shutting down its Spot cloud platform after a security breach exposed customer Kubernetes clusters and secrets.

**Do:** Migrate services and download data from Rackspace Spot before December 8.

[BleepingComputer](https://www.bleepingcomputer.com/news/security/rackspace-shuts-down-spot-cloud-platform-after-security-breach/)

### 🟠 Unclassified CIA System Breached in Cyberattack
`exploited`

An unclassified CIA system was compromised in a cyberattack, though specific details on the compromised data or attribution remain unclear.

[SecurityWeek](https://www.securityweek.com/an-unclassified-cia-system-was-breached-in-a-cyberattack-ap-source-says/) · [BleepingComputer](https://www.bleepingcomputer.com/news/security/hackers-reportedly-breached-cia-intelligence-analysis-system/)

### 🟠 Com-affiliated threat actors execute vishing campaign for cloud access
`exploited`

Threat actors have used vishing attacks to hijack cloud accounts across financial, healthcare, and legal sectors for extortion.

**Do:** Enforce phishing-resistant MFA across all cloud accounts.

[The Hacker News](https://thehackernews.com/2026/11/com-affiliated-hackers-hijack-cloud.html)

### 🟠 Colorado myColorado App Cyberattack Impacts 150,000
`exploited`

A cyberattack on the myColorado digital identification app resulted in data theft affecting 150,000 users.

**Do:** Monitor accounts and follow guidance from Colorado state agencies.

[The Record](https://therecord.media/mycolorado-app-down-data-breach)

### 🟠 Turnitin Discloses Unauthorized Activity on Systems
`exploited`

Turnitin detected unauthorized activity involving certain customer-facing systems.

[BleepingComputer](https://www.bleepingcomputer.com/news/security/turnitin-discloses-cyberattack-affecting-customer-facing-systems/) · [SecurityWeek](https://www.securityweek.com/plagiarism-checker-turnitin-investigating-cyberattack/)

### 🟠 BusyBox tftpd path traversal vulnerability
`CVE-2026-136411 · CVSS 9.8`

BusyBox through 1.38.0 contains an absolute path traversal vulnerability in tftpd allowing unauthenticated remote attackers to read or overwrite sensitive files.

**Do:** Update BusyBox to a patched version when available.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-136411)

## 2026-11-24

### 🔴 Microsoft SharePoint Path Traversal RCE Vulnerability CVE-2026-70193
`CVE-2026-70193 · CVSS 9.9`

A path traversal vulnerability in Microsoft Office SharePoint allows an authorized attacker to execute code over a network. It carries a CVSS score of 9.9.

**Do:** Apply the latest security updates for Microsoft SharePoint.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-70193)

### 🔴 Azure Event Grid Improper Authentication Flaw CVE-2026-62841
`CVE-2026-62841 · CVSS 10.0`

Improper authentication in Azure Event Grid allows an unauthorized attacker to elevate privileges over a network with a CVSS score of 10.0.

**Do:** Apply the latest security updates for Azure Event Grid.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-62841)

### 🔴 VMware vCenter Hit by Another Critical 9.8-Rated Auth Bypass Flaw After Zero-Day Exploitation
`CVE-2026-123903 · exploited`

Broadcom has shipped patches to address 23 vulnerabilities impacting VMware ESX, vCenter, Workstation, Fusion, and Avi Load Balancer, including one critical bug that could be abused to bypass authentication. The critical vulnerability, tracked as CVE-2026-123903, is rated 9.8 out of 10.0 on the CVSS scoring system.

[The Hacker News](https://thehackernews.com/2026/11/vmware-vcenter-hit-by-another-critical.html) · [SecurityWeek](https://www.securityweek.com/vmware-updates-patch-critical-esx-vcenter-vulnerabilities/)

### 🟠 Korea Electric Power Corporation Breached, Impacting 1.5 Million
`exploited`

A threat actor breached the internal network of Korea Electric Power Corporation (KEPCO) and accessed two systems containing customer, employee, and contractor data, impacting 1.5 million.

**Do:** Monitor internal networks and review access controls for critical infrastructure systems.

[BleepingComputer](https://www.bleepingcomputer.com/news/security/south-koreas-power-giant-kepco-confirms-data-breach-impacting-15-million/)

### 🟠 Profile Data Roaming Service SSRF Privilege Escalation CVE-2026-109480
`CVE-2026-109480 · CVSS 9.6`

A server-side request forgery vulnerability in Profile Data Roaming Service (PDRS) allows an authorized attacker to elevate privileges over a network.

**Do:** Apply available security patches for PDRS.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-109480)

### 🟠 Azure Machine Learning SSRF Privilege Escalation CVE-2026-118285
`CVE-2026-118285 · CVSS 9.6`

A server-side request forgery vulnerability in Azure Machine Learning allows an authorized attacker to elevate privileges over a network.

**Do:** Apply the latest Azure Machine Learning updates.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-118285)

### 🟠 Azure Site Recovery Improper Access Control CVE-2026-118286
`CVE-2026-118286 · CVSS 9.1`

Improper access control in Azure Site Recovery allows an unauthorized attacker to elevate privileges over a network.

**Do:** Apply the latest updates for Azure Site Recovery.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-118286)

### 🟠 M365 Copilot Improper Authorization Flaw CVE-2026-50691
`CVE-2026-50691 · CVSS 9.9`

Improper authorization in M365 Copilot allows an authorized attacker to elevate privileges over a network.

**Do:** Apply the latest security updates for M365 Copilot.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-50691)

### 🟠 CVE-2026-123167: SolarWinds Serv-U is affected by a privilege escalation vulnerability that, when exploited, can allow a
`CVE-2026-123167 · CVSS 9.1 · exploited`

SolarWinds Serv-U is affected by a privilege escalation vulnerability that, when exploited, can allow a domain administrator to access files that otherwise would require elevated privileges. The risk is lower for Windows installations.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-123167)

### 🟠 CVE-2026-123168: SolarWinds Serv-U is affected by an insufficient validation vulnerability that, when exploited, could l
`CVE-2026-123168 · CVSS 9.1 · exploited`

SolarWinds Serv-U is affected by an insufficient validation vulnerability that, when exploited, could lead to privilege escalation into the root user in Linux installations. The risk is lower for Windows installations.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-123168)

### 🟠 CVE-2026-123172: Solarwinds Serv-U is affected by a privilege escalation vulnerability that, when exploited, could lead 
`CVE-2026-123172 · CVSS 9.1 · exploited`

Solarwinds Serv-U is affected by a privilege escalation vulnerability that, when exploited, could lead to the escalation of privileges to root for Linux installations. The risk is lower for Windows installations.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-123172)

### 🟠 McDonald’s Japan discloses breach exposing customer purchase and location data

McDonald’s Japan disclosed a cybersecurity breach that exposed customers’ purchase histories and mobile device location data.

[The Record](https://therecord.media/japan-mcdonalds-cyberattack-breach) · [BleepingComputer](https://www.bleepingcomputer.com/news/security/radware-discloses-breach-exposing-customer-cloud-access-keys/)

### 🟠 European Commission Uncovers Data Breach in Cyberattack Investigation

Names and email addresses of EU Academy users were exposed in the AI-assisted cyberattack the European Commission detected in October. The post European Commission Uncovers Data Breach in Cyberattack Investigation appeared first on SecurityWeek .

[SecurityWeek](https://www.securityweek.com/european-commission-uncovers-data-breach-in-cyberattack-investigation/) · [BleepingComputer](https://www.bleepingcomputer.com/news/security/european-commission-confirms-data-theft-in-eu-academy-breach/)

### 🟠 Authentication Methods Portal Extension XSS Flaw CVE-2026-109490
`CVE-2026-109490 · CVSS 9.3`

An XSS vulnerability in the Authentication Methods Portal Extension allows an unauthorized attacker to elevate privileges over a network.

**Do:** Apply available security updates from Microsoft.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-109490)

### 🟠 Microsoft Clarity Authorization Bypass Flaw CVE-2026-113824
`CVE-2026-113824 · CVSS 9.1`

An authorization bypass through user-controlled key in Microsoft Clarity allows an unauthorized attacker to elevate privileges over a network.

**Do:** Apply available updates for Microsoft Clarity.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-113824)

### 🟠 Azure DevTest Labs Authentication Bypass CVE-2026-69899
`CVE-2026-69899 · CVSS 9.1`

Authentication bypass by spoofing in Azure DevTest Labs allows an unauthorized attacker to perform spoofing over a network.

**Do:** Apply available patches for Azure DevTest Labs.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-69899)

### 🟠 Azure Portal XSS Flaw CVE-2026-70305
`CVE-2026-70305 · CVSS 9.6`

Cross-site scripting in Azure Portal allows an unauthorized attacker to perform spoofing over a network.

**Do:** Apply the latest updates for Azure Portal.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-70305)

### 🟠 CVE-2026-82315: SolarWinds Serv-U is affected by another Time-of-Check to Time-of-Use (TOCTOU) vulnerability.
`CVE-2026-82315 · CVSS 9.1`

SolarWinds Serv-U is affected by another Time-of-Check to Time-of-Use (TOCTOU) vulnerability. A user with domain administrator or higher privileges may be able to access or modify protected files outside the intended directory, potentially leading to code execution.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-82315)

### 🟠 CVE-2026-82316: SolarWinds Serv-U is affected by a Time-of-Check to Time-of-Use (TOCTOU) vulnerability.
`CVE-2026-82316 · CVSS 9.1`

SolarWinds Serv-U is affected by a Time-of-Check to Time-of-Use (TOCTOU) vulnerability. A user with domain administrator or higher privileges may be able to access or modify protected files outside the intended directory, potentially leading to code execution.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-82316)

### 🟠 CVE-2026-82319: SolarWinds Serv-U is affected by a time-of-check to time-of-use (TOCTOU) vulnerability.
`CVE-2026-82319 · CVSS 9.1`

SolarWinds Serv-U is affected by a time-of-check to time-of-use (TOCTOU) vulnerability. A user with domain administrator or higher privileges may allow a user to modify protected files outside their home directory.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-82319)

### 🟠 CVE-2026-82320: SolarWinds Serv-U was found to be affected by another type confusion vulnerability that may allow domain
`CVE-2026-82320 · CVSS 9.1`

SolarWinds Serv-U was found to be affected by another type confusion vulnerability that may allow domain administrators to escalate privileges to that of a system administrator. The risk is lower for Windows installations.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-82320)

### 🟠 CVE-2026-82321: SolarWinds Serv-U was found to be affected by a type confusion vulnerability that may allow domain admin
`CVE-2026-82321 · CVSS 9.1`

SolarWinds Serv-U was found to be affected by a type confusion vulnerability that may allow domain administrators to escalate privileges to that of a system administrator. The risk is lower for Windows installations.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-82321)

### 🟠 CVE-2026-82322: SolarWinds Serv-U is affected by an Insecure Direct Object Reference (IDOR) vulnerability that allows a 
`CVE-2026-82322 · CVSS 9.1`

SolarWinds Serv-U is affected by an Insecure Direct Object Reference (IDOR) vulnerability that allows a domain group administrator to bypass restrictions and escalate privileges to the server administrator level. The risk is lower for Windows installations.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-82322)

### 🟠 Amazon says hackers' AI agents found and exploited 0-day with little human input
`exploited`

The Cairn AI framework is proving to be a boon for defenders and attackers.

[Ars Technica](https://arstechnica.com/security/2026/11/amazon-says-hackers-ai-agents-found-and-exploited-0-day-with-little-human-input/)

### 🟠 From Vulnerability Noise to Resilience: Rethinking Security in the AI Era

AI-driven development is adding complexity to software supply chains, leaving security teams overwhelmed by vulnerabilities that may pose little actual risk. RapidFort explains how runtime visibility, container hardening, and automated remediation can reduce vulnerability noise and improve software resilience.

[BleepingComputer](https://www.bleepingcomputer.com/news/security/from-vulnerability-noise-to-resilience-rethinking-security-in-the-ai-era/)

### 🟠 McDonald's Japan data breach exposes customer location information

McDonald's Japan, the fast-food giant's Japanese subsidiary, has disclosed a data breach after attackers accessed a database containing sensitive information for users of the company's official smartphone app. [...]

[BleepingComputer](https://www.bleepingcomputer.com/news/security/mcdonalds-japan-data-breach-exposes-customer-location-information/)

### 🟠 Carnegie Endowment for International Peace says third-party breach leaked donation info

Some donors to the Carnegie Endowment for International Peace had their information leaked due to a cyberattack on a third-party vendor named Soapbox Engage.

[The Record](https://therecord.media/carnegie-endowment-data-breach)

### 🟠 1.5 Million Impacted by Data Breach at South Korean Electric Company KEPCO

Hackers stole personal information from the company’s customer portal and supplier relationship management platform. The post 1.5 Million Impacted by Data Breach at South Korean Electric Company KEPCO appeared first on SecurityWeek .

[SecurityWeek](https://www.securityweek.com/1-5-million-impacted-by-data-breach-at-south-korean-electric-company-kepco/)

### 🟠 Iran-Aligned Volant Manticore Uses IPFS-Based KuboShell Backdoor in Espionage Campaigns

A previously undocumented Iran-aligned cyber espionage group called Volant Manticore has targeted telecommunications companies, airlines, and critical infrastructure in Cyprus. Central to the group's operations is a backdoor called KuboShell that uses the InterPlanetary File System (IPFS) for command-and-control (C2) and deploys Homa, a post-compromise framework that's a reimplementation of

[The Hacker News](https://thehackernews.com/2026/11/iran-aligned-volant-manticore-uses-ipfs.html)

