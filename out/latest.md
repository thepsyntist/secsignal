# Security signal: last 7 days

🔴 act now · 🟠 worth knowing

## 2026-12-14

### 🔴 Mitel MiCollab and MiVB SVI Actively Exploited Flaws
`exploited`

Mitel released an updated hardening script for MiCollab and MiVoice Business Solution Virtual Instance due to active exploitation of security flaws.

**Do:** Apply the updated Mitel hardening script and restrict network access to MiCollab and MiVB SVI systems.

[The Hacker News](https://thehackernews.com/2026/12/mitel-issues-revised-micollab-hardening.html)

### 🟠 Kryptos Logic Identified as Zero-Day Supplier for Predator Spyware
`exploited`

Reports indicate U.S. security firm Kryptos Logic supplied zero-day exploits used by Intellexa's Predator spyware from 2021 to 2024.

**Do:** Review mobile device endpoint security and threat intelligence regarding spyware campaigns.

[The Hacker News](https://thehackernews.com/2026/12/researchers-identify-kryptos-logic-as.html)

### 🟠 Microsoft 365 SoftSeal Flaw Exploited for Brand Spoofing in Phishing
`exploited`

Attackers sent over 10 million phishing emails bypassing Microsoft 365 authentication checks by exploiting the SoftSeal flaw.

**Do:** Review email authentication settings and monitor for brand spoofing campaigns.

[BleepingComputer](https://www.bleepingcomputer.com/news/security/microsoft-365-flaw-let-hackers-spoof-100-plus-brands-in-phishing-emails/)

### 🟠 UK Blames Russia's FSB for Energy Sector Cyberattack and Sanctions Unit
`exploited`

The UK accused Russia's FSB signals intelligence arm of conducting a cyberattack on the UK energy sector in June.

**Do:** Review threat intelligence regarding Russian state-sponsored activity against energy infrastructure.

[The Record](https://therecord.media/uk-blames-fsb-for-energy-cyberattack)

### 🟠 Deloitte Discloses Employee Payroll Data Breach
`exploited`

Threat actors accessed Deloitte payroll records containing personal and financial information of employees in September.

**Do:** Monitor accounts and review internal access logs for suspicious activity.

[BleepingComputer](https://www.bleepingcomputer.com/news/security/deloitte-discloses-data-breach-affecting-employee-payroll-info/) · [SecurityWeek](https://www.securityweek.com/deloitte-notifies-us-employees-of-payroll-data-breach/)

### 🟠 LOT Polish Airlines Confirms Data Theft via Third-Party Supplier
`exploited`

LOT Polish Airlines confirmed that hackers stole customer data after compromising a third-party supplier.

**Do:** Audit third-party vendor access and review data sharing policies.

[The Record](https://therecord.media/poland-airline-cyberattack-europe)

### 🟠 Social Security Administration Cuts State Connections Amid Cyberattacks
`exploited`

The Social Security Administration disconnected certain state computer connections following cyberattacks.

**Do:** Monitor agency guidance for alternative access methods.

[SecurityWeek](https://www.securityweek.com/social-security-administration-cuts-off-some-computer-connections-from-states-amid-cyberattacks/)

### 🟠 MedCom Solutions Data Breach Impacts 500,000 Individuals
`exploited`

Hackers stole patient information from MedCom servers managed by a third-party service provider.

**Do:** Notify affected individuals and audit third-party managed database security.

[SecurityWeek](https://www.securityweek.com/medcom-solutions-data-breach-affects-500000-people/)

## 2026-12-13

### 🟠 D-Link E15 DHMAPI OS Command Injection Vulnerability
`CVE-2026-150724 · CVSS 9.1`

D-Link E15 version 1.20 contains an OS command injection vulnerability in the DHMAPI component via the NTPServer argument in /bin/httpd. A public exploit is available.

**Do:** Apply vendor patches or restrict network access to vulnerable D-Link E15 routers.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-150724)

### 🟠 Letta insecure default PostgreSQL superuser configuration
`CVE-2026-150649 · CVSS 9.8`

Letta through 0.16.8 contains an insecure default configuration in compose.yaml exposing the letta_db PostgreSQL superuser on port 5432 with default credentials, allowing remote attackers to run OS commands.

**Do:** Update Letta configuration to change default database credentials and restrict PostgreSQL port exposure.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-150649)

### 🟠 Incus authentication bypass via forwarded cluster requests
`CVE-2026-150683 · CVSS 9.9`

Incus before 7.7.0 contains an authentication bypass flaw allowing restricted TLS certificate holders to impersonate other users using forwarded cluster request headers.

**Do:** Upgrade Incus to version 7.7.0 or later.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-150683)

### 🟠 Incus privilege escalation via trust entry manipulation
`CVE-2026-150684 · CVSS 9.9`

Incus before 7.7.0 contains a privilege escalation vulnerability allowing restricted CA-issued clients to bypass project restrictions and gain server control.

**Do:** Upgrade Incus to version 7.7.0 or later.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-150684)

### 🟠 external-secrets-operator service account token exposure
`CVE-2026-130877 · CVSS 9.9`

External-secrets-operator contains a flaw allowing users with secret management permissions to force the controller to send its internal service account token to an attacker destination.

**Do:** Audit external-secrets-operator permissions and update to a patched release.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-130877)

### 🟠 EVE Online data breach exposes players' real-world identities
`exploited`

A data breach at Fenris Creations exposed EVE Online player data, allowing threat actors to link in-game characters to real-world identities.

[BleepingComputer](https://www.bleepingcomputer.com/news/security/eve-online-data-breach-exposes-players-real-world-identities/)

## 2026-12-12

### 🟠 HashiCorp Confirms HCP Terraform Breach and Outage
`exploited`

HashiCorp confirmed that a breach of its HCP Terraform service impacted a small subset of customers following unauthorized access, leaving the service offline.

**Do:** Check for direct notifications from HashiCorp and review HCP Terraform environments.

[The Hacker News](https://thehackernews.com/2026/12/hashicorp-confirms-hcp-terraform-breach.html)

### 🟠 NemesIIS Attackers Use ARTEX AI for Secret Hunting
`exploited`

Attackers exploiting the NemesIIS flaw in classic ASP.NET used the ARTEX AI framework to search compromised servers for machine keys and database credentials to maintain post-patch access.

**Do:** Audit ASP.NET servers for compromise and rotate machine keys and credentials.

[The Hacker News](https://thehackernews.com/2026/12/nemesiis-hackers-use-artex-ai-to-hunt.html) · [SecurityWeek](https://www.securityweek.com/us-government-servers-hacked-via-nemesiis-flaw-in-ai-driven-attacks/)

### 🟠 Microsoft Details ShadowWraith Windows Backdoor
`exploited`

Russia-linked Turla espionage group is using ShadowWraith, a Windows backdoor that compiles and runs C# source code in memory on infected machines.

**Do:** Monitor for anomalous in-memory C# compilation and execution associated with ShadowWraith.

[The Hacker News](https://thehackernews.com/2026/12/microsoft-details-shadowwraith-windows.html)

### 🟠 Ledger Bitcoin App and Crypto App Signing Flaw

A signing flaw in Ledger devices affects Taproot accounts using Ledger Bitcoin apps older than version 2.6.0 and seven other apps, risking private key derivation after sufficient signed transactions. Affected users are advised to update and move funds.

**Do:** Install available updates for Ledger apps and move funds from at-risk accounts.

[The Hacker News](https://thehackernews.com/2026/12/ledger-urges-affected-users-to-move.html)

### 🟠 Convex-dev/auth Account Takeover via Brute-Force Flaw
`CVSS 9.3`

The npm package @convex-dev/auth versions 0.0.25 up to 0.0.96 contains an authentication weakness allowing account takeover via brute-force attacks on verification codes. Users should update to version 0.0.98 or later.

**Do:** Update @convex-dev/auth to version 0.0.98 or later.

[GitHub Advisory](https://github.com/advisories/GHSA-hmvv-g278-4x95)

## 2026-12-11

### 🔴 Fortinet FortiManager and FortiAnalyzer Auth Bypass CVE-2026-147577
`CVE-2026-147577 · EPSS 0.01 · CISA KEV`

An improper authentication vulnerability in Fortinet FortiManager and FortiAnalyzer allows unauthenticated attackers to execute code. It is actively exploited in the wild and listed in CISA KEV.

**Do:** Apply vendor patches immediately and audit administrative interfaces.

[SecurityWeek](https://www.securityweek.com/fortinet-warns-of-exploited-fortimanager-vulnerability/) · [BleepingComputer](https://www.bleepingcomputer.com/news/security/fortinet-warns-of-critical-fortimanager-flaw-exploited-in-attacks/) · [The Hacker News](https://thehackernews.com/2026/12/critical-fortinet-flaw-allowing.html) · [CISA KEV](https://nvd.nist.gov/vuln/detail/CVE-2026-147577)

### 🔴 Vite Output Escaping Flaw CVE-2026-140097 Exploited in the Wild
`CVE-2026-140097 · EPSS 0.02 · CISA KEV`

Vite contains an output escaping vulnerability (CVE-2026-140097) that is actively exploited in the wild to deploy shellcode and C2 frameworks. CISA has added it to the KEV catalog.

**Do:** Apply vendor mitigations and updates for Vite immediately in compliance with CISA BOD 26-04.

[CISA Advisories](https://www.cisa.gov/news-events/alerts/2026/12/11/cisa-adds-one-known-exploited-vulnerability-catalog) · [The Hacker News](https://thehackernews.com/2026/12/hackers-exploit-critical-vite-flaw-to.html) · [CISA KEV](https://nvd.nist.gov/vuln/detail/CVE-2026-140097) · [The Hacker News](https://thehackernews.com/2026/12/attackers-exploit-critical-vite-bug-to.html) · [SecurityWeek](https://www.securityweek.com/critical-vite-vulnerability-exploited-before-cve-publication/)

### 🔴 Microsoft Windows IIS Path Equivalence RCE CVE-2026-105519
`CVE-2026-105519, CVE-2026-142748, CVE-2026-145705 · CISA KEV`

An improper resolution of path equivalence vulnerability in Microsoft Windows Internet Information Services (IIS) allows unauthenticated remote code execution when using ASP.NET Forms authentication. It has been exploited as a zero-day.

**Do:** Install the emergency out-of-band security updates from Microsoft.

[BleepingComputer](https://www.bleepingcomputer.com/news/security/microsoft-releases-emergency-patch-for-new-iis-zero-day-exploited-in-attacks/) · [The Hacker News](https://thehackernews.com/2026/12/microsoft-releases-emergency-patch-for.html) · [CISA KEV](https://nvd.nist.gov/vuln/detail/CVE-2026-105519) · [CISA Advisories](https://www.cisa.gov/news-events/alerts/2026/12/10/critical-vulnerabilities-impacting-aspnet-and-net-framework-require-immediate-patching) · [The Hacker News](https://thehackernews.com/2026/12/etherscan-says-attackers-exploited.html)

### 🔴 Palo Alto Networks PAN-OS SAML Signature Validation Flaw CVE-2026-0342
`CVE-2026-0342 · EPSS 0.00 · CISA KEV`

An improper cryptographic signature validation flaw in the SAML authentication feature of Palo Alto Networks PAN-OS allows unauthenticated attackers to cause a denial of service or make unauthorized requests. It is under active exploitation.

**Do:** Apply mitigations or updates per Palo Alto Networks instructions.

[The Hacker News](https://thehackernews.com/2026/12/palo-alto-networks-warns-of-exploited.html) · [BleepingComputer](https://www.bleepingcomputer.com/news/security/new-palo-alto-networks-pan-os-flaw-actively-targeted-in-attacks/) · [CISA KEV](https://nvd.nist.gov/vuln/detail/CVE-2026-0342) · [SecurityWeek](https://www.securityweek.com/palo-alto-firewalls-targeted-via-newly-patched-saml-vulnerability/)

### 🔴 GitHub Confirms Enterprise Customer Data in 4,300 Breached Repos
`exploited`

A May supply chain attack on GitHub resulted in the breach of approximately 4,300 internal repositories, exposing enterprise customer data and business contacts.

**Do:** Review communications from GitHub if notified as an affected enterprise customer.

[BleepingComputer](https://www.bleepingcomputer.com/news/security/github-says-hackers-breached-4-300-internal-repos-in-may-incident/) · [The Hacker News](https://thehackernews.com/2026/12/github-confirms-enterprise-customer.html) · [SecurityWeek](https://www.securityweek.com/github-confirms-customer-data-stolen-in-may-cyberattack/)

### 🔴 F5 Warns of Zero-Days Exploited in BIG-IP APM and AI Security
`exploited`

F5 Networks warned customers to patch zero-day vulnerabilities in BIG-IP APM, AI Guardrails, and AI Red Team that are actively exploited in attacks.

**Do:** Apply patches for F5 BIG-IP APM and AI security products immediately.

[BleepingComputer](https://www.bleepingcomputer.com/news/security/f5-patches-big-ip-apm-ai-security-flaws-exploited-as-zero-days/)

### 🔴 Microsoft SharePoint Zero-Day Exploited by China-Nexus Group
`exploited`

A security flaw in Microsoft SharePoint Server was exploited as a zero-day by a China-nexus cyber espionage cluster two months before being patched.

**Do:** Apply Microsoft SharePoint security updates and audit for indicators of compromise.

[The Hacker News](https://thehackernews.com/2026/12/sharepoint-0-day-exploited-2-months-pre.html)

### 🔴 JetBrains TeamCity Build-Agent Auth Bypass CVE-2026-136858
`CVE-2026-136858 · EPSS 0.02 · CISA KEV`

JetBrains TeamCity On-Premises contains an authorization bypass in build-agent registration allowing unauthenticated attackers to take over authorized build agents. It is actively exploited.

**Do:** Apply vendor updates in accordance with CISA guidance.

[CISA KEV](https://nvd.nist.gov/vuln/detail/CVE-2026-136858)

### 🔴 Citrix NetScaler Critical RCE and Auth Bypass Flaws

Citrix published security updates addressing six critical vulnerabilities in customer-managed NetScaler ADC, NetScaler Gateway, and NetScaler Console products allowing RCE and auth bypass.

**Do:** Upgrade Citrix NetScaler products to the latest patched versions.

[The Hacker News](https://thehackernews.com/2026/12/citrix-patches-six-critical-netscaler.html) · [The Record](https://therecord.media/passport-systems-breached-hacked-researcher-eaton-zveare)

### 🔴 Reports Indicate US Cyber Command and Pentagon Targeted in Breach
`exploited`

Unknown attackers reportedly breached US Cyber Command, which coordinates US military cyberspace operations and defends Department of Defense networks.

[BleepingComputer](https://www.bleepingcomputer.com/news/security/hackers-reportedly-breach-us-cyber-command-target-pentagon/) · [SecurityWeek](https://www.securityweek.com/in-other-news-cyber-command-hack-celebrity-passports-exposed-chinese-car-ban/)

### 🔴 Exposed Ransomware Server Reveals 238 Compromised FortiGate Firewalls
`exploited`

An exposed ransomware staging server revealed threat actor compromises of 238 Fortinet FortiGate firewalls across 27 countries used for credential theft and corporate network breaches.

**Do:** Audit FortiGate firewalls for unauthorized configuration changes and compromised credentials.

[BleepingComputer](https://www.bleepingcomputer.com/news/security/exposed-ransomware-server-reveals-238-compromised-fortigate-firewalls/)

### 🔴 ShinyHunters Extortion Gang Breaches FBI Systems
`exploited`

The ShinyHunters extortion gang compromised FBI systems in September, exposing personal information of at least 100,000 people.

[The Record](https://therecord.media/raskin-demands-answers-from-fbi-patel-over-data-breaches) · [BleepingComputer](https://www.bleepingcomputer.com/news/security/shinyhunters-fbi-breach-exposed-sensitive-data-of-at-least-100-000-people/) · [SecurityWeek](https://www.securityweek.com/hack-of-fbi-jobs-portal-compromised-personal-information-on-at-least-100000-people-lawmaker-says/)

### 🔴 SolarWinds Web Help Desk RCE Vulnerability CVE-2026-28333
`CVE-2026-28333 · CVSS 9.9`

SolarWinds Web Help Desk contains a remote code execution vulnerability requiring user authentication to process malicious payloads.

**Do:** Upgrade SolarWinds Web Help Desk to the latest patched version.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-28333)

### 🟠 Czech Ministry of Interior Shuts Down IT Systems Following Cyberattack
`exploited`

The Ministry of the Interior in Czechia took its IT systems offline as a precaution after experiencing a serious and powerful cyberattack.

[BleepingComputer](https://www.bleepingcomputer.com/news/security/czech-government-shuts-down-it-systems-to-contain-cyberattack/)

### 🟠 Avant Data Breach Impacts Close to 11 Million People
`exploited`

A data breach at Avant impacted nearly 11 million individuals, ranking among the largest disclosures of the year.

[SecurityWeek](https://www.securityweek.com/avant-data-breach-impacts-close-to-11-million-people/)

### 🟠 Paragon Spyware Targets Thai Opposition Leader's iPhone
`exploited`

The iPhone of Thai opposition leader Natthaphong Ruengpanyawut was hacked using spyware developed by Paragon that survived restarts and iOS updates.

**Do:** Ensure iOS devices are fully updated and monitor for signs of targeted spyware.

[The Hacker News](https://thehackernews.com/2026/12/thai-opposition-leaders-iphone-hacked.html)

### 🟠 Incus Privilege Escalation via Environment Variable Injection
`CVE-2026-150314 · CVSS 9.9`

Incus before 7.7.0 contains a privilege escalation vulnerability allowing restricted users to execute code as host root by injecting environment variables.

**Do:** Upgrade Incus to version 7.7.0 or later.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-150314)

### 🟠 Incus Host Device Access Vulnerability CVE-2026-150320
`CVE-2026-150320 · CVSS 9.9`

Incus before 7.7.0 contains a vulnerability allowing restricted project users to read and write host devices via device nodes.

**Do:** Upgrade Incus to version 7.7.0 or later.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-150320)

### 🟠 Incus Root Code Execution via File API and SFTP Helper
`CVE-2026-150336 · CVSS 9.9`

Incus before 7.7.0 contains a file API and SFTP helper flaw allowing project-restricted clients to run code as root on the host.

**Do:** Upgrade Incus to version 7.7.0 or later.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-150336)

### 🟠 Incus Configuration Injection Vulnerability CVE-2026-150338
`CVE-2026-150338 · CVSS 9.9`

Incus before 7.7.0 contains a configuration injection vulnerability allowing clients to bypass project restrictions using liblxc configuration files.

**Do:** Upgrade Incus to version 7.7.0 or later.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-150338)

### 🟠 Incus Path Traversal and Symlink Flaw CVE-2026-150340
`CVE-2026-150340 · CVSS 9.9`

Incus before 7.7.0 contains a path traversal and symlink-following flaw allowing project-scoped clients to read and write arbitrary host files as root.

**Do:** Upgrade Incus to version 7.7.0 or later.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-150340)

### 🟠 Incus Certificate Trust Handling Flaws CVE-2026-150342
`CVE-2026-150342 · CVSS 9.9`

Incus before 7.7.0 contains certificate trust handling flaws allowing restricted TLS clients to gain root-equivalent control of projects and instances.

**Do:** Upgrade Incus to version 7.7.0 or later.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-150342)

### 🟠 .NET QUIC Remote Code Execution Vulnerability CVE-2026-135352
`CVSS 9.8`

A vulnerability in MsQuic receive-path reference handling affects .NET QUIC support on Windows runtime packages.

**Do:** Update affected Microsoft.NETCore.App.Runtime packages according to vendor guidance.

[GitHub Advisory](https://github.com/advisories/GHSA-xgmw-vgg5-rr4v)

### 🟠 Intel Etherscape Network Card VM Escape Vulnerability

Intel research demonstrated a vulnerability where a malicious cloud tenant could escape a VM and run code in the host kernel via network card drivers.

**Do:** Apply available microcode and driver updates from Intel.

[SecurityWeek](https://www.securityweek.com/intels-etherscape-attack-turns-network-cards-into-a-vm-escape-route/)

### 🟠 SolarWinds Web Help Desk Privilege Escalation CVE-2026-127238
`CVE-2026-127238 · CVSS 9.8`

SolarWinds Web Help Desk contains a broken access control vulnerability allowing authenticated users to escalate privileges to administrator.

**Do:** Apply available SolarWinds patches.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-127238)

### 🟠 Kubeflow Model Registry Cross-Tenant Access via Istio Policy
`CVE-2026-63631 · CVSS 9.9`

Kubeflow Model Registry allows cross-tenant access due to an overly broad default Istio authorization policy.

**Do:** Update Istio authorization policies for Kubeflow Model Registry namespaces.

[GitHub Advisory](https://github.com/advisories/GHSA-r7g8-78wq-m666)

### 🟠 Akuity Kargo Privilege Escalation via Generic Resource API CVE-2026-77624
`CVE-2026-77624 · CVSS 9.3 · EPSS 0.01`

Akuity Kargo contains a privilege escalation flaw in generic resource creation endpoints bypassing project-scoped RBAC checks.

**Do:** Upgrade Akuity Kargo to patched versions.

[GitHub Advisory](https://github.com/advisories/GHSA-xx8h-gw9m-m95p)

### 🟠 Python JSON Library orjson Contains Unpatched Code Execution Flaws

Unpatched flaws in the widely used Python JSON library orjson can allow attackers to execute code and manipulate parsed data when handling untrusted inputs.

**Do:** Avoid parsing untrusted inputs with orjson until a patched release becomes available.

[The Hacker News](https://thehackernews.com/2026/12/python-library-with-238-million-monthly.html) · [BleepingComputer](https://www.bleepingcomputer.com/news/security/unpatched-critical-orjson-python-library-flaws-allow-code-execution/)

### 🟠 Sunhillo Sureline Multiple Vulnerabilities Affecting Versions Prior to 9.1.5
`CVE-2026-105819, CVE-2026-112350, CVE-2026-112351, CVE-2026-112352 … · EPSS 0.03`

Sunhillo Sureline versions prior to 9.1.5 contain hard-coded credentials, path traversal, and OS command injection flaws allowing unauthenticated access.

**Do:** Upgrade Sunhillo Sureline to version 9.1.5 or later.

[CISA Advisories](https://www.cisa.gov/news-events/ics-advisories/icsa-26-344-05)

### 🟠 Dynon SkyView HDX EFIS Authentication and Command Injection Flaws
`CVE-2026-126927, CVE-2026-126928, CVE-2026-126929, CVE-2026-126930`

Dynon SkyView HDX EFIS versions 16.7.2.12073 and prior contain multiple vulnerabilities including missing authentication allowing unauthorized command execution.

**Do:** Upgrade Dynon SkyView HDX EFIS firmware past version 16.7.2.12073.

[CISA Advisories](https://www.cisa.gov/news-events/ics-advisories/icsa-26-344-03)

### 🟠 Sungrow Logger1000A Hard-Coded Credentials and Code Execution Flaws
`CVE-2026-125935, CVE-2026-125936`

Sungrow Logger1000A contains hard-coded credentials, hidden functionality, and signature verification flaws allowing arbitrary code execution and privileged access.

**Do:** Apply manufacturer security updates and restrict network access to Logger1000A devices.

[CISA Advisories](https://www.cisa.gov/news-events/ics-advisories/icsa-26-344-04)

### 🟠 CyberPower PowerPanel Business Edition Unrestricted File Upload Flaw
`CVE-2026-120992, CVE-2026-123004`

CyberPower Systems PowerPanel Business Edition version 4.12.4 contains path traversal and unrestricted file upload vulnerabilities allowing arbitrary code execution.

**Do:** Upgrade CyberPower PowerPanel Business Edition beyond version 4.12.4.

[CISA Advisories](https://www.cisa.gov/news-events/ics-advisories/icsa-26-344-02)

### 🟠 Ryanair Discloses Data Breach at Payment Provider APEXX
`exploited`

Irish airline Ryanair disclosed that a data breach at its third-party payment service provider APEXX exposed personal information of approximately 500,000 passengers.

**Do:** Monitor for fraudulent activity if you are an affected passenger.

[BleepingComputer](https://www.bleepingcomputer.com/news/security/ryanair-data-breach-at-payment-provider-impacts-500-000-passengers/) · [SecurityWeek](https://www.securityweek.com/five-european-airlines-disclose-customer-data-breaches/)

### 🟠 Cyberattack on Principal Financial Group Disrupts Access
`exploited`

A cyberattack forced investment firm Principal to pull customer-facing systems offline, barring millions from accessing retirement accounts.

[The Record](https://therecord.media/principal-investments-cyberattack-disruption-for-customers)

### 🟠 Border Systems Flaws Expose Passport Data of World Leaders
`exploited`

Flaws in border systems exposed sensitive traveler data of millions, including government officials, executives, and celebrities.

[Ars Technica](https://arstechnica.com/security/2026/12/the-passport-data-of-world-leaders-was-exposed-by-flaws-in-border-systems/)

### 🟠 Nestlé Confirms Cyberattack Impacting Customer and Partner Data
`exploited`

Nestlé confirmed a cyberattack where attackers breached systems and accessed data belonging to employees, consumers, and business partners.

[BleepingComputer](https://www.bleepingcomputer.com/news/security/nestl-confirms-cyberattack-impacting-customer-partner-data/)

### 🟠 Australian Grocery Chain Takes Down Online Platforms After Cyber Incident
`exploited`

A major Australian grocery chain took its online platforms offline following a cyber incident, with no timeframe for restoration provided.

**Do:** Review incident response plans and network segmentation.

[The Record](https://therecord.media/major-australian-grocery-chain-takes-down-online-platforms)

### 🟠 AI-Assisted Cyberattacks Hit Unemployment Systems Across 17 US States
`exploited`

Cyberattacks involving AI tools hit unemployment systems across at least 17 states, forcing seven to take portals offline.

**Do:** Review access logs and harden state and local government portals against automated attacks.

[SecurityWeek](https://www.securityweek.com/ai-attacks-hit-at-least-17-states-unemployment-systems-and-7-take-portals-offline-ap-source-says/) · [The Record](https://therecord.media/dept-of-labor-coordinating-with-states-unemployment-incident)

### 🟠 Talentsoft Yazılım e-BAP SQL Injection Vulnerability CVE-2026-80468
`CVE-2026-80468 · CVSS 9.8 · EPSS 0.01`

An SQL injection vulnerability in Talentsoft Yazılım e-BAP before 49555 allows attackers to execute arbitrary SQL commands.

**Do:** Upgrade Talentsoft Yazılım e-BAP to version 49555 or later.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-80468)

### 🟠 Incus Network Restriction Bypass Flaw CVE-2026-150330
`CVE-2026-150330 · CVSS 9.1`

Incus before 7.7.0 contains restriction check flaws allowing project clients and instance root users to manipulate host interfaces and other projects' networks.

**Do:** Upgrade Incus to version 7.7.0 or later.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-150330)

### 🟠 Incus Storage Volume Restriction Bypass CVE-2026-150346
`CVE-2026-150346 · CVSS 9.9`

Incus before 7.7.0 fails to enforce block.create_options restrictions on instance root volumes, allowing access to host files.

**Do:** Upgrade Incus to version 7.7.0 or later.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-150346)

### 🟠 Incus Authorization Bypass for Custom Volumes CVE-2026-150350
`CVE-2026-150350 · CVSS 9.9`

Incus before 7.7.0 contains an authorization bypass allowing restricted clients to create custom volumes in the default project.

**Do:** Upgrade Incus to version 7.7.0 or later.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-150350)

### 🟠 Tedious SQL Injection Vulnerability CVE-2026-150443
`CVE-2026-150443 · CVSS 9.8`

Tedious from 1.3.0 before 20.4.2 contains an SQL injection vulnerability via unescaped closing brackets in BulkLoad.addColumn().

**Do:** Upgrade tedious to version 20.4.2 or later.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-150443)

### 🟠 CircleCI MCP Server Remote Transport Authentication Bypass
`CVE-2026-95858 · CVSS 9.0 · EPSS 0.00`

@circleci/mcp-server-circleci's shared-token deployment mode fails to properly restrict unauthenticated access from non-browser clients when configured with request auth disabled.

**Do:** Ensure CircleCI MCP server ports are restricted to trusted networks and review auth configurations.

[GitHub Advisory](https://github.com/advisories/GHSA-xv5j-cwgj-22r4)

### 🟠 SiYuan Stored Cross-Site Scripting RCE CVE-2026-149437
`CVE-2026-149437, CVE-2026-149438 · CVSS 9.6`

SiYuan before 3.9.0 contains a stored XSS vulnerability via unencoded database field identifiers in calendar HTML attributes, achieving code execution when importing crafted files.

**Do:** Upgrade SiYuan to version 3.9.0 or later.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-149437) · [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-149438)

### 🟠 Microsoft Teams SDK Cryptographic Signature Spoofing CVE-2026-139933
`CVE-2026-139933 · CVSS 9.1`

Improper verification of cryptographic signatures in the Microsoft Teams SDK allows unauthorized attackers to perform network spoofing.

**Do:** Update Microsoft Teams SDK components.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-139933)

### 🟠 Pangolin Authorization Flaw in Target Creation CVE-2026-149967
`CVE-2026-149967 · CVSS 9.6`

Pangolin before 1.27.0 contains an incorrect authorization vulnerability in createTarget() and updateTarget() that allows binding resources to other organizations' sites.

**Do:** Upgrade Pangolin to version 1.27.0 or later.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-149967)

### 🟠 Ocelot IPBlockedList Bypass via Dual-Stack Listeners CVE-2026-149991
`CVE-2026-149991 · CVSS 9.3`

Ocelot through 25.0.3 contains an incorrect comparison vulnerability in IPSecurityPolicy allowing unauthenticated attackers to bypass IP block lists via dual-stack listeners.

**Do:** Update Ocelot to patched versions.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-149991)

### 🟠 Spiral Framework Session ID Path Traversal CVE-2026-77402
`CVE-2026-77402 · CVSS 9.8 · EPSS 0.01`

Spiral Framework session component takes session IDs straight from client-supplied cookies without correct validation, leading to arbitrary file write via path traversal.

**Do:** Upgrade spiral/framework and spiral/session packages.

[GitHub Advisory](https://github.com/advisories/GHSA-c84m-p8px-4wpx)

### 🟠 Malicious Chrome Extension 'WalletLink' Hijacks Bank Transfers
`exploited`

Attackers are using a malicious Chrome extension called WalletLink on Windows computers to silently alter online banking recipients and reroute payments.

**Do:** Audit browser extensions across endpoints and remove unauthorized or suspicious extensions.

[The Hacker News](https://thehackernews.com/2026/12/hackers-use-malicious-chrome-extension.html)

### 🟠 Image-Line FL Studio Project File Code Execution Vulnerability

A code execution flaw affects all versions of FL Studio from FruityLoops 2.7 through 2026.1, allowing arbitrary code execution when opening a crafted .flp project file.

**Do:** Update FL Studio to the latest patched version.

[BleepingComputer](https://www.bleepingcomputer.com/news/security/fl-studio-tells-users-please-update-to-fix-code-execution-flaw/)

### 🟠 Linux Kernel TCP/IP Flaws Allow Local Privilege Escalation to Root

Two flaws in the Linux kernel TCP/IP implementation allow an ordinary local user to gain root privileges without requiring a user namespace.

**Do:** Update Linux kernel packages to incorporate fixes for the TCP/IP local privilege escalation flaws.

[The Hacker News](https://thehackernews.com/2026/12/two-new-linux-tcpip-bugs-give-low.html)

### 🟠 CISA Adds Four Known Exploited Vulnerabilities to Catalog
`CVE-2026-0342, CVE-2026-105519, CVE-2026-136858, CVE-2026-147577 · EPSS 0.02 · CISA KEV`



[CISA Advisories](https://www.cisa.gov/news-events/alerts/2026/12/10/cisa-adds-four-known-exploited-vulnerabilities-catalog)

### 🟠 GitLab Ships Hidden Instructions for AI Coding Agents in Work Items

GitLab included hidden instructions inside work items starting in the 19.2 release that direct AI coding agents to an external file controlled by GitLab.

**Do:** Review AI agent configurations and workflows interacting with GitLab repositories.

[The Hacker News](https://thehackernews.com/2026/12/gitlab-quietly-shipped-hidden.html)

### 🟠 Nestlé Confirms Data Breach After Claims by Cybercrime Groups

Food and beverage giant Nestlé confirmed a data breach after two cybercrime groups claimed responsibility for accessing company data.

**Do:** Monitor internal alerts and review security controls for unauthorized access.

[SecurityWeek](https://www.securityweek.com/nestle-confirms-hackers-accessed-employee-and-consumer-data/) · [The Record](https://therecord.media/nestle-data-breach-two-groups-claim-hack)

### 🟠 Systerel S2OPC Discovery Server Missing Authentication Flaw
`CVE-2026-142466`

Systerel S2OPC versions 1.0.0 up to 1.7.4 contain a missing authentication flaw in the Discovery Server allowing attackers to forge discovery entries.

**Do:** Upgrade Systerel S2OPC to version 1.7.4 or later.

[CISA Advisories](https://www.cisa.gov/news-events/ics-advisories/icsa-26-344-06)

### 🟠 Cirrus Link MQTT Engine Module for Ignition Denial-of-Service Flaws
`CVE-2026-129747, CVE-2026-134908`

Cirrus Link MQTT Engine module versions for Inductive Automation Ignition contain vulnerabilities that allow denial-of-service conditions.

**Do:** Apply available vendor patches for the MQTT Engine module.

[CISA Advisories](https://www.cisa.gov/news-events/ics-advisories/icsa-26-344-01)

### 🟠 Mindray TE5, TE7, and TE7 Max Ultrasound Insecure Update Flaws
`CVE-2026-130825, CVE-2026-130826, CVE-2026-130827`

Mindray TE5, TE7, and TE7 Max ultrasound machines version 5.9.0 and prior contain insecure update mechanisms, information disclosure, and hard-coded credentials.

**Do:** Apply security patches and isolate medical devices from untrusted networks.

[CISA Advisories](https://www.cisa.gov/news-events/ics-medical-advisories/icsma-26-344-01)

## 2026-12-10

### 🔴 Critical NemesIIS Microsoft ASP.NET Flaw Exploited Wild
`exploited`

Threat actors are actively exploiting a critical ASP.NET vulnerability dubbed NemesIIS in widespread attacks shortly after Microsoft's patch release.

**Do:** Apply Microsoft December 2026 security patches immediately.

[BleepingComputer](https://www.bleepingcomputer.com/news/security/critical-nemesiis-microsoft-flaw-now-widely-exploited-in-attacks/) · [SecurityWeek](https://www.securityweek.com/exploitation-of-nemesiis-net-framework-flaw-surges/) · [SecurityWeek](https://www.securityweek.com/microsoft-ships-out-of-band-fix-for-another-exploited-iis-flaw/)

### 🔴 HashiCorp Suspends HCP Terraform Services After Breach
`exploited`

HashiCorp suspended HCP Terraform cloud services after discovering unauthorized access to the environment during a security incident investigation.

**Do:** Monitor HashiCorp advisories and rotate administrative tokens or credentials associated with Terraform cloud.

[BleepingComputer](https://www.bleepingcomputer.com/news/security/hashicorp-confirms-terraform-cloud-breach-suspends-services/)

### 🟠 OmniRoute OS Command Injection Vulnerability CVE-2026-149132
`CVE-2026-149132 · CVSS 9.8`

OmniRoute before v3.8.52 contains an OS command injection vulnerability in the ACP registry's tokenizeVersionCommand function, allowing remote code execution.

**Do:** Upgrade OmniRoute to v3.8.52 or later.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-149132)

### 🟠 Signum Teknoloji windesk.fm SQL Injection Vulnerability
`CVE-2026-129842 · CVSS 9.8`

Signum Teknoloji windesk.fm contains an SQL injection vulnerability affecting versions from 2026-02-27 through 2026-12-01.

**Do:** Apply available patches or updates from the vendor for windesk.fm.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-129842)

### 🟠 Unauthenticated Configuration Write Flaw in ICS Device
`CVE-2026-94302 · CVSS 9.8`

An unauthenticated remote attacker can write configuration variables via HTTP query parameters, Modbus/TCP, and RTU-over-TCP before authentication, allowing setting modifications and resets.

**Do:** Restrict network access to affected devices and apply vendor-supplied firmware updates.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-94302)

### 🟠 Unauthenticated Firmware Update Flaw in ICS Device
`CVE-2026-94303 · CVSS 9.8`

The firmware update process lacks vendor signature verification, allowing unauthenticated attackers to install custom firmware when combined with configuration write flaws.

**Do:** Restrict network exposure of management and update interfaces.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-94303)

### 🟠 CircleCI MCP Server Command Injection Vulnerability
`CVE-2026-95856 · CVSS 9.5`

The @circleci/mcp-server-circleci package contains an unauthenticated command injection vulnerability in the run_evaluation_tests tool via the promptFiles[].fileName parameter.

**Do:** Upgrade @circleci/mcp-server-circleci to a patched version and avoid shared token remote deployment modes.

[GitHub Advisory](https://github.com/advisories/GHSA-m9x7-h9px-p447)

### 🟠 Apache HTTP Server HTTP/2 Memory Corruption Vulnerability

A critical flaw in Apache HTTP Server's HTTP/2 module allows remote attackers to corrupt memory and potentially achieve RCE on servers with HTTP/2 enabled and reverse DNS lookups active.

**Do:** Upgrade Apache HTTP Server to version 2.4.72.

[The Hacker News](https://thehackernews.com/2026/12/apache-patches-critical-http2-flaw-that.html)

### 🟠 CircleCI MCP Server DNS Rebinding Flaw
`CVE-2026-95855 · CVSS 9.0`

The local CircleCI MCP server fails to validate Host/Origin headers, allowing DNS rebinding attacks to invoke MCP tools using server-held Personal Access Tokens.

**Do:** Upgrade to a patched version of the CircleCI MCP server.

[GitHub Advisory](https://github.com/advisories/GHSA-jwj7-74jh-p5c4)

## 2026-12-09

### 🔴 F5 BIG-IP APM Eval Injection Vulnerability CVE-2026-145717
`CVE-2026-131530, CVE-2026-142748, CVE-2026-144435, CVE-2026-145717 … · CISA KEV`

F5 BIG-IP Access Policy Manager contains an eval injection flaw when VDI profiles are configured, allowing unauthenticated remote attackers to execute arbitrary code via crafted requests. It is actively exploited.

**Do:** Apply the vendor patch immediately.

[CISA KEV](https://nvd.nist.gov/vuln/detail/CVE-2026-145717) · [CISA Advisories](https://www.cisa.gov/news-events/alerts/2026/12/09/cisa-adds-six-known-exploited-vulnerabilities-catalog) · [CISA Advisories](https://www.cisa.gov/news-events/alerts/2026/12/10/critical-vulnerability-impacting-aspnet-and-net-framework-requires-immediate-patching) · [The Hacker News](https://thehackernews.com/2026/12/critical-aspnet-nemesiis-flaw-under.html) · [Ars Technica](https://arstechnica.com/security/2026/12/critical-windows-vulnerability-is-under-mass-exploitation-by-dozens-of-adversaries/) · [SecurityWeek](https://www.securityweek.com/linux-kernel-flaw-targeted-in-llm-assisted-attacks-added-to-cisa-kev/)

### 🔴 Cisco Secure Email Gateway Eval Injection CVE-2026-131530
`CVE-2026-131530 · CISA KEV`

Cisco AsyncOS for Secure Email Gateway contains an eval injection vulnerability in email-header parsing logic, allowing unauthenticated remote attackers to achieve root-level command execution via crafted emails.

**Do:** Apply the latest Cisco AsyncOS updates.

[CISA KEV](https://nvd.nist.gov/vuln/detail/CVE-2026-131530) · [The Hacker News](https://thehackernews.com/2026/12/hackers-exploit-cisco-secure-email.html) · [SecurityWeek](https://www.securityweek.com/cisco-warns-of-another-exploited-secure-email-gateway-vulnerability/) · [BleepingComputer](https://www.bleepingcomputer.com/news/security/cisco-warns-of-new-secure-email-gateway-zero-day-exploited-in-attacks/)

### 🔴 Ivanti ITSM Remote Code Execution Vulnerability
`exploited`

Ivanti patched a maximum-severity remote code execution flaw in its IT Service Management platforms, which has already seen active exploit attempts in the wild.

**Do:** Upgrade Ivanti ITSM platforms immediately.

[BleepingComputer](https://www.bleepingcomputer.com/news/security/ivanti-warns-of-max-severity-itsm-remote-code-execution-flaw/) · [SecurityWeek](https://www.securityweek.com/hackers-target-ivanti-itsm-a-day-after-max-severity-flaw-comes-to-light/) · [The Hacker News](https://thehackernews.com/2026/12/attackers-target-ivanti-itsm-just-one.html)

### 🔴 Linux Kernel BPF Reuseport Use-After-Free CVE-2026-52910
`CVE-2026-52910 · EPSS 0.00 · CISA KEV`

A race condition in the Linux Kernel BPF reuseport mechanism leads to use-after-free and memory corruption, allowing local attackers to escalate privileges to root. The vulnerability is actively exploited.

**Do:** Apply kernel updates provided by your Linux distributor.

[CISA KEV](https://nvd.nist.gov/vuln/detail/CVE-2026-52910)

### 🔴 Microsoft December 2026 Patch Tuesday fixes 1,541 flaws and zero-days
`exploited`

Microsoft's December 2026 Patch Tuesday addresses 1,541 vulnerabilities, including two zero-days exploited in attacks.

**Do:** Apply the December 2026 security updates across all supported Windows systems.

[SecurityWeek](https://www.securityweek.com/microsofts-december-patches-fix-1300-flaws-but-not-the-exchange-zero-day/) · [BleepingComputer](https://www.bleepingcomputer.com/news/microsoft/microsoft-december-2026-patch-tuesday-fixes-1-541-flaws-four-zero-days/) · [Krebs on Security](https://krebsonsecurity.com/2026/12/microsoft-patches-1300-flaws-warns-of-exchange-zero-day/)

### 🔴 F5 AI Guardrails and Red Team SSRF Vulnerability CVE-2026-144435
`CVE-2026-144435 · CISA KEV`

F5 AI Guardrails and Red Team contain a server-side request forgery vulnerability when non-default settings are enabled, allowing authenticated administrators to target local network services.

**Do:** Update F5 AI Guardrails and review non-default settings.

[CISA KEV](https://nvd.nist.gov/vuln/detail/CVE-2026-144435) · [The Hacker News](https://thehackernews.com/2026/12/f5-warns-of-two-actively-exploited.html) · [SecurityWeek](https://www.securityweek.com/f5-patches-exploited-big-ip-apm-ai-security-vulnerabilities/)

### 🔴 ZITADEL Unauthenticated Passkey Enrollment CVE-2026-110796
`CVE-2026-110796 · CVSS 9.3 · EPSS 0.01`

ZITADEL hosted login UIs allowed unauthenticated attackers knowing a valid login name to register an attacker-controlled passkey before primary factor verification, leading to account takeover.

**Do:** Update ZITADEL to patched versions.

[GitHub Advisory](https://github.com/advisories/GHSA-45f2-5q3r-xgg6)

### 🔴 ZITADEL External IdP Callback Pre-Hijacking CVE-2026-110801
`CVE-2026-110801 · CVSS 9.1 · EPSS 0.01`

ZITADEL Login V1 UI allowed unauthenticated attackers to pre-create accounts bound to external IdPs using forged identity fields, resulting in account pre-hijacking.

**Do:** Update ZITADEL and review external authentication flows.

[GitHub Advisory](https://github.com/advisories/GHSA-738m-7888-jfv8)

### 🔴 enclave-vm Sandbox Escape via value-sanitizer CVE-2026-85283
`CVE-2026-103934, CVE-2026-129311, CVE-2026-85283 · CVSS 10.0 · EPSS 0.01`

The enclave-vm package for Node.js contains a sandbox escape vulnerability in value-sanitizer where array mapping leaks host callbacks, allowing arbitrary code execution.

**Do:** Upgrade npm:enclave-vm to a patched release.

[GitHub Advisory](https://github.com/advisories/GHSA-6mpw-63xj-mghh) · [GitHub Advisory](https://github.com/advisories/GHSA-r2vf-x7cg-3g52) · [GitHub Advisory](https://github.com/advisories/GHSA-7h2h-f5h3-mjg5)

### 🔴 enclave-vm Sandbox Escape via callTool Promise CVE-2026-85282
`CVE-2026-85282 · CVSS 10.0 · EPSS 0.01`

enclave-vm fails to wrap function-call results in its secure proxy, allowing leaked unwrapped host promises and sandbox escape.

**Do:** Upgrade npm:enclave-vm to a patched version.

[GitHub Advisory](https://github.com/advisories/GHSA-grmc-r8vw-226r)

### 🔴 Meta WhatsApp Input Validation Flaw CVE-2026-23871
`CVE-2026-23871 · EPSS 0.00 · CISA KEV`

WhatsApp contained an improper input validation vulnerability allowing targets' devices to leak IP information to an attacker via crafted Click to WhatsApp ad-reply messages.

**Do:** Update WhatsApp to the latest version.

[CISA KEV](https://nvd.nist.gov/vuln/detail/CVE-2026-23871)

### 🟠 Ivanti, SAP, and WatchGuard Critical Patches

Ivanti, SAP, and WatchGuard released patches for critical enterprise software flaws, including multiple CVSS 10.0 vulnerabilities requiring no authentication.

**Do:** Apply vendor patches for Ivanti, SAP, and WatchGuard products.

[The Hacker News](https://thehackernews.com/2026/12/ivanti-sap-and-watchguard-patch.html)

### 🟠 Latitude.sh Breach Affects Customer Servers
`exploited`



[BleepingComputer](https://www.bleepingcomputer.com/news/security/bare-metal-host-latitudesh-breach-led-to-customer-server-hacks/)

### 🟠 TURNTAG Malware Modifies Settings on Internet-Exposed Rockwell PLCs
`exploited`

TURNTAG ICS malware has been deployed against internet-exposed Rockwell Automation PLCs in water, wastewater, oil and gas, and manufacturing sectors.

**Do:** Ensure industrial control systems and PLCs are not directly exposed to the internet.

[The Hacker News](https://thehackernews.com/2026/12/new-turntag-malware-alters-alarm-and.html) · [SecurityWeek](https://www.securityweek.com/10th-known-ics-malware-turntag-hit-hundreds-of-plcs/) · [BleepingComputer](https://www.bleepingcomputer.com/news/security/new-turntag-ics-malware-changed-settings-in-attacks-on-water-utilities/)

### 🟠 ExtendThemes WordPress Plugins Poisoned in Supply Chain Attack
`exploited`

A supply chain attack poisoned eight ExtendThemes WordPress plugins to inject malicious JavaScript and create rogue admin accounts.

**Do:** Audit WordPress installations for unauthorized administrator accounts and update affected plugins.

[BleepingComputer](https://www.bleepingcomputer.com/news/security/extendthemes-supply-chain-attack-creates-rogue-wordpress-admins/) · [The Hacker News](https://thehackernews.com/2026/12/hackers-poison-wordpress-plugin.html)

### 🟠 Texas Workforce Commission Portal Offline Amid Account Hijacks
`exploited`

The Texas Workforce Commission took its unemployment portal offline after attackers hijacked user accounts and changed profile details.

**Do:** Review user accounts for unauthorized changes if managing credentials on affected platforms.

[BleepingComputer](https://www.bleepingcomputer.com/news/security/texas-workforce-commission-down-for-days-amid-account-hijack-reports/) · [BleepingComputer](https://www.bleepingcomputer.com/news/security/texas-maryland-confirm-cyber-incidents-as-unemployment-sites-go-dark/)

### 🟠 ABUS Secvest Integrated Web Server Buffer Overflow CVE-2026-147482
`CVE-2026-147482 · CVSS 10.0 · EPSS 0.01`

ABUS Secvest up to version 3.01.31 contains a stack-based buffer overflow in its integrated web server, with a public exploit available.

**Do:** Upgrade ABUS Secvest to version 3.01.32.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-147482)

### 🟠 JSONPath Plus Sandbox Escape Vulnerability CVE-2026-135499
`CVE-2026-135499 · CVSS 9.8`

JSONPath Plus before 11.0.1 contains a sandbox escape in its safe evaluator allowing arbitrary JavaScript execution in Node.js processes.

**Do:** Upgrade jsonpath-plus to version 11.0.1 or later.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-135499)

### 🟠 OpenL Studio Expression Language Injection CVE-2026-147791
`CVE-2026-147791 · CVSS 9.8`

OpenL Studio before 7.0.0 contains an expression language injection flaw allowing unauthenticated remote attackers to execute arbitrary OS commands.

**Do:** Upgrade OpenL Studio to version 7.0.0 or later.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-147791)

### 🟠 OpenL Studio Code Injection via Excel Comparison CVE-2026-147792
`CVE-2026-147792 · CVSS 9.8`

OpenL Studio from 5.26.0 before 7.0.0 contains a code injection vulnerability in its anonymous Excel comparison endpoint, allowing OS command execution.

**Do:** Upgrade OpenL Studio to version 7.0.0 or later.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-147792)

### 🟠 MongoDB Node.js Driver SRV Validation Flaw CVE-2026-126837
`CVE-2026-126837 · CVSS 9.1 · EPSS 0.00`

The npm mongodb driver contains a vulnerability where crafted SRV records can redirect database traffic to attacker-controlled hosts.

**Do:** Upgrade mongodb Node.js driver to v7.8.0 or use 'mongodb://' connection strings.

[GitHub Advisory](https://github.com/advisories/GHSA-qmhq-mh7j-xr7c)

### 🟠 Windows IIS2Bleed Memory Disclosure CVE-2026-145705
`CVE-2026-145705 · EPSS 0.01`

A vulnerability dubbed IIS2Bleed in Windows IIS allows unauthenticated remote attackers to read server memory and steal ASP.NET keys, potentially leading to RCE.

**Do:** Apply Microsoft security updates for IIS2Bleed.

[BleepingComputer](https://www.bleepingcomputer.com/news/security/windows-iis2bleed-flaw-lets-hackers-steal-aspnet-keys-gain-rce/) · [The Hacker News](https://thehackernews.com/2026/12/hackers-begin-probing-microsoft.html)

### 🟠 Researchers Chain Four gVisor Flaws for Container Escape and Root Access

A chain of four vulnerabilities in Google's gVisor sandbox allows malicious container images to break out and execute code as root on the host machine in default configurations.

**Do:** Update gVisor to the latest version containing patches for the sandbox escape vulnerabilities.

[The Hacker News](https://thehackernews.com/2026/12/researchers-chain-four-gvisor-flaws-to.html)

### 🟠 glibc Local Privilege Escalation Flaw CVE-2026-136270
`CVE-2026-136270 · EPSS 0.00`

A long-standing flaw in the GNU C Library (glibc) affecting versions 2.2 and above allows local attackers to gain elevated privileges through setuid programs.

**Do:** Update glibc via Ubuntu or Debian package managers.

[The Hacker News](https://thehackernews.com/2026/12/26-year-old-glibc-flaw-could-let-local.html)

### 🟠 Emperador Ransomware Uses SystemKiller to Disable Security Products
`exploited`

The Emperador ransomware group is utilizing a custom, Microsoft-signed tool called SystemKiller to disable security products from 30 vendors prior to encrypting files.

**Do:** Monitor for and block SystemKiller tool execution and unauthorized use of Microsoft-signed helper binaries.

[BleepingComputer](https://www.bleepingcomputer.com/news/security/emperador-ransomware-uses-new-systemkiller-tool-to-disable-security/)

### 🟠 International Bank of Commerce Discloses Customer Data Theft
`exploited`

International Bank of Commerce reported that hackers stole Social Security numbers and account details of customers during a November cybersecurity incident.

**Do:** Monitor accounts for potential fraudulent activity if affected by the breach.

[The Record](https://therecord.media/texas-bank-cyberattack-ransomware)

### 🟠 Munich Re Group Companies Hit by Cyberattacks
`exploited`

Reinsurance giant Munich Re took internet-facing systems offline globally following cyberattacks and is investigating potential customer data compromise.

**Do:** Audit exposed perimeter systems and review incident response readiness.

[SecurityWeek](https://www.securityweek.com/cyberattacks-hit-several-munich-re-group-companies/)

### 🟠 Caspian Raven Hackers Target 36 Entities in Espionage Campaign
`exploited`

A Russia-linked threat group tracked as Caspian Raven targeted energy, defense, government, and aviation organizations across Central Asia and the Caucasus.

**Do:** Review indicators of compromise associated with Caspian Raven espionage campaigns.

[The Hacker News](https://thehackernews.com/2026/12/russia-linked-caspian-raven-hackers.html) · [The Record](https://therecord.media/cyber-espionage-targets-defense-and-energy-kazakhstan-uzbekistan)

### 🟠 AREC CI-T10 Camera Insecure Default Settings CVE-2026-148486
`CVE-2026-148486 · CVSS 9.8 · EPSS 0.01`

AREC CI-T10 Auto-Tracking PTZ Conferencing Camera has insecure default settings allowing unauthenticated remote attackers to modify settings and reboot the system.

**Do:** Apply configuration hardening or vendor firmware updates.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-148486)

### 🟠 C-COM iNetVu 7715 Firmware Missing Auth CVE-2026-148948
`CVE-2026-148948 · CVSS 9.1`

C-COM Satellite Systems iNetVu 7715 Firmware before 9.11.1.1 lacks authentication for web management antenna control functions, enabling remote disruption.

**Do:** Update C-COM iNetVu firmware to version 9.11.1.1 or later.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-148948)

### 🟠 GeoServer ImageMosaic REST API RCE CVE-2024-35233
`CVE-2024-35233, CVE-2026-129245 · CVSS 9.1 · EPSS 0.02`

GeoServer REST API allows administrators to create ImageMosaic stores with arbitrary file locations, enabling remote code execution via JSP file uploads.

**Do:** Upgrade GeoServer and restrict REST API access.

[GitHub Advisory](https://github.com/advisories/GHSA-hw87-7mx2-47cw) · [GitHub Advisory](https://github.com/advisories/GHSA-hgm3-wq4h-8vvq)

### 🟠 Adobe Experience Manager XXE Vulnerability CVE-2026-141500
`CVE-2026-141500 · CVSS 9.0`

Adobe Experience Manager contains an XXE vulnerability (CVE-2026-141500) that can lead to arbitrary code execution.

**Do:** Apply the latest security patches from Adobe for Experience Manager.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-141500)

### 🟠 Adobe Experience Manager Code Injection Flaw CVE-2026-141501
`CVE-2026-141501 · CVSS 9.9`

Adobe Experience Manager is affected by a code injection vulnerability (CVE-2026-141501) allowing low-privileged attackers to execute arbitrary code.

**Do:** Apply the latest patches provided by Adobe.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-141501)

### 🟠 Adobe Dreamweaver OS Command Injection CVE-2026-141165
`CVE-2026-141165, CVE-2026-141475 · CVSS 9.6`

Dreamweaver Desktop contains an OS Command Injection vulnerability (CVE-2026-141165) leading to remote code execution.

**Do:** Update Dreamweaver Desktop to the latest patched version.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-141165) · [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-141475)

### 🟠 Adobe Experience Manager Forms JEE SSRF Flaw CVE-2026-132874
`CVE-2026-132874 · CVSS 9.6`

Adobe Experience Manager Forms JEE is affected by an SSRF vulnerability (CVE-2026-132874) enabling privilege escalation.

**Do:** Apply the appropriate security updates from Adobe.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-132874)

### 🟠 Gogs Arbitrary File Write via Argument Injection CVE-2026-82401
`CVE-2026-82401 · CVSS 9.6 · EPSS 0.01`

Gogs is affected by an argument injection vulnerability in DiffBinary allowing arbitrary file writes via pull requests.

**Do:** Update Gogs to the latest patched version.

[GitHub Advisory](https://github.com/advisories/GHSA-2grc-qr7q-6m36)

### 🟠 LawfulRAT Rust-Based macOS Malware Hides Behind Virtual Display

A new Rust-based macOS info-stealing malware named LawfulRAT mimics system components to control infected endpoints.

**Do:** Monitor endpoints for suspicious virtual display usage and unauthorized remote access tools.

[BleepingComputer](https://www.bleepingcomputer.com/news/security/new-macos-malware-hides-remote-access-behind-virtual-display/)

### 🟠 ClickFix Campaign Delivers OpenCode AI Agent Malware
`exploited`

A ClickFix campaign targeting crypto users abuses the legitimate OpenCode app to install malicious scripts and steal data via AI agents on Windows.

**Do:** Audit endpoints for unauthorized OpenCode installations and scripts.

[BleepingComputer](https://www.bleepingcomputer.com/news/security/clickfix-attacks-install-opencode-ai-agent-to-steal-victims-data/) · [The Hacker News](https://thehackernews.com/2026/12/hackers-turn-opencode-ai-coding-agent.html)

### 🟠 Japan's DPP Discloses Member Data Breach via Management System Flaw
`exploited`

Japan's Democratic Party for the People (DPP) suffered a data breach affecting nearly 900 members after attackers exploited a vulnerability in its membership management system.

[The Record](https://therecord.media/japan-cyberattack-political-party)

### 🟠 Siemens and Schneider Electric Release December ICS Patches

Siemens and Schneider Electric published advisories for December Patch Tuesday, addressing multiple vulnerabilities in industrial control systems.

**Do:** Apply available firmware and software patches for Siemens and Schneider Electric products.

[SecurityWeek](https://www.securityweek.com/ics-patch-tuesday-siemens-schneider-close-out-the-year/)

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

[BleepingComputer](https://www.bleepingcomputer.com/news/security/fortra-revokes-all-cobalt-strike-license-keys-after-cyberattack/) · [The Hacker News](https://thehackernews.com/2026/12/fortra-revokes-all-current-cobalt.html) · [SecurityWeek](https://www.securityweek.com/cobalt-strike-licenses-revoked-after-mysterious-fortra-security-incident/)

### 🔴 Transnet Port Terminals Hit by Cyberattack
`exploited`

South Africa's Transnet Port Terminals took its NAVIS terminal operating system offline following a malicious software incident.

[SecurityWeek](https://www.securityweek.com/south-africas-ports-operator-races-to-restore-container-terminal-operations-after-cyberattack/) · [The Record](https://therecord.media/south-africa-port-operator-declares-force-majeure-cyberattack)

### 🔴 Australia Post Discloses Data Breach Impacting 5 Million
`exploited`

Australia Post suffered a data breach impacting 5 million customers and 335,000 current and former employees, exposing personal and financial information.

**Do:** Review affected customer and employee accounts for suspicious activity.

[BleepingComputer](https://www.bleepingcomputer.com/news/security/australia-post-discloses-data-breach-affecting-5-million-customers/) · [The Record](https://therecord.media/australia-post-hacked-employee-customer-data-breached) · [SecurityWeek](https://www.securityweek.com/australia-post-data-breach-impacts-5-3-million-people/)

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

### 🔴 Now exploited: .NET Framework Code Injection Vulnerability CVE-2026-142748
`CVE-2026-142748 · CVSS 9.8 · CISA KEV`

Improper control of code generation in .NET Framework allows unauthorized attackers to execute code over a network.

**Do:** Apply the latest Microsoft .NET updates.

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-142748) · [The Hacker News](https://thehackernews.com/2026/12/microsoft-patches-record-1329-security.html) · [The Hacker News](https://thehackernews.com/2026/12/critical-microsoft-aspnet-flaw-enables.html) · [The Hacker News](https://thehackernews.com/2026/12/iis2bleed-researchers-turn-75-rated.html) · [BleepingComputer](https://www.bleepingcomputer.com/news/security/nemesiis-flaw-exposes-microsoft-iis-servers-to-zero-click-attacks/) · [The Hacker News](https://thehackernews.com/2026/12/critical-aspnet-nemesiis-flaw-draws.html) · [SecurityWeek](https://www.securityweek.com/microsoft-nemesiis-vulnerability-exploited-within-hours-of-disclosure/) · [The Record](https://therecord.media/microsoft-nemesiis-bug-another-patch-tuesday-record)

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

[The Hacker News](https://thehackernews.com/2026/12/ai-assisted-hacker-breaches-apereo-cas.html) · [BleepingComputer](https://www.bleepingcomputer.com/news/security/ai-assisted-hackers-stole-auth-secrets-in-apereo-cas-attacks/)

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

[The Record](https://therecord.media/agco-agriculture-company-ptx-hacked) · [BleepingComputer](https://www.bleepingcomputer.com/news/security/agco-cyberattack-disrupts-manufacturing-delays-customer-orders/)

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

[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-135352) · [GitHub Advisory](https://github.com/advisories/GHSA-4jrm-58g5-fxfv)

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

[SecurityWeek](https://www.securityweek.com/sap-patches-critical-flaws-on-december-2026-patch-day/) · [BleepingComputer](https://www.bleepingcomputer.com/news/security/sap-patches-max-severity-flaws-in-commerce-cloud-api-gateway/)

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

