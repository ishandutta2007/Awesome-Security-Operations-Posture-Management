![Awesome Security Operations & Posture Management](assets/banner.svg)

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🛡️ Awesome-Security-Operations-Posture-Management

## 🚀 Top Security Operations & Posture Management Ecosystem

**Curated List of SaaS/Enterprise Platforms & Open-Source GitHub Projects**  

*Focused on Cloud Security Posture Management (CSPM), CNAPP, Kubernetes & IaC Security, Attack Path Graph Analysis, Runtime XDR & Continuous Compliance*  

**Last updated: December 2026**

This repository tracks notable **SaaS/enterprise platforms** and **open-source projects** for **Security Operations & Posture Management**. These systems continuously audit multi-cloud configurations, Kubernetes clusters, Infrastructure-as-Code (IaC) templates, identities (CIEM), container images, and runtime workloads—eliminating misconfigurations, mapping toxic attack paths, enforcing compliance frameworks (CIS, SOC 2, ISO 27001, PCI-DSS), and automating SecOps remediation.

**Examples** include Intuit Security Center, Wiz, CrowdStrike Falcon Cloud Security, Palo Alto Prisma Cloud, Orca Security, Lacework (FortiCNAPP), SentinelOne Singularity Cloud, Microsoft Defender for Cloud, Datadog Cloud Security, and Splunk Enterprise Security (the category leaders).

