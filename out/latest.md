# Security signal: last 7 days

🔴 act now · 🟠 worth knowing

## 2026-12-23

### 🔴 CyberPanel Cloud API OS Command Injection Flaw
`CVE-2026-157164 · CVSS 9.1 · exploited`

usmannasir CyberPanel up to 1.9.1 contains a remote OS command injection vulnerability in the Cloud API highAvailability module. Public exploits are available.

**Do:** Upgrade CyberPanel or restrict access to the Cloud API.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-157164)

### 🟠 Sompo Japan Insurance Breach Exposes 27.57 Million Records
`exploited`

Sompo Japan Insurance confirmed a cybersecurity incident may have exposed up to 27.57 million customer data records.

[BleepingComputer](https://www.bleepingcomputer.com/news/security/insurance-giant-sompo-warns-of-breach-exposing-276-million-records/)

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

### 🟠 Outstatic Media Route Stored XSS Vulnerability
`CVE-2026-158278 · CVSS 9.3`

Outstatic 1.5.0-canary.0 before 2.2.6 has a cross-site scripting vulnerability in the media route that can steal editor sessions and GitHub tokens via crafted files.

**Do:** Upgrade Outstatic to 2.2.6 or later.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-158278)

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

## 2026-12-22

### 🔴 Now exploited: Apple Patches MobileBackup Zero-Day Exploit
`CVE-2026-138442, CVE-2026-145459 · CISA KEV`

Apple released iOS and iPadOS updates addressing CVE-2026-145459 in MobileBackup, suspected of exploitation in targeted attacks via malicious SQLite databases.

**Do:** Update Apple devices to the latest iOS and iPadOS versions.

[The Hacker News](https://thehackernews.com/2026/12/apple-patches-iphone-zero-day.html) · [SecurityWeek](https://www.securityweek.com/apple-resolves-ios-zero-day-linked-to-highly-targeted-attack/) · [BleepingComputer](https://www.bleepingcomputer.com/news/security/apple-patches-mobilebackup-zero-day-flaw-exploited-in-attacks/) · [CISA Advisories](https://www.cisa.gov/news-events/alerts/2026/12/22/cisa-adds-two-known-exploited-vulnerabilities-catalog) · [CISA KEV](https://nvd.nist.gov/vuln/detail/CVE-2026-138442) · [CISA KEV](https://nvd.nist.gov/vuln/detail/CVE-2026-145459)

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

### 🔴 Microsoft Links Ivanti Credential Abuse to Storm-3429
`exploited`

Microsoft disclosed an AI-assisted campaign tracked as Storm-3429 targeting Ivanti service principals and application integrations under Entra ID tenants.

**Do:** Audit Entra ID tenants for unauthorized application integrations and service principal modifications.

[The Hacker News](https://thehackernews.com/2026/12/microsoft-links-ivanti-credential-abuse.html)

### 🟠 PyMilvus PyPI Package Version 3.0.6 Ships With Credential Stealer
`exploited`

Version 3.0.6 of the PyMilvus Python SDK on PyPI was found shipping with a credential stealer via its release pipeline.

**Do:** Audit environments for PyMilvus version 3.0.6 and rotate exposed developer credentials.

[The Hacker News](https://thehackernews.com/2026/12/hackers-abuse-pymilvus-release-pipeline.html)

### 🟠 ClickDimensions Platform Offline After App Secrets Abuse
`exploited`

Marketing automation platform Click took its service offline following unauthorized abuse of customer application secrets across 18 tenants.

**Do:** Rotate customer application secrets and review tenant activity logs if using Click.

[The Hacker News](https://thehackernews.com/2026/12/clickdimensions-takes-platform-offline.html)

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

### 🟠 Red Hat OpenShift AI Privilege Escalation Flaw
`CVE-2026-11599 · CVSS 9.9`

A flaw in Red Hat OpenShift AI odh-model-controller allows users with standard edit permissions to escalate privileges to cluster-admin by setting a malicious URL annotation.

**Do:** Update Red Hat OpenShift AI to the latest patched version.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-11599)

### 🟠 USPS Confirms Cyberattack Claimed by The Cabal Extortion Group
`exploited`

The United States Postal Service confirmed a cyberattack after extortion group The Cabal claimed to have stolen customer, employee, and financial data.

**Do:** Monitor USPS communications and follow internal security advisories if interacting with postal services.

[The Record](https://therecord.media/usps-contained-cyberattack-after-suspicious-activity) · [BleepingComputer](https://www.bleepingcomputer.com/news/security/usps-confirms-cyberattack-after-the-cabal-claims-data-theft/)

### 🟠 Dicker Data Confirms Microsoft Cloud CSP Breach

Dicker Data confirmed that hackers breached its Microsoft Cloud Solution Provider management environments and accessed several tenancies.

**Do:** Audit Microsoft CSP tenancies and review access logs for unauthorized activity.

[BleepingComputer](https://www.bleepingcomputer.com/news/security/hackers-breach-microsoft-cloud-partner-environments-at-dicker-data/)

### 🟠 OpenWrt Patches Critical uhttpd Web Interface Authentication Flaw

OpenWrt released version 25.12.7 to fix a critical vulnerability in uhttpd allowing unauthenticated root command execution.

**Do:** Upgrade OpenWrt to version 25.12.7 immediately.

[The Hacker News](https://thehackernews.com/2026/12/openwrt-patches-13-year-old-router-web.html)

### 🟠 Khoj VNC Default Configuration Remote Root Execution
`CVE-2026-156964 · CVSS 9.8`

Khoj 1.42.0 before 2.0.0 exposes VNC port 5900 with a hard-coded password and passwordless sudo, allowing unauthenticated remote root code execution.

**Do:** Upgrade Khoj to 2.0.0 or later.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-156964)

### 🟠 Guitar Center Discloses Black Friday Payment Card Breach
`exploited`

Guitar Center disclosed a cyberattack on its e-commerce system on November 27 that compromised payment card info for 4.3 million individuals.

**Do:** Monitor payment cards for fraudulent activity and review e-commerce security controls.

[The Record](https://therecord.media/guitar-center-says-credit-cards-stolen-data-breach)

### 🟠 W3C Resets Passwords After HTML Validator Breach
`exploited`

The World Wide Web Consortium reset all account passwords after an attacker broke into its network via a public HTML validator and copied hashed passwords.

**Do:** Reset passwords if you maintain an account on W3C systems.

[The Hacker News](https://thehackernews.com/2026/12/hacker-breaches-w3c-via-critical-html.html)

### 🟠 Cyberattack Disrupst Major Russian Pharmacy Chains
`exploited`

Four major Russian pharmacy chains suspended operations following a suspected cyberattack, disrupting prescription pickups and online orders.

[The Record](https://therecord.media/russia-pharmacies-cyberattack-outage)

### 🟠 AdvancedMD Takes Cloud Platform Offline After Cyberattack
`exploited`

AdvancedMD took its cloud healthcare platform offline after detecting unauthorized activity, impacting US medical practices.

**Do:** Check AdvancedMD status and follow vendor guidance before restoring connectivity.

[SecurityWeek](https://www.securityweek.com/cyberattack-disrupts-healthcare-platform-used-by-65000-us-practitioners/)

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

### 🟠 Ikaros Spring Boot Actuator Missing Authentication
`CVE-2026-156925 · CVSS 9.8`

Ikaros 0.11.0 before 1.2.7 has a missing authentication flaw allowing unauthenticated access to Spring Boot Actuator endpoints, exposing plaintext super-master passwords.

**Do:** Upgrade Ikaros to 1.2.7 or later.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-156925)

### 🟠 SModelS DatabaseServer Eval Injection RCE
`CVE-2026-156935 · CVSS 9.8`

SModelS before 3.3.0 contains an eval injection vulnerability in DatabaseServer.lookUpResult(), allowing unauthenticated attackers to execute code via crafted query packets.

**Do:** Upgrade SModelS to 3.3.0 or later.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-156935)

### 🟠 Redis-commander Missing Authentication Flaw
`CVE-2026-157031 · CVSS 9.8`

Redis-commander 0.7.0 before 1.0.2 has a missing authentication vulnerability in createApp() when SSO JWT is configured without static credentials, allowing full database access.

**Do:** Upgrade Redis-commander to 1.0.2 or later.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-157031)

### 🟠 OpenSign OTP Brute-Force Account Takeover Flaw
`CVE-2026-157032 · CVSS 9.3`

OpenSign before 3.3.1 lacks rate limiting on the AuthLoginAsMail function, allowing attackers to brute-force 4-digit OTPs and take over administrator accounts.

**Do:** Upgrade OpenSign to 3.3.1 or later.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-157032)

### 🟠 UK Labour Party Confirms Member Data Accessed
`exploited`

The UK Labour Party confirmed in an email to members that personal data belonging to members and supporters was compromised in a cyber incident.

**Do:** Notify affected members and review internal access controls.

[The Record](https://therecord.media/uk-labor-party-data-breach)

## 2026-12-21

### 🔴 Keycloak Critical Authentication Bypass Exploit
`exploited`

A critical authentication bypass vulnerability in Keycloak is being actively exploited to hijack user and administrator accounts without passwords or MFA.

**Do:** Apply the latest security patches for Keycloak immediately and monitor for unauthorized administrative logins.

[BleepingComputer](https://www.bleepingcomputer.com/news/security/critical-keycloak-flaw-reportedly-exploited-to-hijack-accounts/)

### 🔴 Ivanti Cloud ITSM Offline After Credential Theft Attack
`exploited`

Ivanti suspended its cloud-hosted IT Service Management service after attackers accessed shared customer credentials, which were then used to target a limited number of customer Microsoft 365 environments.

**Do:** Audit Microsoft 365 environments for unauthorized access and rotate credentials shared with Ivanti Cloud ITSM.

[The Hacker News](https://thehackernews.com/2026/12/ivanti-takes-cloud-itsm-offline-after.html) · [SecurityWeek](https://www.securityweek.com/ivanti-halts-itsm-cloud-in-response-to-ai-assisted-cyberattack/) · [BleepingComputer](https://www.bleepingcomputer.com/news/security/ivanti-suspends-itsm-cloud-environments-after-ai-powered-cyberattack/)

### 🔴 Floci CodeBuild Emulation Privilege Escalation Flaw
`CVE-2026-156316 · CVSS 9.8 · EPSS 0.01`

Floci versions 1.5.10 up to 2.7.0 contain an improper privilege management vulnerability allowing unauthenticated attackers to run privileged build containers and execute commands as root on the Docker host.

**Do:** Upgrade Floci to 2.7.0 or later.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-156316)

### 🟠 Yazio Data Breach Exposes Personal Data of 26.5 Million Users
`exploited`

Calorie-tracking app Yazio suffered a data breach in an internal analytics environment, exposing personal information belonging to over 26 million users.

**Do:** Notify affected users and monitor for credential stuffing or targeted phishing.

[BleepingComputer](https://www.bleepingcomputer.com/news/security/yazio-data-breach-exposes-personal-data-of-265-million-users/) · [SecurityWeek](https://www.securityweek.com/hackers-accessed-data-of-26-5-million-yazio-users/)

### 🟠 ARTEX Framework Targets US Chipmakers and Federal Agencies
`exploited`

A China-linked threat activity is using the ARTEX offensive framework to target U.S. semiconductor manufacturers, federal organizations, and media entities.

**Do:** Monitor networks for indicators associated with the ARTEX framework and review perimeter defenses.

[BleepingComputer](https://www.bleepingcomputer.com/news/security/ai-powered-artex-attacks-target-us-chipmakers-federal-agencies/)

### 🟠 Fake AI Agent Skills on skills.sh Spread Windows Infostealer
`exploited`

Thousands of fake skills flooded the skills.sh coding agent directory to install a Windows information stealer via artificial ranking inflation.

**Do:** Audit AI coding agent skill installations and restrict untrusted third-party skill repositories.

[The Hacker News](https://thehackernews.com/2026/12/nearly-5000-fake-ai-agent-skills-flood.html) · [BleepingComputer](https://www.bleepingcomputer.com/news/security/vercel-removes-9-100-malicious-ai-skills-stealing-windows-credentials/)

### 🟠 Unmerged Pull Requests Execute Malicious Code in Open-Source Builds
`exploited`

Unmerged pull requests on open-source projects including Gemini CLI, Genesis, and tRPC executed malicious code in build environments, exposing test API keys.

**Do:** Audit CI/CD pipeline permissions and restrict build execution on unmerged or untrusted pull requests.

[The Hacker News](https://thehackernews.com/2026/12/attackers-run-malicious-code-in-gemini.html)

### 🟠 mcp-python-interpreter Missing Authentication RCE Vulnerability
`CVE-2026-155815 · CVSS 9.8`

Versions 1.2.4 through 1.2.5 of mcp-python-interpreter contain a missing authentication flaw in the HTTP and SSE transports, exposing the run_python_code tool to unauthenticated remote code execution.

**Do:** Upgrade mcp-python-interpreter beyond 1.2.5 or restrict network binding and enable authentication.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-155815)

### 🟠 OpenPanel Sandbox Escape and Remote Code Execution
`CVE-2026-156530 · CVSS 9.9`

OpenPanel before 3.38.0 contains a sandbox escape vulnerability in the webhook JavaScript template validator, allowing project members with write access to execute host-realm code.

**Do:** Upgrade OpenPanel to 3.38.0 or later.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-156530)

### 🟠 OpenPanel Image Decoding Memory Corruption Flaw
`CVE-2026-156532 · CVSS 9.5`

OpenPanel before 3.16.2 contains a memory corruption vulnerability in image processing endpoints via libvips, allowing remote unauthenticated attackers to execute code in the API container.

**Do:** Upgrade OpenPanel to 3.16.2 or later.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-156532)

### 🟠 Daptin Authentication Bypass via Olric Cache Listener
`CVE-2026-156554 · CVSS 9.8`

Daptin before 0.13.85 contains an authentication bypass vulnerability allowing unauthenticated attackers to impersonate administrators by writing forged tokens to an exposed cache listener.

**Do:** Upgrade Daptin to 0.13.85 or later.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-156554)

### 🟠 Webmin PAM Conversation Authentication Bypass Flaw
`CVE-2026-156569 · CVSS 9.8`

Webmin through 2.680 contains an authentication bypass vulnerability in miniserv's PAM conversation login via whitespace field injection, allowing unauthenticated attackers to gain root sessions and execute OS commands.

**Do:** Upgrade Webmin beyond 2.680.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-156569)

### 🟠 gpt4free Missing Authentication in MCP Endpoint
`CVE-2026-156570 · CVSS 9.8`

gpt4free through 9.2.8 contains a missing authentication vulnerability in the POST /mcp JSON-RPC endpoint, allowing unauthenticated remote attackers to execute shell commands via the shell_execute tool in containerized deployments.

**Do:** Upgrade gpt4free and ensure G4F_API_KEY is configured with safe mode enabled.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-156570)

### 🟠 Google Messages RCS Attachment Zero-Click RCE Vulnerability

A vulnerability in how Google Messages handles incoming RCS attachments allows chained weaknesses to achieve zero-click code execution inside the app on Android devices.

**Do:** Update Google Messages to the latest patched version.

[The Hacker News](https://thehackernews.com/2026/12/researcher-chains-rcs-attachment-flaw.html) · [The Hacker News](https://thehackernews.com/2026/12/shinyhunters-suspect-accused-of.html)

### 🟠 HeadlessX Default Credentials Vulnerability
`CVE-2026-156301 · CVSS 9.8 · EPSS 0.01`

HeadlessX before 2.2.0 exposes PostgreSQL and Redis with default or weak credentials in its Docker Compose stack, allowing unauthenticated attackers to read or alter API keys and job states.

**Do:** Upgrade HeadlessX to 2.2.0 or later and secure database credentials.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-156301)

### 🟠 Floci Lambda Hot-Reload Path Traversal Flaw
`CVE-2026-156317 · CVSS 9.8 · EPSS 0.01`

Floci versions 1.5.8 up to 2.7.0 contain a path traversal vulnerability in Lambda hot-reload, allowing unauthenticated attackers to bind-mount arbitrary host paths and read or write host files.

**Do:** Upgrade Floci to 2.7.0 or later.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-156317)

### 🟠 Silver Fox Threat Group Targets Belarus with ValleyRAT
`exploited`

The Silver Fox threat actor has been observed targeting Belarus via Telegram phishing campaigns to deploy the ValleyRAT remote access trojan.

**Do:** Block known indicators of compromise for ValleyRAT and train users against Telegram-based phishing lures.

[The Hacker News](https://thehackernews.com/2026/12/suspected-silver-fox-hackers-target.html)

### 🟠 Eurostar Discloses Data Breach via Third-Party Supplier

European railway operator Eurostar disclosed a data breach affecting customer personal and travel information following a security incident at a third-party software provider.

[BleepingComputer](https://www.bleepingcomputer.com/news/security/european-railway-operator-eurostar-discloses-data-breach/) · [The Record](https://therecord.media/eurostar-cyberattack-europe-trains)

### 🟠 Coinbase Customer KYC Data Exposed via AU10TIX Breach
`exploited`

Cryptocurrency exchange Coinbase reported that attackers who breached identity verification provider AU10TIX stole customer KYC verification information.

[BleepingComputer](https://www.bleepingcomputer.com/news/security/coinbase-data-breach-exposes-customer-kyc-verification-information/) · [BleepingComputer](https://www.bleepingcomputer.com/news/security/coinbase-discloses-vendor-data-breach-exposing-kyc-verification-info/)

### 🟠 Nestlé Data Breach Exposes Over 1 Million Accounts
`exploited`

Attackers breached Swiss food and beverage giant Nestlé, stealing email addresses and personal information of more than 1 million accounts.

[BleepingComputer](https://www.bleepingcomputer.com/news/security/nestl-data-breach-exposed-information-of-1-million-accounts/) · [SecurityWeek](https://www.securityweek.com/1-million-email-addresses-exposed-in-nestle-data-breach/)

### 🟠 Cyberattack Disrupts Libyan State-Owned Telecom LTT
`exploited`

Libya Telecom and Technology (LTT) suffered a cyberattack disrupting government and public telecommunication services.

[The Record](https://therecord.media/libya-telecommunications-ltt-cyberattack-websites-disrupted)

### 🟠 HM Revenue and Customs Discloses 2023 Breach Impacting 8.5 Million
`exploited`

British tax agency HMRC disclosed a 2023 data breach affecting 8.5 million people caused by an unpatched Oracle WebLogic vulnerability.

**Do:** Ensure all Oracle WebLogic instances and enterprise software are fully patched against known vulnerabilities.

[SecurityWeek](https://www.securityweek.com/british-tax-agency-data-breach-impacts-8-5-million/) · [The Record](https://therecord.media/hmrc-denies-cover-up-amid-breach-criticism)

### 🟠 Guard Core Authentication Bypass Vulnerability
`CVE-2026-156537 · CVSS 9.3`

Guard Core before 3.13.0 contains an authentication bypass vulnerability where validate_auth_header accepts any Bearer or Basic prefixed value without validation, allowing unauthenticated access to protected endpoints.

**Do:** Upgrade Guard Core to 3.13.0 or later.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-156537)

### 🟠 Alerta Missing Authorization in Permission Decorator
`CVE-2026-156577 · CVSS 9.8`

Alerta 8.6.0 before 9.1.1 contains a missing authorization vulnerability allowing unauthenticated attackers to reach write and admin API routes, list users, and reset administrator passwords when specific options are enabled.

**Do:** Upgrade Alerta to 9.1.1 or later.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-156577)

## 2026-12-20

### 🔴 xoa-updater Unauthenticated WebSocket RCE Flaw
`CVE-2026-91974 · CVSS 9.8 · EPSS 0.01`

xoa-updater before 0.53.0 lacks authentication on the /api/updater WebSocket endpoint, allowing unauthenticated attackers to execute arbitrary code as root.

**Do:** Upgrade xoa-updater to version 0.53.0 or later.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-91974)

### 🟠 IBM TRIRIGA Application Platform Deserialization RCE
`CVE-2026-108370 · CVSS 9.8 · EPSS 0.01`

IBM TRIRIGA Application Platform 5.0.0 through 5.0.10 allows unauthenticated remote code execution due to deserialization of untrusted data.

**Do:** Apply available vendor patches or updates for IBM TRIRIGA Application Platform 5.0.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-108370)

### 🟠 Oracle OpenGrok Unauthenticated Takeover Vulnerability
`CVE-2026-127465 · CVSS 9.8 · EPSS 0.01`

Oracle OpenGrok version 1.15.0 contains an easily exploitable vulnerability allowing unauthenticated network attackers to completely take over the application.

**Do:** Upgrade Oracle OpenGrok to a patched version.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-127465)

### 🟠 Wallos Database Information Disclosure Vulnerability
`CVE-2026-156015 · CVSS 9.3 · EPSS 0.01`

Wallos before 5.11.3 allows unauthenticated attackers to download the SQLite database containing sensitive credentials and password hashes on Apache deployments.

**Do:** Upgrade Wallos to 5.11.3 or later and secure the web root configuration.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-156015)

### 🟠 Grokability Snipe-IT Remote User Auth Bypass
`CVE-2026-156125 · CVSS 9.8 · EPSS 0.01`

Grokability Snipe-IT before 8.8.1 contains an authentication bypass in LoginController::loginViaRemoteUser allowing unauthenticated attackers to hijack superuser sessions by spoofing HTTP headers.

**Do:** Upgrade Snipe-IT to version 8.8.1 or later.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-156125)

### 🟠 AVideo Socket Callback XSS Vulnerability
`CVE-2026-156043 · CVSS 9.3 · EPSS 0.00`

AVideo before 29.11.0 contains an XSS vulnerability via socket-callback escaping sanitizers failing to handle arrays and double quotes, allowing unauthenticated attackers to execute JavaScript.

**Do:** Upgrade AVideo to version 29.11.0 or later.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-156043)

### 🟠 AVideo WebSocket XSS Account Takeover Flaw
`CVE-2026-156044 · CVSS 9.3 · EPSS 0.01`

AVideo before 29.11.0 contains an XSS flaw via anonymous socket clients relaying forged live-on callback messages, enabling account takeover.

**Do:** Upgrade AVideo to version 29.11.0 or later.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-156044)

### 🟠 ToolJet SSRF Denylist Bypass via IPv6 Literals
`CVE-2026-156112 · CVSS 9.3 · EPSS 0.00`

ToolJet before 4.0.6-LTS contains an SSRF denylist bypass in validateUrlForSSRF, allowing attackers to reach internal loopback services and cloud metadata credentials using bracketed IPv6 literals.

**Do:** Upgrade ToolJet to version 4.0.6-LTS or later.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-156112)

