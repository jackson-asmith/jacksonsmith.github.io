---
title: Experience
description: "Ten-plus years across software, platform, and infrastructure engineering: roles, projects, and technical skills."
permalink: /experience/
print_resume: true
---

# Experience

Need a résumé? <button type="button" class="print-button">Save this page as a PDF</button> For a quick chat, [email me](mailto:jackson@jacksonasmith.com) or connect on [LinkedIn](https://www.linkedin.com/in/jackson-a-smith/).
{: .no-print}

<div class="no-print" markdown="1">

## Key Projects & Initiatives

* **Shared Library Engineering**: Replaced copy-pasted helpers with shared, versioned modules (retry, email, HTTP resilience, GitHub platform primitives), now rolling out across all 12 team repos. The email module is now the mail standard for other Corporate Technology teams. Brought core automation to library standards: manifests, versioning, public/private API separation, docs, and the team's first unit tests with CI on every push and PR.

* **High Availability Architecture**: Part of the operations team that removed the single point of failure in core SQL infrastructure with a three-node availability group (sub-15-minute RTO), one piece of taking the platform from 40–60% to 99.99% availability.

* **Legacy Infrastructure Modernization**: Refactored critical systems (internal DNS, certificate lifecycle, syslog normalization), cutting operational escalations 50% over 12 months.

* **Security Engineering**: Worked with InfoSec on the Zscaler Zero Trust rollout (deployed the connectors, helped write the policies, and cut over 3,500 users), the certificate authority migration (Entrust → DigiCert with Azure KeyVault automation), PKI lifecycle management, and major security incident response.

</div>

## Roles

### Software Engineer | Public Consulting Group; Remote -- March 2026–Present

Technical owner of all code for prodapps, the Corporate Technology team that turns PCG's enterprise platforms into reliable, governed services and automation (four engineers, 12 repos). I turn one-off automation into reusable, tested engineering components.

#### Shared Libraries & Engineering Standards

* Replaced copy-pasted helpers with shared, versioned modules. Each app had its own retry and email logic, causing drift and unclear ownership. Made the case for the modules and built them; the email module is now the mail standard for other Corporate Technology teams and is rolling out across all 12 team repos.
* Standardized HTTP resilience (bounded retries, backoff, Retry-After handling), ending per-app reimplementations.
* Modernized email with a backward-compatible drop-in for Send-MailMessage: Graph by default, SMTP fallback, transport hidden from callers.
* Brought core automation to library standards: manifests, versioning, public/private API separation, docs, and test coverage.

#### GitHub Platform & Governance

* Built a shared GitHub platform layer (discovery, REST/GraphQL access, normalization) so governance and access-review tools share primitives instead of parallel implementations.
* Automated recurring GitHub access reviews on that layer, replacing manual examination.
* Put GitHub Copilot administration on a data-driven footing: consumption and seat-utilization reporting, policy assessment, governance standards for leadership, and cost controls automated through the billing API.
* Designed the BI solution for GitHub Enterprise billing (API ingestion, star-schema model, Power BI dashboards) and re-platformed the ETL to Python so the data team could own it.

#### Testing, CI & AI-Assisted Development

* Established the team's first Pester unit test suite, shared test infrastructure, and CI running on every push and PR, adding automated quality gates to an existing codebase that had none.
* Authored a GitHub Copilot custom-instructions file codifying the team's PowerShell style guide, cutting recurring AI-generated anti-patterns across the codebase before changes reach review.
* Use a structured AI-assisted development workflow daily: research findings and implementation plans are documented before any code is generated, with explicit review checkpoints to correct assumptions and scope. AI-authored code goes through the same tests and CI gates as any other change, preserving architectural control instead of accepting output wholesale.

<div class="no-print" markdown="1">

#### Beyond the Team

* Partnered with a junior engineer outside prodapps to make Corporate Technology's license-assignment automation reliable.
* Identified a credential-exposure risk while reviewing onboarding automation, treating security as part of correctness.

</div>

### Operations Engineer | Lincoln Investment; Remote -- April 2022–January 2026

Core member of the operations team that took a 1,200-server hybrid Azure/VMware platform (900 Linux, 300 Windows) from frequent outages (40–60% availability) to 99.99%, serving 3,500 users across 300+ offices.

#### What I owned

* **Monitoring:** designed and ran the observability platform (New Relic, Zabbix) with SLI/SLO-based alerting, cutting unplanned downtime 35% and catching failures before users did.
* **Automation:** owned OS and infrastructure deployment automation and the team's GitHub repository. Built the Satellite/SCCM patching pipeline that reduced monthly vulnerability exposure 70% and eliminated $400K/yr in outsourced patching.
* **Three virtualized datacenters:** ran day-to-day operations and led the vSphere 6.5 → 8.0.3 upgrade, improving resource efficiency 30%.
* **Legacy systems:** refactored internal DNS, certificate lifecycle, and syslog normalization, cutting operational escalations 50% over 12 months.
* **Integrations:** built unattended workflows across CrowdStrike, Microsoft Graph, and Atlassian REST APIs with retry logic and structured logging.

#### How we got there (team efforts where I was a core contributor)

* Removed the SQL single point of failure with a three-node availability group (sub-15-minute RTO).
* Rebuilt backup on NetBackup with Azure archive tier, improving RTO from 24 hours to 4; ran semiannual DR validation for line-of-business apps.
* Migrated workloads to Server 2022 and RHEL 8/9 18 months ahead of end of life.
* Federated identity across 20+ M365/Entra ID tenants from a single on-prem AD source.
* Moved the certificate authority from Entrust to DigiCert in six months, with Azure Key Vault automating renewals.

<div class="no-print" markdown="1">

#### Also

* Helped run our Azure VMs, applications, and application-layer gateways, and owned Entra ID and the automation around it.
* Deployed the connectors, helped write the policies, and handled cutover for 3,500 users in InfoSec's Zscaler Zero Trust rollout, and worked with InfoSec on incident response.
* Was a second set of eyes for our Java developers on production issues, through log analysis, app server tuning, and reading the code itself. They'd walk me through what the application should be doing, and between my questions and their answers we'd usually find what was wrong, cutting MTTR 40%.

</div>

<div class="early-roles" markdown="1">

### Network Analyst | Chester County Library System; Remote -- February 2019–April 2022

<div class="no-print" markdown="1">

#### Infrastructure Automation & Efficiency

* Replaced in-house Ghost imaging (several hours per machine, four at a time) with Dell factory provisioning via Image Assist and an automated PowerShell image-build pipeline, so devices were dropshipped plug-and-play to 18 branches. Lease refreshes across a 1,000-device fleet went from one library per day to several, freeing two of three technicians from several weeks of rollout work each cycle.
* Modernized network infrastructure across 18 public libraries by replacing legacy Cisco wireless controller with cloud-managed Meraki platform, reducing support overhead by 60% and cutting licensing costs by 40%.
* Taught 5–10 reference librarians enough HTML and CSS to publish their own content on our two websites (one I hosted, one on a CMS), so updates went live the same day instead of in 3–5 days.

#### Proactive Modernization & Business Continuity

* Led early adoption of Windows 11 and Server 2019, moving endpoints off Windows 10 about 3.5 years before its end of life and servers off Server 2012 R2 24 months before its end of life. Built PowerShell and MDT deployment tooling for zero-touch provisioning.
* Served as technical lead for County Disaster Recovery and Business Continuity planning. When about 300 staff went remote in 2020, expanded VPN capacity from about 15 users to 300 and made sure every site had redundant ISP failover. Most staff stayed hybrid on that setup.
* Mentored two junior system administrators.

</div>

### Service Analyst | County of Chester; West Chester, PA -- October 2016–February 2019

<div class="no-print" markdown="1">

* Supported 2,500+ users across a hybrid VMware/Windows/Linux environment with 95%+ CSAT.
* Advised the County Disaster Recovery and Business Continuity committees on high-availability architecture, network redundancy, and ISP failover.

</div>

### IT Consultant | Robert Half Technology; Philadelphia, PA -- February 2016–October 2016

<div class="no-print" markdown="1">

* Moved multi-site clients from on-premises Active Directory and Exchange to Azure AD and Microsoft 365 with zero data loss.
* Kept client Windows and Linux servers at 99.9% uptime through configuration management and patching.
* Coordinated infrastructure deployments with local vendors and clients' preferred partners, ran site walkthroughs with project managers and technicians, and signed off on the finished cabling and equipment installs.

</div>

### Technician | County of Chester; West Chester, PA -- April 2015–April 2016

<div class="no-print" markdown="1">

* Provided Level 2 technical support to 900+ users across county agencies, developing PowerShell automation scripts and documentation that reduced ticket escalations by 25%.

</div>

</div>

## Projects

### Open Source

**Duplicate-send safety, across three codebases:** Retrying a request after an ambiguous failure, such as a timeout or a 504, can deliver it twice. I built the rule against it into [Keel](/projects/keel/), my PowerShell modules, then found the same flaw in two other projects.

* **Microsoft Kiota:** Took Keel's rule upstream to Kiota, the HTTP runtime under the Microsoft Graph SDKs: never resend a request that may already have been processed. After I reported the bug and fixed it in .NET, the maintainer asked me to port it to every language. Designed an opt-in setting that retries a non-idempotent request (POST, PATCH) only when the server is known not to have processed it. Implemented it in all eight language SDKs ([.NET](https://github.com/microsoft/kiota-dotnet/pull/864), [Go](https://github.com/microsoft/kiota-http-go/pull/312), [Java](https://github.com/microsoft/kiota-java/pull/2251), [Python](https://github.com/microsoft/kiota-python/pull/897), [TypeScript](https://github.com/microsoft/kiota-typescript/pull/2230), [PHP](https://github.com/microsoft/kiota-php/pull/143), [Ruby](https://github.com/microsoft/kiota-ruby/pull/225), [Dart](https://github.com/microsoft/kiota-dart/pull/179)), tracing how each runtime orders its redirect and retry middleware, what a retry resends, and which extension points exist.
* After automated review flagged a 303-redirect edge case in Dart, found the same flaw in Go, where the rule could resend an already-accepted POST; fixed both and documented a library-level limitation in Dart. All eight PRs merged upstream. [Write-up: one retry fix, eight SDKs](/writing/2026/one-retry-fix-eight-sdks/).
* **Mailozaurr:** Found two bugs in this PowerShell email module. A Graph send could be delivered more than once, through retries after a 504 or SMTP fallback after a timeout, and that fallback failed outright when set up as its README showed. Reproduced both end to end before reporting them; the maintainer fixed both the same day and shipped the fixes in 3.1.5 ([#747](https://github.com/EvotecIT/Mailozaurr/issues/747), [#748](https://github.com/EvotecIT/Mailozaurr/issues/748)).

<div class="no-print" markdown="1">

### Home Projects

* Local LLM Infrastructure & Fine-Tuning: Run local models through Ollama (currently Qwen and DeepSeek) for private experimentation. Previously ran Mixtral 8x7B and 8x22B and fine-tuned a custom Mixtral 8x7B model, gaining hands-on experience with model architecture, quantization, and GPU resource optimization.
* Rocket.Chat Cloud Deployment: Deployed and managed Rocket.Chat in the public cloud on a Debian cluster (Node.js, MongoDB, NGINX) with automated SSL/TLS certificate lifecycle via Certbot/Let's Encrypt. Provisioned with Ruby/Shell (Chef) and monitored via Prometheus + Grafana.

</div>

## Community

### Vice President (previously Secretary) | League of Professional Systems Administrators (LOPSA); Volunteer -- September 2021–2025

Board member of a nonprofit professional association for systems administrators: appointed in 2021 and re-elected in 2022, 2023, and 2024.

<div class="no-print" markdown="1">

* Spent several years with the board trying to revitalize the organization. When its local chapters had all gone inactive, I proposed finding a larger organization to carry our members forward rather than letting LOPSA fade out.
* Helped lead the search, evaluating several potential partners before choosing the Association for Computing Machinery (ACM), the largest of them and the one that offered members the most.
* Dissolved LOPSA in 2025 and moved every current member to two years of ACM membership, with access to ACM's monthly publication, its Digital Library, and discounted O'Reilly Online Learning, after an open AMA with members.
* Quoted as a LOPSA board member in [Dice](https://www.dice.com/career-advice/systems-administrator-degree-do-you-need-one-to-succeed) on sysadmin careers.

</div>

## Technical Skills

* **Languages:** PowerShell, Python, Bash, Ruby; contributed upstream in C#, Go, Java, TypeScript, PHP, and Dart (Microsoft Kiota)
* **Testing & CI:** Pester, bats, ShellCheck, Go testing; GitHub Actions (CI quality gates, egress firewall); local HTTP stubs for failure testing
* **HTTP & API Engineering:** Retry and backoff policy, Retry-After, idempotency and duplicate-send safety, redirect handling; REST and GraphQL; Microsoft Graph, GitHub, Atlassian, CrowdStrike, Power BI APIs
* **GitHub Platform & Governance:** GitHub Enterprise, rulesets and required checks, secret scanning, `gh` CLI extensions, Copilot administration and billing API
* **Library Engineering:** Versioned modules, public/private API separation, architecture decision records (ADRs), documentation as part of the deliverable
* **AI-Assisted Development:** Claude Code, GitHub Copilot with custom instructions (daily development); Ollama with Qwen and DeepSeek (local models); Mixtral 8x7B (prior fine-tuning work)
* **Cloud & Infrastructure:** AWS, Azure; VMware vSphere, Hyper-V, VirtualBox
* **Automation & Infrastructure as Code:** Ansible, Terraform, HCL; Chef (familiar with Puppet and Salt)
* **Monitoring & Observability:** New Relic, Zabbix; Prometheus, Grafana; OpenTelemetry; rsyslog, Logstash (ELK Stack)
* {: .no-print} **Containerization:** Docker
* {: .no-print} **Databases:** Microsoft SQL Server; PostgreSQL, MySQL, MariaDB; MongoDB, Cassandra
* {: .no-print} **Version Control & Development Tools:** Git, GitHub, GitLab, Bitbucket; VS Code, Vim; Vagrant, VirtualBox; strace/truss, Valgrind; PowerCLI, MDT
* {: .no-print} **Configuration Management:** SCCM, Satellite
* {: .no-print} **Application Support:** Java application troubleshooting; XML configuration; Application server middleware
* {: .no-print} **Data & Analytics:** Power BI, DAX; Semantic modeling (star schema); ETL pipeline design (Python, Jupyter, PowerShell)
* {: .no-print} **Networking & Security:** Cisco, Meraki; DNS, PKI/Certificate Management; SSL/TLS Automation (Certbot, Let's Encrypt, ACME Protocol); OpenVPN, AnyConnect, GlobalProtect, Zscaler
* {: .no-print} **Web Services & Load Balancers:** NGINX, HAProxy; Apache httpd, IIS
* {: .no-print} **Backup Solutions:** Veritas NetBackup; Veritas HubStor (NetBackup SaaS Protection); Dell Avamar, Dell NetWorker; Veeam
* {: .no-print} **Directory Services & IAM:** Active Directory; 389 Directory Service, Samba; OneLogin, Okta
* {: .no-print} **Email & Messaging Platforms:** Microsoft Exchange (On-Premises & Online); Microsoft 365 & Teams Administration; Google Workspace Administration; Slack Administration (SAML/SSO Integration); Cisco Unified Communications; Email Authentication (DMARC, SPF, DKIM); SMTP Protocol & Relay Configuration (SendGrid, Mailgun, IIS); Compliance & eDiscovery (Purview, Smarsh)
* {: .no-print} **Operating Systems:** Linux: Debian, CentOS, RHEL; Unix: macOS, OpenBSD, FreeBSD; Windows: NT 3.1-11, Server 2003-2025
* {: .no-print} **Package Managers:** apt, dpkg, pkg, yum; chocolatey, nuget, winget (Windows)
* {: .no-print} **Collaboration Tools:** Jira, Confluence; Slack, Rocket.Chat, Microsoft Teams

## Education

**B.A., Political Science** | West Chester University, 2013
