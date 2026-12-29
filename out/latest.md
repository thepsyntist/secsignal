# Security signal: last 7 days

🔴 act now · 🟠 worth knowing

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

[The Hacker News](https://thehackernews.com/2026/12/hackers-exploit-cvss-100-bytedance-ui.html) · [BleepingComputer](https://www.bleepingcomputer.com/news/security/hackers-exploit-critical-rce-flaw-in-bytedance-ai-agent/)

### 🔴 Teclib GLPI .htaccess Removal Flaw
`CVE-2020-15175 · EPSS 0.70 · CISA KEV`

Teclib GLPI contains a files accessibility vulnerability in pluginimage.send.php allowing unauthenticated attackers to remove the .htaccess file and access sensitive files. The vulnerability is tracked in CISA KEV.

**Do:** Apply mitigations in accordance with vendor instructions and CISA guidance.

[CISA KEV](https://nvd.nist.gov/vuln/detail/CVE-2020-15175)

### 🔴 Now exploited: maven:nu.validator:validator and vnu-jar RCE Flaw
`CVE-2020-15175, CVE-2026-149358, CVE-2026-161211, CVE-2026-52728 · CVSS 9.8 · CISA KEV`

Validator checker service in maven:nu.validator:validator and vnu-jar contains an RCE vulnerability through request-supplied schemas.

**Do:** Update validator packages to the latest patched version.

[GitHub Advisory](https://github.com/advisories/GHSA-h42g-x9f9-rgvr) · [CISA Advisories](https://www.cisa.gov/news-events/alerts/2026/12/29/cisa-adds-four-known-exploited-vulnerabilities-catalog) · [CISA KEV](https://nvd.nist.gov/vuln/detail/CVE-2026-161211) · [CISA KEV](https://nvd.nist.gov/vuln/detail/CVE-2026-52728) · [CISA KEV](https://nvd.nist.gov/vuln/detail/CVE-2026-149358)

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

### 🟠 HaloPSA /api/Tickets Auth Bypass and SQLi Flaw
`CVE-2026-160777 · CVSS 9.8`

HaloPSA prior to 2.250.115 contains an authentication bypass and SQL injection vulnerability in the /api/Tickets endpoint allowing admin account takeover.

**Do:** Upgrade HaloPSA to version 2.250.115 or later (or beta builds 2.264.9+).

[BleepingComputer](https://www.bleepingcomputer.com/news/security/halopsa-urges-self-hosted-users-to-go-offline-amid-zero-day-attacks/) · [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-160777) · [The Hacker News](https://thehackernews.com/2026/12/halo-confirms-hackers-are-exploiting.html) · [SecurityWeek](https://www.securityweek.com/halopsa-zero-day-halo2shell-exploited-one-day-after-disclosure/)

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

[The Hacker News](https://thehackernews.com/2026/12/new-bunkerbuster-linux-kernel-flaw-lets.html)

### 🟠 Wyoming Declares State of Emergency After Cyberattacks
`exploited`

The State of Wyoming declared a state of emergency following multiple cyberattacks impacting government systems.

[BleepingComputer](https://www.bleepingcomputer.com/news/security/wyoming-declares-state-of-emergency-after-flood-of-cyberattacks/)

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

### 🔴 Linux Backdoor Discovered in Debian and Ubuntu Anacron Package

A backdoor capable of running a payload with root privileges was discovered in anacron versions 2.3-46 through 2.3-53 shipped with Debian and Ubuntu.

**Do:** Update anacron to a patched version and audit systems for unauthorized modifications.

[The Hacker News](https://thehackernews.com/2026/12/google-uncovers-linux-backdoor-hidden.html) · [BleepingComputer](https://www.bleepingcomputer.com/news/security/google-finds-year-old-anacron-backdoor-affecting-debian-ubuntu-kali-linux/)

### 🟠 Adminer Pre-Auth RCE Vulnerability in PostgreSQL Login

Adminer version 6.3.4 fixes a critical pre-authentication RCE flaw (CVSS 9.8) allowing unauthenticated users to execute code via the PostgreSQL login page. The official Docker image is currently shipping the vulnerable version.

**Do:** Upgrade Adminer to 6.3.4+ and update official Docker images.

[The Hacker News](https://thehackernews.com/2026/12/adminer-fixes-critical-pre-auth-rce.html)

### 🟠 Eclipse Adoptium Temurin 17 Marketplace Listing Altered via Leaked Key

A leaked Eclipse Adoptium marketplace signing key was used to sign an altered marketplace download URL for Eclipse Temurin 17 Linux build, pointing to an outside web host for four minutes.

**Do:** Verify integrity of Eclipse Temurin 17 builds deployed from the marketplace during the incident.

[The Hacker News](https://thehackernews.com/2026/12/leaked-adoptium-key-used-to-sign.html)

### 🟠 Coinbase Deposit Processing Bug Exploited to Steal Corporate Funds
`exploited`

Attackers exploited a deposit processing bug in Coinbase to steal a small amount of corporate funds. The bug has been patched, and customer funds were not affected.

[The Hacker News](https://thehackernews.com/2026/12/hackers-exploit-coinbase-deposit.html) · [BleepingComputer](https://www.bleepingcomputer.com/news/security/coinbase-confirms-christmas-day-exploit-after-80-million-in-crypto-withdrawals/) · [The Record](https://therecord.media/coinbase-crypto-theft-cyberattack)

### 🟠 iOS AirDrop Certificate Validation Flaw
`CVE-2026-114015 · EPSS 0.01`

A certificate flaw in iOS tracked as CVE-2026-114015 allowed a nearby attacker to push a file via AirDrop that opened without user interaction. Apple patched the vulnerability in iOS 27.3.1.

**Do:** Upgrade to iOS 27.3.1 or later.

[The Hacker News](https://thehackernews.com/2026/12/researchers-exploit-ios-certificate.html)

## 2026-12-24

### 🟠 Singapore NHG Health Data Breach Affects 1.1 Million
`exploited`

Singapore's NHG Health disclosed a data breach impacting approximately 1.1 million individuals, with indications that threat actors utilized AI tools during the attack.

[BleepingComputer](https://www.bleepingcomputer.com/news/security/singapore-healthcare-data-breach-impacts-11-million-people/)

### 🟠 ScyllaDB Cloud Breach Exposes Source Code and Customer Data
`exploited`

A threat actor exploited a zero-day vulnerability to gain access to ScyllaDB’s development, CI/CD, and production environments, exposing data and source code.

**Do:** Review cloud environment access logs and apply vendor security updates.

[SecurityWeek](https://www.securityweek.com/scylladb-cloud-breach-exposes-customer-data-and-source-code/)

### 🟠 Argo CD Arbitrary Command Execution via Symlink Flaw
`CVE-2026-159562 · CVSS 9.9`

Argo CD versions 1.8.0 through 3.6.6 contain a vulnerability allowing symlinks into the .git directory, enabling arbitrary command execution on the server. Fixed in versions 3.4.19, 3.5.13, and 3.6.7.

**Do:** Upgrade Argo CD to versions 3.4.19, 3.5.13, 3.6.7 or later.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-159562)

### 🟠 Argo CD Argument Injection Vulnerability
`CVE-2026-159564 · CVSS 9.9`

Argo CD versions 2.1.0 through 3.6.6 contain an argument injection vulnerability allowing authenticated users to execute commands via Kustomize helmCharts releaseName. Fixed in versions 3.4.19, 3.5.13, and 3.6.7.

**Do:** Upgrade Argo CD to versions 3.4.19, 3.5.13, 3.6.7 or later.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-159564)

### 🟠 Zbtlink WG3526 and Z8103AX OS Command Injection Flaw
`CVE-2026-155818 · CVSS 9.8`

Zbtlink WG3526 firmware 26.08.08 and Zbtlink Z8103AX firmware 26.08.06 contain an unauthenticated OS command injection vulnerability in the set_wifi_client operation of the /cgi-bin/webapi interface. Unauthenticated remote attackers can send a crafted macaddr parameter to execute arbitrary commands as root.

**Do:** Apply vendor firmware updates if available or restrict access to the web management interface.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-155818)

### 🟠 facileManager Missing Authentication Flaw
`CVE-2026-159152, CVE-2026-159443 · CVSS 10.0`

facileManager before 6.0.11 contains a missing authentication vulnerability in admin-servers.php that allows unauthenticated attackers to retrieve stored SSH private keys and gain root access on managed servers.

**Do:** Upgrade facileManager to version 6.0.11 or later.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-159152) · [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-159443)

### 🟠 Platypush Path Traversal and RCE Vulnerability
`CVE-2026-159153 · CVSS 9.8`

Platypush before 1.4.2 contains a path traversal vulnerability in the unauthenticated GET /resources/ route, enabling attackers to read configuration files and replay session tokens to execute commands.

**Do:** Upgrade Platypush to version 1.4.2 or later.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-159153)

### 🟠 PaperCut NG and MF Servers Targeted in AI-Assisted Attacks
`exploited`

PaperCut warns that threat actors are using AI tools to exploit complex multi-step vulnerability chains in internet-facing PaperCut NG and MF servers.

**Do:** Audit exposure of PaperCut NG and MF servers and apply latest vendor patches and mitigations.

[BleepingComputer](https://www.bleepingcomputer.com/news/security/papercut-ng-mf-servers-targeted-in-ai-assisted-zero-day-attacks/) · [The Hacker News](https://thehackernews.com/2026/12/papercut-warns-of-ai-generated-attacks.html)

### 🟠 KFC Japan Data Breach Exposes Customer Information
`exploited`

KFC Japan disclosed a data breach affecting up to 17.45 million customers after hackers compromised a third-party cloud-based data analytics service.

[BleepingComputer](https://www.bleepingcomputer.com/news/security/kfc-japan-warns-of-data-breach-affecting-up-to-1745-million-customers/)

### 🟠 Card-Skimming Campaign Affects 300+ Payment Pages
`exploited`

A card-skimming campaign has compromised over 300 payment pages across eight countries, including municipal and utility portals.

**Do:** Audit web checkout pages for unauthorized scripts and third-party code integrity.

[The Hacker News](https://thehackernews.com/2026/12/hackers-plant-card-skimming-loaders-on.html)

### 🟠 City of Omaha Confirms Ransomware Attack
`exploited`

The government of Omaha, Nebraska, confirmed it is facing a ransomware extortion attack involving the theft of data belonging to residents.

[The Record](https://therecord.media/omaha-cyberattack-ransomware-nebraska)

### 🟠 Convex Auth Improper Authentication Vulnerability
`CVE-2026-159417 · CVSS 9.3`

Convex Auth before 0.0.99 contains an improper authentication flaw allowing unauthenticated attackers to take over accounts by manipulating email and phone parameters.

**Do:** Upgrade Convex Auth to 0.0.99 or later.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-159417)

### 🟠 NocoBase plugin-block-template Privilege Escalation Flaw
`CVE-2026-155832 · CVSS 9.8`

NocoBase @nocobase/plugin-block-template from 1.7.0 prior to 2.2.59 contains a privilege escalation vulnerability in the blockTemplates:link action. Authenticated users with the default member role can assign themselves administrative roles and permissions.

**Do:** Upgrade NocoBase @nocobase/plugin-block-template to version 2.2.59 or later.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-155832)

### 🟠 Kirschbaum-development eloquent-power-joins SQL Injection
`CVE-2026-159138 · CVSS 9.3`

Kirschbaum-development eloquent-power-joins before 4.4.0 contains an SQL injection vulnerability via crafted aggregation arguments supplied to orderByPowerJoins(), allowing attackers to read data from accessible tables.

**Do:** Upgrade eloquent-power-joins to version 4.4.0 or later.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-159138)

### 🟠 libopenapi-validator Authentication Bypass Flaw
`CVE-2026-159159, CVE-2026-159160 · CVSS 9.3`

libopenapi-validator before 0.16.3 contains an authentication bypass vulnerability due to path matching failing to percent-decode path segments during radix tree lookups.

**Do:** Upgrade libopenapi-validator to version 0.16.3 or later.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-159159) · [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-159160)

### 🟠 Tanq16 local-content-share Path Traversal Flaw
`CVE-2026-159174 · CVSS 9.8`

Tanq16 local-content-share through 37 contains a path traversal vulnerability in file handling endpoints, allowing unauthenticated attackers to read, overwrite, delete, or rename server files.

**Do:** Upgrade or apply patches to local-content-share beyond version 37.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-159174)

### 🟠 Microsoft Windows SMB Signing Unpatched Flaw

An unpatched flaw in SMB signing affecting Windows 11 and Windows Server allows attackers to intercept and forge AES-GMAC signed session traffic to read, change, or delete files.

**Do:** Monitor Microsoft security advisories and apply patches when available.

[The Hacker News](https://thehackernews.com/2026/12/microsoft-warns-of-unpatched-smb-flaw.html) · [BleepingComputer](https://www.bleepingcomputer.com/news/security/microsoft-shares-mitigations-for-unpatched-windows-smb-flaw/)

### 🟠 Casio Confirms Data Breach via Third-Party Provider Yotpo
`exploited`

Casio confirmed that a security breach at its third-party service provider Yotpo exposed 1.35 million customer records.

**Do:** Monitor accounts for potential phishing or credential misuse if affected.

[BleepingComputer](https://www.bleepingcomputer.com/news/security/casio-says-yotpo-breach-exposed-135-million-customer-records/)

### 🟠 node-git-lib OS Command Injection Vulnerability
`CVE-2020-37295 · CVSS 9.8`

Node-git-lib through 1.6.0 contains an OS command injection vulnerability in the add() function, allowing attackers controlling input to execute system commands.

**Do:** Upgrade node-git-lib beyond version 1.6.0.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2020-37295)

## 2026-12-23

### 🔴 ServiceNow AI Platform Sandbox Escape Zero-Day Exploited
`exploited`

ServiceNow warned of a critical sandbox escape zero-day vulnerability in its AI Platform being exploited in the wild, allowing unauthenticated remote code execution.

**Do:** Apply emergency patches provided by ServiceNow immediately.

[SecurityWeek](https://www.securityweek.com/cisa-calls-for-urgent-patching-of-servicenow-flaw-exploited-as-zero-day/) · [BleepingComputer](https://www.bleepingcomputer.com/news/security/servicenow-warns-of-ai-platform-zero-day-exploited-in-attacks/)

### 🔴 Quantum CatDV Server SQL Injection Flaw
`CVE-2026-156442 · EPSS 0.00 · CISA KEV`

Quantum CatDV Server contains an SQL injection vulnerability allowing authenticated privileged users to impact confidentiality and integrity, now confirmed exploited in the wild.

**Do:** Apply vendor mitigations for CVE-2026-156442 immediately.

[CISA KEV](https://nvd.nist.gov/vuln/detail/CVE-2026-156442) · [SecurityWeek](https://www.securityweek.com/cisa-orders-urgent-fixes-for-two-quantum-catdv-zero-days/)

### 🔴 Quantum CatDV Server Authentication Bypass
`CVE-2026-156441 · EPSS 0.01 · CISA KEV`

Quantum CatDV Server contains a missing authentication vulnerability allowing remote unauthenticated attackers to create administrator accounts, now confirmed exploited in the wild.

**Do:** Apply vendor mitigations for CVE-2026-156441 immediately.

[CISA KEV](https://nvd.nist.gov/vuln/detail/CVE-2026-156441) · [The Hacker News](https://thehackernews.com/2026/12/hackers-exploit-two-quantum-catdv-zero.html)

### 🔴 Six Apart Movable Type OS Command Injection Flaw
`CVE-2026-125615 · EPSS 0.26 · CISA KEV`

Six Apart Movable Type contains an OS command injection vulnerability in mt-wizard.cgi, allowing remote unauthenticated attackers to execute arbitrary system commands, confirmed exploited in the wild.

**Do:** Apply vendor mitigations for CVE-2026-125615 immediately.

[CISA KEV](https://nvd.nist.gov/vuln/detail/CVE-2026-125615) · [SecurityWeek](https://www.securityweek.com/three-movable-type-vulnerabilities-exploited-in-attacks/)

### 🔴 Six Apart Movable Type Information Disclosure Flaw
`CVE-2026-144980 · EPSS 0.01 · CISA KEV`

Six Apart Movable Type contains an observable discrepancy vulnerability in its Data API, allowing remote unauthenticated attackers to obtain sensitive information, confirmed exploited in the wild.

**Do:** Apply vendor mitigations for CVE-2026-144980 immediately.

[CISA KEV](https://nvd.nist.gov/vuln/detail/CVE-2026-144980)

### 🔴 CISA Adds Four Exploited Vulnerabilities to KEV Catalog
`CVE-2026-125615, CVE-2026-144980, CVE-2026-156441, CVE-2026-156442 · EPSS 0.26 · CISA KEV`

CISA added four actively exploited vulnerabilities affecting Six Apart Movable Type and Quantum CatDV Server to its KEV catalog.

**Do:** Review CISA KEV catalog additions and apply required mitigations.

[CISA Advisories](https://www.cisa.gov/news-events/alerts/2026/12/23/cisa-adds-four-known-exploited-vulnerabilities-catalog)

### 🔴 InsForge OAuth Authentication Bypass Flaw
`CVE-2026-158879 · CVSS 9.3`

InsForge through 2.3.5 contains an authentication bypass in findOrCreateThirdPartyUser() linking OAuth identities by unverified email, allowing persistent session hijacking.

**Do:** Upgrade InsForge beyond version 2.3.5.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-158879)

### 🔴 CyberPanel Cloud API OS Command Injection Flaw
`CVE-2026-157164 · CVSS 9.1 · exploited`

usmannasir CyberPanel up to 1.9.1 contains a remote OS command injection vulnerability in the Cloud API highAvailability module. Public exploits are available.

**Do:** Upgrade CyberPanel or restrict access to the Cloud API.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-157164)

### 🟠 DigiCert and Barnes & Noble Compromised via Third-Party Scripts
`exploited`

Third-party scripts used by DigiCert and Barnes & Noble were compromised to plant malicious code stealing payment card data.

**Do:** Audit third-party script integrations and check for unauthorized external script execution.

[BleepingComputer](https://www.bleepingcomputer.com/news/security/digicert-barnes-and-noble-sites-compromised-to-steal-credit-cards/)

### 🟠 Compromised News Sites Deploy DarkSword and Coruna Exploit Chains
`exploited`

A cluster of news sites, including Khaleej Times, was observed serving Coruna and DarkSword exploit chains to steal iPhone credentials and data.

**Do:** Avoid visiting compromised news sites from vulnerable mobile devices and ensure iOS is fully updated.

[The Hacker News](https://thehackernews.com/2026/12/hackers-deploy-darksword-on-news-sites.html)

### 🟠 Trellix Patches Critical HX Appliance Flaws
`CVE-2026-107101 · exploited`

Trellix patched three critical vulnerabilities in its HX appliance line, with potential links to zero-day attacks.

**Do:** Update Trellix HX appliances to the latest patched versions.

[SecurityWeek](https://www.securityweek.com/critical-trellix-vulnerabilities-linked-to-zero-day-attacks/) · [The Hacker News](https://thehackernews.com/2026/12/attackers-exploit-3-critical-trellix-hx.html)

### 🟠 Sompo Japan Insurance Breach Exposes 27.57 Million Records
`exploited`

Sompo Japan Insurance confirmed a cybersecurity incident may have exposed up to 27.57 million customer data records.

[BleepingComputer](https://www.bleepingcomputer.com/news/security/insurance-giant-sompo-warns-of-breach-exposing-276-million-records/) · [SecurityWeek](https://www.securityweek.com/vendor-breach-puts-up-to-27-57-million-sompo-records-at-risk/)

### 🟠 Smart Gateways Smart Meter Gateway Default Credentials
`CVE-2026-158779 · CVSS 9.8`

Smart Gateways Smart Meter Gateway firmware through 2026120201 contains default administrative credentials (admin:smartgateways) that remain active after commissioning.

**Do:** Change default credentials on Smart Gateways Smart Meter Gateway devices.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-158779)

### 🟠 Milvus Missing Authentication Configuration Flaw
`CVE-2026-158813 · CVSS 9.8`

Milvus 2.6.16 before 2.6.25 and 3.0.0 before 3.0.3 contains a missing authentication vulnerability in HandleAlterConfig() allowing unauthenticated attackers to write arbitrary etcd configuration keys.

**Do:** Upgrade Milvus to versions 2.6.25, 3.0.3, or later.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-158813)

### 🟠 tick-stock-panel Code Injection Flaw
`CVE-2026-158897 · CVSS 9.8`

tick-stock-panel before 0.1.86 contains a code injection vulnerability allowing unauthenticated attackers to bypass strategy code safety checks and execute arbitrary Python code.

**Do:** Upgrade tick-stock-panel to version 0.1.86 or later.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-158897)

### 🟠 IBM Verify and Security Verify Access Command Injection
`CVE-2026-125351 · CVSS 9.8`

IBM Verify Identity Access 11.0-11.0.3.2 Interim Fix 001 and Security Verify Access 10.0-10.0.9.4 Interim Fix 001 contain a template engine command injection vulnerability.

**Do:** Apply IBM interim fixes and patches.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-125351)

### 🟠 IBM Verify and Security Verify Access Deserialization Flaw
`CVE-2026-16995 · CVSS 9.0`

IBM Security Verify Access and Verify Identity Access Appliance versions contain an unsafe Java object deserialization vulnerability allowing remote code execution.

**Do:** Apply IBM patches for CVE-2026-16995.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-16995)

### 🟠 IBM Verify and Security Verify Access Auth Bypass Flaw
`CVE-2026-17205 · CVSS 9.8`

IBM Security Verify Access and Verify Identity Access Appliance versions contain an authentication bypass vulnerability due to improper authentication and certificate validation.

**Do:** Apply IBM patches for CVE-2026-17205.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-17205)

### 🟠 goshs Missing Authentication Command Execution Flaw
`CVE-2026-158987 · CVSS 9.8`

goshs 2.0.0 before 2.1.9 contains a missing authentication vulnerability in the Check() startup guard allowing unauthenticated command execution when basic auth credentials are empty.

**Do:** Upgrade goshs to version 2.1.9 or later and ensure credentials are set.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-158987)

### 🟠 Kodbox Authentication Bypass Vulnerability
`CVE-2026-158243 · CVSS 9.8`

Kodbox before 1.71.04 contains an authentication bypass via Host header spoofing in KodSSO::checkToken(), allowing unauthenticated attackers to access Adminer.

**Do:** Upgrade Kodbox to 1.71.04 or later.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-158243)

### 🟠 Proxmox VE libpve-network-api-perl Command Injection Flaw
`CVE-2026-158251 · CVSS 9.4`

Proxmox VE libpve-network-api-perl before 1.6.16 contains an OS command injection vulnerability allowing SDN administrators to execute root commands.

**Do:** Upgrade Proxmox VE libpve-network-api-perl to 1.6.16 or later.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-158251)

### 🟠 MongoDB Ops Manager Admin Password Reset Vulnerability
`CVE-2026-155101 · EPSS 0.00`

A critical flaw (CVE-2026-155101) in MongoDB Ops Manager allows unauthenticated attackers to reset admin passwords on installations with self-registration enabled.

**Do:** Disable self-registration in MongoDB Ops Manager and apply vendor patches immediately.

[The Hacker News](https://thehackernews.com/2026/12/critical-mongodb-ops-manager-flaw-lets.html) · [BleepingComputer](https://www.bleepingcomputer.com/news/security/critical-mongodb-ops-manager-flaw-lets-hackers-reset-admin-passwords/)

### 🟠 Grafana SQL Expressions Critical Arbitrary Code Execution Flaw

A critical vulnerability in Grafana allows users with the Viewer role or unauthenticated visitors to execute arbitrary code as the Grafana process.

**Do:** Upgrade Grafana to patched versions immediately.

[The Hacker News](https://thehackernews.com/2026/12/grafana-patches-critical-sql.html)

### 🟠 Outstatic Media Route Stored XSS Vulnerability
`CVE-2026-158278 · CVSS 9.3`

Outstatic 1.5.0-canary.0 before 2.2.6 has a cross-site scripting vulnerability in the media route that can steal editor sessions and GitHub tokens via crafted files.

**Do:** Upgrade Outstatic to 2.2.6 or later.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-158278)

### 🟠 itch.io Discloses Data Breach Affecting Early Accounts
`exploited`

Indie game marketplace itch.io disclosed a data breach involving account information registered before April 2015 and older server source code.

**Do:** Review accounts for potential credential reuse if registered prior to April 2015.

[BleepingComputer](https://www.bleepingcomputer.com/news/security/game-marketplace-itchio-discloses-data-breach-affecting-early-users/)

### 🟠 Fidelity International UK Reports Data Breach
`exploited`

The British arm of Fidelity International reported a data breach amid a wave of cyber incidents targeting UK investment platforms.

**Do:** Monitor UK investment account security.

[The Record](https://therecord.media/fidelity-uk-investment-platform-data-breach)

### 🟠 Cegid Investigates Security Incident Affecting Services
`exploited`

Accounting and payroll software provider Cegid is investigating a security incident affecting two of its services.

**Do:** Monitor Cegid software deployments for security advisories.

[The Record](https://therecord.media/hackers-test-bank-accounts-after-cyberattack-on-french-accounting-firm)

### 🟠 Gaming and Software Download Sites Compromised to Deliver Malware
`exploited`

An operator used an AI-powered pentesting tool to compromise five gaming and software download sites, replacing legitimate downloads with remote access malware.

**Do:** Audit software and game downloads from affected sites for malware.

[The Hacker News](https://thehackernews.com/2026/12/attacker-uses-ai-to-hijack-five-gaming.html)

### 🟠 Redis Confirms Unauthorized Access Using Stolen Credentials
`exploited`

Redis confirmed that credentials exposed in a recent breach of its development systems were used to gain unauthorized access.

**Do:** Rotate all internal development credentials and audit access logs.

[The Hacker News](https://thehackernews.com/2026/12/redis-confirms-stolen-credentials-were.html)

### 🟠 Voya Financial Data Breach Exposes Advisor Personal Data

Voya Financial disclosed a data breach after attackers accessed two online portals in October and stole personal data, including Social Security numbers, of financial advisors.

**Do:** Monitor accounts and review access logs for Voya portals.

[SecurityWeek](https://www.securityweek.com/voya-financial-discloses-data-breach-impacting-thousands/) · [BleepingComputer](https://www.bleepingcomputer.com/news/security/voya-financial-discloses-data-breach-exposing-financial-advisors-info/)

### 🟠 IBM Verify and Security Verify Access Crypto Flaw
`CVE-2026-13261 · CVSS 9.1`

IBM Security Verify Access and Verify Identity Access in certain configurations provide weaker than expected cryptographic validation.

**Do:** Apply official IBM updates and review cryptographic configurations.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-13261)

### 🟠 Sandboxed Containers Operator PeerPod API Authorization Flaw
`CVE-2026-158191 · CVSS 9.9`

Sandboxed Containers Operator PeerPod API contains a potential authorization concern where tenant-controlled references may be processed by a reconciler beyond the tenant namespace.

**Do:** Review Sandboxed Containers Operator configuration and updates.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-158191)

### 🟠 rConfig Core and Pro Vue Template Injection Flaw
`CVE-2026-158271 · CVSS 9.3`

rConfig Core 8.x before 8.3.10 and Pro 8.x before 8.5.1 contain a client-side Vue template injection vulnerability allowing script execution.

**Do:** Upgrade rConfig Core to 8.3.10+ and Pro to 8.5.1+.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-158271)

### 🟠 ovos-tts-plugin-cotovia OS Command Injection Flaw
`CVE-2026-158298 · CVSS 9.8`

ovos-tts-plugin-cotovia before 0.5.1a1 contains an OS command injection vulnerability via unsanitized spoken text passed to shell execution.

**Do:** Upgrade ovos-tts-plugin-cotovia to 0.5.1a1 or later.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-158298)

### 🟠 NASA F Prime CfdpManager Path Traversal Flaw
`CVE-2026-158339 · CVSS 9.1`

NASA F Prime 4.3.0 through 4.4.2 contains a path traversal vulnerability in the CFDP receive path allowing arbitrary file creation or overwriting.

**Do:** Upgrade NASA F Prime beyond version 4.4.2.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-158339)

### 🟠 DNSSEC Validation Flaw Affects BIND, Knot Resolver, and PowerDNS

A DNSSEC validation flaw in BIND, Knot Resolver, and PowerDNS Recursor allows resolvers to authenticate forged answers for nonexistent names.

**Do:** Apply patches for BIND, Knot Resolver, and PowerDNS Recursor.

[The Hacker News](https://thehackernews.com/2026/12/dnssec-flaw-let-attackers-trick-major.html)

## 2026-12-22

### 🔴 vm2 Host Promise Species Handling Sandbox Escape
`CVE-2026-93606 · CVSS 10.0 · EPSS 0.01`

vm2 fails to sanitize rejection reasons on host-realm promises returned by exposed async APIs, allowing sandbox escape and RCE.

**Do:** Update vm2 or migrate away from unsupported vm2 packages.

[GitHub Advisory](https://github.com/advisories/GHSA-6454-5x88-m6jw)

### 🔴 vm2 Nullish this-receiver Host Function Sandbox Escape
`CVE-2026-93603 · CVSS 10.0 · EPSS 0.01`

When host functions are called without a receiver in sloppy mode, vm2 passes the host global object back, allowing sandboxed scripts to access process and execute host commands.

**Do:** Ensure all exposed host functions use strict mode or update vm2.

[GitHub Advisory](https://github.com/advisories/GHSA-j89j-5m6r-cr2q)

### 🟠 Edimax BR-6428nS formUpload Signature Verification Flaw
`CVE-2026-156911 · CVSS 10.0`

Edimax BR-6428nS 1.16 contains a remote code execution vulnerability in the formUpload function of /bin/webs due to improper cryptographic signature verification.

**Do:** Apply vendor patches or replace vulnerable Edimax routers.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-156911)

### 🟠 Lucee Admin.cfc Missing Authentication RCE Flaw
`CVE-2026-157914 · CVSS 9.8`

Lucee before 5.4.4.22 and 6.0 before 6.0.1.1 contains a missing authentication vulnerability in Admin.cfc invoke() allowing unauthenticated attackers to create scheduled tasks and execute code.

**Do:** Upgrade Lucee to version 5.4.4.22, 6.0.1.1, or later.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-157914)

### 🟠 Adobe Experience Manager Forms Code Injection Flaw
`CVE-2026-119015 · CVSS 9.9`

Adobe Experience Manager Forms is affected by an Improper Control of Generation of Code vulnerability that allows low-privileged attackers to execute arbitrary code.

**Do:** Apply the latest security updates from Adobe.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-119015)

### 🟠 Adobe Experience Manager Forms Deserialization Flaw
`CVE-2026-119016 · CVSS 9.9`

Adobe Experience Manager Forms is affected by a Deserialization of Untrusted Data vulnerability that allows low-privileged attackers to execute arbitrary code.

**Do:** Apply the latest security updates from Adobe.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-119016)

### 🟠 Linksys Velop LN1100 container.cgi Path Traversal Flaw
`CVE-2026-156255 · CVSS 9.9 · EPSS 0.01`

Linksys Velop LN1100 1.0.9.216616 contains a path traversal vulnerability in /cgi-bin/container.cgi via the c_name argument, with public exploits available.

**Do:** Apply firmware updates or restrict access to the web interface.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-156255)

### 🟠 Four-Faith F-NR100 Hard-Coded Credentials Flaw
`CVE-2026-157089 · CVSS 10.0`

Four-Faith F-NR100 2.0 contains hard-coded credentials that can be exploited remotely, with public exploits available.

**Do:** Change default credentials and restrict management interface access.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-157089)

### 🟠 AbstractIntegratedModule P2P Layer Pickle Deserialization
`CVE-2026-97386 · CVSS 9.2 · EPSS 0.01`

AbstractIntegratedModule has a pre-auth deserialization vulnerability in its P2P layer where pickle.loads() is called before signature verification.

**Do:** Upgrade AbstractIntegratedModule to a patched version.

[GitHub Advisory](https://github.com/advisories/GHSA-cj6c-8r52-wgg4)

### 🟠 OpenAM XACML Policy Import Remote Code Execution
`CVE-2026-63468 · CVSS 9.1`

OpenAM's XACML policy import endpoint instantiates arbitrary classes from attacker-controlled XML without an allowlist, leading to RCE.

**Do:** Upgrade OpenAM entitlements component to a patched version.

[GitHub Advisory](https://github.com/advisories/GHSA-f4gj-9m66-8rcx)

### 🟠 pnpm v12 Global Virtual Store Path Traversal Flaw
`CVE-2026-145650 · CVSS 10.0 · EPSS 0.01`

On the Rust pnpm v12 install path, a dependency's version string is copied verbatim into the store path without traversal checks, allowing files to be written outside the store.

**Do:** Upgrade pnpm to a patched version.

[GitHub Advisory](https://github.com/advisories/GHSA-jg5c-8mvg-5wph)

### 🟠 Dicker Data Confirms Microsoft Cloud CSP Breach

Dicker Data confirmed that hackers breached its Microsoft Cloud Solution Provider management environments and accessed several tenancies.

**Do:** Audit Microsoft CSP tenancies and review access logs for unauthorized activity.

[BleepingComputer](https://www.bleepingcomputer.com/news/security/hackers-breach-microsoft-cloud-partner-environments-at-dicker-data/)

### 🟠 Guitar Center Discloses Black Friday Payment Card Breach
`exploited`

Guitar Center disclosed a cyberattack on its e-commerce system on November 27 that compromised payment card info for 4.3 million individuals.

**Do:** Monitor payment cards for fraudulent activity and review e-commerce security controls.

[The Record](https://therecord.media/guitar-center-says-credit-cards-stolen-data-breach)

### 🟠 W3C Resets Passwords After HTML Validator Breach
`exploited`

The World Wide Web Consortium reset all account passwords after an attacker broke into its network via a public HTML validator and copied hashed passwords.

**Do:** Reset passwords if you maintain an account on W3C systems.

[The Hacker News](https://thehackernews.com/2026/12/hacker-breaches-w3c-via-critical-html.html) · [BleepingComputer](https://www.bleepingcomputer.com/news/security/w3c-resets-all-account-passwords-after-hackers-breach-its-systems/)

### 🟠 OpenStack meta-operator Privilege Escalation Flaw
`CVE-2026-156546 · CVSS 9.9`

An authenticated user with standard edit or admin rights in one project can create a matching resource that causes the meta-operator to rewrite cluster-wide role bindings and admission webhook configurations.

**Do:** Upgrade OpenStack meta-operator to the latest patched version.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-156546)

### 🟠 Hanko LinkAccount Improper Authentication Flaw
`CVE-2026-157933 · CVSS 9.3`

Hanko before 3.1.0 contains an improper authentication vulnerability in LinkAccount() that skips email verification for OAuth/OIDC logins, allowing account takeover.

**Do:** Upgrade Hanko to version 3.1.0 or later.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-157933)

### 🟠 Multicluster Global Hub Initialization Privilege Escalation
`CVE-2026-158189 · CVSS 9.9`

A tenant-created MulticlusterGlobalHub or MulticlusterGlobalHubAgent can cause ServiceAccounts in the tenant's namespace to receive broad cluster permissions.

**Do:** Upgrade Multicluster Global Hub to a patched version.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-158189)

### 🟠 Agent Sandbox Router Unauthenticated Cross-Namespace Access
`CVE-2026-158192 · CVSS 9.9`

In allow-all configurations, a caller reaching the Agent Sandbox router can name another tenant's sandbox and proxy requests into it, bypassing network isolation.

**Do:** Review and update Agent Sandbox router configurations.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-158192)

### 🟠 OpenAM Groovy Script Sandbox Escape RCE Flaw
`CVE-2026-62261 · CVSS 9.9 · EPSS 0.01`

OpenAM sandboxes Groovy scripts using a runtime-only interceptor, allowing compile-time AST annotations to execute arbitrary code during script validation.

**Do:** Restrict script validation/creation rights and apply patches.

[GitHub Advisory](https://github.com/advisories/GHSA-5hgj-6j53-p729)

### 🟠 UK Labour Party Confirms Member Data Accessed
`exploited`

The UK Labour Party confirmed in an email to members that personal data belonging to members and supporters was compromised in a cyber incident.

**Do:** Notify affected members and review internal access controls.

[The Record](https://therecord.media/uk-labor-party-data-breach)

