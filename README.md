# Awesome-Security-Operations-Posture-Management

# Top Security Operations & Posture Management Ecosystem

**Curated List of SaaS/Enterprise Platforms & Open-Source GitHub Projects**  
*Focused on Cloud Security Posture Management (CSPM), CNAPP, Kubernetes & IaC Security, Attack Path Graph Analysis, Runtime XDR & Continuous Compliance*  
**Last updated: December 2026**

This repository tracks notable **SaaS/enterprise platforms** and **open-source projects** for **Security Operations & Posture Management**. These systems continuously audit multi-cloud configurations, Kubernetes clusters, Infrastructure-as-Code (IaC) templates, identities (CIEM), container images, and runtime workloads—eliminating misconfigurations, mapping toxic attack paths, enforcing compliance frameworks (CIS, SOC 2, ISO 27001, PCI-DSS), and automating SecOps remediation.

**Examples** include Intuit Security Center, Wiz, CrowdStrike Falcon Cloud Security, Palo Alto Prisma Cloud, Orca Security, Lacework (FortiCNAPP), SentinelOne Singularity Cloud, Microsoft Defender for Cloud, Datadog Cloud Security, and Splunk Enterprise Security (the category leaders).

**Open-source emphasis**: This section is heavily expanded with every major active project for multi-cloud CSPM scanners, cloud asset & attack-path graph engines, Infrastructure-as-Code (IaC) policy scanners, Kubernetes security posture tools, eBPF runtime protection, and unified XDR/SIEM platforms — ideal for cloud security architects, DevSecOps engineers, SOC analysts, and compliance teams.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Intuit Security Center & Compliance Operations](https://intuit.com)**  
  Enterprise security posture, continuous compliance, and risk management ecosystem protecting cloud infrastructure, financial data pipelines, and customer trust at scale.

- **[Wiz](https://wiz.io)**  
  Agentless Cloud-Native Application Protection Platform (CNAPP) uniting CSPM, vulnerability management, CIEM, DSPM, and Security Graph attack-path analysis.

- **[CrowdStrike Falcon Cloud Security](https://crowdstrike.com)**  
  Unified CNAPP combining agentless cloud posture management (CSPM) and CIEM with real-time Falcon runtime workload protection and Next-Gen SIEM.

- **[Palo Alto Networks Prisma Cloud](https://paloaltonetworks.com)**  
  Comprehensive code-to-cloud CNAPP platform covering IaC scanning, CSPM, container/Kubernetes security, CWPP runtime defense, and WAAS.

- **[Orca Security](https://orca.security)**  
  Agentless cloud security platform powered by SideScanning technology to detect vulnerabilities, malware, misconfigurations, and IAM risks across multi-cloud environments.

- **[Lacework FortiCNAPP (Fortinet)](https://fortinet.com)**  
  AI-driven cloud-native security platform combining behavioral anomaly detection, CSPM compliance auditing, CIEM, and Kubernetes workload protection.

- **[SentinelOne Singularity Cloud Security](https://sentinelone.com)**  
  AI-powered CNAPP and XDR platform uniting agentless CSPM, offensive security path analysis, and real-time autonomous eBPF runtime protection.

- **[Microsoft Defender for Cloud](https://microsoft.com)**  
  Multi-cloud CNAPP and SecOps platform providing secure score posture tracking, attack path analysis, DevOps security, and workload protection across Azure, AWS, and GCP.

- **[Datadog Cloud Security](https://datadoghq.com)**  
  Real-time cloud security management platform uniting CSPM, Cloud Workload Security (eBPF), vulnerability management, and Cloud SIEM with live observability telemetry.

- **[Splunk Enterprise Security (Cisco)](https://splunk.com)**  
  Enterprise SecOps and SIEM platform correlating cloud posture findings, identity telemetry, and threat intelligence with risk-based alerting and SOAR automation.

## Open-Source GitHub Projects

- **[Prowler (`prowler-cloud/prowler`)](https://github.com)**  
  Leading open-source multi-cloud security posture management (CSPM) tool covering AWS, Azure, GCP, and Kubernetes with hundreds of checks for CIS, NIST, GDPR, HIPAA, and SOC 2.

- **[CloudQuery (`cloudquery/cloudquery`)](https://github.com)**  
  High-performance open-source ELT framework written in Go that syncs multi-cloud and SaaS asset configurations into SQL databases for custom CSPM policy queries.

- **[Steampipe (`turbot/steampipe`)](https://github.com)**  
  Open-source zero-ETL SQL engine enabling security teams to query live AWS, Azure, GCP, Kubernetes, and GitHub configurations with pre-built CIS and SOC 2 compliance benchmarks.

- **[Cartography (`cartography-cncf/cartography`)](https://github.com)**  
  CNCF open-source Python tool (created at Lyft) that consolidates cloud infrastructure, identities, and vulnerabilities into a Neo4j graph to visualize Wiz-style attack paths.

- **[CloudSploit (`aquasecurity/cloudsploit`)](https://github.com)**  
  Open-source cloud security configuration scanner by Aqua Security designed to detect misconfigurations and compliance drift across AWS, Azure, GCP, and Oracle Cloud.

- **[ScoutSuite (`nccgroup/ScoutSuite`)](https://github.com)**  
  Multi-cloud security auditing tool from NCC Group that gathers cloud provider API configurations offline and generates interactive HTML attack-surface reports.

- **[Cloud Custodian (`cloud-custodian/cloud-custodian`)](https://github.com)**  
  CNCF incubating rules engine for real-time cloud governance, security posture enforcement, automated remediation responders, and tag/cost compliance across AWS, Azure, and GCP.

- **[Trivy (`aquasecurity/trivy`)](https://github.com)**  
  All-in-one open-source security scanner detecting CVEs, IaC misconfigurations, exposed secrets, and SBOM issues across containers, Kubernetes clusters, filesystems, and Git repos.

- **[Checkov (`bridgecrewio/checkov`)](https://github.com)**  
  Static code analysis tool for Infrastructure-as-Code (Terraform, OpenTofu, CloudFormation, Kubernetes, Helm, Dockerfile) featuring 1,000+ built-in graph-based security policies.

- **[Kubescape (`kubescape/kubescape`)](https://github.com)**  
  CNCF incubating Kubernetes security posture platform providing cluster risk analysis, NSA/CISA & MITRE ATT&CK scanning, RBAC visualization, and eBPF runtime relevancy.

- **[kube-bench (`aquasecurity/kube-bench`)](https://github.com)**  
  Open-source tool by Aqua Security verifying whether Kubernetes clusters are deployed securely according to the official CIS Kubernetes Benchmark.

- **[Kyverno (`kyverno/kyverno`)](https://github.com)**  
  CNCF graduated Kubernetes-native policy engine allowing security teams to validate, mutate, and enforce posture guardrails on cluster resources using declarative YAML.

- **[Open Policy Agent / OPA (`open-policy-agent/opa`)](https://github.com)**  
  CNCF graduated general-purpose policy engine (using Rego) providing unified posture-as-code enforcement across Kubernetes admission controllers, Terraform plans, and microservices.

- **[Falco (`falcosecurity/falco`)](https://github.com)**  
  CNCF graduated cloud-native runtime security engine monitoring Linux kernel syscalls and eBPF events to detect container escapes, privilege escalations, and anomalous behavior.

- **[Tetragon (`cilium/tetragon`)](https://github.com)**  
  eBPF-based security observability and real-time runtime enforcement tool from Cilium blocking malicious process executions, file access, and network sockets in the kernel.

- **[Wazuh (`wazuh/wazuh`)](https://github.com)**  
  Unified open-source XDR and SIEM platform providing cloud posture monitoring, endpoint vulnerability detection, file integrity monitoring (FIM), and active SecOps response.

- **[CISO Assistant (`intuitem/ciso-assistant-community`)](https://github.com)**  
  Modern open-source GRC and security posture management platform tracking compliance audits (ISO 27001, SOC 2, NIST CSF, GDPR), risk matrices, and remediation plans.

- **[DefectDojo (`DefectDojo/django-DefectDojo`)](https://github.com)**  
  Leading open-source Application Security Posture Management (ASPM) and vulnerability aggregation platform deduplicating findings from 150+ scanners into unified risk metrics.

- **[OpenSearch Security Analytics (`opensearch-project/security-analytics`)](https://github.com)**  
  Open-source SIEM and SecOps engine featuring Sigma rule correlation, threat intelligence enrichment, and continuous security log alerting.

- **[TheHive (`TheHive-Project/TheHive`) & Shuffle (`Shuffle/Shuffle`)](https://github.com)**  
  Open-source Security Incident Response Platform (SIRP) and visual SOAR automation engine for triaging posture alerts and orchestrating automated SecOps playbooks.

### Additional Strong Open-Source Options

- **[Parliament / Policy Sentry (`salesforce/policy_sentry`)](https://github.com)** for open-source IAM least-privilege policy generation and CIEM auditing on cloud environments.
- **[Terrascan (`tenable/terrascan`)](https://github.com)** for detecting compliance and security violations across Infrastructure-as-Code templates before cloud provisioning.