### 🟠 IBM Financial Transaction Manager XSS Flaw
`CVE-2026-18088 · CVSS 9.3 · EPSS 0.00`

IBM Financial Transaction Manager versions 4.0.6.0 through 4.0.11.2 contain a cross-site scripting vulnerability allowing remote information disclosure and unauthorized actions.

**Do:** Apply the latest iFix or update provided by IBM for FTM.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-18088)

## 2026-12-19

### 🟠 LinkPi ENC1 Missing Authentication Remote Command Injection
`CVE-2026-155911 · CVSS 9.8`

LinkPi ENC1 builds 20231130 through 20260930 contain a missing authentication flaw in /link/relay.php allowing unauthenticated attackers to execute shell commands as root.

**Do:** Restrict network access to LinkPi ENC1 management interfaces and apply vendor firmware updates.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-155911)

### 🟠 LinkPi ENC1 Unauthenticated OS Command Injection
`CVE-2026-155912 · CVSS 9.8`

LinkPi ENC1 firmware builds 20260731 through 20260930 contain an unauthenticated OS command injection vulnerability in /link/upgrade.php allowing root command execution.

**Do:** Restrict network access to LinkPi ENC1 interfaces and apply vendor firmware updates.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-155912)

### 🟠 Fake fixes in GitHub issues push malware via PowerShell
`exploited`

Threat actors are replying to GitHub bug reports in OpenAI Codex, Anthropic Claude Code, and other repositories with fake fixes that trick users into running PowerShell malware.

**Do:** Warn developers not to execute untrusted PowerShell scripts or commands suggested in GitHub issue comments.