**Open-source emphasis**: This section is heavily expanded with every major active project for multi-cloud CSPM scanners, cloud asset & attack-path graph engines, Infrastructure-as-Code (IaC) policy scanners, Kubernetes security posture tools, eBPF runtime protection, and unified XDR/SIEM platforms — ideal for cloud security architects, DevSecOps engineers, SOC analysts, and compliance teams.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS/Hosted Platforms](#️-saashosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [📈 Star History](#-star-history)
- [💖 Support](#-support)

## 📊 Sector Overview & Market Dynamics

The global Cloud Security & CNAPP/SecOps market is estimated at **$20B–$35B+ in 2026** and is expanding rapidly at ~20%+ CAGR as enterprises consolidate point tools into unified posture and runtime platforms. The sector is **moderately concentrated at the top**—with hyperscalers and major platform vendors (Microsoft, Palo Alto Networks, CrowdStrike, Cisco/Splunk, and Google/Wiz) capturing a large share of enterprise spend—while remaining **vibrantly fragmented in specialized open-source and mid-market tooling**.

## ☁️ SaaS/Hosted Platforms

| Platform | Description | Starting Price | Free Tier / Trial Limits | Company Size (Revenue / Valuation) |
| :--- | :--- | :--- | :--- | :--- |
| **[Microsoft Defender for Cloud](https://microsoft.com)** | Multi-cloud CNAPP and SecOps platform providing secure score posture tracking, attack path analysis, DevOps security, and workload protection across Azure, AWS, and GCP. | **~$4.91/server/month** (Defender for Servers Plan 1); ~$14.60/server/month (Plan 2) | **Free Tier:** Foundational CSPM (asset inventory, MCSB recommendations); **30-day free trial** for paid workload plans (500 MB/server/day Log Analytics grant in Plan 2) | **~$331.84B** annual revenue (Microsoft) |
| **[Splunk Enterprise Security (Cisco)](https://splunk.com)** | Enterprise SecOps and SIEM platform correlating cloud posture findings, identity telemetry, and threat intelligence with risk-based alerting and SOAR automation. | **~$750–$2,000+ per GB/day/year** (ingest-based; ~$100k+/year typical entry) | **14-day free trial** (Splunk Cloud); **60-day trial** (Splunk Enterprise); permanent free license capped at **500 MB/day** indexing | **~$63.33B** annual revenue / ~$471B market cap (Cisco) |
| **[Intuit Security Center & Compliance Operations](https://intuit.com)** | Enterprise security posture, continuous compliance, and risk management ecosystem protecting cloud infrastructure, financial data pipelines, and customer trust at scale. | **Included** with Intuit platform subscriptions (QuickBooks/TurboTax/Mailchimp; internal enterprise ops) | **Free forever** public portal access (phishing reporting, security guidelines, bug bounty, trust/compliance docs) | **~$21.45B** annual revenue / ~$75B–$80B market cap (Intuit) |
| **[Palo Alto Networks Prisma Cloud](https://paloaltonetworks.com)** | Comprehensive code-to-cloud CNAPP platform covering IaC scanning, CSPM, container/Kubernetes security, CWPP runtime defense, and WAAS. | **Credit-based** enterprise licensing (typical entry contracts start ~$50k+/year via sales/AWS Marketplace) | **30-day free trial** (guided PoC for multi-cloud CSPM & workload protection) | **~$11.48B** annual revenue / ~$360.5B market cap (Palo Alto Networks) |
| **[Lacework FortiCNAPP (Fortinet)](https://fortinet.com)** | AI-driven cloud-native security platform combining behavioral anomaly detection, CSPM compliance auditing, CIEM, and Kubernetes workload protection. | **Per-vCPU** enterprise licensing (Standard, Professional, Enterprise tiers with minimum vCPU commitments) | **No self-serve free trial**; requires sales-led PoC (legacy Lacework free tiers sunset) | **~$8.8B–$9B** TTM revenue / ~$125.9B market cap (Fortinet) |
| **[CrowdStrike Falcon Cloud Security](https://crowdstrike.com)** | Unified CNAPP combining agentless cloud posture management (CSPM) and CIEM with real-time Falcon runtime workload protection and Next-Gen SIEM. | **~$59.99–$184.99/device/year** (Falcon endpoint baseline; cloud workloads priced per VM/container) | **15-day free trial** (no credit card required; online self-serve bundles capped at 100 devices) | **~$4.81B** annual revenue / ~$230B–$266B market cap (CrowdStrike) |
| **[Datadog Cloud Security](https://datadoghq.com)** | Real-time cloud security management platform uniting CSPM, Cloud Workload Security (eBPF), vulnerability management, and Cloud SIEM with live observability telemetry. | **$10/host/month** (CSM Pro); $25/host/month (CSM Enterprise) | **14-day free trial** (no credit card); general free tier covers **up to 5 hosts** (1-day retention, excludes security modules) | **~$3.43B** annual revenue / ~$63B–$67B market cap (Datadog) |
| **[SentinelOne Singularity Cloud Security](https://sentinelone.com)** | AI-powered CNAPP and XDR platform uniting agentless CSPM, offensive security path analysis, and real-time autonomous eBPF runtime protection. | **~$36/VM or node/month** (Cloud Workload Protection); ~$179.99/endpoint/year (Singularity Complete) | **No self-serve free trial**; sales/partner-led PoC (up to 60-day guarantee via select MSPs; 14-day data retention on base tier) | **~$1.09B** TTM revenue / ~$11B market cap (SentinelOne) |
| **[Wiz](https://wiz.io)** | Agentless Cloud-Native Application Protection Platform (CNAPP) uniting CSPM, vulnerability management, CIEM, DSPM, and Security Graph attack-path analysis. | **~$24,000–$25,000/year** (Wiz Essential base plan; metered per 100 workloads) | **No self-serve free trial or free tier**; requires sales-led PoC | **~$1B** ARR / **$32B** acquisition valuation by Alphabet (Wiz) |
| **[Orca Security](https://orca.security)** | Agentless cloud security platform powered by SideScanning technology to detect vulnerabilities, malware, misconfigurations, and IAM risks across multi-cloud environments. | **~$50,000–$150,000/year** (small deployments, 500–2,000 workloads) | **No self-serve free trial or free tier**; requires sales-led PoC | **~$64M–$143M** est. ARR / **$1.8B–$2.5B** valuation (Orca Security) |



## 🛠️ Open-Source GitHub Projects

- **[Trivy (`aquasecurity/trivy`)](https://github.com/aquasecurity/trivy)** [![GitHub Repo stars](https://img.shields.io/github/stars/aquasecurity/trivy?style=social&color=white)](https://github.com/aquasecurity/trivy/stargazers)  
  All-in-one open-source security scanner detecting CVEs, IaC misconfigurations, exposed secrets, and SBOM issues across containers, Kubernetes clusters, filesystems, and Git repos.

- **[osquery (`osquery/osquery`)](https://github.com/osquery/osquery)** [![GitHub Repo stars](https://img.shields.io/github/stars/osquery/osquery?style=social&color=white)](https://github.com/osquery/osquery/stargazers)  
  SQL-powered operating system instrumentation, monitoring, and analytics framework for endpoint visibility and SecOps posture querying across Linux, macOS, and Windows.

- **[Wazuh (`wazuh/wazuh`)](https://github.com/wazuh/wazuh)** [![GitHub Repo stars](https://img.shields.io/github/stars/wazuh/wazuh?style=social&color=white)](https://github.com/wazuh/wazuh/stargazers)  
  Unified open-source XDR and SIEM platform providing cloud posture monitoring, endpoint vulnerability detection, file integrity monitoring (FIM), and active SecOps response.

- **[Prowler (`prowler-cloud/prowler`)](https://github.com/prowler-cloud/prowler)** [![GitHub Repo stars](https://img.shields.io/github/stars/prowler-cloud/prowler?style=social&color=white)](https://github.com/prowler-cloud/prowler/stargazers)  
  Leading open-source multi-cloud security posture management (CSPM) tool covering AWS, Azure, GCP, and Kubernetes with hundreds of checks for CIS, NIST, GDPR, HIPAA, and SOC 2.

- **[Open Policy Agent / OPA (`open-policy-agent/opa`)](https://github.com/open-policy-agent/opa)** [![GitHub Repo stars](https://img.shields.io/github/stars/open-policy-agent/opa?style=social&color=white)](https://github.com/open-policy-agent/opa/stargazers)  
  CNCF graduated general-purpose policy engine (using Rego) providing unified posture-as-code enforcement across Kubernetes admission controllers, Terraform plans, and microservices.

- **[Kubescape (`kubescape/kubescape`)](https://github.com/kubescape/kubescape)** [![GitHub Repo stars](https://img.shields.io/github/stars/kubescape/kubescape?style=social&color=white)](https://github.com/kubescape/kubescape/stargazers)  
  CNCF incubating Kubernetes security posture platform providing cluster risk analysis, NSA/CISA & MITRE ATT&CK scanning, RBAC visualization, and eBPF runtime relevancy.

- **[Falco (`falcosecurity/falco`)](https://github.com/falcosecurity/falco)** [![GitHub Repo stars](https://img.shields.io/github/stars/falcosecurity/falco?style=social&color=white)](https://github.com/falcosecurity/falco/stargazers)  
  CNCF graduated cloud-native runtime security engine monitoring Linux kernel syscalls and eBPF events to detect container escapes, privilege escalations, and anomalous behavior.

- **[Checkov (`bridgecrewio/checkov`)](https://github.com/bridgecrewio/checkov)** [![GitHub Repo stars](https://img.shields.io/github/stars/bridgecrewio/checkov?style=social&color=white)](https://github.com/bridgecrewio/checkov/stargazers)  
  Static code analysis tool for Infrastructure-as-Code (Terraform, OpenTofu, CloudFormation, Kubernetes, Helm, Dockerfile) featuring 1,000+ built-in graph-based security policies.

- **[Kyverno (`kyverno/kyverno`)](https://github.com/kyverno/kyverno)** [![GitHub Repo stars](https://img.shields.io/github/stars/kyverno/kyverno?style=social&color=white)](https://github.com/kyverno/kyverno/stargazers)  
  CNCF graduated Kubernetes-native policy engine allowing security teams to validate, mutate, and enforce posture guardrails on cluster resources using declarative YAML.

- **[kube-bench (`aquasecurity/kube-bench`)](https://github.com/aquasecurity/kube-bench)** [![GitHub Repo stars](https://img.shields.io/github/stars/aquasecurity/kube-bench?style=social&color=white)](https://github.com/aquasecurity/kube-bench/stargazers)  
  Open-source tool by Aqua Security verifying whether Kubernetes clusters are deployed securely according to the official CIS Kubernetes Benchmark.

- **[Steampipe (`turbot/steampipe`)](https://github.com/turbot/steampipe)** [![GitHub Repo stars](https://img.shields.io/github/stars/turbot/steampipe?style=social&color=white)](https://github.com/turbot/steampipe/stargazers)  
  Open-source zero-ETL SQL engine enabling security teams to query live AWS, Azure, GCP, Kubernetes, and GitHub configurations with pre-built CIS and SOC 2 compliance benchmarks.

- **[ScoutSuite (`nccgroup/ScoutSuite`)](https://github.com/nccgroup/ScoutSuite)** [![GitHub Repo stars](https://img.shields.io/github/stars/nccgroup/ScoutSuite?style=social&color=white)](https://github.com/nccgroup/ScoutSuite/stargazers)  
  Multi-cloud security auditing tool from NCC Group that gathers cloud provider API configurations offline and generates interactive HTML attack-surface reports.

- **[CloudQuery (`cloudquery/cloudquery`)](https://github.com/cloudquery/cloudquery)** [![GitHub Repo stars](https://img.shields.io/github/stars/cloudquery/cloudquery?style=social&color=white)](https://github.com/cloudquery/cloudquery/stargazers)  
  High-performance open-source ELT framework written in Go that syncs multi-cloud and SaaS asset configurations into SQL databases for custom CSPM policy queries.

- **[Cloud Custodian (`cloud-custodian/cloud-custodian`)](https://github.com/cloud-custodian/cloud-custodian)** [![GitHub Repo stars](https://img.shields.io/github/stars/cloud-custodian/cloud-custodian?style=social&color=white)](https://github.com/cloud-custodian/cloud-custodian/stargazers)  
  CNCF incubating rules engine for real-time cloud governance, security posture enforcement, automated remediation responders, and tag/cost compliance across AWS, Azure, and GCP.

- **[DefectDojo (`DefectDojo/django-DefectDojo`)](https://github.com/DefectDojo/django-DefectDojo)** [![GitHub Repo stars](https://img.shields.io/github/stars/DefectDojo/django-DefectDojo?style=social&color=white)](https://github.com/DefectDojo/django-DefectDojo/stargazers)  
  Leading open-source Application Security Posture Management (ASPM) and vulnerability aggregation platform deduplicating findings from 150+ scanners into unified risk metrics.

- **[Tetragon (`cilium/tetragon`)](https://github.com/cilium/tetragon)** [![GitHub Repo stars](https://img.shields.io/github/stars/cilium/tetragon?style=social&color=white)](https://github.com/cilium/tetragon/stargazers)  
  eBPF-based security observability and real-time runtime enforcement tool from Cilium blocking malicious process executions, file access, and network sockets in the kernel.

- **[Terrascan (`tenable/terrascan`)](https://github.com/tenable/terrascan)** [![GitHub Repo stars](https://img.shields.io/github/stars/tenable/terrascan?style=social&color=white)](https://github.com/tenable/terrascan/stargazers)  
  Detect compliance and security violations across Infrastructure-as-Code templates before cloud provisioning.

- **[CISO Assistant (`intuitem/ciso-assistant-community`)](https://github.com/intuitem/ciso-assistant-community)** [![GitHub Repo stars](https://img.shields.io/github/stars/intuitem/ciso-assistant-community?style=social&color=white)](https://github.com/intuitem/ciso-assistant-community/stargazers)  
  Modern open-source GRC and security posture management platform tracking compliance audits (ISO 27001, SOC 2, NIST CSF, GDPR), risk matrices, and remediation plans.

- **[Velociraptor (`Velocidex/velociraptor`)](https://github.com/Velocidex/velociraptor)** [![GitHub Repo stars](https://img.shields.io/github/stars/Velocidex/velociraptor?style=social&color=white)](https://github.com/Velocidex/velociraptor/stargazers)  
  Advanced digital forensics and incident response (DFIR) endpoint visibility tool for rapid SecOps triage and threat hunting at scale.

- **[Cartography (`cartography-cncf/cartography`)](https://github.com/cartography-cncf/cartography)** [![GitHub Repo stars](https://img.shields.io/github/stars/cartography-cncf/cartography?style=social&color=white)](https://github.com/cartography-cncf/cartography/stargazers)  
  CNCF open-source Python tool (created at Lyft) that consolidates cloud infrastructure, identities, and vulnerabilities into a Neo4j graph to visualize Wiz-style attack paths.

- **[TheHive (`TheHive-Project/TheHive`)](https://github.com/TheHive-Project/TheHive)** [![GitHub Repo stars](https://img.shields.io/github/stars/TheHive-Project/TheHive?style=social&color=white)](https://github.com/TheHive-Project/TheHive/stargazers)  
  Scalable, open-source Security Incident Response Platform (SIRP) designed for SOC analysts to triage posture alerts and collaborate on investigations.

- **[CloudSploit (`aquasecurity/cloudsploit`)](https://github.com/aquasecurity/cloudsploit)** [![GitHub Repo stars](https://img.shields.io/github/stars/aquasecurity/cloudsploit?style=social&color=white)](https://github.com/aquasecurity/cloudsploit/stargazers)  
  Open-source cloud security configuration scanner by Aqua Security designed to detect misconfigurations and compliance drift across AWS, Azure, GCP, and Oracle Cloud.

- **[KICS (`Checkmarx/kics`)](https://github.com/Checkmarx/kics)** [![GitHub Repo stars](https://img.shields.io/github/stars/Checkmarx/kics?style=social&color=white)](https://github.com/Checkmarx/kics/stargazers)  
  Keeping Infrastructure as Code Secure — open-source static analysis solution for finding security vulnerabilities, compliance issues, and misconfigurations in IaC.

- **[Shuffle (`Shuffle/Shuffle`)](https://github.com/Shuffle/Shuffle)** [![GitHub Repo stars](https://img.shields.io/github/stars/Shuffle/Shuffle?style=social&color=white)](https://github.com/Shuffle/Shuffle/stargazers)  
  Open-source visual SOAR automation engine for orchestrating automated SecOps playbooks and incident response workflows.

- **[Parliament / Policy Sentry (`salesforce/policy_sentry`)](https://github.com/salesforce/policy_sentry)** [![GitHub Repo stars](https://img.shields.io/github/stars/salesforce/policy_sentry?style=social&color=white)](https://github.com/salesforce/policy_sentry/stargazers)  
  Open-source IAM least-privilege policy generation and CIEM auditing tool for cloud environments.

- **[OpenSearch Security Analytics (`opensearch-project/security-analytics`)](https://github.com/opensearch-project/security-analytics)** [![GitHub Repo stars](https://img.shields.io/github/stars/opensearch-project/security-analytics?style=social&color=white)](https://github.com/opensearch-project/security-analytics/stargazers)  
  Open-source SIEM and SecOps engine featuring Sigma rule correlation, threat intelligence enrichment, and continuous security log alerting.

## 📈 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Security-Operations-Posture-Management&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Security-Operations-Posture-Management&type=date&legend=top-left)

## 💖 Support

Thank you for exploring this curated ecosystem! 🙏 If you found this repository helpful, please consider **starring ⭐**, **forking 🍴**, and **sharing 📢** it with your SecOps and cloud security community.

[![Buy Me A Coffee / Sponsor](https://img.shields.io/badge/Sponsor-%E2%9D%A4-ff69b4?style=for-the-badge&logo=github-sponsors)](https://github.com/sponsors/ishandutta2007)