[BleepingComputer](https://www.bleepingcomputer.com/news/security/fake-fixes-in-openai-codex-claude-code-github-issues-push-malware/)

### 🟠 FreshBooks and State Department Take Systems Offline Due to Incidents

FreshBooks took its cloud accounting platform offline following a security threat, while the State Department disconnected systems amid a cybersecurity investigation.

**Do:** Monitor affected vendor status pages and check internal audit logs for unauthorized access.

[Ars Technica](https://arstechnica.com/gadgets/2026/12/state-department-takes-systems-offline-amid-cybersecurity-investigation/) · [BleepingComputer](https://www.bleepingcomputer.com/news/security/freshbooks-takes-accounting-platform-offline-after-security-threat/)

### 🟠 Quest Diagnostics Data Breach Exposes 2.45 Million Patient Records
`exploited`

Quest Diagnostics confirmed a data breach impacting approximately 2.45 million individuals, exposing personal and medical information.

**Do:** Notify potentially impacted individuals and review internal access controls.

[BleepingComputer](https://www.bleepingcomputer.com/news/security/quest-diagnostics-breach-exposes-health-data-of-245-million-patients/) · [SecurityWeek](https://www.securityweek.com/guitar-center-data-breach-hits-nearly-4-4-million-people/) · [SecurityWeek](https://www.securityweek.com/quest-diagnostics-data-breach-impacts-2-45-million-people/) · [The Record](https://therecord.media/quest-cyberattack-data-sec)

### 🟠 IBM Netezza Appliance CallHome and NPS Format String RCE
`CVE-2026-128891 · CVSS 9.8`

IBM Netezza Appliance CallHome, NPS, and Cyclops contain a format string vulnerability allowing remote code execution due to an unbounded '%s' placeholder.

**Do:** Apply available patches or updates provided by IBM for Netezza appliances.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-128891)

### 🟠 Agenta Default Credentials Admin Takeover Flaw
`CVE-2026-155908 · CVSS 9.8`

Agenta before 0.133.2 contains a default credentials vulnerability allowing unauthenticated remote attackers to gain administrator access when AGENTA_AUTH_KEY is unset.

**Do:** Upgrade Agenta to version 0.133.2 or later and ensure AGENTA_AUTH_KEY is properly configured.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-155908)

### 🟠 llama.cpp Out-of-Bounds Read and Write Vulnerability
`CVE-2026-155920 · CVSS 9.8`

llama.cpp builds b12658 through b13467 contain an out-of-bounds read and write vulnerability in deserialize_tensor() allowing attackers to read and write server process memory.

**Do:** Update llama.cpp beyond build b13467.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-155920)

### 🟠 Konami data breach exposes up to 2.24 million accounts
`exploited`

Konami disclosed a data breach affecting up to 2.24 million accounts dating back to 2003 on its online store, Konami Style.

[BleepingComputer](https://www.bleepingcomputer.com/news/security/konami-breach-impacts-up-to-224-million-accounts-dating-back-to-2003/) · [SecurityWeek](https://www.securityweek.com/konami-data-breach-may-affect-2-2-million-records/)

## 2026-12-18

### 🔴 SonicWall SMA 1000 Auth Bypass Exploited in the Wild (CVE-2026-152654)
`CVE-2026-152654 · exploited`

A critical authentication bypass in the management REST API of SonicWall SMA 1000 Series appliances is suspected of being exploited in the wild.

**Do:** Apply the latest security updates provided by SonicWall immediately.

[The Hacker News](https://thehackernews.com/2026/12/sonicwall-warns-of-suspected.html) · [BleepingComputer](https://www.bleepingcomputer.com/news/security/sonicwall-warns-of-critical-sma1000-flaw-targeted-in-attacks/) · [SecurityWeek](https://www.securityweek.com/sonicwall-fixes-sma-1000-flaw-after-suspected-attacks/)

### 🔴 ServiceNow AI Platform Critical Sandbox Escape RCE (CVE-2026-138442)
`CVE-2026-138442 · exploited`

A critical sandbox escape vulnerability in the ServiceNow AI Platform allows unauthenticated users to execute arbitrary code. Exploitation has been observed.

**Do:** Apply ServiceNow security updates immediately.

[The Hacker News](https://thehackernews.com/2026/12/critical-servicenow-ai-platform-bug.html)

### 🔴 LiteLLM Proxy Flaws Enable Admin Takeover and API Key Theft

Vulnerabilities in open-source AI gateway LiteLLM allow callers with any valid key to gain full administrative control and read stored AI provider and master keys.

**Do:** Review LiteLLM advisories and apply available patches immediately.

[The Hacker News](https://thehackernews.com/2026/12/critical-litellm-proxy-flaws-enable.html)

### 🔴 Linksys LN1400, MBE7000, MX6200 JNAP Command Injection
`CVE-2026-155219 · CVSS 9.1 · exploited`

A remote OS command injection vulnerability in setup.lua of Linksys LN1400, MBE7000 and MX6200 version 1.0.14 via JNAP StopBlinkingNodeLed has a public exploit.

**Do:** Apply vendor patches or restrict management access on affected Linksys routers.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-155219)

### 🔴 CVE-2026-152070: Acronis Backup Improper Authorization Vulnerability
`CVE-2026-146857, CVE-2026-146859, CVE-2026-146868, CVE-2026-146879 … · EPSS 0.00 · CISA KEV`

Acronis Backup plugin for cPanel & WHM contains an improper authorization vulnerability in the system log collectioon that allows for local privilege escalation. Required action: Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see U

**Do:** Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

[CISA KEV](https://nvd.nist.gov/vuln/detail/CVE-2026-152070) · [CISA Advisories](https://www.cisa.gov/news-events/alerts/2026/12/18/cisa-adds-10-known-exploited-vulnerabilities-catalog)

### 🔴 CVE-2026-152079: Acronis Backup OS Command Injection Vulnerability
`CVE-2026-152079 · EPSS 0.01 · CISA KEV`

Acronis Backup plugin for cPanel & WHM contains an OS command injection vulnerability that allows for local privilege escalation. Required action: Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes).

**Do:** Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

[CISA KEV](https://nvd.nist.gov/vuln/detail/CVE-2026-152079)

### 🔴 Hackers Exploit Eight Mitel MiCollab and MiVoice Flaws, Including Critical RCE Bugs
`CVE-2026-146888 · CISA KEV`

Mitel on Thursday confirmed that threat actors are exploiting eight vulnerabilities in MiCollab and MiVoice Business Solution Virtual Instance (MiVB SVI), days after it released an updated hardening script to help customers mitigate their exposure. The list of exploited vulnerabilities is below - CVE-2026-146888 (CVSS score: 9.0) - A command injection vulnerability in the Audio, Web and

**Do:** Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

[The Hacker News](https://thehackernews.com/2026/12/hackers-exploit-eight-mitel-micollab.html) · [CISA KEV](https://nvd.nist.gov/vuln/detail/CVE-2026-146888) · [SecurityWeek](https://www.securityweek.com/mitel-details-eight-exploited-micollab-flaws-as-cisa-sounds-alarm/)

### 🔴 CVE-2026-146879: Mitel MiCollab Use of Hard-coded Credentials Vulnerability
`CVE-2026-146879 · CISA KEV`

Mitel MiCollab contains a use of hard-coded credentials vulnerability in the Audio, Web and Video Conferencing (AWV) component that could allow an unauthenticated remote attacker to gain unauthorized access to conferencing functionality due to embedded service account credentials. Successful exploitation could allow an attacker to create and schedule conferences, resulting in unauthorized use of c

**Do:** Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

[CISA KEV](https://nvd.nist.gov/vuln/detail/CVE-2026-146879)

### 🔴 CVE-2026-146868: Mitel MiCollab and MiVoice Unrestricted Upload of File with Dangerous Type Vulnerability
`CVE-2026-146868 · CISA KEV`

Mitel MiCollab and MiVoice Business Solution Virtual Instance (MiVB SVI) contain an unrestricted upload of file with dangerous type vulnerability in the MiCollab Client Service component that could allow an authenticated remote attacker to upload a specially crafted file due to insufficient validation of uploaded content. Successful exploitation could allow arbitrary code execution in the context 

**Do:** Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

[CISA KEV](https://nvd.nist.gov/vuln/detail/CVE-2026-146868)

### 🔴 CVE-2026-146859: Mitel MiCollab OS Command Injection Vulnerability
`CVE-2026-146859 · CISA KEV`

Mitel MiCollab contains an OS command injection vulnerability in the Audio, Web and Video Conferencing (AWV) component that could allow an authenticated remote attacker with administrative privileges to execute arbitrary commands within the context of the system due to improper handling of user-controlled input. Successful exploitation could allow remote code execution, potentially impacting the c

**Do:** Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

[CISA KEV](https://nvd.nist.gov/vuln/detail/CVE-2026-146859)

### 🔴 CVE-2026-146857: Mitel MiCollab SQL Injection Vulnerability
`CVE-2026-146857 · CISA KEV`

Mitel MiCollab contains a SQL injection vulnerability in the Audio, Web and Video Conferencing (AWV) component that could allow an authenticated remote attacker with administrative privileges to conduct a SQL injection attack due to insufficient input validation. Successful exploitation could allow an attacker to execute arbitrary operating system commands, potentially impacting the confidentialit

**Do:** Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

[CISA KEV](https://nvd.nist.gov/vuln/detail/CVE-2026-146857)

### 🔴 CVE-2026-155117: Mitel MiCollab Untrusted Search Path Vulnerability
`CVE-2026-155117 · CISA KEV`

Mitel MiCollab contains an untrusted search path vulnerability in the NuPoint Unified Messaging (NPM) component that could allow an authenticated local attacker to execute arbitrary commands with elevated privileges due to improper validation of externally supplied configuration files. Required action: Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26

**Do:** Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

[CISA KEV](https://nvd.nist.gov/vuln/detail/CVE-2026-155117)

### 🔴 CVE-2026-155111: Mitel MiCollab Initialization of a Resource with an Insecure Default Vulnerability
`CVE-2026-155111 · CISA KEV`

Mitel MiCollab contains an initialization of a resource with an insecure default vulnerability in the Audio, Web and Video Conferencing (AWV) component that could allow an unauthenticated attacker to execute pre-staged malicious content due to an insecure web server configuration. Successful exploitation could allow arbitrary code execution in the context of the web server, potentially resulting i

**Do:** Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

[CISA KEV](https://nvd.nist.gov/vuln/detail/CVE-2026-155111)

### 🔴 CVE-2026-155112: Mitel MiCollab OS Command Injection Vulnerability
`CVE-2026-155112 · CISA KEV`

Mitel MiCollab contains an OS command injection vulnerability in the Audio, Web and Video Conferencing (AWV) component that could allow an authenticated attacker to execute arbitrary commands within the context of the system due to insufficient parameter sanitization. Successful exploitation could allow the attacker to achieve remote code execution, impacting the confidentiality, integrity, and av

**Do:** Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

[CISA KEV](https://nvd.nist.gov/vuln/detail/CVE-2026-155112)

### 🟠 Deloitte Data Breach Exposes Payroll Info of 390,000 Employees
`exploited`

Accounting firm Deloitte revealed that attackers stole payroll data of nearly 390,000 employees during a September security breach.

[BleepingComputer](https://www.bleepingcomputer.com/news/security/deloitte-breach-exposed-payroll-data-of-nearly-390-000-employees/)

### 🟠 Polish Energy Giants Orlen and Tauron Report Cyberattacks
`exploited`

Polish energy companies Orlen and Tauron reported disruptive cyberattacks and data breach investigations.

[The Record](https://therecord.media/poland-orlen-tauron-cyber-incidents-disruptions)

### 🟠 Broadcom VMware Critical Heap Out-of-Bounds RCE Flaws
`CVE-2026-149556`

Broadcom released updates for 13 vulnerabilities in VMware ESX, vCenter, Workstation, Fusion, and Remote Console, including critical heap out-of-bounds memory access issues allowing arbitrary code execution.

**Do:** Apply VMware patches across affected ESX, vCenter, and virtualization products.

[The Hacker News](https://thehackernews.com/2026/12/four-critical-vmware-flaws-could-enable.html)

### 🟠 Acronis Backup Plugin for cPanel PrivEsc Exploited in Attacks
`exploited`

Attackers exploited two high-severity privilege escalation flaws in the Acronis Backup plugin for cPanel & WHM in targeted attacks. Update to build 1.9.3.1039.

**Do:** Upgrade the Acronis Backup plugin for cPanel to version 1.9.3.1039 or later.

[The Hacker News](https://thehackernews.com/2026/12/hackers-exploit-two-more-acronis-backup.html) · [The Hacker News](https://thehackernews.com/2026/12/hackers-exploit-two-acronis-backup.html) · [SecurityWeek](https://www.securityweek.com/fresh-acronis-cpanel-backup-plugin-flaws-exploited-in-attacks/)

### 🟠 Red Hat OpenShift Logging Operator Privilege Escalation (CVE-2026-154329)
`CVE-2026-154329 · CVSS 9.9 · EPSS 0.01`

A privilege escalation vulnerability in the Red Hat OpenShift Logging Operator allows tenant users to bind the cluster-wide metadata-reader ClusterRole via custom resources. The issue is resolved in updated operator releases.

**Do:** Upgrade Red Hat OpenShift Logging Operator to the latest patched version.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-154329)

### 🟠 ZITADEL Management API Privilege Escalation (CVE-2026-155594)
`CVE-2026-155594 · CVSS 9.9`

ZITADEL 4.2.0 before 4.20.8 fails to validate project-scoped roles in the Management API V1 project-creation endpoint, allowing organization creators to assign themselves IAM_OWNER or SYSTEM_OWNER roles.

**Do:** Upgrade ZITADEL to version 4.20.8 or later.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-155594)

### 🟠 ZITADEL User Impersonation Privilege Escalation (CVE-2026-155597)
`CVE-2026-155597 · CVSS 9.6`

ZITADEL versions 4.15.2 before 4.20.8 contain a privilege escalation flaw allowing organization administrators to impersonate users across organizations by specifying arbitrary user IDs.

**Do:** Upgrade ZITADEL to version 4.20.8 or later.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-155597)

### 🟠 Microsoft Dataverse SQL Injection Privilege Escalation
`CVE-2026-122186 · CVSS 9.3`

An SQL injection vulnerability in Microsoft Dataverse allows an unauthorized attacker to elevate privileges over a network.

**Do:** Apply the latest security updates from Microsoft for Dataverse.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-122186)

### 🟠 Microsoft Purview Authentication Bypass Privilege Escalation
`CVE-2026-125148 · CVSS 9.8`

An authentication bypass by spoofing in Microsoft Purview allows an unauthorized attacker to elevate privileges over a network.

**Do:** Apply the latest security updates from Microsoft for Purview.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-125148)

### 🟠 DrayTek Vigor2960 Heap-Based Buffer Overflow
`CVE-2026-155178 · CVSS 9.9`

A heap-based buffer overflow in DrayTek Vigor2960 version 1.5.1.6 allows remote attackers to execute arbitrary code via the app_guest_export function. Public exploits are available.

**Do:** Upgrade DrayTek Vigor2960 to version 1.5.1.7 or later.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-155178)

### 🟠 DrayTek Vigor2960 Command Injection Flaw
`CVE-2026-155181 · CVSS 9.9`

A command injection vulnerability in DrayTek Vigor2960 version 1.5.1.6 allows remote code execution via the doAPMUpload function. Public exploits are available.

**Do:** Upgrade DrayTek Vigor2960 to version 1.5.1.7 or later.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-155181)

### 🟠 DrayTek Vigor2960 OS Command Injection in cvmupload
`CVE-2026-155182 · CVSS 9.9`

An OS command injection vulnerability in DrayTek Vigor2960 version 1.5.1.6 allows remote attackers to execute code via the cvmupload component. Public exploits are available.

**Do:** Upgrade DrayTek Vigor2960 to version 1.5.1.7 or later.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-155182)

### 🟠 DrayTek Vigor2960 Remote Command Injection
`CVE-2026-155183 · CVSS 9.1`

A command injection vulnerability in DrayTek Vigor2960 up to version 1.5.1.6 allows remote code execution via manipulation of the mac_addr argument. Public exploits are available.

**Do:** Upgrade DrayTek Vigor2960 to version 1.5.1.7 or later.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-155183)

### 🟠 1Password Incident: Fake Job Interview Leads to Data Theft
`exploited`

Attackers used a stolen developer token from a compromised personal computer to access customer account records. Encrypted vaults and keys were not accessed.

**Do:** Review internal developer onboarding and endpoint security controls against social engineering campaigns.

[The Hacker News](https://thehackernews.com/2026/12/1password-hack-began-with-fake-job.html) · [BleepingComputer](https://www.bleepingcomputer.com/news/security/1password-links-november-security-breach-to-fake-job-interview/) · [The Record](https://therecord.media/fbi-warns-of-fake-cita-lab-company-operating-as-north-korean-front) · [SecurityWeek](https://www.securityweek.com/fake-job-interview-led-to-1password-data-breach/)

### 🟠 Microsoft Security Scan Triggers Multi-Region Azure Storage Outage

An internal Microsoft security scan exposed a dormant Host Agent bug, causing Azure Storage servers to go offline across multiple regions.

[SecurityWeek](https://www.securityweek.com/microsoft-security-scan-triggered-major-azure-outage/)

### 🟠 Apache Traffic Server Patches 39 Vulnerabilities Including CVSS 10.0 Flaws

The Apache Software Foundation fixed 39 security flaws in Apache Traffic Server caching proxy, including critical request-smuggling and access-bypass issues in versions 9.2.17 and 10.2.2.

**Do:** Upgrade Apache Traffic Server to version 9.2.17 or 10.2.2.

[The Hacker News](https://thehackernews.com/2026/12/apache-traffic-server-patches-39.html) · [SecurityWeek](https://www.securityweek.com/max-severity-vulnerabilities-patched-in-apache-traffic-server/)

### 🟠 Wave of Cyber Incidents Hits Over 20 UK Brands via Shared Suppliers
`exploited`

At least 22 brands in Britain reported data breaches over a 10-day period, impacting customer personal data via shared technology suppliers.

[The Record](https://therecord.media/british-brands-report-wave-of-christmas-breaches)

### 🟠 Iranian Hackers Use Fake Think-Tank Sites to Deliver Backdoors
`exploited`

Suspected Iranian threat actors leveraged fake Atlantic Council and CBS News web pages to distribute macOS and Windows backdoors targeting experts.

[The Hacker News](https://thehackernews.com/2026/12/suspected-iranian-hackers-use-fake.html)

### 🟠 UK ICO Reprimands HMRC Over Unpatched Oracle WebLogic Flaw
`CVE-2017-10271 · EPSS 1.00 · CISA KEV`



[The Record](https://therecord.media/british-tax-agency-hacked-and-never-told-victims)

### 🟠 EticSoft SanalPosPRO PrestaShop Auth Bypass (CVE-2026-138673)
`CVE-2026-138673 · CVSS 9.8`

A missing authentication vulnerability in the EticSoft SanalPosPRO PrestaShop Payment Module (versions 10.1.0 before 10.1.1) allows unauthenticated authentication bypass.

**Do:** Update SanalPosPRO PrestaShop Payment Module to version 10.1.1 or later.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-138673)

### 🟠 GuruxDLMS.c IPv6 Heap Buffer Overflow (CVE-2026-155634)
`CVE-2026-155634 · CVSS 9.1`

GuruxDLMS.c before 9.0.2608.1701 contains a heap-based buffer overflow in cosem_copyIP6Address() allowing remote unauthenticated attackers to crash the application via oversized IPv6 addresses.

**Do:** Update GuruxDLMS.c to version 9.0.2608.1701 or later.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-155634)

### 🟠 GuruxDLMS.c Out-of-Bounds Write (CVE-2026-155680)
`CVE-2026-155680 · CVSS 9.1`

GuruxDLMS.c before 9.0.2608.1701 contains an out-of-bounds write vulnerability in apdu_parsePDU() allowing remote unauthenticated attackers to overwrite security state via crafted AARQ requests.

**Do:** Update GuruxDLMS.c to version 9.0.2608.1701 or later.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-155680)

### 🟠 Polish energy giants hit by cyberattacks disrupting gas station sales

Two major Polish energy firms, Orlen and Tauron, have been hit by cyberattacks that disrupted operations and may have compromised data. [...]

[BleepingComputer](https://www.bleepingcomputer.com/news/security/polish-energy-giants-hit-by-cyberattacks-disrupting-gas-station-sales/)

### 🟠 New Rust-Based SUOMIRAT Backdoor With Worming Capabilities Deployed via ClickFix Attacks

ClickFix social engineering lures served on compromised WordPress sites and delivered via the KongTuke traffic distribution system (TDS) are being used to deploy a new Rust-based backdoor called SUOMIRAT. "SUOMIRAT is delivered as a malicious loader DLL that decrypts, decompresses, and manually maps an embedded Rust agent into memory," Elastic Security Labs researchers Daniel Stepanic and Jia

[The Hacker News](https://thehackernews.com/2026/12/new-rust-based-suomirat-backdoor-with.html)

## 2026-12-17

### 🔴 CISA KEV: PingAM, Barracuda ESG, and Drupal Core Exploited
`CVE-2026-133146, CVE-2026-151754, CVE-2026-154269 · CVSS 9.8 · EPSS 0.01 · CISA KEV`

CISA added three actively exploited vulnerabilities to its KEV catalog, including Ping Identity PingAM (CVE-2026-133146), Barracuda Email Security Gateway OS command injection (CVE-2026-151754), and Drupal Core missing authorization (CVE-2026-154269).

**Do:** Review CISA KEV and apply vendor patches immediately for PingAM, Barracuda ESG, and Drupal Core.

[CISA Advisories](https://www.cisa.gov/news-events/alerts/2026/12/17/cisa-adds-three-known-exploited-vulnerabilities-catalog) · [CISA KEV](https://nvd.nist.gov/vuln/detail/CVE-2026-151754) · [CISA KEV](https://nvd.nist.gov/vuln/detail/CVE-2026-154269) · [CISA KEV](https://nvd.nist.gov/vuln/detail/CVE-2026-133146) · [The Hacker News](https://thehackernews.com/2026/12/cisa-flags-21-flaws-under-active-attack.html) · [SecurityWeek](https://www.securityweek.com/barracuda-warns-of-third-exploited-esg-vulnerability-since-november/) · [BleepingComputer](https://www.bleepingcomputer.com/news/security/barracuda-patches-security-gateway-zero-day-exploited-in-attacks/) · [SecurityWeek](https://www.securityweek.com/second-anthropic-found-drupal-flaw-comes-under-attack/) · [SecurityWeek](https://www.securityweek.com/critical-ping-identity-vulnerability-exploited-in-attacks/)

### 🔴 US Department of Justice Emergency System Breached
`exploited`

Hackers breached the US Department of Justice emergency communications system, exfiltrating employee phone numbers and text communications. The attack exploited the NemesIIS vulnerability using AI-assisted tools.

**Do:** Investigate systems for NemesIIS exposure and monitor for AI-assisted attacks.

[BleepingComputer](https://www.bleepingcomputer.com/news/security/us-justice-department-confirms-cyberattack-amid-ai-hacking-wave/) · [The Hacker News](https://thehackernews.com/2026/12/hackers-breach-us-justice-department.html) · [SecurityWeek](https://www.securityweek.com/us-justice-department-reportedly-hacked-via-nemesiis-vulnerability/)

### 🔴 Node.js 26 JSON.parse Critical RCE Vulnerability
`exploited`

A critical flaw in the built-in JSON.parse() function in Node.js 26 allows unauthenticated remote code execution. The Node.js project urges users to upgrade to version 26.15.1.

**Do:** Upgrade Node.js 26 to version 26.15.1 immediately and restart applications.

[The Hacker News](https://thehackernews.com/2026/12/critical-nodejs-26-jsonparse-flaw-could.html)

### 🔴 Barracuda Email Security Gateway Critical Flaw Exploited in Wild
`exploited`

Attackers exploited a critical OS command injection flaw in Barracuda Email Security Gateway appliances to gain root access, install persistence, and erase logs.

**Do:** Apply Barracuda patches and audit ESG appliances for unauthorized root access and log tampering.

[The Hacker News](https://thehackernews.com/2026/12/hackers-exploit-critical-barracuda-flaw.html)

### 🔴 Redis Development Infrastructure Breached, Customer Backups Exposed
`exploited`

Redis disclosed a security breach where attackers compromised development credentials, pushed malicious workflows, and gained unauthorized access to customer database backup infrastructure.

**Do:** Review Redis access logs and rotate credentials if interacting with affected Redis infrastructure.

[SecurityWeek](https://www.securityweek.com/redis-development-systems-hacked-customer-data-exposed/) · [BleepingComputer](https://www.bleepingcomputer.com/news/security/redis-suffers-security-breach-exposing-customer-database-backups/)

### 🔴 Candiru-Linked Zero-Click WeChat Android Exploit Discovered
`exploited`

Researchers reconstructed a zero-click exploit linked to spyware vendor Candiru that achieved RCE on Android via malicious WeChat friend requests. Tencent patched the underlying vulnerabilities in October.

**Do:** Ensure WeChat for Android is updated to the latest version.

[The Hacker News](https://thehackernews.com/2026/12/candiru-linked-wechat-exploit-enabled.html) · [The Record](https://therecord.media/spyware-maker-candiru-developed-zero-click-exploit-targeting-wechat)

### 🔴 Landray OA Unauthenticated RCE Exploited in the Wild (CVE-2022-51036)
`CVE-2022-51036 · CVSS 9.8 · exploited`

Landray OA contains an unauthenticated RCE flaw in the /data/sys-common/treexml.tmpl endpoint via the s_bean parameter. Shadowserver observed active exploitation in the wild.

**Do:** Apply patches or restrict access to Landray OA endpoints.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2022-51036)

### 🟠 Canada Alberta Province Reports Cyberattack Exposing 5 Million Citizens
`exploited`

The Canadian province of Alberta announced that personal information belonging to more than five million residents was stolen during a recent cyberattack.

**Do:** Monitor accounts and credit reports if residing in Alberta.

[The Record](https://therecord.media/canada-alberta-cyberattack-data)

### 🟠 Abbott Data Breach Impacts 14.5 Million Individuals
`exploited`

Abbott has begun notifying 14.5 million individuals affected by a cyberattack on its Cancer Diagnostics business (formerly Exact Sciences).

**Do:** Review notification letters and monitor credit reports.

[SecurityWeek](https://www.securityweek.com/abbott-data-breach-reportedly-impacts-14-5-million-people/)

### 🟠 PHP Apache Module Critical Remote Code Execution Flaws

PHP patched 15 security flaws, including two critical RCE vulnerabilities in its Apache module dating back to 2003 and 2005.

**Do:** Upgrade PHP to the latest supported patched versions.

[The Hacker News](https://thehackernews.com/2026/12/php-patches-four-potential-rce-flaws.html) · [BleepingComputer](https://www.bleepingcomputer.com/news/security/php-fixes-two-critical-rce-flaws-in-apache-mod-php/) · [SecurityWeek](https://www.securityweek.com/php-security-updates-resolve-critical-code-execution-vulnerabilities/) · [The Hacker News](https://thehackernews.com/2026/12/to-me-my-php-admins-get-ready-for.html)

### 🟠 Drupal Core JSON:API Restricted Data Exposure Exploited
`exploited`

A critical vulnerability in Drupal's core JSON:API module is actively exploited in the wild to expose restricted site data. Fixed versions are available for supported branches and Drupal 10.

**Do:** Upgrade Drupal to the latest patched versions across all supported branches.

[The Hacker News](https://thehackernews.com/2026/12/drupal-warns-of-actively-exploited.html)

### 🟠 MONAILabel Path Traversal Arbitrary File Write
`CVE-2026-133968 · CVSS 9.3 · EPSS 0.78 · CISA KEV`



[GitHub Advisory](https://github.com/advisories/GHSA-qc22-rmgc-vg94)

### 🟠 HestiaCP Web Domain Proxy OS Command Injection (CVE-2026-154143)
`CVE-2026-154143 · CVSS 9.9`

HestiaCP up to 1.10.5 contains an OS command injection vulnerability in the Web Domain Proxy component via the v_proxy_ext argument. Public exploits are available.

**Do:** Upgrade HestiaCP to version 1.10.6 or later.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-154143)

### 🟠 DPS Telecom NetGuardian832-G5 Multiple Critical Flaws
`CVE-2026-134590, CVE-2026-134906, CVE-2026-134911, CVE-2026-140328 …`

DPS Telecom NetGuardian832-G5 versions v5.0B through v5.6I.0093 suffer from multiple vulnerabilities including stack-based buffer overflows, allowing full device takeover.

**Do:** Apply vendor firmware updates for NetGuardian832-G5.

[CISA Advisories](https://www.cisa.gov/news-events/ics-advisories/icsa-26-351-02)

### 🟠 Crebri Technologies ERP Account Takeover Flaw (CVE-2026-147536)
`CVE-2026-147536`

All versions of Crebri Technologies ERP contain a weak password recovery mechanism allowing unauthenticated attackers to take over user accounts.

**Do:** Apply mitigations or updates provided by Crebri Technologies.

[CISA Advisories](https://www.cisa.gov/news-events/ics-advisories/icsa-26-351-01)

### 🟠 Tenda HG15 ONT Hard-Coded Credentials and Hidden Functionality
`CVE-2026-134905, CVE-2026-146410`

Tenda HG15 AX1500 Wi-Fi VoIP XPON ONT <=4.0.0-260302 contains hard-coded credentials and hidden functionality allowing attackers to gain administrative access and expose a root telnet service.

**Do:** Update Tenda HG15 firmware and disable unnecessary management services.

[CISA Advisories](https://www.cisa.gov/news-events/ics-advisories/icsa-26-351-07)

### 🟠 OpenShift Data Foundation OLMv0 Role Aggregation Privilege Escalation
`CVE-2026-154890 · CVSS 9.9 · EPSS 0.01`

A privilege escalation flaw in Operator Lifecycle Manager v0 role aggregation allows namespace-scoped users to access sensitive storage secrets or compromise volume snapshots.

**Do:** Upgrade OpenShift Data Foundation and apply vendor-supplied patches for OLMv0 role aggregation.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-154890)

### 🟠 BiJetSoft BIOS Report Hard-Coded Cryptographic Key
`CVE-2026-154860 · CVSS 10.0 · exploited`

BiJetSoft BIOS Report 6.1 and 7.0 contain a hard-coded cryptographic key in the Authentication Remember-Me Cookie Handler, with public exploits available.

**Do:** Apply patches from the vendor or restrict access to vulnerable systems.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-154860)

### 🟠 Linux Kernel kTLS 'Dirty Wrap' Local Root / Container Escape (CVE-2026-145930)
`CVE-2026-145930`

A vulnerability in the Linux kernel kTLS implementation (CVE-2026-145930) allows unprivileged local users to gain root privileges and escape Docker containers under certain conditions.

**Do:** Apply the latest Linux kernel patches addressing CVE-2026-145930.

[The Hacker News](https://thehackernews.com/2026/12/new-linux-dirty-wrap-exploit-lets.html)

### 🟠 Germany BSI Sinkholes Keenadu Android Malware and Displays Warnings
`exploited`

Germany's BSI sinkholed the Keenadu Android backdoor C2 communications and is leveraging the malware to push warning pop-ups to infected devices.

**Do:** Scan Android devices for Keenadu infections and follow BSI remediation advice.

[BleepingComputer](https://www.bleepingcomputer.com/news/security/germany-sends-android-device-alerts-to-keenadu-malware-victims/)

### 🟠 WebRTC Payment Card Skimmers Abusing jsDelivr CDN
`exploited`

Attackers abused the genuine jsDelivr CDN to serve malicious JavaScript disguised as common libraries, deploying WebRTC-based payment card skimmers across eight sites.

**Do:** Audit web applications for unauthorized external script loading and CSP violations.

[The Hacker News](https://thehackernews.com/2026/12/hackers-abuse-jsdelivr-and-lowes-cdns.html)

### 🟠 GhostBroker Android Malware Uses Multiple Exploits to Root Devices
`exploited`

A new Android malware named GhostBroker utilizes over 100 exploits to root compromised devices.

**Do:** Avoid downloading unverified investment applications and keep mobile devices updated.

[BleepingComputer](https://www.bleepingcomputer.com/news/security/new-ghostbroker-android-malware-uses-133-exploits-to-root-devices/)

### 🟠 Italian Luxury Fashion Houses Investigate Ransomware Incidents
`exploited`

Brunello Cucinelli and Loro Piana are investigating suspected ransomware attacks following extortion claims affecting multiple luxury brands.

**Do:** Monitor internal systems for unauthorized access and review offline backup integrity.

[The Record](https://therecord.media/italy-fashion-ransomware-cyberattacks)

### 🟠 Wasmtime Cranelift Jump Offset Calculation Memory Corruption
`CVE-2026-147386 · CVSS 9.8 · EPSS 0.01`

An integer overflow flaw in Wasmtime's Cranelift code generator near memory boundaries can lead to memory corruption and potential RCE or DoS.

**Do:** Update Wasmtime to a version containing the Cranelift fix.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-147386)

### 🟠 Cost Management Metrics Operator Credential and Metrics Disclosure
`CVE-2026-152219 · CVSS 9.9`

A path concatenation flaw in Cost Management Metrics Operator allows users modifying CostManagementMetricsConfig to redirect uploads containing credentials or cluster usage data.

**Do:** Upgrade Cost Management Metrics Operator to the fixed version.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-152219)

### 🟠 HAVELSAN Liman MYS Authorization Bypass Flaw
`CVE-2026-154142 · CVSS 9.9`

An incorrect authorization vulnerability in HAVELSAN Liman MYS versions 2.3.5-1136 up to 2.3.7 allows unconstrained access to restricted functionalities.

**Do:** Upgrade Liman MYS to version 2.3.7 or later.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-154142)

### 🟠 @remix-run/data-table SQL Injection Vulnerability
`CVE-2026-154719 · CVSS 9.8 · EPSS 0.01`

A SQL injection flaw in @remix-run/data-table before 1.1.0 via the sql tagged-template helper allows unauthenticated attackers to read, modify, or delete database data.

**Do:** Upgrade @remix-run/data-table to version 1.1.0 or higher.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-154719)

### 🟠 Nette php-generator Code Injection Vulnerability
`CVE-2026-154729 · CVSS 9.8 · EPSS 0.01`

A code injection flaw in Nette php-generator before 4.2.5 allows attackers to execute arbitrary PHP code via unvalidated array keys used as named arguments.

**Do:** Upgrade Nette php-generator to version 4.2.5 or higher.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-154729)

### 🟠 HeadlessX Missing Authentication in API Proxy Route
`CVE-2026-154738 · CVSS 9.8 · EPSS 0.01`

A missing authentication vulnerability in HeadlessX before 2.2.0 allows unauthenticated attackers to invoke internal API routes via the dashboard proxy.

**Do:** Upgrade HeadlessX to version 2.2.0 or higher.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-154738)

### 🟠 MintHCM Weak Password Recovery Account Takeover
`CVE-2026-154822 · CVSS 9.8 · EPSS 0.01`

A weak password recovery flaw in MintHCM before 4.3.6 allows unauthenticated attackers to reset administrator passwords using unrelated tokens.

**Do:** Upgrade MintHCM to version 4.3.6 or higher.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-154822)

### 🟠 Monoscope Unauthenticated SQL Injection Flaw
`CVE-2026-154827 · CVSS 9.8 · EPSS 0.01`

An SQL injection vulnerability in Monoscope before 0.6.32 via the GET /chart_data_shot endpoint allows unauthenticated attackers to read multi-tenant data.

**Do:** Upgrade Monoscope to version 0.6.32 or higher.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-154827)

### 🟠 AWS Load Balancer Operator Namespace TargetGroupBinding Flaw
`CVE-2026-154998 · CVSS 9.1`

An authorization flaw in AWS Load Balancer Operator via OLMv0 role aggregation allows namespace users to bind arbitrary AWS target groups to operator-managed resources.

**Do:** Review and update AWS Load Balancer Operator permissions and OpenShift OLM configurations.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-154998)

### 🟠 Edrys Default Secret Authentication Bypass Flaw
`CVE-2026-155018 · CVSS 9.3`

Edrys through commit 9aae4c8 contains an authentication bypass via a default secret fallback, allowing attackers to forge tokens and impersonate teachers.

**Do:** Update Edrys and ensure custom non-default secrets are configured.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-155018)

### 🟠 Govee Home Android App Embedded Cloud API Signing Secret
`CVE-2026-127225 · CVSS 9.3`

The Govee Home Android app through 7.6.21 embeds the secret used to sign cloud API session tokens, allowing unauthenticated account takeovers and data enumeration.

**Do:** Upgrade Govee Home Android application to the latest version.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-127225)

### 🟠 Govee Home Cloud API Password-Reset Brute-Force Flaw
`CVE-2026-127226 · CVSS 9.3`

The Govee Home cloud API lacked rate limiting on password-reset 4-digit codes, allowing unauthenticated code-guessing attacks until fixed on November 16, 2026.

**Do:** Ensure all client applications enforce strict rate limiting on authentication and reset endpoints.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-127226)

### 🟠 AnthonyGress lab-dash Hard-Coded JWT Secret RCE
`CVE-2026-155113 · CVSS 9.4`

AnthonyGress lab-dash before 2.0.0 uses a hard-coded JWT signing secret when unconfigured, enabling admin token forgery and remote code execution via Docker.

**Do:** Upgrade lab-dash to version 2.0.0+ and ensure the SECRET environment variable is set.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-155113)

### 🟠 Tozed Kangwei ZLT X300 CPE Router Command Injection (CVE-2026-147761)
`CVE-2026-147761`

Tozed Kangwei ZLT X300 and X300A 5G CPE routers <=V7.0.0.0 contain an OS command injection vulnerability allowing remote code execution.

**Do:** Update Tozed Kangwei router firmware to mitigate command injection risks.

[CISA Advisories](https://www.cisa.gov/news-events/ics-advisories/icsa-26-351-08)

### 🟠 Booking.com Warns of Third-Party Identity Verification Breach
`exploited`

Booking.com notified customers of a data breach at a third-party identity verification provider that exposed sensitive personal information, including identification document data.

**Do:** Monitor for phishing and identity theft if you received a notification.

[BleepingComputer](https://www.bleepingcomputer.com/news/security/bookingcom-warns-of-third-party-breach-exposing-id-verification-data/)

### 🟠 OMEGA Discloses Customer Data Breach via Third-Party Component
`exploited`

Luxury watchmaker OMEGA suffered a data breach impacting customer personal data after attackers exploited a vulnerability in a third-party component.

[BleepingComputer](https://www.bleepingcomputer.com/news/security/luxury-watchmaker-omega-discloses-data-breach-impacting-customers/)

### 🟠 Hostelworld Data Breach Exposes Guest Bookings and Contacts
`exploited`

Hostelworld suffered a data breach after attackers exploited an IT systems vulnerability to access guest booking information and contact details.

[BleepingComputer](https://www.bleepingcomputer.com/news/security/hostelworld-data-breach-exposes-guest-bookings-contact-details/)

### 🟠 Inductive Automation Ignition Gateway Authorization Flaw (CVE-2026-146833)
`CVE-2026-146833`

Inductive Automation Ignition Gateway versions 8.3.0 through 8.3.10 and 8.1 contain an incorrect authorization flaw allowing modification of database records.

**Do:** Apply vendor updates for Ignition Gateway.

[CISA Advisories](https://www.cisa.gov/news-events/ics-advisories/icsa-26-351-03)

### 🟠 Lantronix EDS5000 File Overwrite Vulnerability (CVE-2026-147700)
`CVE-2026-147700`

Lantronix EDS5000 Device Server Firmware before 2.3.0.1R1 contains an improper link resolution vulnerability allowing unauthenticated root-privileged file creation or overwriting.

**Do:** Update Lantronix EDS5000 firmware to 2.3.0.1R1 or later.

[CISA Advisories](https://www.cisa.gov/news-events/ics-advisories/icsa-26-351-05)

### 🟠 Netis Systems MW5360 Hidden Functionality RCE Flaw
`CVE-2026-144285`

Netis Systems MW5360 Router <=V1.0.1.7563 contains a hidden functionality vulnerability that could allow an attacker to execute arbitrary commands or take full control of the device.

**Do:** Disable remote management and apply vendor patches if available.

[CISA Advisories](https://www.cisa.gov/news-events/ics-advisories/icsa-26-351-06)

### 🟠 LPD-MAX LPD-503 Exposed Dangerous Method Flaw
`CVE-2026-123793`

LPD-MAX LPD-503 devices have an exposed dangerous method or function vulnerability allowing unauthenticated attackers to view and modify network and Modbus configuration.

**Do:** Restrict network access to LPD-503 devices and isolate management interfaces.

[CISA Advisories](https://www.cisa.gov/news-events/ics-advisories/icsa-26-351-04)

## 2026-12-16

### 🔴 Cisco ASA and FTD VPN Web Server Heap Buffer Overflow (CVE-2026-131524)
`CVE-2026-131524 · CVSS 10.0 · CISA KEV`

A heap-based buffer overflow in the VPN web server of Cisco Secure Firewall ASA and FTD allows unauthenticated remote attackers to execute code as root via crafted HTTP requests. Exploitation has been confirmed via CISA KEV.

**Do:** Apply Cisco updates immediately to affected ASA and FTD devices and check for signs of compromise.

[CISA KEV](https://nvd.nist.gov/vuln/detail/CVE-2026-131524) · [The Hacker News](https://thehackernews.com/2026/12/cisco-discloses-actively-exploited-cvss.html) · [BleepingComputer](https://www.bleepingcomputer.com/news/security/cisco-warns-of-max-severity-asa-ftd-firewall-flaw-exploited-in-attacks/) · [SecurityWeek](https://www.securityweek.com/code-execution-flaw-in-cisco-firewalls-exploited-in-attacks/)

### 🔴 Broadcom VMware vCenter Server and ONLYOFFICE Workspace Flaws Added to KEV
`CVE-2026-123903, CVE-2026-142119 · EPSS 0.21 · CISA KEV`

CISA added Broadcom VMware vCenter Server CVE-2026-123903 and ONLYOFFICE Workspace CVE-2026-142119 to its KEV catalog following active exploitation.

**Do:** Apply vendor updates immediately for VMware vCenter Server and ONLYOFFICE Workspace per CISA BOD 26-04.

[CISA Advisories](https://www.cisa.gov/news-events/alerts/2026/12/15/cisa-adds-two-known-exploited-vulnerabilities-catalog) · [CISA KEV](https://nvd.nist.gov/vuln/detail/CVE-2026-142119) · [CISA KEV](https://nvd.nist.gov/vuln/detail/CVE-2026-123903) · [The Hacker News](https://thehackernews.com/2026/12/cisa-flags-critical-vmware-vcenter-and.html) · [SecurityWeek](https://www.securityweek.com/critical-vmware-vcenter-flaw-exploited-in-ai-assisted-attack/) · [BleepingComputer](https://www.bleepingcomputer.com/news/security/cisa-vmware-auth-bypass-flaw-now-exploited-in-ransomware-attacks/) · [BleepingComputer](https://www.bleepingcomputer.com/news/security/cisa-warns-of-critical-vmware-vcenter-server-flaw-exploited-in-attacks/) · [SecurityWeek](https://www.securityweek.com/cisa-urges-immediate-patching-of-onlyoffice-flaw-exploited-as-zero-day/)

### 🔴 SAP NetWeaver AS ABAP Authentication Bypass Exploited in Wild (CVE-2026-120017)
`CVE-2026-120017 · EPSS 0.00 · CISA KEV`

An improper signature verification flaw in SAP NetWeaver AS ABAP and ABAP Platform allows unauthenticated attackers to impersonate privileged accounts and achieve full system compromise. Threat actors are actively exploiting it in the wild.

**Do:** Apply the vendor patch released by SAP immediately and audit for unauthorized privileged sessions.

[The Hacker News](https://thehackernews.com/2026/12/hackers-exploit-cvss-100-sap-netweaver.html) · [SecurityWeek](https://www.securityweek.com/max-severity-sap-netweaver-vulnerability-exploited-in-attacks/) · [CISA KEV](https://nvd.nist.gov/vuln/detail/CVE-2026-120017) · [BleepingComputer](https://www.bleepingcomputer.com/news/security/hackers-now-exploit-max-severity-sap-netweaver-flaw-in-attacks/)

### 🔴 Fortinet FortiWeb GUI Path Traversal Actively Exploited (CVE-2026-142383)
`CVE-2026-142383 · EPSS 0.02 · CISA KEV`

A path traversal flaw in the Fortinet FortiWeb GUI allows unauthenticated remote attackers to bypass authentication and execute admin requests. Active exploitation involves creating admin accounts and stealing TLS keys.

**Do:** Update FortiWeb immediately, restrict GUI access, and audit administrator accounts.

[SecurityWeek](https://www.securityweek.com/recently-patched-fortiweb-vulnerability-comes-under-attack/) · [CISA KEV](https://nvd.nist.gov/vuln/detail/CVE-2026-142383) · [BleepingComputer](https://www.bleepingcomputer.com/news/security/hackers-exploit-critical-fortiweb-flaw-to-create-rogue-admin-accounts/) · [The Hacker News](https://thehackernews.com/2026/12/hackers-exploit-critical-fortiweb-flaw.html)

### 🔴 Schneider Electric PowerLogic and CODESYS Control Critical Flaws Added to KEV
`CVE-2026-111497, CVE-2026-127148, CVE-2026-132613 · EPSS 1.00 · CISA KEV`

Schneider Electric products using CODESYS Control runtime face active exploitation via critical flaws including CVE-2026-127148.

**Do:** Apply Schneider Electric mitigations and updates for affected PowerLogic and CODESYS Control runtimes.

[CISA Advisories](https://www.cisa.gov/news-events/ics-advisories/icsa-26-349-05) · [CISA Advisories](https://www.cisa.gov/news-events/ics-advisories/icsa-26-349-04) · [CISA Advisories](https://www.cisa.gov/news-events/ics-advisories/icsa-26-349-03)

### 🔴 Citrix NetScaler SVM CVE-2026-141110 Exploited by AI Agent
`CVE-2026-141110 · EPSS 0.01 · exploited`

An agentic threat actor is actively exploiting critical Citrix NetScaler Service Virtual Machine flaw CVE-2026-141110 to steal configurations.

**Do:** Apply Citrix NetScaler security updates immediately and audit appliance configurations.

[The Hacker News](https://thehackernews.com/2026/12/suspected-ai-agent-exploits-critical.html)

### 🔴 Supply Chain Attacks Target Engine Manufacturer Updates and GitHub Actions Secrets
`exploited`

Threat actors compromised SerDia update hosting and targeted the bex-co/bex GitHub repository to exfiltrate production secrets via CI logs.

**Do:** Audit GitHub Actions workflows and verify integrity of supplier update mechanisms.

[SecurityWeek](https://www.securityweek.com/supply-chain-attack-on-engine-manufacturer-impacts-hundreds-of-organizations/) · [The Hacker News](https://thehackernews.com/2026/12/bex-supply-chain-attack-dumps.html) · [The Hacker News](https://thehackernews.com/2026/12/two-redis-engineers-github-accounts.html)

### 🔴 Self-Spreading Worm Actively Exploiting Microsoft NemesIIS Flaw
`exploited`

Microsoft confirmed that threat actors have deployed a self-spreading worm exploiting the NemesIIS vulnerability to propagate across vulnerable web servers.

**Do:** Immediately apply Microsoft security updates mitigating the NemesIIS vulnerability on all IIS web servers.

[The Record](https://therecord.media/nemesiis-autohunt) · [The Record](https://therecord.media/cisa-researchers-warn-of-ransomware-gangs-exploiting-nemesIIS) · [BleepingComputer](https://www.bleepingcomputer.com/news/security/nemesiis-exploitation-from-reconnaissance-to-ransomware/)

### 🔴 Vercel Next.js Middleware Authorization Bypass Added to KEV (CVE-2025-29927)
`CVE-2022-0342, CVE-2022-26771, CVE-2022-32793, CVE-2023-45648 … · EPSS 0.99 · CISA KEV`

Vercel Next.js contains an improper authorization flaw allowing attackers to bypass middleware checks and access protected resources. CISA confirmed active exploitation by adding it to KEV.

**Do:** Update Next.js applications relying on middleware for authorization per vendor instructions.

[CISA KEV](https://nvd.nist.gov/vuln/detail/CVE-2025-29927) · [CISA Advisories](https://www.cisa.gov/news-events/alerts/2026/12/16/cisa-adds-22-known-exploited-vulnerabilities-catalog)

### 🔴 Veeam Service Provider Console Path Traversal Added to KEV (CVE-2026-58072)
`CVE-2026-58072 · EPSS 0.00 · CISA KEV`

A path traversal vulnerability in Veeam Service Provider Console allows arbitrary file writes to the management server, potentially resulting in RCE. Confirmed exploited in the wild via KEV.

**Do:** Apply Veeam updates to Service Provider Console management servers.

[CISA KEV](https://nvd.nist.gov/vuln/detail/CVE-2026-58072)

### 🔴 Veeam Service Provider Console Auth Bypass Added to KEV (CVE-2026-58073)
`CVE-2026-58073 · EPSS 0.00 · CISA KEV`

An authentication bypass flaw in Veeam Service Provider Console enables unauthenticated attackers to impersonate managed agents and steal credentials. Added to CISA KEV.

**Do:** Patch Veeam Service Provider Console and inspect logs for unauthorized agent registrations.

[CISA KEV](https://nvd.nist.gov/vuln/detail/CVE-2026-58073)

### 🔴 Zyxel Firewalls CGI Authentication Bypass Added to KEV (CVE-2022-0342)
`CVE-2022-0342 · EPSS 0.95 · CISA KEV`

Multiple Zyxel firewall series (USG/ZyWALL, USG FLEX, ATP, VPN, NSG) contain a CGI access control flaw enabling unauthenticated remote administrative access. Added to KEV.

**Do:** Apply Zyxel firmware updates to all affected firewall series immediately.

[CISA KEV](https://nvd.nist.gov/vuln/detail/CVE-2022-0342)

### 🔴 Oracle Database XML DB Pre-Auth Remote Code Execution (Oracle24Shell)

A 24-year-old pre-authentication flaw in Oracle Database's default XML DB component allows unauthenticated attackers with network access to execute OS commands with system privileges. Patched in the latest monthly security update.

**Do:** Apply Oracle's security patch to all Oracle Database instances and restrict network access to XML DB ports.

[The Hacker News](https://thehackernews.com/2026/12/24-year-old-oracle24shell-database-flaw.html) · [SecurityWeek](https://www.securityweek.com/oracle-patches-797-vulnerabilities-with-december-2026-cspu/) · [BleepingComputer](https://www.bleepingcomputer.com/news/security/24-year-old-oracle24shell-database-flaw-lets-remote-hackers-run-commands/)

### 🔴 Oracle Autonomous Database Serverless Docker Image RCE Vulnerability
`CVE-2026-127505 · CVSS 9.1`

Oracle Autonomous Database Serverless versions 26.9.4.1-26ai and 26.9.4.2 contain a high-privileged RCE vulnerability tracked as CVE-2026-127505.

**Do:** Apply Oracle security patches for Autonomous Database Serverless.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-127505)

### 🔴 mcp-atlassian Path Injection and SSRF Vulnerability
`CVE-2026-152952 · CVSS 9.6`

mcp-atlassian before 0.24.1 contains a path injection and SSRF flaw via confluence_download_attachment allowing arbitrary Confluence read access.

**Do:** Upgrade mcp-atlassian to version 0.24.1 or later.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-152952)

### 🟠 Siemens SENTRON 7KT PAC1261 Data Manager Use-After-Free Vulnerability
`CVE-2026-98432 · EPSS 0.87`

Siemens SENTRON 7KT PAC1261 Data Manager is affected by CVE-2026-98432, a use-after-free in Linux IPv4 TCP handling allowing remote code execution.

**Do:** Apply Siemens updates or mitigations as available.

[CISA Advisories](https://www.cisa.gov/news-events/ics-advisories/icsa-26-349-11) · [Project Zero](https://projectzero.google/2026/12/linux-ip-concurrency.html)

### 🟠 Siemens Private Mendix Platform OpenJDK Base64 Heap Out-of-Bounds Write
`CVE-2026-114938 · EPSS 0.73`

Siemens Private Mendix Platform V1 and V2 are affected by CVE-2026-114938 (Java4Shell), allowing remote code execution.

**Do:** Upgrade Siemens Private Mendix Platform to version 2.8.2 or later.

[CISA Advisories](https://www.cisa.gov/news-events/ics-advisories/icsa-26-349-09)

### 🟠 DEUTZ SerDia update infrastructure compromised to push infostealers
`exploited`

Attackers compromised the update infrastructure for DEUTZ SerDia diagnostic software, delivering information-stealing malware to hundreds of organizations.

**Do:** Audit systems running DEUTZ SerDia for unauthorized payloads and restrict update sources.

[BleepingComputer](https://www.bleepingcomputer.com/news/security/ai-powered-attack-hijacked-deutz-serdia-updates-to-push-infostealer/)

### 🟠 Chromium Compositing Out-of-Bounds Write Sandbox Escape (CVE-2024-3157)
`CVE-2024-3157 · EPSS 0.01 · CISA KEV`

An out-of-bounds write flaw in Chromium Compositing allows attackers with a compromised GPU process to escape the browser sandbox via UI gestures. CISA added the flaw to KEV.

**Do:** Update Chrome, Edge, and other Chromium-based browsers to patched versions.

[CISA KEV](https://nvd.nist.gov/vuln/detail/CVE-2024-3157)

### 🟠 F5 BIG-IP iControl REST Command Execution Added to KEV (CVE-2026-41225)
`CVE-2026-41225 · EPSS 0.00 · CISA KEV`

An incorrect API usage flaw in F5 BIG-IP iControl REST allows authenticated users with Manager roles to execute arbitrary commands. Listed in CISA KEV as exploited.

**Do:** Patch BIG-IP instances and restrict access to the iControl REST interface.

[CISA KEV](https://nvd.nist.gov/vuln/detail/CVE-2026-41225)

### 🟠 Grafana Client-Side Path Traversal and SSRF Flaw Added to KEV (CVE-2025-4123)
`CVE-2025-4123 · EPSS 0.97 · CISA KEV`

Grafana contains an open redirect and client-side path traversal flaw enabling arbitrary JavaScript execution and potential SSRF if the Image Renderer plugin is present. CISA confirmed in-the-wild exploitation.

**Do:** Update Grafana instances and review permissions for front-end plugins.

[CISA KEV](https://nvd.nist.gov/vuln/detail/CVE-2025-4123)

### 🟠 Apache HTTP Server mod_rewrite Script Execution Added to KEV (CVE-2024-38474)
`CVE-2024-38474 · EPSS 0.02 · CISA KEV`

An improper output encoding bug in Apache HTTP Server mod_rewrite allows execution of scripts or CGI source disclosure under certain configurations. Listed in CISA KEV.

**Do:** Upgrade Apache HTTP Server and audit mod_rewrite configurations.

[CISA KEV](https://nvd.nist.gov/vuln/detail/CVE-2024-38474)

### 🟠 Apache Tomcat Request Smuggling via Trailer Headers in KEV (CVE-2023-45648)
`CVE-2023-45648 · EPSS 0.06 · CISA KEV`

Improper trailer header parsing in Apache Tomcat allows unauthenticated request smuggling when behind a reverse proxy. Confirmed exploited via CISA KEV.

**Do:** Update Apache Tomcat to patched versions.

[CISA KEV](https://nvd.nist.gov/vuln/detail/CVE-2023-45648)

### 🟠 Netis NC63 Wake-on-LAN OS Command Injection Vulnerability
`CVE-2026-152160 · CVSS 10.0`

Netis NC63 3.0.0.3327 contains an OS command injection vulnerability via wakeup_mac/pin_host parameters with public exploit availability.

**Do:** Isolate or replace unsupported Netis NC63 devices.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-152160)

### 🟠 Netis NC63 Diagnostic Tool OS Command Injection Vulnerability
`CVE-2026-152161 · CVSS 10.0`

Netis NC63 3.0.0.3327 contains an OS command injection vulnerability in /bin/netis.cgi via the IpAddr parameter with public exploits.

**Do:** Isolate or replace unsupported Netis NC63 devices.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-152161)

### 🟠 D-Link AQUILA PRO AI M60 HTTPD OS Command Injection Vulnerability
`CVE-2026-152164 · CVSS 10.0`

D-Link AQUILA PRO AI M60 versions 1.20.B02 and 1.87.01 contain an OS command injection flaw in the httpd module upload handler with public exploits.

**Do:** Upgrade D-Link firmware or restrict administrative access.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-152164)

### 🟠 EDM115 unzip-bot Path Traversal Vulnerability
`CVE-2026-152638 · CVSS 9.1`

EDM115 unzip-bot before 7.4.1 contains a path traversal vulnerability in thumbrename allowing arbitrary file overwrite and deletion.

**Do:** Upgrade unzip-bot to version 7.4.1 or later.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-152638)

### 🟠 Imperial College London WACC Reference Compiler RCE Vulnerability
`CVE-2026-112349 · CVSS 9.8`

Imperial College London WACC Reference Compiler running unsandboxed emulated programs prior to December 2026 allows unauthenticated remote code execution.

**Do:** Ensure strict sandboxing is enabled for the WACC compiler emulated program execution.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-112349)

### 🟠 Compliance Operator Privilege Escalation Vulnerability
`CVE-2026-152697 · CVSS 9.9`

A privilege escalation flaw in the Compliance Operator allows crafted ComplianceRemediation custom resources to perform cluster-level actions.

**Do:** Update Compliance Operator and audit custom resource permissions.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-152697)

### 🟠 MistServer RTMP Output Handler Server-Side Request Forgery
`CVE-2026-143980 · CVSS 9.8`

MistServer before 3.13.1 contains an SSRF vulnerability in the RTMP output handler allowing unauthenticated attackers to achieve root remote code execution.

**Do:** Upgrade MistServer to version 3.13.1 or later.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-143980)

### 🟠 One-api Default Credentials Authentication Bypass Flaw
`CVE-2023-54427 · CVSS 9.8`

One-api through 0.6.11-preview.7 contains a default root password vulnerability (123456) allowing unauthenticated administrative access.

**Do:** Upgrade One-api and change default administrative credentials immediately.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2023-54427)

### 🟠 Oracle Fusion Middleware Service Delivery Platform Messaging Enabler Flaw
`CVE-2026-127430 · CVSS 9.9`

Oracle Fusion Middleware Service Delivery Platform versions 12.2.1.4.0 and 14.1.2.0.0 contain an easily exploitable RCE vulnerability via T3 and IIOP.

**Do:** Apply Oracle critical patch update packages.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-127430)

### 🟠 Oracle Business Process Management Suite Human Workflow Flaw
`CVE-2026-127434 · CVSS 9.6`

Oracle Business Process Management Suite versions 12.2.1.4.0 and 14.1.2.0.0 contain a vulnerability in Human Workflow allowing unauthorized modifications via SOAP.

**Do:** Apply Oracle critical patch update packages.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-127434)

### 🟠 Oracle Internet Directory OID Replication Server Vulnerability
`CVE-2026-127457 · CVSS 9.1`

Oracle Internet Directory versions 12.2.1.4.0 and 12.2.1.2.1 contain an easily exploitable takeover vulnerability in OID Replication Server via LDAP.

**Do:** Apply Oracle critical patch update packages.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-127457)

### 🟠 Oracle Forms Services RCE Vulnerability
`CVE-2026-127470 · CVSS 9.9`

Oracle Forms versions 12.2.1.19.0 and 14.1.2.0.0 contain an easily exploitable vulnerability allowing compromise via HTTP.

**Do:** Apply Oracle critical patch update packages.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-127470)

### 🟠 Oracle Database Server Oracle Text Vulnerability
`CVE-2026-127506 · CVSS 9.9`

Oracle Database Server versions 19.3-19.33, 21.3-21.24, and 23.4.0-23.26.4 contain an Oracle Text compromise vulnerability.

**Do:** Apply Oracle critical patch update packages.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-127506)

### 🟠 Oracle Hospitality OPERA 5 Property Services Opera Servlet Vulnerability
`CVE-2026-127581 · CVSS 9.0`

Oracle Hospitality OPERA 5 Property Services versions 5.6.27.0-5.6.27.9 and 5.6.28.0-5.6.28.3 contain a vulnerable Opera Servlet component.

**Do:** Apply Oracle critical patch update packages.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-127581)

### 🟠 Oracle Hyperion Calculation Manager Rules Vulnerability
`CVE-2026-127583 · CVSS 9.9`

Oracle Hyperion Calculation Manager version 11.2.26 contains a compromise vulnerability in the Rules component via HTTP.

**Do:** Apply Oracle critical patch update packages.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-127583)

### 🟠 mcp-atlassian Authentication Bypass Vulnerability
`CVE-2026-152979 · CVSS 10.0`

mcp-atlassian from 0.22.0 before 0.23.1 contains an authentication bypass flaw allowing unauthenticated execution of tools over SSE transport.

**Do:** Upgrade mcp-atlassian to version 0.23.1 or later.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-152979)

### 🟠 Siemens SICAM FCM Configurator directory path traversal vulnerability
`CVE-2026-121879 · EPSS 0.01`

SICAM FCM Configurator contains a directory path traversal vulnerability allowing file overwrite and arbitrary code execution.

**Do:** Apply Siemens mitigations and restrict use of SICAM FCM Configurator until patches are available.

[CISA Advisories](https://www.cisa.gov/news-events/ics-advisories/icsa-26-349-12)

### 🟠 GitLab Patches Critical Image::ExifTool Code Execution Flaw (CVE-2026-151084)
`CVE-2026-151084 · EPSS 0.01`

GitLab released updates for CE and EE resolving a critical code execution vulnerability in Image::ExifTool (versions 13.20 before 13.68) triggered via crafted images.

**Do:** Update GitLab CE and EE installations to the latest patched releases.

[The Hacker News](https://thehackernews.com/2026/12/gitlab-patches-critical-exiftool-flaw.html)

### 🟠 Julia Language CI Breached; AWS Keys and PyPI Tokens Stolen
`exploited`

Attackers compromised the CI systems building the Julia language, stealing live secrets including four AWS access keys and two PyPI publishing tokens. Maintainers mitigated access and report no tampered artifacts.

**Do:** Verify package integrity from Julia-maintained PyPI repos and review logs for unauthorized PyPI releases.

[The Hacker News](https://thehackernews.com/2026/12/hackers-breach-julia-programming.html)

### 🟠 Redsys payment gateway breached, exposing 500,000 credit cards
`exploited`

Spanish payment processor Redsys suffered a breach of its e-commerce payment gateway, exposing data for 500,000 payment cards.

**Do:** Monitor payment systems and review transaction logs for fraudulent activity if integrated with Redsys.

[BleepingComputer](https://www.bleepingcomputer.com/news/security/hackers-breach-redsys-payment-gateway-500-000-credit-cards-exposed/)

### 🟠 Hostile Harbor phishing kit targets Microsoft 365 accounts
`exploited`

The Hostile Harbor phishing kit automated over 2,800 Microsoft 365 account takeovers across 265 organizations, establishing persistent access rapidly.

**Do:** Review M365 sign-in logs for suspicious persistent access tokens and enforce phishing-resistant MFA.

[BleepingComputer](https://www.bleepingcomputer.com/news/security/phishing-kit-hijacks-2-800-microsoft-365-accounts-in-automated-attacks/)

### 🟠 Woolworths grocery stores hit by cyberattack causing major disruptions
`exploited`

A cyberattack disrupted operations at Australia’s Woolworths grocery stores, halting online shopping and affecting store inventory displays.

[SecurityWeek](https://www.securityweek.com/cyberattack-leaves-shelves-empty-and-halts-online-shopping-at-australias-woolworths-grocery-stores/)

### 🟠 Siemens SICAM FSI Manager Hard-Coded Credentials Allow RCE (CVE-2026-121878)
`CVE-2026-121878 · CVSS 9.8`

Siemens SICAM FSI Manager before V1.5.0 contains hard-coded credentials allowing unauthenticated remote code execution. Patches have been released in version 1.5.0.

**Do:** Upgrade Siemens SICAM FSI Manager to V1.5.0 or later.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-121878)

### 🟠 Oracle Business Process Management Suite BPM Composer Vulnerability
`CVE-2026-127436 · CVSS 9.0`

Oracle Business Process Management Suite versions 12.2.1.4.0 and 14.1.2.0.0 contain a local compromise vulnerability in BPM Composer.

**Do:** Apply Oracle critical patch update packages.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-127436)

### 🟠 RandReaper UEFI Wiper Targets Israeli Defense Manufacturer
`exploited`

An Iran-aligned threat group deployed a Rust-based UEFI wiper dubbed RandReaper against an Israeli defense-connected company. The wiper disguises itself as Windows CHKDSK to erase fixed and removable drives.

**Do:** Monitor endpoints for abnormal CHKDSK execution and verify UEFI/firmware integrity protections.

[The Hacker News](https://thehackernews.com/2026/12/new-randreaper-uefi-wiper-targets.html) · [BleepingComputer](https://www.bleepingcomputer.com/news/security/randreaper-uefi-data-wiper-poses-as-windows-chkdsk-while-erasing-drives/)

### 🟠 Flawed signatures expose Bitcoin Taproot private keys

Signatures from unidentified signing software contained a pattern allowing researchers to recover 678 Bitcoin Taproot private keys holding funds.

**Do:** Review signing software and migrate funds from vulnerable Taproot addresses.

[The Hacker News](https://thehackernews.com/2026/12/flawed-signatures-let-researchers.html)

### 🟠 Siemens Polarion multiple vulnerabilities patched
`CVE-2026-103861, CVE-2026-103862, CVE-2026-33859, CVE-2026-33860 … · EPSS 0.01`

Siemens Polarion versions before V2512 contain multiple vulnerabilities allowing data extraction, denial of service, or RCE.

**Do:** Update Siemens Polarion to the latest version.

[CISA Advisories](https://www.cisa.gov/news-events/ics-advisories/icsa-26-349-08)

### 🟠 Siemens COMOS PDFium heap buffer overflow vulnerabilities
`CVE-2026-2648, CVE-2026-4455, CVE-2026-6305, CVE-2026-6306 … · EPSS 0.01`

Siemens COMOS versions prior to 10.6.2 contain heap-based buffer overflows in PDFium that could allow RCE via crafted PDF files.

**Do:** Update Siemens COMOS to version 10.6.2 or later.

[CISA Advisories](https://www.cisa.gov/news-events/ics-advisories/icsa-26-349-07)

### 🟠 Siemens SIMATIC S7-1500 web server and PLC vulnerabilities
`CVE-2026-133110, CVE-2026-135681, CVE-2026-136161, CVE-2026-136162 … · EPSS 0.01`

SIMATIC S7-1500 devices contain web server, request smuggling, and memory disclosure vulnerabilities affecting availability and confidentiality.

**Do:** Apply Siemens firmware updates and follow recommended network mitigations for S7-1500 devices.

[CISA Advisories](https://www.cisa.gov/news-events/ics-advisories/icsa-26-349-13) · [CISA Advisories](https://www.cisa.gov/news-events/ics-advisories/icsa-26-349-14) · [CISA Advisories](https://www.cisa.gov/news-events/ics-advisories/icsa-26-349-15)

### 🟠 Apple Multiple Products GPU Driver Memory Disclosure (CVE-2022-32793)
`CVE-2022-32793 · EPSS 0.01 · CISA KEV`



[CISA KEV](https://nvd.nist.gov/vuln/detail/CVE-2022-32793)

### 🟠 Apple IOSurfaceAccelerator Memory Corruption Vulnerability (CVE-2022-26771)
`CVE-2022-26771 · EPSS 0.01 · CISA KEV`



[CISA KEV](https://nvd.nist.gov/vuln/detail/CVE-2022-26771)

### 🟠 Claris FileMaker Server XML Interface Authorization Bypass (CVE-2026-86934)
`CVE-2026-86934 · EPSS 0.00 · CISA KEV`



[CISA KEV](https://nvd.nist.gov/vuln/detail/CVE-2026-86934)

### 🟠 Adobe Experience Manager Server-Side Request Forgery Flaw (CVE-2025-54249)
`CVE-2025-54249 · EPSS 0.02 · CISA KEV`



[CISA KEV](https://nvd.nist.gov/vuln/detail/CVE-2025-54249)

### 🟠 Liferay Portal and DXP Blogs Reflected XSS (CVE-2025-4576)
`CVE-2025-4576 · EPSS 0.01 · CISA KEV`



[CISA KEV](https://nvd.nist.gov/vuln/detail/CVE-2025-4576)

### 🟠 Liferay Portal and DXP Marketplace Manager Reflected XSS (CVE-2025-4388)
`CVE-2025-4388 · EPSS 0.04 · CISA KEV`



[CISA KEV](https://nvd.nist.gov/vuln/detail/CVE-2025-4388)

### 🟠 ADOdb PostgreSQL pg_insert_id SQL Injection (CVE-2025-46337)
`CVE-2025-46337 · EPSS 0.01 · CISA KEV`



[CISA KEV](https://nvd.nist.gov/vuln/detail/CVE-2025-46337)

### 🟠 Liferay Portal and DXP Open Redirect (CVE-2024-25608)
`CVE-2024-25608 · EPSS 0.01 · CISA KEV`



[CISA KEV](https://nvd.nist.gov/vuln/detail/CVE-2024-25608)

### 🟠 Argo CD /api/v1/settings Information Disclosure (CVE-2024-37152)
`CVE-2024-37152 · EPSS 0.02 · CISA KEV`



[CISA KEV](https://nvd.nist.gov/vuln/detail/CVE-2024-37152)

### 🟠 Trend Micro discloses data breach following NemesIIS attacks
`exploited`

Trend Micro suffered a data breach after threat actors exploited the Microsoft IIS NemesIIS vulnerability to steal customer information and partner portal credentials.

**Do:** Ensure Microsoft IIS servers are patched against NemesIIS and audit partner portal access credentials.

[BleepingComputer](https://www.bleepingcomputer.com/news/security/trend-micro-discloses-data-breach-after-nemesiis-attacks/) · [SecurityWeek](https://www.securityweek.com/trend-micro-hacked-via-nemesiis-vulnerability/)

### 🟠 MetLife confirms cyberattack impacting employee benefits portals
`exploited`

MetLife experienced a cyberattack that forced certain systems offline temporarily, affecting employee benefits portals.

**Do:** Monitor MetLife communications and review internal HR portal logs if applicable.

[The Record](https://therecord.media/metlife-confirms-cyberattack-that-exposed-data-on-employee-benefits-portals) · [BleepingComputer](https://www.bleepingcomputer.com/news/security/insurance-giant-metlife-discloses-breach-of-groups-benefits-portals/) · [SecurityWeek](https://www.securityweek.com/cyberattack-wave-hits-us-insurers-as-metlife-athene-allstate-come-forward/)

### 🟠 RadNet reports multiple cyber intrusions impacting patient data
`exploited`

Healthcare imaging giant RadNet disclosed three cyber intrusions occurring between October and December that likely exposed patient data.

**Do:** Review healthcare network access controls and monitor for unauthorized data exfiltration.

[The Record](https://therecord.media/radnet-radiology-company-reports-cyberattacks)

### 🟠 EU sanctions Iranian hackers over supermarket refrigerator attacks
`exploited`

The European Union sanctioned three individuals and an IRGC cyber unit for attacks targeting supermarket refrigeration systems.

[SecurityWeek](https://www.securityweek.com/eu-sanctions-iranian-hackers-over-supermarket-refrigerator-attacks/)

### 🟠 Siemens industrial products affected by WIBU CodeMeter flaws
`CVE-2026-81572, CVE-2026-81573, CVE-2026-81574, CVE-2026-81575 … · EPSS 0.00`

Multiple vulnerabilities in WIBU CodeMeter Runtime affect industrial products including SIMATIC PCS neo.

**Do:** Update affected Siemens products and CodeMeter runtime to the latest patched versions.

[CISA Advisories](https://www.cisa.gov/news-events/ics-advisories/icsa-26-349-17)

### 🟠 Siemens SCALANCE LPE9403 and LPE9423 memory corruption flaws
`CVE-2026-101197, CVE-2026-101198 · EPSS 0.00`

Siemens SCALANCE LPE9403 and LPE9423 with firmware up to V5.0 contain memory corruption vulnerabilities leading to denial of service.

**Do:** Apply recommended Siemens mitigations for SCALANCE devices.

[CISA Advisories](https://www.cisa.gov/news-events/ics-advisories/icsa-26-349-10)

### 🟠 Siemens Tecnomatix Plant Simulation file parsing vulnerabilities
`CVE-2026-121004, CVE-2026-121005 · EPSS 0.00`

Siemens Tecnomatix Plant Simulation V2504 prior to 2504.0021 contains file parsing flaws allowing application crash or RCE via SPP files.

**Do:** Update Siemens Tecnomatix Plant Simulation to version 2504.0021 or later.

[CISA Advisories](https://www.cisa.gov/news-events/ics-advisories/icsa-26-349-16)

### 🟠 Siemens Building X Access OAuth token handling vulnerabilities
`CVE-2026-101194, CVE-2026-101199 · EPSS 0.01`

Siemens Building X Access apps for Android and iOS prior to version 2.3.2 contain OAuth handling flaws enabling token access.

**Do:** Update Building X Access app to version 2.3.2 or later.

[CISA Advisories](https://www.cisa.gov/news-events/ics-advisories/icsa-26-349-06)

### 🟠 Advance Care IP Nurse Call System authorization flaw
`CVE-2026-146700`

The web management interface of the Advance Care IP Nurse Call System contains a missing authorization flaw allowing remote settings modification.

**Do:** Restrict network access to the IP Nurse Call System management interface.

[CISA Advisories](https://www.cisa.gov/news-events/ics-medical-advisories/icsma-26-349-01)

### 🟠 Germany Hijacks Keenadu Android Malware to Push Screen Warnings
`exploited`

Germany's BSI hijacked command-and-control channels of the Keenadu supply-chain backdoor found in low-cost Android firmware to display security alerts directly to victims.

**Do:** Audit inventory for uncertified low-cost Android devices and block network traffic associated with Keenadu C2.

[The Hacker News](https://thehackernews.com/2026/12/germany-sends-security-alerts-to.html) · [The Record](https://therecord.media/germany-android-malware-infection)

