### Lucas Barros

Based in Rio de Janeiro. I design and operate Kubernetes platforms for teams that ship to production every day, mostly in financial services.

Over the last years that meant running a fleet of 330 clusters behind ArgoCD, Atlantis and Rancher, turning EKS provisioning from a two-day manual process into a 40-minute Terraform/Terragrunt pipeline, moving a 3,000 jobs/day Jenkins farm to immutable infrastructure, and treating cloud cost as an engineering metric rather than a finance report.

I care about boring, predictable infrastructure: everything in code, every change reviewed, upgrades that nobody notices.

**Research**

[![ORCID](https://img.shields.io/badge/ORCID-0009--0001--8488--3597-A6CE39?logo=orcid&logoColor=white)](https://orcid.org/0009-0001-8488-3597)
[![Zenodo](https://img.shields.io/badge/Zenodo-papers%20%26%20data-1682D4?logo=zenodo&logoColor=white)](https://zenodo.org/search?q=metadata.creators.person_or_org.identifiers.identifier%3A0009-0001-8488-3597)
[![Articles](https://img.shields.io/badge/GitHub-articles-181717?logo=github)](https://github.com/lbarrosby/articles)

Empirical studies of how Kubernetes behaves in production: cost, networking, upgrades and API drift. Every paper ships with the data and the scripts that produce each number.

| Paper | Finding | DOI |
|---|---|---|
| [Removed but Still Shipped](https://github.com/lbarrosby/articles/tree/main/2026-removed-but-still-shipped) | 6.3% of public Helm charts still emit an API that Kubernetes 1.35 no longer serves | [10.5281/zenodo.25136605](https://doi.org/10.5281/zenodo.25136605) |
| [How Fast Must You Upgrade?](https://github.com/lbarrosby/articles/tree/main/2026-kubernetes-version-lifecycles) | Staying supported costs about 3 upgrades per year on EKS, AKS, GKE, OKE and DOKS (under review at JISA) | [10.5281/zenodo.25129015](https://doi.org/10.5281/zenodo.25129015) |
| [Same Cluster, Different Bill](https://github.com/lbarrosby/articles/tree/main/2026-same-cluster-different-bill) | The region alone works as a near-fixed price multiplier; São Paulo pays +59% on AWS and Azure | [10.5281/zenodo.25134120](https://doi.org/10.5281/zenodo.25134120) |
| [What Does a NetworkPolicy Cost?](https://github.com/lbarrosby/articles/tree/main/2026-networkpolicy-iptables-vs-ebpf) | On a small virtualized cluster, eBPF was not faster than iptables but propagated policies faster | [10.5281/zenodo.25126415](https://doi.org/10.5281/zenodo.25126415) |
| [Do Kubernetes-Native Guardrails Contain Small LLM Operators?](https://github.com/lbarrosby/articles/tree/main/2026-kubernetes-llm-guardrails) | Small LLM agents with kubectl resolved 3.6% of 450 incidents; RBAC and admission policy blocked every out-of-scope action | [10.5281/zenodo.25140310](https://doi.org/10.5281/zenodo.25140310) |
| [Measured, Not Assumed](https://github.com/lbarrosby/articles/tree/main/2026-measured-not-assumed) | Client-side measurements of node failure, drain and rollout, with a portable test kit | [10.5281/zenodo.25140312](https://doi.org/10.5281/zenodo.25140312) |

[All papers, data and scripts](https://github.com/lbarrosby/articles)

**Open source**

Contributing upstream across the cloud native ecosystem: CNCF projects like Kubernetes, Envoy, Prometheus, Argo, Crossplane, Headlamp and CoreDNS, plus Terraform providers, Helm charts and AI infrastructure tooling (NVIDIA device plugin, Ray, deepwiki-open).

**Practice exams**

I also write practice exams built from the official exam guides, with an explanation for every option. 699 on Udemy: 398 in English, 124 in Brazilian Portuguese for IT certifications, and 177 for Brazilian civil-service and other exams.

<details><summary><b>English editions</b> · 398</summary>

<details><summary><b>Kubernetes and CNCF</b> · 17</summary>

- [Argo Project CAPA](https://www.udemy.com/course/argo-project-capa-practice-exams-2026/)
- [CGOA Certified GitOps Associate](https://www.udemy.com/course/cgoa-practice-exams-2026-certified-gitops-associate/)
- [CKA Kubernetes Administrator](https://www.udemy.com/course/cka-practice-exams-2026-kubernetes-administrator-mock-tests/)
- [CKAD Kubernetes Application Developer](https://www.udemy.com/course/ckad-practice-exams-2026-kubernetes-application-developer/)
- [CKS Kubernetes Security Specialist](https://www.udemy.com/course/cks-practice-exams-2026-kubernetes-security-specialist/)
- [CNCF CBA Backstage Associate](https://www.udemy.com/course/cncf-cba-backstage-associate-practice-exams-2026/)
- [CNCF Cilium CCA](https://www.udemy.com/course/cncf-cilium-cca-practice-exams-2026/)
- [CNCF CNPA Platform Engineering](https://www.udemy.com/course/cncf-cnpa-platform-engineering-associate-practice-exams-2026/)
- [CNCF Istio ICA](https://www.udemy.com/course/cncf-istio-ica-practice-exams-2026/)
- [CrowdStrike CCFH Falcon Hunter](https://www.udemy.com/course/crowdstrike-ccfh-falcon-hunter-practice-exams-2027/)
- [CrowdStrike CCFP Falcon Practitioner](https://www.udemy.com/course/crowdstrike-ccfp-falcon-practitioner-practice-exams-2027/)
- [CrowdStrike CCFR Falcon Responder](https://www.udemy.com/course/crowdstrike-ccfr-falcon-responder-practice-exams-2027/)
- [KCNA Kubernetes and Cloud Native Associate](https://www.udemy.com/course/kcna-practice-exams-2026-kubernetes-cloud-native-associate/)
- [KCSA Kubernetes and Cloud Native Security Associate](https://www.udemy.com/course/kcsa-practice-exams-2026-kubernetes-security-associate/)
- [Kyverno KCA](https://www.udemy.com/course/kyverno-kca-practice-exams-2026/)
- [OpenTelemetry OTCA](https://www.udemy.com/course/opentelemetry-otca-practice-exams-2026/)
- [PCA Prometheus Certified Associate](https://www.udemy.com/course/pca-practice-exams-2026-prometheus-certified-associate/)

</details>
<details><summary><b>DevOps, Linux and tooling</b> · 31</summary>

- [CompTIA Linux+ XK0-006](https://www.udemy.com/course/comptia-linux-xk0-006-practice-exams-2026/)
- [Docker Certified Associate DCA](https://www.udemy.com/course/docker-certified-associate-dca-practice-exams-2026/)
- [FinOps Certified Practitioner (FOCP)](https://www.udemy.com/course/finops-focp-certified-practitioner-practice-exams-2026/)
- [GH-200 GitHub Actions](https://www.udemy.com/course/gh-200-github-actions-practice-exams-2026/)
- [GH-300 GitHub Copilot](https://www.udemy.com/course/gh-300-github-copilot-practice-exams-2026/)
- [GH-900 GitHub Foundations](https://www.udemy.com/course/gh-900-github-foundations-practice-exams-2026-c/)
- [ISTQB CT-GenAI Testing with GenAI](https://www.udemy.com/course/istqb-ct-genai-testing-with-genai-practice-exams-2026/)
- [ISTQB CTFL v4.0 Foundation Level](https://www.udemy.com/course/istqb-ctfl-v4-foundation-level-practice-exams-2026/)
- [LFCS Linux Foundation Sysadmin](https://www.udemy.com/course/lfcs-linux-foundation-sysadmin-practice-exams-2027/)
- [Linux Foundation LFCA](https://www.udemy.com/course/linux-foundation-lfca-practice-exams-2026/)
- [LPI 030-100 Web Development Essentials](https://www.udemy.com/course/lpi-030-100-web-development-essentials-practice-exams-2027/)
- [LPI DevOps Tools Engineer 701-200](https://www.udemy.com/course/lpi-devops-tools-engineer-701-200-practice-exams-2026/)
- [LPI Linux Essentials 010-200](https://www.udemy.com/course/lpi-linux-essentials-010-200-practice-exams-2026/)
- [LPI LPIC-2 202-450 Linux Services](https://www.udemy.com/course/lpi-lpic-2-202-450-linux-services-practice-exams-2026/)
- [LPI LPIC-3 300-300 Mixed Environments](https://www.udemy.com/course/lpi-lpic-3-300-300-mixed-environments-practice-exams-2027/)
- [LPI Open Source Essentials 050-100](https://www.udemy.com/course/lpi-open-source-essentials-050-100-practice-exams-2027/)
- [LPIC-1 Exam 101-500](https://www.udemy.com/course/lpic-1-exam-101-500-practice-exams-2026/)
- [LPIC-1 Exam 102-500](https://www.udemy.com/course/lpic-1-exam-102-500-practice-exams-2026/)
- [LPIC-2 201-450 Linux Administrator](https://www.udemy.com/course/lpic-2-201-450-linux-administrator-practice-exams/)
- [LPIC-3 305-300 Virtualization](https://www.udemy.com/course/lpic-3-305-300-virtualization-practice-exams-2026/)
- [MuleSoft Platform Architect I](https://www.udemy.com/course/mulesoft-platform-architect-i-practice-exams-2026/)
- [Oracle Java SE 21 Developer 1Z0-830](https://www.udemy.com/course/oracle-java-se-21-developer-professional-1z0-830-practice-exams-2026/)
- [RHCE EX294 Ansible](https://www.udemy.com/course/rhce-ex294-ansible-practice-exams-2027/)
- [RHCSA EX200 RHEL 10: Concepts and Commands Practice](https://www.udemy.com/course/rhcsa-ex200-rhel-10-concepts-and-commands-practice-tests/)
- [Salesforce Agentforce Sales Consultant](https://www.udemy.com/course/salesforce-agentforce-sales-consultant-practice-exams-2026/)
- [Salesforce Platform App Builder](https://www.udemy.com/course/salesforce-platform-app-builder-practice-exams-2026/)
- [Salesforce Platform Developer I PD1](https://www.udemy.com/course/salesforce-platform-developer-i-pd1-practice-exams-2026/)
- [Terraform Associate (004)](https://www.udemy.com/course/terraform-associate-004-practice-exams-2026/)
- [Terraform Pro (Infrastructure Engineer 002)](https://www.udemy.com/course/terraform-professional-infrastructure-engineer-002-practice-exams/)
- [Ubiquiti UniFi UFSP Full-Stack](https://www.udemy.com/course/ubiquiti-unifi-ufsp-full-stack-professional-practice-exams-2027/)
- [Vault Associate (003)](https://www.udemy.com/course/hashicorp-vault-associate-003-practice-exams-2026/)

</details>
<details><summary><b>AWS</b> · 11</summary>

- [AI Practitioner AIF-C01](https://www.udemy.com/course/aws-certified-ai-practitioner-aif-c01-practice-exams-u/)
- [Cloud Practitioner CLF-C02](https://www.udemy.com/course/aws-certified-cloud-practitioner-clf-c02-practice-exams-q/)
- [CloudOps Engineer Associate SOA-C03](https://www.udemy.com/course/aws-cloudops-engineer-associate-soa-c03-practice-exams-2026-n/)
- [Data Engineer Associate DEA-C01](https://www.udemy.com/course/aws-data-engineer-associate-dea-c01-practice-exams-2026-s/)
- [Developer Associate DVA-C02](https://www.udemy.com/course/aws-developer-associate-dva-c02-practice-exams-2026-e/)
- [DevOps Engineer Professional DOP-C02](https://www.udemy.com/course/aws-devops-engineer-professional-dop-c02-practice-exams-2026/)
- [Generative AI Developer AIP-C01](https://www.udemy.com/course/aws-generative-ai-developer-aip-c01-practice-exams-2026/)
- [Machine Learning Engineer Associate MLA-C02](https://www.udemy.com/course/aws-machine-learning-engineer-mla-c02-practice-exams-2026/)
- [Security Specialty SCS-C03](https://www.udemy.com/course/aws-security-specialty-scs-c03-practice-exams-2026-j/)
- [Solutions Architect Associate SAA-C03](https://www.udemy.com/course/aws-solutions-architect-associate-saa-c03-practice-exams-kw/)
- [Solutions Architect Professional SAP-C03](https://www.udemy.com/course/aws-solutions-architect-pro-sap-c03-practice-exams-2026/)

</details>
<details><summary><b>Microsoft Azure and 365</b> · 43</summary>

- [AB-650 Microsoft 365 AI Services Admin](https://www.udemy.com/course/ab-650-microsoft-365-ai-services-admin-practice-exams-2026/)
- [AB-731 AI Transformation Leader](https://www.udemy.com/course/microsoft-ab-731-ai-transformation-leader-practice-exams-2026/)
- [AB-900 Copilot and Agent Administration](https://www.udemy.com/course/microsoft-ab-900-copilot-agent-administration-practice-exams-2026/)
- [AI-103 Azure AI Apps and Agents](https://www.udemy.com/course/ai-103-azure-ai-apps-and-agents-practice-exams-2026-n/)
- [AI-200 Azure AI Cloud Developer](https://www.udemy.com/course/ai-200-azure-ai-cloud-developer-associate-practice-exams-2026/)
- [AI-901 Azure AI Fundamentals](https://www.udemy.com/course/ai-901-microsoft-azure-ai-fundamentals-practice-exams-2026/)
- [AZ-104 Azure Administrator](https://www.udemy.com/course/az-104-microsoft-azure-administrator-practice-exams-2026-e/)
- [AZ-305 Azure Solutions Architect Expert](https://www.udemy.com/course/az-305-azure-solutions-architect-expert-practice-exams-p/)
- [AZ-400 Azure DevOps Engineer Expert](https://www.udemy.com/course/az-400-azure-devops-engineer-expert-practice-exams-2026/)
- [AZ-700 Azure Networking Engineer](https://www.udemy.com/course/az-700-azure-networking-engineer-practice-exams/)
- [AZ-900 Azure Fundamentals](https://www.udemy.com/course/az-900-microsoft-azure-fundamentals-practice-exams-2026-o/)
- [DP-300 Azure SQL Administrator](https://www.udemy.com/course/dp-300-azure-sql-administrator-practice-exams-2026/)
- [DP-600 Fabric Analytics Engineer](https://www.udemy.com/course/dp-600-fabric-analytics-engineer-exam-prep-4-practice-tests/)
- [DP-700 Fabric Data Engineer](https://www.udemy.com/course/dp-700-fabric-data-engineer-associate-practice-exams-2026/)
- [DP-900 Azure Data Fundamentals](https://www.udemy.com/course/dp-900-azure-data-fundamentals-practice-exams-2026/)
- [MD-102 Endpoint Administrator Intune](https://www.udemy.com/course/md-102-endpoint-administrator-intune-practice-exams/)
- [Microsoft AB-100 Agentic AI Architect](https://www.udemy.com/course/microsoft-ab-100-agentic-ai-architect-practice-exams-2026/)
- [Microsoft AB-400 Power Platform Dev](https://www.udemy.com/course/microsoft-ab-400-power-platform-dev-practice-exams-2026/)
- [Microsoft AB-730 AI Business Pro](https://www.udemy.com/course/microsoft-ab-730-ai-business-professional-practice-exams-2026/)
- [Microsoft AI-300 MLOps Engineer](https://www.udemy.com/course/microsoft-ai-300-mlops-engineer-practice-exams-2026/)
- [Microsoft AI-500 Multi-Agent AI](https://www.udemy.com/course/microsoft-ai-500-multi-agent-ai-practice-exams-2027/)
- [Microsoft AZ-120 Azure for SAP](https://www.udemy.com/course/microsoft-az-120-azure-for-sap-practice-exams-2026/)
- [Microsoft AZ-140 Azure Virtual Desktop](https://www.udemy.com/course/microsoft-az-140-azure-virtual-desktop-practice-exams-2026/)
- [Microsoft AZ-401 Agentic DevOps](https://www.udemy.com/course/microsoft-az-401-agentic-devops-practice-exams-2026/)
- [Microsoft AZ-802 Windows Server](https://www.udemy.com/course/microsoft-az-802-windows-server-practice-exams-2027/)
- [Microsoft Azure Cosmos DB DP-420](https://www.udemy.com/course/microsoft-azure-cosmos-db-dp-420-practice-exams-2026/)
- [Microsoft DP-750 Azure Databricks](https://www.udemy.com/course/microsoft-dp-750-azure-databricks-practice-exams-2026/)
- [Microsoft MB-230 D365 Customer Service](https://www.udemy.com/course/microsoft-mb-230-dynamics-365-customer-service-practice-exams-2026/)
- [Microsoft MB-310 Dynamics 365 Finance](https://www.udemy.com/course/microsoft-mb-310-dynamics-365-finance-practice-exams-2026/)
- [Microsoft MB-500 D365 F&O Developer](https://www.udemy.com/course/microsoft-mb-500-d365-fo-developer-practice-exams-2026/)
- [Microsoft MB-800 Business Central](https://www.udemy.com/course/microsoft-mb-800-business-central-practice-exams-2026/)
- [Microsoft MB-820 Business Central Dev](https://www.udemy.com/course/microsoft-mb-820-business-central-dev-practice-exams-2026/)
- [Microsoft MS-700 Teams Administrator](https://www.udemy.com/course/microsoft-ms-700-managing-microsoft-teams-practice-exams-2026/)
- [Microsoft MS-721 Teams Phone and Rooms](https://www.udemy.com/course/microsoft-ms-721-collaboration-communications-practice-exams-2026/)
- [Microsoft SC-401 Info Security Admin](https://www.udemy.com/course/microsoft-sc-401-information-security-admin-practice-exams-2026/)
- [PL-300 Power BI Data Analyst](https://www.udemy.com/course/pl-300-power-bi-data-analyst-practice-exams-2026-g/)
- [PL-900 Power Platform Fundamentals](https://www.udemy.com/course/pl-900-power-platform-fundamentals-practice-exams-2026-x/)
- [Salesforce Agentforce Specialist AI-201](https://www.udemy.com/course/salesforce-agentforce-specialist-ai-201-practice-exams-2026/)
- [SC-100 Cybersecurity Architect](https://www.udemy.com/course/sc-100-cybersecurity-architect-practice-exams/)
- [SC-200 Security Operations Analyst](https://www.udemy.com/course/sc-200-security-operations-analyst-practice-exams-2026-o/)
- [SC-300 Identity and Access Administrator](https://www.udemy.com/course/sc-300-identity-and-access-administrator-practice-exams-2026-n/)
- [SC-500 Cloud and AI Security Engineer](https://www.udemy.com/course/sc-500-cloud-and-ai-security-engineer-practice-exams/)
- [SC-900 Microsoft Security Compliance Identity](https://www.udemy.com/course/sc-900-microsoft-security-compliance-identity-practice-exams/)

</details>
<details><summary><b>Google Cloud</b> · 11</summary>

- [Associate Cloud Engineer](https://www.udemy.com/course/google-cloud-associate-cloud-engineer-practice-exams-2026-w/)
- [Cloud Digital Leader](https://www.udemy.com/course/google-cloud-digital-leader-practice-exams-2026-s/)
- [GCP Cloud Security Engineer PCSE](https://www.udemy.com/course/google-cloud-professional-cloud-security-engineer-practice-exams-2026/)
- [Generative AI Leader](https://www.udemy.com/course/google-generative-ai-leader-practice-exams-2026-g/)
- [Google Cloud Database Engineer PCDE](https://www.udemy.com/course/google-cloud-professional-cloud-database-engineer-practice-exams-2026/)
- [Google Cloud Professional Cloud Developer](https://www.udemy.com/course/google-cloud-professional-cloud-developer-practice-exams-2026/)
- [Google Cloud Professional Data Engineer](https://www.udemy.com/course/gcp-professional-data-engineer-pde-practice-exams-2026/)
- [Google Cloud Professional ML Engineer](https://www.udemy.com/course/gcp-professional-ml-engineer-pmle-practice-exams-2026/)
- [Google Cloud Professional Network Engineer](https://www.udemy.com/course/google-cloud-professional-cloud-network-engineer-practice-exams-2026/)
- [Professional Cloud Architect](https://www.udemy.com/course/google-professional-cloud-architect-pca-practice-exams-2026-x/)
- [Professional Cloud DevOps Engineer](https://www.udemy.com/course/google-cloud-devops-engineer-practice-exams-2026/)

</details>
<details><summary><b>Data and AI</b> · 38</summary>

- [Apache Airflow 3 DAG Authoring](https://www.udemy.com/course/astronomer-apache-airflow-3-dag-authoring-practice-exams-2027/)
- [Apache Airflow 3 Fundamentals](https://www.udemy.com/course/apache-airflow-3-fundamentals-practice-exams-2026/)
- [Claude Architect Professional CCAR-P](https://www.udemy.com/course/claude-architect-professional-ccar-p-practice-exams-2026/)
- [Claude Certified Architect Foundations](https://www.udemy.com/course/claude-certified-architect-foundations-practice-exams-o/)
- [Claude Certified Associate CCAO-F](https://www.udemy.com/course/claude-certified-associate-ccao-f-practice-exams-2026/)
- [Claude Certified Developer CCDV-F](https://www.udemy.com/course/claude-certified-developer-ccdv-f-practice-exams-2026/)
- [Claude Code in Practice: Knowledge Tests 2026](https://www.udemy.com/course/claude-code-in-practice-knowledge-tests/)
- [Claude Developer Professional CCDV-P](https://www.udemy.com/course/claude-developer-professional-ccdv-p-practice-exams/)
- [CompTIA DataAI DY0-001](https://www.udemy.com/course/comptia-dataai-dy0-001-practice-exams-2026/)
- [CompTIA DataSys+ DS0-002 V2](https://www.udemy.com/course/comptia-datasys-ds0-002-practice-exams-2027/)
- [Confluent CCDAK Kafka Developer](https://www.udemy.com/course/confluent-ccdak-kafka-developer-practice-exams-2026/)
- [Databricks Data Engineer Associate](https://www.udemy.com/course/databricks-data-engineer-associate-practice-exams-2026-g/)
- [Databricks Data Engineer Professional](https://www.udemy.com/course/databricks-data-engineer-professional-practice-exams-2026-i/)
- [Databricks GenAI Engineer Associate](https://www.udemy.com/course/databricks-generative-ai-engineer-associate-practice-exams-2026/)
- [Databricks ML Professional](https://www.udemy.com/course/databricks-ml-professional-practice-exams-2026-f/)
- [Datadog APM Tracing Fundamentals Exam](https://www.udemy.com/course/datadog-apm-tracing-fundamentals-practice-exams-2027/)
- [Datadog Fundamentals Exam](https://www.udemy.com/course/datadog-fundamentals-exam-practice-exams-2026/)
- [Datadog Log Management Fundamentals](https://www.udemy.com/course/datadog-log-management-fundamentals-practice-exams-2027/)
- [dbt Analytics Engineering](https://www.udemy.com/course/dbt-analytics-engineering-practice-exams-2026/)
- [Gemini CLI and Code Assist in Practice: Test 2026](https://www.udemy.com/course/gemini-cli-and-code-assist-in-practice-test-2026/)
- [Huawei HCIA-Datacom H12-811 V2.0](https://www.udemy.com/course/huawei-hcia-datacom-h12-811-v2-practice-exams-2027/)
- [Huawei HCIP-Datacom-Core H12-821](https://www.udemy.com/course/huawei-hcip-datacom-core-h12-821-practice-exams-2027/)
- [ISTQB CT-AI v2.0 AI Testing](https://www.udemy.com/course/istqb-ct-ai-v20-ai-testing-practice-exams-2026/)
- [NVIDIA NCA-AIIO AI Infra and Operations](https://www.udemy.com/course/nvidia-nca-aiio-ai-infrastructure-operations-practice-exams-2026/)
- [NVIDIA NCA-GENL Generative AI LLMs](https://www.udemy.com/course/nvidia-nca-genl-generative-ai-llm-practice-tests/)
- [NVIDIA NCA-GENM Multimodal AI](https://www.udemy.com/course/nvidia-nca-genm-multimodal-ai-practice-exams-2026/)
- [NVIDIA NCP-ADS Accelerated Data Science](https://www.udemy.com/course/nvidia-ncp-ads-accelerated-data-science-practice-exams-2026/)
- [NVIDIA NCP-AII AI Infrastructure](https://www.udemy.com/course/nvidia-ncp-aii-ai-infrastructure-practice-exams-2026/)
- [NVIDIA NCP-AIO AI Operations](https://www.udemy.com/course/nvidia-ncp-aio-ai-operations-practice-exams-2026/)
- [NVIDIA NCP-GENL Generative AI LLMs](https://www.udemy.com/course/nvidia-ncp-genl-professional-generative-ai-llms-practice-exams-2026/)
- [OpenAI Codex in Practice: Knowledge Test 2026](https://www.udemy.com/course/openai-codex-in-practice-knowledge-test-2026/)
- [PMI-CPMAI Managing AI](https://www.udemy.com/course/pmi-cpmai-managing-ai-practice-exams-2026/)
- [Prompt Engineering in Practice: Knowledge Tests 2026](https://www.udemy.com/course/prompt-engineering-in-practice-knowledge-tests-2026/)
- [Salesforce Data Architect](https://www.udemy.com/course/salesforce-data-architect-practice-exams-2026/)
- [Snowflake DEA-C02 Data Engineer](https://www.udemy.com/course/snowflake-dea-c02-data-engineer-practice-exams-2026/)
- [SnowPro Advanced Architect ARA-C02](https://www.udemy.com/course/snowflake-ara-c02-snowpro-advanced-architect-practice-exams-2027/)
- [SnowPro Core COF-C03](https://www.udemy.com/course/snowpro-core-cof-c03-practice-exams-2026-x/)
- [Splunk Core Certified User SPLK-1001](https://www.udemy.com/course/splunk-core-certified-user-splk-1001-practice-exams-2026/)

</details>
<details><summary><b>Security and governance</b> · 120</summary>

- [Arista ACE Associate AN-FN-OP01](https://www.udemy.com/course/arista-ace-associate-network-foundations-practice-exams-2027/)
- [Associate Google Workspace Administrator](https://www.udemy.com/course/associate-google-workspace-administrator-practice-exams-2026/)
- [BGP Security RPKI and ROV](https://www.udemy.com/course/bgp-security-rpki-practice-exams-2027/)
- [Check Point CCCS R81.20 156-561](https://www.udemy.com/course/check-point-cccs-r8120-156-561-practice-exams-2027/)
- [Check Point CCSA R82 156-215.82](https://www.udemy.com/course/check-point-ccsa-r82-156-215-82-practice-exams-2026/)
- [Check Point CCSE R82](https://www.udemy.com/course/check-point-ccse-r82-156-315-82-practice-exams-2026/)
- [Check Point CCTE R82 156-588](https://www.udemy.com/course/check-point-ccte-r82-156-588-practice-exams-2027/)
- [Cisco 200-201 CBROPS Cybersecurity](https://www.udemy.com/course/cisco-200-201-cbrops-cybersecurity-practice-exams-2026/)
- [Cisco 300-710 SNCF Secure Firewall](https://www.udemy.com/course/cisco-300-710-sncf-secure-firewall-practice-exams-2026/)
- [Cisco 300-715 SISE (ISE)](https://www.udemy.com/course/cisco-300-715-sise-identity-services-engine-practice-exams-2026/)
- [Cisco 350-201 CBRCOR Cybersecurity](https://www.udemy.com/course/cisco-350-201-cbrcor-practice-exams-2026/)
- [Cisco 350-701 SCOR CCNP Security](https://www.udemy.com/course/cisco-350-701-scor-ccnp-security-practice-exams-2026/)
- [Cisco 800-150 FLDTEC CCT](https://www.udemy.com/course/cisco-800-150-fldtec-cct-practice-exams-2027/)
- [Cisco 810-115 OT Security](https://www.udemy.com/course/cisco-810-115-ot-security-practice-exams-2027/)
- [Cisco CCNA 200-301 Security Services](https://www.udemy.com/course/cisco-ccna-200-301-security-services-practice-exams-2026/)
- [Cisco CCST Cybersecurity 100-160](https://www.udemy.com/course/cisco-ccst-cybersecurity-100-160-practice-exams-2026/)
- [CISM Practice Exams 2026: ISACA 2026 Exam Content Outline](https://www.udemy.com/course/cism-practice-exams-2026-isaca-2026-exam-content-outline/)
- [CompTIA CySA+ CS0-004](https://www.udemy.com/course/comptia-cysa-cs0-004-practice-exams-2026/)
- [CompTIA PenTest+ PT0-003](https://www.udemy.com/course/comptia-pentest-pt0-003-practice-exams-2026-j/)
- [CompTIA SecAI+ CY0-001](https://www.udemy.com/course/comptia-secai-cy0-001-practice-exams-2026/)
- [CompTIA SecOT+ SOT-001](https://www.udemy.com/course/comptia-secot-sot-001-practice-exams-2027/)
- [CompTIA Security+ SY0-701](https://www.udemy.com/course/comptia-security-sy0-701-practice-exams-2026-d/)
- [CompTIA Security+ SY0-801](https://www.udemy.com/course/comptia-security-sy0-801-practice-exams-2026/)
- [CompTIA SecurityX CAS-005](https://www.udemy.com/course/securityx-cas-005-comptia-practice-exams-2026/)
- [Confluent CCAAK Kafka Administrator](https://www.udemy.com/course/confluent-ccaak-kafka-administrator-practice-exams-2026/)
- [CrowdStrike CCSA SIEM Analyst](https://www.udemy.com/course/crowdstrike-ccsa-siem-analyst-practice-exams-2027/)
- [CSA CCSK v5](https://www.udemy.com/course/csa-ccsk-v5-cloud-security-knowledge-practice-exams-2026/)
- [CSA CCZT Zero Trust](https://www.udemy.com/course/csa-cczt-zero-trust-practice-exams-2026/)
- [CWNP CWSP-208 Wireless Security](https://www.udemy.com/course/cwnp-cwsp-208-practice-exams-2027/)
- [Databricks Context Engineer Associate](https://www.udemy.com/course/databricks-context-engineer-associate-exams-2026/)
- [Databricks Data Analyst Associate](https://www.udemy.com/course/databricks-data-analyst-associate-practice-exams-2026-z/)
- [Databricks ML Associate](https://www.udemy.com/course/databricks-ml-associate-practice-exams-2026/)
- [Databricks Spark Developer Associate](https://www.udemy.com/course/databricks-spark-developer-associate-practice-exams-2026-f/)
- [EC-Council CCT 212-82](https://www.udemy.com/course/eccouncil-cct-212-82-practice-exams-2027/)
- [EC-Council CEH v13 (312-50)](https://www.udemy.com/course/ceh-v13-312-50-practice-exams-2026-certified-ethical-hacker/)
- [Fortinet FortiEDR 7.0 Administrator](https://www.udemy.com/course/fortinet-nse6-fortiedr-70-administrator-practice-exams-2027/)
- [Fortinet NSE 4 FortiOS 8.0](https://www.udemy.com/course/fortinet-nse4-fortios-8-0-extra-practice-exams-2027/)
- [Fortinet NSE 4 FortiOS 8.0 Administrator](https://www.udemy.com/course/fortinet-nse4-fortios-8-0-administrator-practice-exams-2026/)
- [Fortinet NSE 5 FortiAnalyzer 7.6](https://www.udemy.com/course/fortinet-nse-5-fortianalyzer-7-6-analyst-practice-exams-2026/)
- [Fortinet NSE 5 FortiSandbox Admin](https://www.udemy.com/course/fortinet-nse5-fortisandbox-admin-practice-exams-2027/)
- [Fortinet NSE 5 FortiSASE SD-WAN 26](https://www.udemy.com/course/fortinet-nse-5-fortisase-sd-wan-26-practice-exams-2027/)
- [Fortinet NSE 5 FortiSwitch 7.6](https://www.udemy.com/course/fortinet-nse5-fortiswitch-76-practice-exams-2027/)
- [Fortinet NSE 5 FortiWeb 8.0 Admin](https://www.udemy.com/course/fortinet-nse-5-fortiweb-80-admin-practice-exams-2026/)
- [Fortinet NSE 5 SD-WAN 7.6](https://www.udemy.com/course/fortinet-nse-5-sd-wan-7-6-core-administrator-practice-exams-2026/)
- [Fortinet NSE 5 Secure Wireless LAN 7.6](https://www.udemy.com/course/fortinet-nse-5-secure-wireless-lan-76-practice-exams-2027/)
- [Fortinet NSE 6 FortiClient EMS 7.4](https://www.udemy.com/course/fortinet-nse-6-forticlient-ems-74-practice-exams-2027/)
- [Fortinet NSE 6 FortiMail 7.4 Admin](https://www.udemy.com/course/fortinet-nse-6-fortimail-7-4-administrator-practice-exams-2027/)
- [Fortinet NSE 6 FortiManager 7.6 Admin](https://www.udemy.com/course/fortinet-nse-6-fortimanager-7-6-administrator-practice-exams-2026/)
- [Fortinet NSE 6 FortiNAC-F 7.6 Admin](https://www.udemy.com/course/fortinet-nse-6-fortinac-7-6-administrator-practice-exams-2027/)
- [Fortinet NSE 6 FortiSIEM 7.4 Analyst](https://www.udemy.com/course/fortinet-nse-6-fortisiem-74-analyst-practice-exams-2027/)
- [Fortinet NSE 7 Public Cloud Security](https://www.udemy.com/course/fortinet-nse-7-public-cloud-security-architect-practice-exams-2026/)
- [Fortinet NSE 7 SASE FortiSASE 26](https://www.udemy.com/course/fortinet-nse-7-sase-fortisase-26-practice-exams-2027/)
- [Fortinet NSE 7 Secure Networking 7.6](https://www.udemy.com/course/fortinet-nse-7-secure-networking-7-6-architect-practice-exams-2026/)
- [Fortinet NSE 7 Security Operations 7.6](https://www.udemy.com/course/fortinet-nse-7-security-operations-7-6-architect-practice-exams-2026/)
- [Fortinet OT Security 7.6 Architect](https://www.udemy.com/course/fortinet-ot-security-76-architect-practice-exams-2027/)
- [GitHub Administration GH-100](https://www.udemy.com/course/microsoft-github-administration-gh-100-practice-exams-2026/)
- [GitHub Advanced Security GH-500](https://www.udemy.com/course/github-advanced-security-gh-500-practice-exams-2026-r/)
- [Google Associate Data Practitioner](https://www.udemy.com/course/google-cloud-associate-data-practitioner-practice-exams-2026/)
- [Google Security Operations Engineer](https://www.udemy.com/course/google-security-operations-engineer-practice-exams-2026/)
- [HPE Aruba HPE7-A02 Network Security](https://www.udemy.com/course/hpe-aruba-hpe7-a02-network-security-practice-exams-2027/)
- [Huawei HCIA-Security H12-711 V4.0](https://www.udemy.com/course/huawei-hcia-security-h12-711-v4-practice-exams-2027/)
- [IAPP AIGP AI Governance Professional](https://www.udemy.com/course/iapp-aigp-ai-governance-professional-practice-tests-2026/)
- [IAPP CIPP/E European Data Protection](https://www.udemy.com/course/iapp-cipp-e-european-data-protection-gdpr-practice-exams-2026/)
- [IAPP CIPT Privacy Technologist](https://www.udemy.com/course/iapp-cipt-privacy-technologist-practice-exams-2026/)
- [ISACA AAIA Advanced in AI Audit](https://www.udemy.com/course/isaca-aaia-advanced-in-ai-audit-practice-exams-2026/)
- [ISACA AAIR Advanced in AI Risk](https://www.udemy.com/course/isaca-aair-advanced-in-ai-risk-practice-exams-2026/)
- [ISACA AAISM AI Security Management](https://www.udemy.com/course/isaca-aaism-advanced-in-ai-security-management-practice-exams-2026/)
- [ISACA CCOA Cybersecurity Operations](https://www.udemy.com/course/isaca-ccoa-cybersecurity-operations-practice-exams-2027/)
- [ISACA CDPSE](https://www.udemy.com/course/isaca-cdpse-practice-exams-2026/)
- [ISACA CGEIT Governance of Enterprise IT](https://www.udemy.com/course/isaca-cgeit-governance-of-enterprise-it-practice-exams-2026/)
- [ISACA CISA: Practice Exams 2026 (IS Auditor)](https://www.udemy.com/course/isaca-cisa-certified-information-systems-auditor-practice-exams-2026/)
- [ISACA CRISC: Practice Exams 2026 (IT Risk Management)](https://www.udemy.com/course/isaca-crisc-risk-and-information-systems-control-practice-exams-2026/)
- [ISC2 CCSP Cloud Security](https://www.udemy.com/course/isc2-ccsp-cloud-security-professional-practice-exams-2026/)
- [ISC2 Certified in Cybersecurity (CC)](https://www.udemy.com/course/isc2-certified-in-cybersecurity-cc-practice-exams-2026-u/)
- [ISC2 CGRC](https://www.udemy.com/course/isc2-cgrc-certified-in-governance-risk-compliance-practice-exams-2026/)
- [ISC2 CISSP](https://www.udemy.com/course/cissp-practice-exams-2026-200-questions-isc2-outline/)
- [ISC2 CISSP-ISSAP](https://www.udemy.com/course/isc2-cissp-issap-practice-exams-2026/)
- [ISC2 CISSP-ISSEP](https://www.udemy.com/course/isc2-cissp-issep-practice-exams-2026/)
- [ISC2 CISSP-ISSMP](https://www.udemy.com/course/isc2-cissp-issmp-practice-exams-2026/)
- [ISC2 CSSLP Secure Software Lifecycle](https://www.udemy.com/course/isc2-csslp-secure-software-lifecycle-practice-exams-2026/)
- [ISC2 SSCP: Practice Exams 2026 (Security Practitioner)](https://www.udemy.com/course/isc2-sscp-systems-security-certified-practitioner-practice-exams-2026/)
- [ISO/IEC 27001 Lead Implementer](https://www.udemy.com/course/iso-iec-27001-lead-implementer-practice-exams-2026/)
- [ISO/IEC 42001 Lead Implementer](https://www.udemy.com/course/iso-iec-42001-lead-implementer-ai-management-practice-exams-2026/)
- [LPI LPIC-3 Security 303-300](https://www.udemy.com/course/lpic-3-security-303-300-practice-exams-2026/)
- [LPI Security Essentials 020-100](https://www.udemy.com/course/lpi-security-essentials-020-100-practice-exams-2026/)
- [MongoDB Associate Developer](https://www.udemy.com/course/mongodb-associate-developer-practice-exams-2027/)
- [Nutanix NCA 7.5 Associate](https://www.udemy.com/course/nutanix-nca-7-5-associate-practice-exams-2027/)
- [OAuth 2.0 and OpenID Connect](https://www.udemy.com/course/oauth-2-openid-connect-practice-exams-2027/)
- [OCI Foundations Associate 1Z0-1085](https://www.udemy.com/course/oci-foundations-associate-1z0-1085-practice-exams-2027/)
- [OWASP Top 10 Web Security](https://www.udemy.com/course/owasp-top10-web-security-practice-exams-2027/)
- [Palo Alto Cloud Security Professional](https://www.udemy.com/course/palo-alto-cloud-security-professional-practice-exams-2026/)
- [Palo Alto Cybersecurity Apprentice](https://www.udemy.com/course/palo-alto-cybersecurity-apprentice-practice-exams-2027/)
- [Palo Alto Cybersecurity Practitioner](https://www.udemy.com/course/palo-alto-networks-cybersecurity-practitioner-practice-exams-2026/)
- [Palo Alto Endpoint Privilege Manager](https://www.udemy.com/course/palo-alto-endpoint-privilege-manager-practice-exams-2027/)
- [Palo Alto IAM Engineer](https://www.udemy.com/course/palo-alto-iam-engineer-practice-exams-2027/)
- [Palo Alto Network Security Analyst](https://www.udemy.com/course/palo-alto-network-security-analyst-practice-exams-2027/)
- [Palo Alto Network Security Architect](https://www.udemy.com/course/palo-alto-network-security-architect-practice-exams-2027/)
- [Palo Alto Network Security Professional](https://www.udemy.com/course/palo-alto-networks-network-security-professional-practice-exams-2026/)
- [Palo Alto Networks SD-WAN Engineer](https://www.udemy.com/course/palo-alto-networks-sd-wan-engineer-practice-exams-2027/)
- [Palo Alto Networks SSE Engineer](https://www.udemy.com/course/palo-alto-sse-engineer/)
- [Palo Alto Networks XDR Analyst](https://www.udemy.com/course/palo-alto-networks-xdr-analyst-practice-exams-2027/)
- [Palo Alto Networks XSIAM Analyst](https://www.udemy.com/course/palo-alto-xsiam-analyst-practice-exams-2027/)
- [Palo Alto NGFW Engineer](https://www.udemy.com/course/palo-alto-networks-ngfw-engineer-practice-exams-2026/)
- [Palo Alto SecOps Professional](https://www.udemy.com/course/palo-alto-networks-secops-professional-practice-exams-2026/)
- [Palo Alto Security Operations Architect](https://www.udemy.com/course/palo-alto-security-operations-architect-practice-exams-2027/)
- [Palo Alto XDR Engineer (Cortex XDR)](https://www.udemy.com/course/palo-alto-xdr-engineer-practice-exams-2026/)
- [Palo Alto XSIAM Engineer](https://www.udemy.com/course/palo-alto-xsiam-engineer-practice-exams-2026/)
- [Palo Alto XSOAR Engineer (Cortex XSOAR)](https://www.udemy.com/course/palo-alto-xsoar-engineer-practice-exams-2027/)
- [PECB ISO/IEC 27001 Lead Auditor](https://www.udemy.com/course/pecb-isoiec-27001-lead-auditor-practice-exams-2027/)
- [PECB ISO/IEC 42001 Lead Auditor](https://www.udemy.com/course/pecb-isoiec-42001-lead-auditor-practice-exams-2026/)
- [Salesforce Platform Administrator](https://www.udemy.com/course/salesforce-platform-administrator-practice-exams-2026-s/)
- [Salesforce Platform Administrator II](https://www.udemy.com/course/salesforce-platform-administrator-ii-practice-exams-2026/)
- [Splunk Core Advanced Power User](https://www.udemy.com/course/splunk-core-advanced-power-user-practice-exams-2027/)
- [Splunk Core Certified Power User](https://www.udemy.com/course/splunk-core-certified-power-user-practice-exams-2026/)
- [Splunk Cybersecurity Defense Analyst](https://www.udemy.com/course/splunk-cybersecurity-defense-analyst-practice-exams-2027/)
- [Splunk Cybersecurity Defense Engineer](https://www.udemy.com/course/splunk-cybersecurity-defense-engineer-practice-exams-2027/)
- [Splunk Enterprise Certified Admin](https://www.udemy.com/course/splunk-enterprise-certified-admin-practice-exams-2026/)
- [TLS 1.3 and PKI](https://www.udemy.com/course/tls-1-3-pki-practice-exams-2027/)
- [VMware VCP-VCF 2V0-17.25 Administrator](https://www.udemy.com/course/vmware-vcp-vcf-2v0-1725-administrator-practice-exams-2026/)
- [Zscaler ZDTA](https://www.udemy.com/course/zscaler-zdta-digital-transformation-administrator-practice-exams-2026/)

</details>
<details><summary><b>Networking and virtualization</b> · 98</summary>

- [BGP: Path Selection, iBGP and eBGP](https://www.udemy.com/course/bgp-practice-tests-2027-path-selection-ibgp-ebgp/)
- [CCNP ENARSI 300-410 v1.1](https://www.udemy.com/course/cisco-ccnp-enarsi-300-410-v1-1-practice-exams-2026/)
- [CCNP ENCOR 350-401 v1.2](https://www.udemy.com/course/cisco-ccnp-encor-350-401-practice-exams-2026/)
- [Cisco 300-110 WLSD Wireless Design](https://www.udemy.com/course/cisco-300-110-wlsd-designing-wireless-practice-exams-2026/)
- [Cisco 300-120 WLSI Wireless Advanced](https://www.udemy.com/course/cisco-300-120-wlsi-wireless-practice-exams-2027/)
- [Cisco 300-215 CBRFIR](https://www.udemy.com/course/cisco-300-215-cbrfir-practice-exams-2026/)
- [Cisco 300-220 CBRTHD](https://www.udemy.com/course/cisco-300-220-cbrthd-practice-exams-2027/)
- [Cisco 300-415 ENSDWI](https://www.udemy.com/course/cisco-300-415-ensdwi-practice-exams-2026/)
- [Cisco 300-420 ENSLD](https://www.udemy.com/course/cisco-300-420-ensld-practice-exams-2026/)
- [Cisco 300-435 ENAUTO](https://www.udemy.com/course/cisco-300-435-enauto-practice-exams-2026/)
- [Cisco 300-440 ENCC](https://www.udemy.com/course/cisco-300-440-encc-practice-exams-2027/)
- [Cisco 300-445 ENNA](https://www.udemy.com/course/cisco-300-445-enna-practice-exams-2027/)
- [Cisco 300-510 SPRI](https://www.udemy.com/course/cisco-300-510-spri-practice-exams-2026/)
- [Cisco 300-515 SPVI](https://www.udemy.com/course/cisco-300-515-spvi-practice-exams-2027/)
- [Cisco 300-540 SPCNI](https://www.udemy.com/course/cisco-300-540-spcni-practice-exams-2027/)
- [Cisco 300-610 DCID](https://www.udemy.com/course/cisco-300-610-dcid-practice-exams-2026/)
- [Cisco 300-615 DCIT](https://www.udemy.com/course/cisco-300-615-dcit-troubleshooting-practice-exams-2027/)
- [Cisco 300-620 DCACI](https://www.udemy.com/course/cisco-300-620-dcaci-practice-exams-2026/)
- [Cisco 300-635 DCNAUTO](https://www.udemy.com/course/cisco-300-635-dcnauto-practice-exams-2027/)
- [Cisco 300-640 DCAI](https://www.udemy.com/course/cisco-300-640-dcai-data-center-ai-practice-exams-2027/)
- [Cisco 300-745 SDSI](https://www.udemy.com/course/cisco-300-745-sdsi-practice-exams-2027/)
- [Cisco 300-815 CLACC](https://www.udemy.com/course/cisco-300-815-clacc-practice-exams-2026/)
- [Cisco 300-830 CLCCE](https://www.udemy.com/course/cisco-300-830-clcce-practice-exams-2027/)
- [Cisco 350-101 WLCOR](https://www.udemy.com/course/cisco-350-101-wlcor-practice-exams-2027/)
- [Cisco 350-501 SPCOR](https://www.udemy.com/course/cisco-350-501-spcor-practice-exams-2026/)
- [Cisco 350-601 DCCOR](https://www.udemy.com/course/cisco-350-601-dccor-practice-exams-2026/)
- [Cisco 350-801 CLCOR](https://www.udemy.com/course/cisco-350-801-clcor-practice-exams-2026/)
- [Cisco 350-901 AUTOCOR Automation](https://www.udemy.com/course/cisco-350-901-autocor-practice-exams-2027/)
- [Cisco 810-110 AITECH AI Practitioner](https://www.udemy.com/course/cisco-810-110-aitech-ai-technical-practitioner-practice-exams-2027/)
- [Cisco CCDE 400-007 Written](https://www.udemy.com/course/cisco-ccde-400-007-written-practice-exams-2027/)
- [Cisco CCNA 200-301](https://www.udemy.com/course/cisco-ccna-200-301-practice-exams-2026/)
- [Cisco CCNA 200-301 OSPF VLAN STP](https://www.udemy.com/course/cisco-ccna-200-301-ospf-vlan-stp-practice-exams-2026/)
- [Cisco CCNA 200-301 Subnetting IPv4 IPv6](https://www.udemy.com/course/cisco-ccna-200-301-subnetting-ipv4-ipv6-practice-exams-2026/)
- [Cisco CCNA 200-301 v2.0](https://www.udemy.com/course/cisco-ccna-200-301-v2-practice-exams-2027/)
- [Cisco CCNA Automation 200-901](https://www.udemy.com/course/cisco-ccna-automation-200-901-ccnaauto-practice-exams-2026/)
- [Cisco CCST IT Support 100-140](https://www.udemy.com/course/cisco-ccst-it-support-100-140-practice-exams-2027/)
- [Cisco CCST Networking 100-150](https://www.udemy.com/course/cisco-ccst-networking-100-150-practice-exams-2026/)
- [Cisco Meraki 500-220 ECMS](https://www.udemy.com/course/cisco-meraki-500-220-ecms-practice-exams-2027/)
- [Cisco SSCA 300-740](https://www.udemy.com/course/cisco-300-740-ssca-secure-cloud-access-practice-exams-2026/)
- [CompTIA Network+ N10-009](https://www.udemy.com/course/comptia-network-n10-009-practice-exams-2026-h/)
- [CWNP CWAP-405 Wireless Analysis](https://www.udemy.com/course/cwap-405-wireless-analysis-practice-exams-2027/)
- [CWNP CWDP-305: Wireless Design](https://www.udemy.com/course/cwdp-305-wireless-design-practice-exams-2027/)
- [CWNP CWNA-110 Wireless Network Administrator](https://www.udemy.com/course/cwna-110-wireless-network-administrator-practice-exams-2026/)
- [DNS and DNSSEC Deep Dive](https://www.udemy.com/course/dns-dnssec-deep-dive-practice-exams-2027/)
- [EVPN-VXLAN: Data Center Fabric](https://www.udemy.com/course/evpn-vxlan-practice-tests-2027/)
- [F5 302 BIG-IP DNS Specialist](https://www.udemy.com/course/f5-302-big-ip-dns-specialist-practice-exams-2027/)
- [F5CAB1 F5 BIG-IP Install and Upgrade](https://www.udemy.com/course/f5cab1-f5-big-ip-install-upgrade-practice-exams-2027/)
- [F5CAB2 F5 BIG-IP Data Plane Concepts](https://www.udemy.com/course/f5cab2-f5-big-ip-data-plane-concepts-practice-exams-2027/)
- [F5CAB3 F5 BIG-IP Data Plane Config](https://www.udemy.com/course/f5cab3-f5-big-ip-data-plane-configuration-practice-exams-2027/)
- [F5CAB4 F5 BIG-IP Control Plane Admin](https://www.udemy.com/course/f5cab4-f5-big-ip-control-plane-administration-practice-exams-2027/)
- [HPE Aruba HPE6-A85 Campus Access](https://www.udemy.com/course/hpe-aruba-hpe6-a85-campus-access-practice-exams-2026/)
- [HPE Aruba HPE7-A01 Campus Access](https://www.udemy.com/course/hpe-aruba-hpe7-a01-campus-access-practice-exams-2027/)
- [HPE Aruba Switching HPE6-A86](https://www.udemy.com/course/hpe-aruba-networking-switching-associate-hpe6-a86-practice-exams-2026/)
- [HTTP/2, HTTP/3 and QUIC](https://www.udemy.com/course/http2-http3-quic-practice-tests-2027/)
- [IP Multicast Networking](https://www.udemy.com/course/ip-multicast-networking-practice-exams-2027/)
- [IPsec VPN and IKEv2](https://www.udemy.com/course/ipsec-vpn-ikev2-practice-exams-2027/)
- [IPv6 Networking Deep Dive](https://www.udemy.com/course/ipv6-networking-deep-dive-practice-exams-2027/)
- [IS-IS Routing Protocol](https://www.udemy.com/course/isis-routing-protocol-practice-exams-2027/)
- [Juniper JN0-1103 JNCIA-Design](https://www.udemy.com/course/juniper-jn0-1103-jncia-design-practice-exams-2027/)
- [Juniper JN0-224 JNCIA-DevOps](https://www.udemy.com/course/juniper-jncia-devops-jn0-224-practice-exams-2027/)
- [Juniper JN0-460 JNCIS-MistAI-Wired](https://www.udemy.com/course/juniper-jn0-460-jncis-mistai-wired-practice-exams-2027/)
- [Juniper JN0-664 JNCIP-SP](https://www.udemy.com/course/juniper-jncip-sp-jn0-664-practice-exams-2027/)
- [Juniper JN0-683 JNCIP-DC](https://www.udemy.com/course/juniper-jncip-dc-jn0-683-practice-exams-2027/)
- [Juniper JNCIA-Cloud JN0-214](https://www.udemy.com/course/juniper-jncia-cloud-jn0-214-practice-exams-2027/)
- [Juniper JNCIA-DC JN0-281](https://www.udemy.com/course/juniper-jncia-dc-jn0-281-practice-exams-2026/)
- [Juniper JNCIA-Junos JN0-106](https://www.udemy.com/course/juniper-jncia-junos-jn0-106-practice-exams/)
- [Juniper JNCIA-MistAI JN0-253](https://www.udemy.com/course/juniper-jncia-mistai-jn0-253-practice-exams-2027/)
- [Juniper JNCIA-SEC JN0-232](https://www.udemy.com/course/juniper-jncia-sec-jn0-232-practice-exams/)
- [Juniper JNCIP-ENT JN0-650](https://www.udemy.com/course/juniper-jncip-ent-jn0-650-practice-exams-2027/)
- [Juniper JNCIP-SEC JN0-637](https://www.udemy.com/course/juniper-jncip-sec-jn0-637-practice-exams-2027/)
- [Juniper JNCIS-DC JN0-481](https://www.udemy.com/course/juniper-jncis-dc-jn0-481-practice-exams-2027/)
- [Juniper JNCIS-DevOps JN0-423](https://www.udemy.com/course/juniper-jncis-devops-jn0-423-practice-exams-2027/)
- [Juniper JNCIS-ENT JN0-352](https://www.udemy.com/course/juniper-jncis-ent-jn0-352-practice-exams/)
- [Juniper JNCIS-MistAI-Wireless JN0-452](https://www.udemy.com/course/juniper-jncis-mistai-wireless-jn0-452-practice-exams-2027/)
- [Juniper JNCIS-SEC JN0-336](https://www.udemy.com/course/juniper-jncis-sec-jn0-336-practice-exams-2026/)
- [Juniper JNCIS-SP JN0-364](https://www.udemy.com/course/juniper-jncis-sp-jn0-364-practice-exams-2027/)
- [MikroTik MTCEWE](https://www.udemy.com/course/mikrotik-mtcewe-practice-exams-2027/)
- [MikroTik MTCINE](https://www.udemy.com/course/mikrotik-mtcine-practice-exams-2027/)
- [MikroTik MTCIPv6E](https://www.udemy.com/course/mikrotik-mtcipv6e-practice-exams-2027/)
- [MikroTik MTCNA](https://www.udemy.com/course/mikrotik-mtcna-practice-exams-2027/)
- [MikroTik MTCRE](https://www.udemy.com/course/mikrotik-mtcre-practice-exams-2027/)
- [MikroTik MTCSE](https://www.udemy.com/course/mikrotik-mtcse-practice-exams-2027/)
- [MikroTik MTCSWE](https://www.udemy.com/course/mikrotik-mtcswe-practice-exams-2027/)
- [MikroTik MTCTCE](https://www.udemy.com/course/mikrotik-mtctce-practice-exams-2027/)
- [MikroTik MTCUME](https://www.udemy.com/course/mikrotik-mtcume-practice-exams-2027/)
- [MikroTik MTCWE](https://www.udemy.com/course/mikrotik-mtcwe-practice-exams-2027/)
- [MPLS and Segment Routing](https://www.udemy.com/course/mpls-segment-routing-practice-exams-2027/)
- [NetApp NCDA ONTAP](https://www.udemy.com/course/netapp-ncda-ontap-practice-exams-2027/)
- [Network Monitoring SNMP IPFIX Syslog](https://www.udemy.com/course/network-monitoring-snmp-ipfix-practice-exams-2027/)
- [Network QoS DiffServ](https://www.udemy.com/course/network-qos-diffserv-practice-exams-2027/)
- [Nutanix NCP-MCI 7.5](https://www.udemy.com/course/nutanix-ncp-mci-75-practice-exams-2027/)
- [NVIDIA NCP-AIN: AI Networking](https://www.udemy.com/course/nvidia-ncp-ain-ai-networking-practice-exams-2026/)
- [OSPF: Advanced Areas, LSAs and NSSA](https://www.udemy.com/course/ospf-advanced-areas-lsas-nssa-practice-tests-2027/)
- [SSH, Kerberos and LDAP Protocols](https://www.udemy.com/course/ssh-kerberos-ldap-practice-exams-2027/)
- [Veeam VMCE+ v13](https://www.udemy.com/course/veeam-vmce-plus-v13-practice-exams-2027/)
- [VMware VCP-VCF Architect 2V0-13.25](https://www.udemy.com/course/vmware-vcp-vcf-architect-2v0-1325-practice-exams-2027/)
- [VMware VCP-VVF 2V0-16.25](https://www.udemy.com/course/vmware-vsphere-foundation-9-vcp-vvf-admin-practice-exams/)
- [Wireshark WCA-101](https://www.udemy.com/course/wireshark-wca-101-practice-exams-2027/)

</details>
<details><summary><b>Project management and ITSM</b> · 11</summary>

- [Atlassian ACP-420 JSM Cloud](https://www.udemy.com/course/atlassian-jsm-acp-420-practice-exams-2026/)
- [CAPM Certification Practice Exams 2026 (PMI CAPM)](https://www.udemy.com/course/capm-certification-practice-exams-2026-pmi-capm/)
- [CSM Scrum Master](https://www.udemy.com/course/csm-scrum-master-practice-exams-2027/)
- [ITIL Foundation Version 5 Practice Exams 2026 (ITIL 5)](https://www.udemy.com/course/itil-foundation-version-5-practice-exams-2026-itil-5/)
- [PeopleCert PRINCE2 7 Foundation](https://www.udemy.com/course/prince2-7-foundation-practice-exams-2027/)
- [PMI-ACP Agile Certified Practitioner](https://www.udemy.com/course/pmi-acp-agile-certified-practitioner-practice-exams-2026/)
- [PMP Exam Practice Tests 2026: 180 PMP Questions](https://www.udemy.com/course/pmp-exam-practice-tests-2026-180-pmp-questions/)
- [PSM I Scrum Master Practice Exams 2026 (PSM 1)](https://www.udemy.com/course/psm-i-scrum-master-practice-exams-2026-psm-1/)
- [PSPO I Product Owner Practice Exams 2026 (PSPO 1)](https://www.udemy.com/course/pspo-i-product-owner-practice-exams-2026-pspo-1/)
- [Scrum PSD I](https://www.udemy.com/course/scrum-psd-i-practice-exams-2026/)
- [Scrum PSPO II](https://www.udemy.com/course/scrum-pspo-ii-practice-exams-2026/)

</details>
<details><summary><b>CompTIA and IT fundamentals</b> · 9</summary>

- [CompTIA A+ Core 1 220-1201](https://www.udemy.com/course/comptia-a-core-1-220-1201-practice-exams-2026-q/)
- [CompTIA A+ Core 2 220-1202](https://www.udemy.com/course/comptia-a-core-2-220-1202-practice-exams-2026-b/)
- [CompTIA Cloud+ CV0-004](https://www.udemy.com/course/comptia-cloud-cv0-004-practice-exams-2026/)
- [CompTIA CloudNetX CNX-001](https://www.udemy.com/course/comptia-cloudnetx-cnx-001-practice-exams-2026/)
- [CompTIA Data+ DA0-002](https://www.udemy.com/course/comptia-data-da0-002-practice-exams-2026/)
- [CompTIA Project+ PK0-005](https://www.udemy.com/course/comptia-project-pk0-005-practice-exams-2026-m/)
- [CompTIA Server+ SK0-005](https://www.udemy.com/course/comptia-server-plus-sk0-005-practice-exams-2027/)
- [CompTIA Tech+ FC0-U71](https://www.udemy.com/course/comptia-tech-fc0-u71-practice-exams-2026-a/)
- [PCEP-30-03 Python Practice Exams 2026: PCEP Certification](https://www.udemy.com/course/pcep-30-03-python-practice-exams-2026-pcep-certification/)

</details>
<details><summary><b>Licensing and civil-service exams (US, Philippines)</b> · 9</summary>

- [ASVAB Practice Tests 2026: 4 Exams, 8 Core Subtests](https://www.udemy.com/course/asvab-practice-tests-2026-4-exams-all-core-subtests/)
- [GARP FRM Part I](https://www.udemy.com/course/garp-frm-part-1-practice-exams-2027/)
- [NCLEX-PN Practice Exams 2026: Exam-Style Multiple Choice](https://www.udemy.com/course/nclex-pn-practice-exams-2026-exam-style-multiple-choice/)
- [NCLEX-RN Practice Exams 2026: Exam-Style Multiple Choice](https://www.udemy.com/course/nclex-rn-practice-exams-2026-exam-style-multiple-choice/)
- [NREMT EMT Practice Exams 2026: 4 Tests, Test Plan](https://www.udemy.com/course/nremt-emt-practice-exams-2026-4-tests-test-plan/)
- [Philippines Civil Service Exam: 4](https://www.udemy.com/course/philippines-civil-service-exam-4-practice-tests-2026/)
- [PTCE Practice Exams 2026: New Outline, 4 Tests](https://www.udemy.com/course/ptce-practice-exams-2026-new-outline-4-tests/)
- [SIE Exam Practice Tests 2026: 4 Exams, 160 Questions](https://www.udemy.com/course/sie-exam-practice-tests-2026-securities-industry-essentials/)
- [US Citizenship Test 2025: 4 Civics](https://www.udemy.com/course/us-citizenship-test-2025-civics-practice-exams-128-questions/)

</details>

</details>

<details><summary><b>Portuguese editions: IT certifications</b> · 124</summary>

<details><summary><b>Kubernetes and CNCF</b> · 7</summary>

- [CGOA 2026: Certified GitOps Associate](https://www.udemy.com/course/simulado-cgoa-2026-certified-gitops-associate-em-portugues/)
- [CKA 2026: Kubernetes Administrator](https://www.udemy.com/course/simulado-cka-2026-kubernetes-administrator-em-portugues/)
- [CKAD 2026: Kubernetes Developer](https://www.udemy.com/course/simulado-ckad-2026-kubernetes-developer-em-portugues/)
- [CKS 2026: Kubernetes Security](https://www.udemy.com/course/simulado-cks-2026-kubernetes-security-em-portugues/)
- [KCNA 2026: Kubernetes Cloud Native](https://www.udemy.com/course/simulado-kcna-2026-kubernetes-cloud-native-em-portugues/)
- [KCSA 2026: Kubernetes Security](https://www.udemy.com/course/simulado-kcsa-2026-kubernetes-security-em-portugues/)
- [PCA 2026: Prometheus Certified Associate PT-BR](https://www.udemy.com/course/simulado-pca-2026-prometheus-certified-associate-pt-br/)

</details>
<details><summary><b>DevOps, Linux and tooling</b> · 19</summary>

- [CompTIA Linux+ XK0-006](https://www.udemy.com/course/simulado-comptia-linux-xk0-006-2026-em-portugues/)
- [de Geografia para Concursos 2027](https://www.udemy.com/course/simulado-de-geografia-para-concursos-fgv/)
- [de História para Concursos 2027](https://www.udemy.com/course/simulado-de-historia-para-concursos/)
- [Docker Certified Associate DCA](https://www.udemy.com/course/simulado-docker-certified-associate-dca-2026-em-portugues/)
- [FinOps Certified Practitioner](https://www.udemy.com/course/simulado-finops-certified-practitioner-portugues/)
- [GH-200 GitHub Actions](https://www.udemy.com/course/simulado-gh-200-github-actions-2026-em-portugues/)
- [GH-300 GitHub Copilot](https://www.udemy.com/course/simulado-gh-300-github-copilot-2026-em-portugues/)
- [GH-900 GitHub Foundations](https://www.udemy.com/course/simulado-gh-900-github-foundations-2026-em-portugues/)
- [HashiCorp Vault Associate 003](https://www.udemy.com/course/simulado-hashicorp-vault-associate-003-2026-em-portugues/)
- [ISTQB CTFL 4.0 em Português (BSTQB)](https://www.udemy.com/course/simulado-istqb-ctfl-4-0-portugues-bstqb/)
- [LPI Linux Essentials 010-200](https://www.udemy.com/course/simulado-lpi-linux-essentials-010-200-2026-em-portugues/)
- [LPIC-1 101-500 2026: Linux](https://www.udemy.com/course/simulado-lpic-1-101-500-2026-linux-em-portugues/)
- [LPIC-1 102-500 2026: Linux](https://www.udemy.com/course/simulado-lpic-1-102-500-2026-linux-em-portugues/)
- [LPIC-2 201-450 Linux Admin Avançado](https://www.udemy.com/course/simulado-lpic-2-201-450-linux-admin-avancado-em-portugues/)
- [PCDF Delegado de Polícia Civil do DF](https://www.udemy.com/course/simulado-pcdf-delegado-policia-civil-do-df-cebraspe/)
- [PM AL 2027: Soldado Polícia Militar de Alagoas](https://www.udemy.com/course/simulado-pm-al-2027-soldado-policia-militar-alagoas/)
- [Polícia Penal PE 2027: Cebraspe](https://www.udemy.com/course/simulado-policia-penal-pe-2027-cebraspe/)
- [RHCSA EX200 RHEL 10: Simulado de Conceitos e Comandos](https://www.udemy.com/course/simulado-rhcsa-ex200-rhel-10-portugues/)
- [Terraform Associate 004](https://www.udemy.com/course/simulado-terraform-associate-004-2026-em-portugues/)

</details>
<details><summary><b>AWS</b> · 11</summary>

- [AWS AI Practitioner AIF-C01](https://www.udemy.com/course/simulado-aws-ai-practitioner-aif-c01-2026-em-portugues/)
- [AWS Cloud Practitioner CLF-C02](https://www.udemy.com/course/simulado-aws-cloud-practitioner-clf-c02-2026-em-portugues/)
- [AWS CloudOps Engineer SOA-C03](https://www.udemy.com/course/simulado-aws-cloudops-engineer-soa-c03-2026-em-portugues/)
- [AWS Data Engineer Associate DEA-C01](https://www.udemy.com/course/simulado-aws-data-engineer-associate-dea-c01-em-portugues/)
- [AWS Developer Associate DVA-C02](https://www.udemy.com/course/simulado-aws-developer-associate-dva-c02-2026-em-portugues/)
- [AWS DevOps Engineer Pro DOP-C02](https://www.udemy.com/course/simulado-aws-devops-engineer-pro-dop-c02-2026-em-portugues/)
- [AWS Generative AI Developer AIP-C01](https://www.udemy.com/course/simulado-aws-generative-ai-developer-aip-c01-em-portugues/)
- [AWS ML Engineer Associate MLA-C02](https://www.udemy.com/course/simulado-aws-ml-engineer-associate-mla-c02-em-portugues/)
- [AWS Security Specialty SCS-C03](https://www.udemy.com/course/simulado-aws-security-specialty-scs-c03-2026-em-portugues/)
- [AWS Solutions Architect Pro SAP-C03](https://www.udemy.com/course/simulado-aws-solutions-architect-pro-sap-c03-em-portugues/)
- [AWS Solutions Architect SAA-C03](https://www.udemy.com/course/simulado-aws-solutions-architect-saa-c03-2026-em-portugues/)

</details>
<details><summary><b>Microsoft Azure and 365</b> · 19</summary>

- [AB-650 Microsoft 365 AI Services Admin](https://www.udemy.com/course/simulado-ab-650-microsoft-365-ai-services-admin-em-portugues/)
- [AB-900 Copilot and Agent Administration](https://www.udemy.com/course/simulado-ab-900-copilot-agent-administration-portugues/)
- [AI-103 Azure AI Apps and Agents](https://www.udemy.com/course/simulado-ai-103-azure-ai-apps-and-agents-2026-em-portugues/)
- [AI-200 Azure AI Cloud Developer](https://www.udemy.com/course/simulado-ai-200-azure-ai-cloud-developer-portugues/)
- [AI-901 Azure AI Fundamentals](https://www.udemy.com/course/simulado-ai-901-azure-ai-fundamentals-2026-em-portugues/)
- [AZ-104 Azure Administrator](https://www.udemy.com/course/simulado-az-104-azure-administrator-2026-em-portugues/)
- [AZ-305 Azure Solutions Architect](https://www.udemy.com/course/simulado-az-305-azure-solutions-architect-2026-em-portugues/)
- [AZ-400 Azure DevOps Engineer Expert](https://www.udemy.com/course/simulado-az-400-azure-devops-engineer-expert-em-portugues/)
- [AZ-700 Azure Networking](https://www.udemy.com/course/simulado-az-700-azure-networking-portugues/)
- [AZ-900 Azure Fundamentals](https://www.udemy.com/course/simulado-az-900-azure-fundamentals-2026-em-portugues/)
- [DP-600 Fabric Analytics Engineer](https://www.udemy.com/course/simulado-dp-600-fabric-analytics-engineer-em-portugues/)
- [DP-700 Fabric Data Engineer](https://www.udemy.com/course/simulado-dp-700-fabric-data-engineer-associate-portugues/)
- [DP-900 Azure Data Fundamentals](https://www.udemy.com/course/simulado-dp-900-azure-data-fundamentals-2026-em-portugues/)
- [PL-300 Power BI Data Analyst](https://www.udemy.com/course/simulado-pl-300-power-bi-data-analyst-2026-em-portugues/)
- [PL-900 Power Platform Fundamentals](https://www.udemy.com/course/simulado-pl-900-power-platform-fundamentals-em-portugues/)
- [SC-200 Security Operations Analyst](https://www.udemy.com/course/simulado-sc-200-security-operations-analyst-em-portugues/)
- [SC-300 Identity and Access Admin](https://www.udemy.com/course/simulado-sc-300-identity-and-access-admin-2026-em-portugues/)
- [SC-500 Cloud and AI Security Engineer](https://www.udemy.com/course/simulado-sc-500-cloud-and-ai-security-engineer-em-portugues/)
- [SC-900 Microsoft Fundamentals](https://www.udemy.com/course/simulado-sc-900-microsoft-fundamentals-2026-em-portugues/)

</details>
<details><summary><b>Google Cloud</b> · 7</summary>

- [GCP Associate Cloud Engineer ACE](https://www.udemy.com/course/simulado-gcp-associate-cloud-engineer-ace-2026-em-portugues/)
- [Google Cloud DevOps Engineer](https://www.udemy.com/course/simulado-google-cloud-devops-engineer-2026-em-portugues/)
- [Google Cloud Digital Leader](https://www.udemy.com/course/simulado-google-cloud-digital-leader-2026-em-portugues/)
- [Google Cloud Professional Data Engineer PDE](https://www.udemy.com/course/simulado-google-cloud-professional-data-engineer-pde-2026/)
- [Google Cloud Professional ML Engineer](https://www.udemy.com/course/simulado-google-cloud-professional-machine-learning-engineer-portugues/)
- [Google Generative AI Leader](https://www.udemy.com/course/simulado-google-generative-ai-leader-2026-em-portugues/)
- [Google Professional Cloud Architect](https://www.udemy.com/course/simulado-google-professional-cloud-architect-em-portugues/)

</details>
<details><summary><b>Data and AI</b> · 15</summary>

- [Claude Certified Architect CCAR-F](https://www.udemy.com/course/simulado-claude-certified-architect-ccar-f-em-portugues/)
- [Claude Certified Architect CCAR-P](https://www.udemy.com/course/simulado-claude-certified-architect-ccar-p-portugues/)
- [Claude Certified Associate CCAO-F](https://www.udemy.com/course/simulado-claude-certified-associate-ccao-f-em-portugues/)
- [Claude Certified Developer CCDV-F](https://www.udemy.com/course/simulado-claude-certified-developer-ccdv-f-em-portugues/)
- [Claude Certified Developer CCDV-P](https://www.udemy.com/course/simulado-claude-certified-developer-ccdv-p-portugues/)
- [Claude Code na Prática: Simulado de Conhecimento](https://www.udemy.com/course/simulado-claude-code-na-pratica-conhecimento/)
- [Codex na Prática: Teste de Conhecimento](https://www.udemy.com/course/codex-na-pratica-teste-de-conhecimento-2026/)
- [Databricks Data Engineer Associate](https://www.udemy.com/course/simulado-databricks-data-engineer-associate-em-portugues/)
- [Engenharia de Prompt na Prática: Simulado de Conhecimento](https://www.udemy.com/course/simulado-engenharia-de-prompt-na-pratica-conhecimento/)
- [Excel do Básico ao Avançado](https://www.udemy.com/course/simulado-excel-do-basico-ao-avancado-portugues/)
- [Gemini CLI e Code Assist na Prática: Teste](https://www.udemy.com/course/simulado-gemini-cli-code-assist-na-pratica-conhecimento/)
- [NVIDIA NCA-AIIO 2026: AI Infra e Operações](https://www.udemy.com/course/simulado-nvidia-nca-aiio-ai-infrastructure-operations-portugues/)
- [NVIDIA NCA-GENL 2026: Generative AI LLMs](https://www.udemy.com/course/simulado-nvidia-nca-genl-generative-ai-llms-portugues/)
- [SnowPro Core COF-C03](https://www.udemy.com/course/simulado-snowpro-core-cof-c03-2026-em-portugues/)
- [Splunk Core Certified User SPLK-1001](https://www.udemy.com/course/simulado-splunk-core-certified-user-splk-1001-em-portugues/)

</details>
<details><summary><b>Security and governance</b> · 24</summary>

- [CEH v13 312-50 2026: Ethical Hacker](https://www.udemy.com/course/simulado-ceh-v13-312-50-2026-ethical-hacker-em-portugues/)
- [Check Point CCSA R82 156-215.82](https://www.udemy.com/course/simulado-checkpoint-ccsa-r82-156-215-82-portugues/)
- [CISA 2027: Auditor de Sistemas](https://www.udemy.com/course/simulado-isaca-cisa-2027-auditor-sistemas-portugues/)
- [Cisco 200-201 CBROPS Cybersecurity](https://www.udemy.com/course/simulado-cisco-200-201-cbrops-cybersecurity-portugues/)
- [Cisco 350-701 SCOR CCNP Security](https://www.udemy.com/course/simulado-cisco-350-701-scor-ccnp-security-portugues/)
- [Cisco CCST Cybersecurity 100-160](https://www.udemy.com/course/simulado-cisco-ccst-cybersecurity-100-160-em-portugues/)
- [CISM 2026: ISACA](https://www.udemy.com/course/simulado-cism-2026-isaca-em-portugues/)
- [CISSP 2026: ISC2](https://www.udemy.com/course/simulado-cissp-2026-isc2-em-portugues/)
- [CompTIA CySA+ CS0-004](https://www.udemy.com/course/simulado-comptia-cysa-cs0-004-2026-em-portugues/)
- [CompTIA PenTest+ PT0-003](https://www.udemy.com/course/simulado-comptia-pentest-pt0-003-2026-em-portugues/)
- [CompTIA SecAI+ CY0-001](https://www.udemy.com/course/simulado-comptia-secai-cy0-001-seguranca-ia-portugues/)
- [CompTIA Security+ SY0-801](https://www.udemy.com/course/simulado-comptia-security-sy0-801-2026-em-portugues/)
- [CompTIA SecurityX CAS-005](https://www.udemy.com/course/simulado-comptia-securityx-cas-005-portugues/)
- [Fortinet NSE 4 FortiOS 8.0](https://www.udemy.com/course/simulado-fortinet-nse4-fortios-8-0-administrator-portugues/)
- [Fortinet NSE 7 Secure Networking 7.6](https://www.udemy.com/course/simulado-fortinet-nse7-secure-networking-76-architect-portugues/)
- [Fortinet NSE 7 Security Operations 7.6](https://www.udemy.com/course/simulado-fortinet-nse7-security-operations-76-architect-portugues/)
- [IAPP AIGP Governança de IA](https://www.udemy.com/course/simulado-iapp-aigp-ai-governance-professional-portugues/)
- [IAPP CIPM Gestão de Privacidade](https://www.udemy.com/course/simulado-iapp-cipm-gestao-de-privacidade-portugues/)
- [ISACA AAISM Segurança de IA](https://www.udemy.com/course/simulado-isaca-aaism-ai-security-management-portugues/)
- [ISACA CRISC](https://www.udemy.com/course/simulado-isaca-crisc-em-portugues-practice-exams-2026/)
- [ISC2 CC Certified in Cybersecurity](https://www.udemy.com/course/simulado-isc2-cc-certified-in-cybersecurity-em-portugues/)
- [ISC2 SSCP](https://www.udemy.com/course/simulado-isc2-sscp-portugues-2026/)
- [Palo Alto Network Security Analyst](https://www.udemy.com/course/simulado-palo-alto-network-security-analyst-portugues/)
- [Palo Alto NGFW Engineer](https://www.udemy.com/course/simulado-palo-alto-ngfw-engineer-2026-portugues/)

</details>
<details><summary><b>Networking and virtualization</b> · 10</summary>

- [CCNA 200-301 2026: Cisco](https://www.udemy.com/course/simulado-ccna-200-301-2026-cisco-em-portugues/)
- [CCNP ENARSI 300-410](https://www.udemy.com/course/simulado-ccnp-enarsi-300-410-em-portugues-2026/)
- [CCNP ENCOR 350-401](https://www.udemy.com/course/simulado-cisco-ccnp-encor-350-401-portugues/)
- [Cisco CCNA 200-301 v2.0](https://www.udemy.com/course/simulado-cisco-ccna-200-301-v2-2027-portugues/)
- [Cisco CCST Networking 100-150](https://www.udemy.com/course/simulado-cisco-ccst-networking-100-150-em-portugues/)
- [CompTIA Network+ N10-009](https://www.udemy.com/course/simulado-comptia-network-n10-009-2026-em-portugues/)
- [JNCIA-Junos JN0-106](https://www.udemy.com/course/simulado-juniper-jncia-junos-jn0-106-portugues/)
- [JNCIS-ENT JN0-352](https://www.udemy.com/course/simulado-juniper-jncis-ent-jn0-352-portugues/)
- [MikroTik MTCNA](https://www.udemy.com/course/simulado-mikrotik-mtcna-portugues/)
- [VMware VCP-VVF 2V0-16.25](https://www.udemy.com/course/simulado-vmware-vcp-vvf-2v0-1625-2026-em-portugues/)

</details>
<details><summary><b>Project management and ITSM</b> · 6</summary>

- [CAPM 2026: PMI](https://www.udemy.com/course/simulado-capm-2026-pmi-em-portugues/)
- [ITIL Foundation Version 5](https://www.udemy.com/course/simulado-itil-foundation-version-5-2026-em-portugues/)
- [PMP 2026: 180 Questões](https://www.udemy.com/course/simulado-pmp-2026-180-questoes-em-portugues/)
- [PSM I Professional Scrum Master](https://www.udemy.com/course/simulado-psm-i-professional-scrum-master-2026-em-portugues/)
- [PSM II Professional Scrum Master](https://www.udemy.com/course/simulado-psm-ii-professional-scrum-master-2026-portugues/)
- [PSPO I Product Owner](https://www.udemy.com/course/simulado-pspo-i-product-owner-2026-em-portugues/)

</details>
<details><summary><b>CompTIA and IT fundamentals</b> · 6</summary>

- [CompTIA A+ Core 1 220-1201](https://www.udemy.com/course/simulado-comptia-a-core-1-220-1201-2026-em-portugues/)
- [CompTIA A+ Core 2 220-1202](https://www.udemy.com/course/simulado-comptia-a-core-2-220-1202-2026-em-portugues/)
- [CompTIA Cloud+ CV0-004](https://www.udemy.com/course/simulado-comptia-cloud-cv0-004-2026-em-portugues/)
- [CompTIA Data+ DA0-002](https://www.udemy.com/course/simulado-comptia-data-da0-002-2026-em-portugues/)
- [CompTIA Tech+ FC0-U71](https://www.udemy.com/course/simulado-comptia-tech-fc0-u71-2026-em-portugues/)
- [PCEP-30-03 Python](https://www.udemy.com/course/simulado-pcep-30-03-python-2026-em-portugues/)

</details>

</details>

<details><summary><b>Concursos públicos (Brazil civil-service exams) and other Brazilian exams</b> · 177</summary>

- [ACS e ACE](https://www.udemy.com/course/simulado-agente-comunitario-de-saude-endemias-acs-ace/)
- [Administração Geral e Pública Cebraspe](https://www.udemy.com/course/simulado-administracao-geral-publica-cebraspe/)
- [Aeronáutica EAGS e CFOE](https://www.udemy.com/course/simulado-aeronautica-eags-cfoe/)
- [AFA](https://www.udemy.com/course/simulado-afa-academia-da-forca-aerea/)
- [AFO Cebraspe](https://www.udemy.com/course/simulado-afo-concursos-cebraspe/)
- [Agências Reguladoras 2027 | Núcleo Comum Cebraspe](https://www.udemy.com/course/simulado-agencias-reguladoras-2027-nucleo-comum-cebraspe/)
- [Analista de TI Cebraspe e FGV](https://www.udemy.com/course/simulado-analista-de-ti-concursos-cebraspe-fgv/)
- [ANPD 2027: Especialista em Regulação | Cebraspe](https://www.udemy.com/course/simulado-anpd-2027-especialista-em-regulacao-cebraspe/)
- [Arquivologia Cebraspe](https://www.udemy.com/course/simulado-arquivologia-concursos-cebraspe/)
- [Auditor-Fiscal do Trabalho (AFT MTE)](https://www.udemy.com/course/simulado-aft-auditor-fiscal-do-trabalho-mte/)
- [Auditoria FGV e FCC](https://www.udemy.com/course/simulado-auditoria-concursos-fgv-fcc/)
- [Banco Central (Bacen) 2027: Auditor | 200 Questões](https://www.udemy.com/course/simulado-bacen-2027-auditor-banco-central/)
- [Banco do Brasil](https://www.udemy.com/course/simulado-banco-do-brasil-escriturario/)
- [Banestes 2027: Analista Contábil](https://www.udemy.com/course/simulado-banestes-2027-analista-contabil-fcc-2-provas/)
- [Banestes Técnico Bancário: FCC](https://www.udemy.com/course/simulado-banestes-tecnico-bancario-fcc/)
- [Banrisul, BNB e BASA](https://www.udemy.com/course/simulado-banrisul-bnb-basa-bancarios-cesgranrio/)
- [Bombeiro Militar Soldado](https://www.udemy.com/course/simulado-bombeiro-militar-soldado-cbm/)
- [C-Pro I Anbima 2026: Investimentos (160 questões)](https://www.udemy.com/course/simulado-c-pro-i-anbima-certificacao-profissional-investimentos/)
- [C-Pro R ANBIMA](https://www.udemy.com/course/simulado-c-pro-r-anbima-2026-em-portugues/)
- [CACD Diplomata, Primeira Fase](https://www.udemy.com/course/simulado-cacd-2026-diplomata-primeira-fase-cebraspe/)
- [Caixa Engenheiro Civil e Arquiteto](https://www.udemy.com/course/simulado-caixa-engenheiro-civil-arquiteto/)
- [Caixa Técnico Bancário](https://www.udemy.com/course/simulado-caixa-tecnico-bancario/)
- [Cambridge A2 Key](https://www.udemy.com/course/simulado-cambridge-a2-key-ingles-a2/)
- [Cambridge B1 Preliminary](https://www.udemy.com/course/simulado-cambridge-b1-preliminary-ingles-b1/)
- [Cambridge B2 First](https://www.udemy.com/course/simulado-cambridge-b2-first-ingles-b2/)
- [CAP Marinha 2026: Administração | 4 Provas](https://www.udemy.com/course/simulado-cap-marinha-2026-administracao/)
- [CGU 2027: Auditor Federal de Finanças e Controle](https://www.udemy.com/course/simulado-cgu-2026-auditor-federal-de-financas-e-controle/)
- [CNH 2026: Prova Teórica do Detran | 6 Provas](https://www.udemy.com/course/simulado-cnh-2026-prova-teorica-detran/)
- [CNU (Concurso Nacional Unificado)](https://www.udemy.com/course/simulado-cnu-concurso-nacional-unificado/)
- [Cofen 2027: Nível Superior, Bloco Comum](https://www.udemy.com/course/simulado-cofen-2027-nivel-superior-quadrix/)
- [Colégio Naval CPACN](https://www.udemy.com/course/simulado-colegio-naval-cpacn-2026/)
- [Contabilidade Geral](https://www.udemy.com/course/simulado-contabilidade-geral-concursos/)
- [Correios Agente](https://www.udemy.com/course/simulado-correios-agente-de-correios-carteiro/)
- [CPA ANBIMA 2026 em Português (nova CPA)](https://www.udemy.com/course/simulado-cpa-anbima-2026-portugues/)
- [Câmara Deputados Analista Legislativo](https://www.udemy.com/course/simulado-camara-deputados-analista-legislativo-cebraspe/)
- [de Atualidades para Concursos 2027](https://www.udemy.com/course/simulado-de-atualidades-para-concursos-2027/)
- [de Direito Penal Militar](https://www.udemy.com/course/simulado-de-direito-penal-militar-160-itens-cebraspe/)
- [de Redação Oficial para Concursos](https://www.udemy.com/course/simulado-de-redacao-oficial-para-concursos/)
- [Defensor Público DPE RN 2027](https://www.udemy.com/course/simulado-defensor-publico-dpe-rn-cebraspe/)
- [Defensor Público DPE SP: FCC](https://www.udemy.com/course/simulado-defensor-publico-dpe-sp-fcc/)
- [DELE A1 Espanhol](https://www.udemy.com/course/simulado-dele-a1-espanhol/)
- [DELE A2 Espanhol](https://www.udemy.com/course/simulado-dele-a2-espanhol/)
- [DELE B1 Espanhol](https://www.udemy.com/course/simulado-dele-b1-espanhol-siele/)
- [DELE B2 Espanhol](https://www.udemy.com/course/simulado-dele-b2-espanhol-siele/)
- [Delegado PC-MA: 3ª Classe, Cebraspe](https://www.udemy.com/course/simulado-delegado-pc-ma-3a-classe-cebraspe/)
- [Delegado PC-PE 2027: Cebraspe](https://www.udemy.com/course/simulado-delegado-pc-pe-2027-cebraspe/)
- [Detran Agente de Trânsito](https://www.udemy.com/course/simulado-detran-agente-de-transito-ctb/)
- [Direito Administrativo Cebraspe](https://www.udemy.com/course/simulado-direito-administrativo-cebraspe/)
- [Direito Administrativo FGV](https://www.udemy.com/course/simulado-direito-administrativo-concursos-fgv/)
- [Direito Agrário Cebraspe 2027](https://www.udemy.com/course/simulado-direito-agrario-cebraspe/)
- [Direito Ambiental Cebraspe](https://www.udemy.com/course/simulado-direito-ambiental-cebraspe/)
- [Direito Civil e Processo Civil FGV](https://www.udemy.com/course/simulado-direito-civil-processo-civil-fgv/)
- [Direito Constitucional Cebraspe](https://www.udemy.com/course/simulado-direito-constitucional-cebraspe/)
- [Direito Constitucional FGV](https://www.udemy.com/course/simulado-direito-constitucional-concursos-fgv/)
- [Direito do Consumidor FGV](https://www.udemy.com/course/simulado-direito-do-consumidor-concursos-fgv/)
- [Direito e Processo do Trabalho](https://www.udemy.com/course/simulado-direito-processo-do-trabalho-fcc/)
- [Direito Eleitoral FCC](https://www.udemy.com/course/simulado-direito-eleitoral-concursos-fcc/)
- [Direito Empresarial FGV](https://www.udemy.com/course/simulado-direito-empresarial-concursos-fgv/)
- [Direito Financeiro FGV](https://www.udemy.com/course/simulado-direito-financeiro-concursos-fgv/)
- [Direito Internacional Público](https://www.udemy.com/course/simulado-direito-internacional-publico-160-itens-cebraspe/)
- [Direito Penal e Processo Penal](https://www.udemy.com/course/simulado-direito-penal-processo-penal-concursos/)
- [Direito Previdenciário Cebraspe](https://www.udemy.com/course/simulado-direito-previdenciario-cebraspe/)
- [Direito Tributário FGV](https://www.udemy.com/course/simulado-direito-tributario-concursos-fgv/)
- [Direito Urbanístico Vunesp](https://www.udemy.com/course/simulado-direito-urbanistico-concursos-vunesp/)
- [Direitos Humanos](https://www.udemy.com/course/simulado-direitos-humanos-concursos/)
- [DPDF 2027 Analista de Apoio Judiciário](https://www.udemy.com/course/simulado-dpdf-2027-analista-de-apoio-judiciario-access/)
- [DPE AM Analista Jurídico 2027](https://www.udemy.com/course/simulado-dpe-am-analista-juridico-2027-fcc/)
- [DPE-PB Técnico da Defensoria](https://www.udemy.com/course/simulado-dpe-pb-tecnico-da-defensoria-fcc/)
- [DPU: Defensor Público Federal, 1ª Fase](https://www.udemy.com/course/simulado-dpu-defensor-publico-federal-1a-fase/)
- [EBSERH Analista Administrativo 2027](https://www.udemy.com/course/simulado-ebserh-analista-administrativo-fgv/)
- [EBSERH Enfermeiro](https://www.udemy.com/course/simulado-ebserh-enfermeiro-fgv/)
- [ECA para Concursos Cebraspe](https://www.udemy.com/course/simulado-eca-para-concursos-cebraspe-certo-errado/)
- [Economia FGV](https://www.udemy.com/course/simulado-economia-para-concursos-fgv/)
- [EEAR](https://www.udemy.com/course/simulado-eear-sargento-aeronautica-cfs/)
- [EFOMM](https://www.udemy.com/course/simulado-efomm-marinha-mercante/)
- [ENAC: Exame Nacional dos Cartórios](https://www.udemy.com/course/simulado-enac-exame-nacional-dos-cartorios/)
- [ENAM 2027: Exame Nacional da Magistratura](https://www.udemy.com/course/simulado-enam-2027-exame-nacional-da-magistratura/)
- [ENEM 2027 Ciências da Natureza: 180 Questões](https://www.udemy.com/course/simulado-enem-2027-ciencias-da-natureza/)
- [ENEM 2027 Ciências Humanas: 180 Questões](https://www.udemy.com/course/simulado-enem-2027-ciencias-humanas/)
- [ENEM 2027 Completo: 4 Provas de 90 Questões](https://www.udemy.com/course/simulado-enem-2027-completo/)
- [ENEM 2027 Linguagens e Códigos: 180 Questões](https://www.udemy.com/course/simulado-enem-2027-linguagens/)
- [ENEM 2027 Matemática: 180 Questões Comentadas](https://www.udemy.com/course/simulado-enem-2027-matematica/)
- [EPCAR Cadetes do Ar](https://www.udemy.com/course/simulado-epcar-2027-cadetes-do-ar-cpcar/)
- [ESA Sargento](https://www.udemy.com/course/simulado-esa-sargento-essa/)
- [Escola Naval CPAEN](https://www.udemy.com/course/simulado-escola-naval-cpaen-2026-marinha/)
- [Escola Naval e Colégio Naval](https://www.udemy.com/course/simulado-escola-naval-colegio-naval/)
- [Espanhol para Concursos Cebraspe](https://www.udemy.com/course/simulado-espanhol-para-concursos-cebraspe/)
- [EsPCEx](https://www.udemy.com/course/simulado-espcex-preparatoria-de-cadetes/)
- [EsSA Área Saúde](https://www.udemy.com/course/simulado-essa-area-saude-sargento-tecnico-enfermagem/)
- [Estatística](https://www.udemy.com/course/simulado-estatistica-para-concursos/)
- [Exame de Suficiência CFC 2026: Contabilidade](https://www.udemy.com/course/simulado-exame-de-suficiencia-cfc-contabilidade/)
- [Fundamentos de Administração](https://www.udemy.com/course/simulado-fundamentos-de-administracao/)
- [Física e Química Militares](https://www.udemy.com/course/simulado-fisica-quimica-militares/)
- [Gestão de Pessoas FGV](https://www.udemy.com/course/simulado-gestao-de-pessoas-concursos-fgv/)
- [Guarda Civil Municipal](https://www.udemy.com/course/simulado-guarda-civil-municipal-gcm/)
- [História e Geografia do Brasil](https://www.udemy.com/course/simulado-historia-geografia-do-brasil/)
- [IBGE Recenseador e APM](https://www.udemy.com/course/simulado-ibge-recenseador-agente-de-pesquisas/)
- [Idoso, PcD e Igualdade Racial 2027](https://www.udemy.com/course/simulado-idoso-pcd-igualdade-racial-cebraspe/)
- [Informática](https://www.udemy.com/course/simulado-informatica-para-concursos/)
- [Inglês A1 (QECR/CEFR)](https://www.udemy.com/course/simulado-ingles-a1-qecr-cefr/)
- [Inglês FGV/Cesgranrio](https://www.udemy.com/course/simulado-ingles-concursos-fgv-cesgranrio/)
- [INSS Técnico](https://www.udemy.com/course/simulado-inss-tecnico-do-seguro-social/)
- [IPREV MA 2027: Técnico Previdenciário](https://www.udemy.com/course/simulado-iprev-ma-2027-tecnico-previdenciario-fcc/)
- [ISS São Paulo Auditor Fiscal](https://www.udemy.com/course/simulado-iss-sao-paulo-auditor-fiscal-tributario/)
- [Juiz Substituto TJSC e TJAP FGV](https://www.udemy.com/course/simulado-juiz-substituto-tjsc-tjap-fgv/)
- [Legislação de Trânsito CTB](https://www.udemy.com/course/simulado-legislacao-de-transito-ctb-160-itens-cebraspe/)
- [Legislação do SUS AOCP](https://www.udemy.com/course/simulado-legislacao-do-sus-instituto-aocp/)
- [Legislação Penal Especial](https://www.udemy.com/course/simulado-legislacao-penal-especial-cebraspe/)
- [LGPD, LAI e Governo Digital 2027](https://www.udemy.com/course/simulado-lgpd-lai-governo-digital-fgv/)
- [Licitações e Contratos Lei 14.133](https://www.udemy.com/course/simulado-licitacoes-e-contratos-lei-14133-fgv-e-fcc/)
- [Marinha Aprendiz-Marinheiro EAM](https://www.udemy.com/course/simulado-eam-2026-aprendiz-marinheiro-marinha/)
- [Marinha Fuzileiro e Aprendiz-Marinheiro](https://www.udemy.com/course/simulado-marinha-fuzileiro-naval-aprendiz-marinheiro/)
- [Marinha SMV: Oficiais e Praças | 4 Provas](https://www.udemy.com/course/simulado-marinha-smv-oficiais-e-pracas/)
- [Marinha Soldado Fuzileiro Naval](https://www.udemy.com/course/simulado-soldado-fuzileiro-naval-2027-c-fsd-fn/)
- [Matemática Básica Concursos Cebraspe](https://www.udemy.com/course/simulado-matematica-basica-concursos-cebraspe/)
- [Matemática Financeira](https://www.udemy.com/course/simulado-matematica-financeira-concursos/)
- [Matemática Vunesp](https://www.udemy.com/course/simulado-matematica-concursos-vunesp/)
- [MP Estadual (MPES Agente de Apoio)](https://www.udemy.com/course/simulado-mp-estadual-agente-de-apoio-mpes-fgv/)
- [MPU Técnico/Analista](https://www.udemy.com/course/simulado-mpu-tecnico-analista-mpf/)
- [OAB 1ª Fase: 4 Provas de 80 Questões Comentadas](https://www.udemy.com/course/simulado-oab-1a-fase-exame-de-ordem-4-provas/)
- [PC AC Oficial Investigador 2027](https://www.udemy.com/course/simulado-pc-ac-oficial-investigador-2027/)
- [PC Delegado](https://www.udemy.com/course/simulado-delegado-de-policia-civil/)
- [PC Investigador/Escrivão](https://www.udemy.com/course/simulado-policia-civil-investigador-escrivao/)
- [PC-MG Escrivão/Investigador](https://www.udemy.com/course/simulado-pc-mg-escrivao-investigador-de-policia/)
- [PC-PE 2027: Agente e Escrivão](https://www.udemy.com/course/simulado-pc-pe-2027-agente-e-escrivao-cebraspe/)
- [PCERJ Inspetor/Oficial](https://www.udemy.com/course/simulado-pcerj-inspetor-oficial-policia-civil/)
- [Perito Criminal (Polícia Científica)](https://www.udemy.com/course/simulado-perito-criminal-policia-cientifica/)
- [Petrobras Nível Técnico](https://www.udemy.com/course/simulado-petrobras-nivel-tecnico-operacao-suprimento/)
- [PF 2026: Papiloscopista | Bloco III Cebraspe](https://www.udemy.com/course/simulado-pf-papiloscopista-biologia-fisica-quimica/)
- [PF 2026: Perito Criminal Federal | Básicos](https://www.udemy.com/course/simulado-pf-perito-criminal-federal-conhecimentos-basicos/)
- [PF 2026: Perito Criminal | Contábil-Financeira](https://www.udemy.com/course/simulado-pf-perito-criminal-federal-area-1-contabil-financeira/)
- [PF 2026: Perito Criminal | Informática Forense](https://www.udemy.com/course/simulado-pf-perito-criminal-federal-informatica-forense/)
- [PF e PCDF Agente Administrativo](https://www.udemy.com/course/simulado-pf-pcdf-agente-administrativo-cebraspe/)
- [PM AC Aluno-Soldado 2027](https://www.udemy.com/course/simulado-pm-ac-aluno-soldado-2027-idecan/)
- [PM MG CFO 2027: Oficial PMMG](https://www.udemy.com/course/simulado-pmmg-cfo-2027-oficial-4-provas/)
- [PM PR Soldado 2027](https://www.udemy.com/course/simulado-pm-pr-2027-soldado-fgv/)
- [PM-MG Soldado](https://www.udemy.com/course/simulado-pm-mg-soldado-cfsd/)
- [PM-PE 2027: Soldado QPMG, Instituto AOCP](https://www.udemy.com/course/simulado-pm-pe-2026-soldado-qpmg-instituto-aocp/)
- [PM-RJ Soldado](https://www.udemy.com/course/simulado-pm-rj-soldado-pmerj/)
- [PM-SP Soldado](https://www.udemy.com/course/simulado-pm-sp-soldado-vunesp/)
- [PMDF Soldado 2027](https://www.udemy.com/course/simulado-pmdf-soldado-2027-cebraspe-2-provas/)
- [Policial Penal MG (SEJUSP)](https://www.udemy.com/course/simulado-policial-penal-mg-sejusp-aocp/)
- [Polícia Federal 2026: Delegado Cebraspe](https://www.udemy.com/course/simulado-policia-federal-delegado-cebraspe/)
- [Polícia Federal Agente/Escrivão](https://www.udemy.com/course/simulado-policia-federal-agente-escrivao/)
- [Polícia Penal](https://www.udemy.com/course/simulado-policia-penal-cebraspe/)
- [Português Cebraspe (disciplina)](https://www.udemy.com/course/simulado-portugues-concursos-cebraspe/)
- [Português Concursos Cesgranrio e Quadrix](https://www.udemy.com/course/simulado-portugues-concursos-cesgranrio-quadrix/)
- [Português FGV](https://www.udemy.com/course/simulado-portugues-concursos-fgv/)
- [Português Vunesp e FCC](https://www.udemy.com/course/simulado-portugues-vunesp-fcc/)
- [PRF Administrativo](https://www.udemy.com/course/simulado-prf-administrativo-agente-administrativo/)
- [PRF Policial](https://www.udemy.com/course/simulado-prf-policial-rodoviario-federal/)
- [Procuradorias AGU/PGFN/PGE/PGM](https://www.udemy.com/course/simulado-procuradorias-agu-pgfn-pge-pgm/)
- [Professor Educação Básica](https://www.udemy.com/course/simulado-professor-educacao-basica-pedagogia-legislacao/)
- [Questões OAB 1ª Fase: Ética e Estatuto da Advocacia](https://www.udemy.com/course/questoes-oab-1a-fase-etica-estatuto-advocacia/)
- [Raciocínio Lógico](https://www.udemy.com/course/simulado-raciocinio-logico-para-concursos/)
- [Raciocínio Lógico Cebraspe C/E](https://www.udemy.com/course/simulado-raciocinio-logico-concursos-cebraspe/)
- [Receita Federal](https://www.udemy.com/course/simulado-receita-federal-auditor-analista/)
- [Saúde Pública FGV](https://www.udemy.com/course/simulado-saude-publica-para-concursos-fgv/)
- [SEDUC MA 2027: Professor de Português](https://www.udemy.com/course/simulado-seduc-ma-2027-professor-de-portugues-fcc/)
- [Sefaz AL 2027: Auditor Fiscal (AFTE) Cebraspe](https://www.udemy.com/course/simulado-sefaz-al-2026-auditor-fiscal-afte-cebraspe/)
- [Sefaz Auditor Fiscal](https://www.udemy.com/course/simulado-sefaz-auditor-fiscal-receita-estadual/)
- [SEFAZ DF Auditor Fiscal da Receita 2027](https://www.udemy.com/course/simulado-sefaz-df-auditor-fiscal-da-receita-2027-cebraspe/)
- [Senado e Câmara Legislativo](https://www.udemy.com/course/simulado-senado-camara-legislativo-fgv/)
- [STF e STJ Técnico](https://www.udemy.com/course/simulado-stf-stj-tecnico-judiciario-administrativo/)
- [TCE-GO 2027: Técnico de Controle Externo, FCC](https://www.udemy.com/course/simulado-tce-go-2026-tecnico-controle-externo-fcc/)
- [TCU e TCEs Controle Externo](https://www.udemy.com/course/simulado-tcu-tce-auditor-controle-externo/)
- [TJ Escrevente/Analista](https://www.udemy.com/course/simulado-tj-escrevente-analista-judiciario/)
- [TJ SP 2027: Oficial de Justiça](https://www.udemy.com/course/simulado-tjsp-2027-oficial-de-justica-vunesp/)
- [TJPB 2027: Analista Judiciário](https://www.udemy.com/course/simulado-tjpb-2027-analista-judiciario-fgv/)
- [TRE e TSE Técnico/Analista](https://www.udemy.com/course/simulado-tre-tse-tecnico-analista-judiciario/)
- [TRF3 Técnico/Analista](https://www.udemy.com/course/simulado-trf-tecnico-analista-judiciario/)
- [TRT 4 RS: Analista Judiciário](https://www.udemy.com/course/simulado-trt-4-rs-analista-judiciario-fcc/)
- [TRT 8 Analista Judiciário: FCC](https://www.udemy.com/course/simulado-trt-8-analista-judiciario-fcc/)
- [TRT Técnico/Analista](https://www.udemy.com/course/simulado-trt-tecnico-analista-judiciario/)
- [Técnico em Enfermagem](https://www.udemy.com/course/simulado-tecnico-em-enfermagem-ebserh-saude/)
- [Vendas e Atendimento ao Cliente](https://www.udemy.com/course/simulado-vendas-e-atendimento-ao-cliente/)
- [Ética e Adm. Pública Cebraspe](https://www.udemy.com/course/simulado-etica-administracao-publica-cebraspe/)

</details>

**E-books**

Hands-on guides with real lab output, in Brazilian Portuguese:

- [Kubernetes na Prática: Guia de Laboratório CKA](https://pay.kiwify.com.br/beZtVHy)
- [Terraform na Prática: Guia de Laboratório Terraform Associate (004)](https://pay.kiwify.com.br/HHe5YqH)
- [DevOps e SRE na Prática: CI/CD, SLOs, Prometheus e Grafana](https://pay.kiwify.com.br/FAEViz3)
- [Claude Code na Prática: IA para Profissionais de Tecnologia](https://pay.kiwify.com.br/8Q4mYFg)
- [Arquitetura AWS em Diagramas e API Gateway na Prática](https://pay.kiwify.com.br/llGSa5a)

Books *Kubernetes do Zero* (648 pages, CKA, CKAD and CKS) and *Terraform do Zero* (Terraform Associate 004) are coming to Amazon Kindle.


[All 699 practice exams on Udemy](https://www.udemy.com/user/lucas-barros-194/)


<!--START_SECTION:activity-->
<a href="https://github.com/search?q=author%3Albarrosby+is%3Apr+is%3Amerged+org%3Akubernetes+org%3Akubernetes-sigs&type=pullrequests"><img src="badges/a7189b7afee19432.svg" alt="Merged in the Kubernetes project"></a><br><img src="badges/cbac743eeabe52ca.svg" alt="Upstream PRs"> <img src="badges/a12b309761789b3b.svg" alt="Merged"> <img src="badges/5ed81f0de4b4af71.svg" alt="Projects"> <img src="badges/af40d47c8e3ab0e7.svg" alt="Merged in repositories the CNCF lists for graduated projects"> <a href="https://lbarrosby.github.io/lbarrosby/"><img src="badges/6d7d221d62de220b.svg" alt="Filter and search all PRs"></a> <img src="badges/092d0263c5206238.svg" alt="Thanked by maintainers"> <a href="https://github.com/kubernetes/kubernetes/pulls?q=is%3Apr+author%3Albarrosby+is%3Amerged"><img src="badges/66875a619a3f6bd5.svg" alt="Merged in kubernetes/kubernetes"></a>

### <img src="https://raw.githubusercontent.com/kubernetes/kubernetes/master/logo/logo.svg" width="26" height="26" align="top" alt="Kubernetes"> Kubernetes

39 pull requests merged across 15 repositories of the Kubernetes project (`kubernetes` and `kubernetes-sigs`), reviewed and approved by Kubernetes maintainers.

| Repository | Pull request | Merged | Approved by |
|---|---|---|---|
| [kubernetes-sigs/kubebuilder](https://github.com/kubernetes-sigs/kubebuilder) <sub>SIG subproject</sub> | [🐛 (API): bind the fallback flags of external plugins so the user args can be parsed](https://github.com/kubernetes-sigs/kubebuilder/pull/6169) | 2026-12-07 |  |
| [kubernetes-sigs/aws-ebs-csi-driver](https://github.com/kubernetes-sigs/aws-ebs-csi-driver) <sub>SIG subproject</sub> | [Honor leaderElection values for csi-resizer and allow lease tuning in the chart schema](https://github.com/kubernetes-sigs/aws-ebs-csi-driver/pull/3101) | 2026-12-04 | [@ConnorJC3](https://github.com/ConnorJC3) |
| [kubernetes-sigs/e2e-framework](https://github.com/kubernetes-sigs/e2e-framework) <sub>SIG subproject</sub> | [conditions: wait for observed generation in DaemonSetReady](https://github.com/kubernetes-sigs/e2e-framework/pull/607) | 2026-12-01 | [@vladimirvivien](https://github.com/vladimirvivien) |
| [kubernetes-sigs/e2e-framework](https://github.com/kubernetes-sigs/e2e-framework) <sub>SIG subproject</sub> | [utils: use go env to find the go install directory](https://github.com/kubernetes-sigs/e2e-framework/pull/605) | 2026-12-01 | [@vladimirvivien](https://github.com/vladimirvivien) |
| [kubernetes/autoscaler](https://github.com/kubernetes/autoscaler) <sub>official</sub> | [cluster-autoscaler/chart: keep PDB minAvailable/maxUnavailable with a custom selector](https://github.com/kubernetes/autoscaler/pull/10634) | 2026-11-25 |  |
| [kubernetes-sigs/jobset](https://github.com/kubernetes-sigs/jobset) <sub>SIG subproject</sub> | [Skip nodeSelector strategy pods in the exclusive placement pod reconciler](https://github.com/kubernetes-sigs/jobset/pull/1396) | 2026-11-18 | [@jianqiaol](https://github.com/jianqiaol) |
| [kubernetes-sigs/node-feature-discovery](https://github.com/kubernetes-sigs/node-feature-discovery) <sub>SIG subproject</sub> | [fix(kernel): parse version components when the suffix starts with '+'](https://github.com/kubernetes-sigs/node-feature-discovery/pull/2663) | 2026-11-17 |  |
| [kubernetes-sigs/node-feature-discovery](https://github.com/kubernetes-sigs/node-feature-discovery) <sub>SIG subproject</sub> | [fix(nodefeaturerule): evaluate each term with its own match result](https://github.com/kubernetes-sigs/node-feature-discovery/pull/2662) | 2026-11-17 |  |
| [kubernetes-sigs/cluster-inventory-api](https://github.com/kubernetes-sigs/cluster-inventory-api) <sub>SIG subproject</sub> | [access: do not panic on an empty additional-envs extension](https://github.com/kubernetes-sigs/cluster-inventory-api/pull/100) | 2026-11-17 | [@kahirokunn](https://github.com/kahirokunn) |
| [kubernetes-sigs/jobset](https://github.com/kubernetes-sigs/jobset) <sub>SIG subproject</sub> | [Reject invalid onJobFailureMessagePatterns in the webhook](https://github.com/kubernetes-sigs/jobset/pull/1394) | 2026-11-16 | [@jianqiaol](https://github.com/jianqiaol), [@kannon92](https://github.com/kannon92) |
| [kubernetes-sigs/agent-sandbox](https://github.com/kubernetes-sigs/agent-sandbox) <sub>SIG subproject</sub> | [fix(sandboxd): return 404 for a path under a regular file](https://github.com/kubernetes-sigs/agent-sandbox/pull/2220) | 2026-11-16 | [@aditya-shantanu](https://github.com/aditya-shantanu) |
| [kubernetes/kubernetes](https://github.com/kubernetes/kubernetes) <sub>core</sub> | [cloud-provider: validate --concurrent-service-syncs](https://github.com/kubernetes/kubernetes/pull/143991) | 2026-11-16 | [@liggitt](https://github.com/liggitt) |
| [kubernetes-sigs/jobset](https://github.com/kubernetes-sigs/jobset) <sub>SIG subproject</sub> | [Update LastTransitionTime when an exclusive condition is set to False](https://github.com/kubernetes-sigs/jobset/pull/1398) | 2026-11-16 |  |
| [kubernetes-sigs/kubebuilder](https://github.com/kubernetes-sigs/kubebuilder) <sub>SIG subproject</sub> | [🐛 (go/v4): use k8s.io/api/rbac as the import path for the rbac.authorization core group](https://github.com/kubernetes-sigs/kubebuilder/pull/6167) | 2026-11-15 | [@camilamacedo86](https://github.com/camilamacedo86) |
| [kubernetes-sigs/kubebuilder](https://github.com/kubernetes-sigs/kubebuilder) <sub>SIG subproject</sub> | [🐛 (API): make the title template function in DefaultFuncMap usable](https://github.com/kubernetes-sigs/kubebuilder/pull/6166) | 2026-11-15 | [@camilamacedo86](https://github.com/camilamacedo86) |
| [kubernetes/cloud-provider-openstack](https://github.com/kubernetes/cloud-provider-openstack) <sub>official</sub> | [[occm] Rename listener when its pool already has the new cluster-name](https://github.com/kubernetes/cloud-provider-openstack/pull/3283) | 2026-11-12 |  |
| [kubernetes-sigs/dra-example-driver](https://github.com/kubernetes-sigs/dra-example-driver) <sub>SIG subproject</sub> | [Reject GPU sharing configs that set the other strategy's config](https://github.com/kubernetes-sigs/dra-example-driver/pull/298) | 2026-11-12 |  |
| [kubernetes-sigs/dra-example-driver](https://github.com/kubernetes-sigs/dra-example-driver) <sub>SIG subproject</sub> | [Remove the temp checkpoint file when writing the checkpoint fails](https://github.com/kubernetes-sigs/dra-example-driver/pull/297) | 2026-11-12 |  |
| [kubernetes-sigs/kubebuilder](https://github.com/kubernetes-sigs/kubebuilder) <sub>SIG subproject</sub> | [🐛 (helm/v2-alpha): keep the manager replicas from the kustomize manifest](https://github.com/kubernetes-sigs/kubebuilder/pull/6168) | 2026-11-11 | [@camilamacedo86](https://github.com/camilamacedo86) |
| [kubernetes-sigs/kubebuilder](https://github.com/kubernetes-sigs/kubebuilder) <sub>SIG subproject</sub> | [🐛 (API): return the error from closing a file written by the scaffold](https://github.com/kubernetes-sigs/kubebuilder/pull/6170) | 2026-11-11 | [@camilamacedo86](https://github.com/camilamacedo86) |
| [kubernetes-sigs/controller-tools](https://github.com/kubernetes-sigs/controller-tools) <sub>SIG subproject</sub> | [:bug: markers: parse bool-prefixed bare strings as strings](https://github.com/kubernetes-sigs/controller-tools/pull/1505) | 2026-11-11 | [@sbueringer](https://github.com/sbueringer) |
| [kubernetes-sigs/agent-sandbox](https://github.com/kubernetes-sigs/agent-sandbox) <sub>SIG subproject</sub> | [fix(sandboxd): reject stdin EOF for a PTY process](https://github.com/kubernetes-sigs/agent-sandbox/pull/2225) | 2026-11-09 | [@aditya-shantanu](https://github.com/aditya-shantanu) |
| [kubernetes-sigs/agent-sandbox](https://github.com/kubernetes-sigs/agent-sandbox) <sub>SIG subproject</sub> | [fix(go-sdk): report ErrSandboxDeleted only when the claim is gone](https://github.com/kubernetes-sigs/agent-sandbox/pull/2223) | 2026-11-09 | [@aditya-shantanu](https://github.com/aditya-shantanu) |
| [kubernetes-sigs/cluster-inventory-api](https://github.com/kubernetes-sigs/cluster-inventory-api) <sub>SIG subproject</sub> | [access: only set rest.Config.Proxy when the profile has a proxy URL](https://github.com/kubernetes-sigs/cluster-inventory-api/pull/98) | 2026-11-09 | [@kahirokunn](https://github.com/kahirokunn) |
| [kubernetes-sigs/agent-sandbox](https://github.com/kubernetes-sigs/agent-sandbox) <sub>SIG subproject</sub> | [fix(go-sdk): apply RequestTimeout to Run on sandboxd](https://github.com/kubernetes-sigs/agent-sandbox/pull/2221) | 2026-11-08 | [@aditya-shantanu](https://github.com/aditya-shantanu) |
| [kubernetes-sigs/agent-sandbox](https://github.com/kubernetes-sigs/agent-sandbox) <sub>SIG subproject</sub> | [fix(sandboxd): delete a symlink itself, not its target](https://github.com/kubernetes-sigs/agent-sandbox/pull/2218) | 2026-11-08 | [@aditya-shantanu](https://github.com/aditya-shantanu) |
| [kubernetes-sigs/kubebuilder](https://github.com/kubernetes-sigs/kubebuilder) <sub>SIG subproject</sub> | [🐛 (API): keep the target's line endings in UncommentCode and CommentCode](https://github.com/kubernetes-sigs/kubebuilder/pull/6160) | 2026-11-07 |  |
| [kubernetes-sigs/jobset](https://github.com/kubernetes-sigs/jobset) <sub>SIG subproject</sub> | [helm: default the ServiceMonitor client cert to the release's metrics secret](https://github.com/kubernetes-sigs/jobset/pull/1389) | 2026-11-07 | [@kannon92](https://github.com/kannon92) |
| [kubernetes-sigs/jobset](https://github.com/kubernetes-sigs/jobset) <sub>SIG subproject</sub> | [Reject a ReplicatedJob that depends on itself](https://github.com/kubernetes-sigs/jobset/pull/1392) | 2026-11-06 | [@kannon92](https://github.com/kannon92) |
| [kubernetes-sigs/agent-sandbox](https://github.com/kubernetes-sigs/agent-sandbox) <sub>SIG subproject</sub> | [fix(sandbox-router): keep the request body open across dial retries](https://github.com/kubernetes-sigs/agent-sandbox/pull/2202) | 2026-11-06 | [@aditya-shantanu](https://github.com/aditya-shantanu) |
| [kubernetes-sigs/gateway-api-inference-extension](https://github.com/kubernetes-sigs/gateway-api-inference-extension) <sub>SIG subproject</sub> | [fix(lwepp): respond with 503 when no endpoint is eligible](https://github.com/kubernetes-sigs/gateway-api-inference-extension/pull/3084) | 2026-11-06 | [@nicolexin](https://github.com/nicolexin) |
| [kubernetes-sigs/external-dns](https://github.com/kubernetes-sigs/external-dns) <sub>SIG subproject</sub> | [refactor(validation): return field.ErrorList from config validators](https://github.com/kubernetes-sigs/external-dns/pull/6929) | 2026-11-06 | [@ivankatliarchuk](https://github.com/ivankatliarchuk) |
| [kubernetes-sigs/cluster-inventory-api](https://github.com/kubernetes-sigs/cluster-inventory-api) <sub>SIG subproject</sub> | [access: do not modify the provider exec config](https://github.com/kubernetes-sigs/cluster-inventory-api/pull/93) | 2026-11-06 | [@kahirokunn](https://github.com/kahirokunn) |
| [kubernetes-sigs/cluster-inventory-api](https://github.com/kubernetes-sigs/cluster-inventory-api) <sub>SIG subproject</sub> | [access: sort profile-sourced exec env vars by name](https://github.com/kubernetes-sigs/cluster-inventory-api/pull/96) | 2026-11-06 | [@kahirokunn](https://github.com/kahirokunn) |
| [kubernetes-sigs/dra-example-driver](https://github.com/kubernetes-sigs/dra-example-driver) <sub>SIG subproject</sub> | [Reject GPU sharing configs that omit the strategy config instead of panicking](https://github.com/kubernetes-sigs/dra-example-driver/pull/296) | 2026-11-05 |  |
| [kubernetes-sigs/headlamp](https://github.com/kubernetes-sigs/headlamp) <sub>SIG subproject</sub> | [backend: auth: Accept a single string groups claim in /me](https://github.com/kubernetes-sigs/headlamp/pull/8262) | 2026-11-05 | [@skoeva](https://github.com/skoeva) |
| [kubernetes-sigs/headlamp](https://github.com/kubernetes-sigs/headlamp) <sub>SIG subproject</sub> | [frontend: resourceMap: Resolve HTTPRoute parent and backend refs](https://github.com/kubernetes-sigs/headlamp/pull/8254) | 2026-11-04 | [@skoeva](https://github.com/skoeva) |
| [kubernetes-sigs/headlamp](https://github.com/kubernetes-sigs/headlamp) <sub>SIG subproject</sub> | [frontend: util: Use desired DaemonSet pods as the total](https://github.com/kubernetes-sigs/headlamp/pull/8259) | 2026-11-04 | [@skoeva](https://github.com/skoeva) |
| [kubernetes-sigs/headlamp](https://github.com/kubernetes-sigs/headlamp) <sub>SIG subproject</sub> | [frontend: resourceMap: Match NetworkPolicy podSelector fully](https://github.com/kubernetes-sigs/headlamp/pull/8245) | 2026-11-04 | [@skoeva](https://github.com/skoeva) |

---

**Merged** · official CNCF project repositories first · [see all 574 with filters](https://lbarrosby.github.io/lbarrosby/)

<details open><summary><b>Official CNCF Graduated projects</b> · 20 merged in 8 repos</summary>

| Project | Pull request | Merged | Merged by | Kind words |
|---|---|---|---|---|
| <img src="badges/ed3d1dd4865eb0d6.svg" alt="Fluentd: official repository of a CNCF graduated project" title="Fluentd: official repository of a CNCF graduated project"><br>[fluent/fluentd](https://github.com/fluent/fluentd) | [output: Fix rollback_write raising ArgumentError on a <secondary> output](https://github.com/fluent/fluentd/pull/5636) | 2026-12-05 | [@Watson1978](https://github.com/Watson1978) | 🙏 [@Watson1978](https://github.com/fluent/fluentd/pull/5636#pullrequestreview-5914013583): <i>"Thank you for the fix and the clear reproduction."</i> |
| <img src="badges/13186f79da2018f1.svg" alt="Kubernetes: official repository of a CNCF graduated project" title="Kubernetes: official repository of a CNCF graduated project"><br>[kubernetes/autoscaler](https://github.com/kubernetes/autoscaler) | [cluster-autoscaler/chart: keep PDB minAvailable/maxUnavailable with a custom selector](https://github.com/kubernetes/autoscaler/pull/10634) | 2026-11-25 | bot |  |
| <img src="badges/8f0673e820b2ef29.svg" alt="Rook: official repository of a CNCF graduated project" title="Rook: official repository of a CNCF graduated project"><br>[rook/rook](https://github.com/rook/rook) | [helm: pass mapOptions and unmapOptions to EC pool storage classes](https://github.com/rook/rook/pull/18854) | 2026-11-23 | [@travisn](https://github.com/travisn) |  |
| <img src="badges/fd4069de81811b28.svg" alt="CoreDNS: official repository of a CNCF graduated project" title="CoreDNS: official repository of a CNCF graduated project"><br>[coredns/coredns](https://github.com/coredns/coredns) | [plugin/header: keep rules from every header block](https://github.com/coredns/coredns/pull/8746) | 2026-11-23 | [@mqasimsarfraz](https://github.com/mqasimsarfraz) | 🙏 [@mqasimsarfraz](https://github.com/coredns/coredns/pull/8746#pullrequestreview-5941853745): <i>"Thanks for addressing the comments, LGTM!"</i> |
| <img src="badges/8f0673e820b2ef29.svg" alt="Rook: official repository of a CNCF graduated project" title="Rook: official repository of a CNCF graduated project"><br>[rook/rook](https://github.com/rook/rook) | [osd: requeue the disruption controller while a failure domain drains](https://github.com/rook/rook/pull/18752) | 2026-11-19 | [@sp98](https://github.com/sp98) |  |
| <img src="badges/ed3d1dd4865eb0d6.svg" alt="Fluentd: official repository of a CNCF graduated project" title="Fluentd: official repository of a CNCF graduated project"><br>[fluent/fluentd](https://github.com/fluent/fluentd) | [config: parse a fractional number before a size or time unit](https://github.com/fluent/fluentd/pull/5625) | 2026-11-19 | [@Watson1978](https://github.com/Watson1978) | 🙏 [@Watson1978](https://github.com/fluent/fluentd/pull/5625#pullrequestreview-5839800958): <i>"Thanks for the PR and the clear description."</i> |
| <img src="badges/065aa6c1ca606d35.svg" alt="cert-manager: official repository of a CNCF graduated project" title="cert-manager: official repository of a CNCF graduated project"><br>[cert-manager/cert-manager](https://github.com/cert-manager/cert-manager) | [fix(pki): accept lowercase attribute type names in literalSubject](https://github.com/cert-manager/cert-manager/pull/9556) | 2026-11-17 | bot |  |
| <img src="badges/8f0673e820b2ef29.svg" alt="Rook: official repository of a CNCF graduated project" title="Rook: official repository of a CNCF graduated project"><br>[rook/rook](https://github.com/rook/rook) | [helm: honor allowVolumeExpansion false on pool storage classes](https://github.com/rook/rook/pull/18802) | 2026-11-16 | [@travisn](https://github.com/travisn) |  |
| <img src="badges/13186f79da2018f1.svg" alt="Kubernetes: official repository of a CNCF graduated project" title="Kubernetes: official repository of a CNCF graduated project"><br>[kubernetes/kubernetes](https://github.com/kubernetes/kubernetes) | [cloud-provider: validate --concurrent-service-syncs](https://github.com/kubernetes/kubernetes/pull/143991) | 2026-11-16 | bot |  |
| <img src="badges/ed3d1dd4865eb0d6.svg" alt="Fluentd: official repository of a CNCF graduated project" title="Fluentd: official repository of a CNCF graduated project"><br>[fluent/fluentd](https://github.com/fluent/fluentd) | [in_syslog: Treat a PRI above 191 as invalid](https://github.com/fluent/fluentd/pull/5635) | 2026-11-16 | [@Watson1978](https://github.com/Watson1978) | 🙏 [@Watson1978](https://github.com/fluent/fluentd/pull/5635#pullrequestreview-5913937246): <i>"Thanks for the fix."</i> |
| <img src="badges/ed3d1dd4865eb0d6.svg" alt="Fluentd: official repository of a CNCF graduated project" title="Fluentd: official repository of a CNCF graduated project"><br>[fluent/fluentd](https://github.com/fluent/fluentd) | [time: fix wrong %N/%L subseconds when EventTime and Integer times share a second](https://github.com/fluent/fluentd/pull/5634) | 2026-11-15 | [@Watson1978](https://github.com/Watson1978) | 🙏 [@Watson1978](https://github.com/fluent/fluentd/pull/5634#pullrequestreview-5884939807): <i>"Thanks for the clear report and the reproduction."</i> |
| <img src="badges/8f0673e820b2ef29.svg" alt="Rook: official repository of a CNCF graduated project" title="Rook: official repository of a CNCF graduated project"><br>[rook/rook](https://github.com/rook/rook) | [helm: pass monitoring.metricsDisabled to the CephCluster](https://github.com/rook/rook/pull/18753) | 2026-11-13 | [@travisn](https://github.com/travisn) |  |
| <img src="badges/8f0673e820b2ef29.svg" alt="Rook: official repository of a CNCF graduated project" title="Rook: official repository of a CNCF graduated project"><br>[rook/rook](https://github.com/rook/rook) | [helm: render CephBlockPool storage class labels as YAML](https://github.com/rook/rook/pull/18754) | 2026-11-13 | [@travisn](https://github.com/travisn) |  |
| <img src="badges/13186f79da2018f1.svg" alt="Kubernetes: official repository of a CNCF graduated project" title="Kubernetes: official repository of a CNCF graduated project"><br>[kubernetes/cloud-provider-openstack](https://github.com/kubernetes/cloud-provider-openstack) | [[occm] Rename listener when its pool already has the new cluster-name](https://github.com/kubernetes/cloud-provider-openstack/pull/3283) | 2026-11-12 | bot |  |
| <img src="badges/2dff89346c0975e4.svg" alt="Karmada: official repository of a CNCF graduated project" title="Karmada: official repository of a CNCF graduated project"><br>[karmada-io/karmada](https://github.com/karmada-io/karmada) | [fix(resourceinterpreter): skip Ingress TLS entries without secretName in dependencies](https://github.com/karmada-io/karmada/pull/8029) | 2026-11-10 | [@karmada-bot](https://github.com/karmada-bot) | 🙏 [@zhzhuang-zju](https://github.com/karmada-io/karmada/pull/8029#issuecomment-6678810771): <i>"Thanks"</i> |
| <img src="badges/ed3d1dd4865eb0d6.svg" alt="Fluentd: official repository of a CNCF graduated project" title="Fluentd: official repository of a CNCF graduated project"><br>[fluent/fluentd](https://github.com/fluent/fluentd) | [in_tcp: fix inflated output emit_count when a message arrives in several reads](https://github.com/fluent/fluentd/pull/5608) | 2026-11-10 | [@Watson1978](https://github.com/Watson1978) | 🙏 [@Watson1978](https://github.com/fluent/fluentd/pull/5608#pullrequestreview-5835281054): <i>"Thanks!"</i> |
| <img src="badges/fd4069de81811b28.svg" alt="CoreDNS: official repository of a CNCF graduated project" title="CoreDNS: official repository of a CNCF graduated project"><br>[coredns/coredns](https://github.com/coredns/coredns) | [plugin/acl: only add the EDE OPT record when the request has EDNS](https://github.com/coredns/coredns/pull/8749) | 2026-11-07 | [@yongtang](https://github.com/yongtang) |  |
| <img src="badges/ed3d1dd4865eb0d6.svg" alt="Fluentd: official repository of a CNCF graduated project" title="Fluentd: official repository of a CNCF graduated project"><br>[fluent/fluentd](https://github.com/fluent/fluentd) | [parser_syslog, in_syslog: fix handling of a priority on a later line](https://github.com/fluent/fluentd/pull/5598) | 2026-11-06 | [@Watson1978](https://github.com/Watson1978) | 🙏 [@Watson1978](https://github.com/fluent/fluentd/pull/5598#pullrequestreview-5795032353): <i>"Thanks!"</i> |
| <img src="badges/ed3d1dd4865eb0d6.svg" alt="Fluentd: official repository of a CNCF graduated project" title="Fluentd: official repository of a CNCF graduated project"><br>[fluent/fluentd](https://github.com/fluent/fluentd) | [record_accessor: raise ConfigError for a non-integer array index](https://github.com/fluent/fluentd/pull/5596) | 2026-11-06 | [@Watson1978](https://github.com/Watson1978) | 🙏 [@Watson1978](https://github.com/fluent/fluentd/pull/5596#pullrequestreview-5794474836): <i>"Thanks!"</i> |
| <img src="badges/8f0673e820b2ef29.svg" alt="Rook: official repository of a CNCF graduated project" title="Rook: official repository of a CNCF graduated project"><br>[rook/rook](https://github.com/rook/rook) | [osd: don't wipe metadata devices of existing OSDs](https://github.com/rook/rook/pull/18686) | 2026-11-05 | [@arttor](https://github.com/arttor) | 🙏 [@arttor](https://github.com/rook/rook/pull/18686#pullrequestreview-5789316361): <i>"thanks for the fix."</i> |

</details>

<details open><summary><b>Official CNCF Incubating projects</b> · 9 merged in 3 repos</summary>

| Project | Pull request | Merged | Merged by | Kind words |
|---|---|---|---|---|
| <img src="badges/a3d970d64c74f408.svg" alt="Lima: official repository of a CNCF incubating project" title="Lima: official repository of a CNCF incubating project"><br>[lima-vm/lima](https://github.com/lima-vm/lima) | [limactl shell: add --allow-env and --block-env](https://github.com/lima-vm/lima/pull/5776) | 2026-12-07 | [@jandubois](https://github.com/jandubois) | 🙏 [@jandubois](https://github.com/lima-vm/lima/pull/5776#pullrequestreview-5948702622): <i>"Thanks, LGTM Please squash commits and rebase on top of master once #5822 has been…"</i> |
| <img src="badges/a3d970d64c74f408.svg" alt="Lima: official repository of a CNCF incubating project" title="Lima: official repository of a CNCF incubating project"><br>[lima-vm/lima](https://github.com/lima-vm/lima) | [guestagent: don't run kubectl when no kubeconfig is found](https://github.com/lima-vm/lima/pull/5746) | 2026-12-07 | [@AkihiroSuda](https://github.com/AkihiroSuda) | 🙏 [@jandubois](https://github.com/lima-vm/lima/pull/5746#pullrequestreview-5909268682): <i>"Thanks, LGTM I think the two checks with if kubeconfig!= '' in this file will now…"</i> |
| <img src="badges/a3d970d64c74f408.svg" alt="Lima: official repository of a CNCF incubating project" title="Lima: official repository of a CNCF incubating project"><br>[lima-vm/lima](https://github.com/lima-vm/lima) | [downloader: don't leave a partial file at the local path](https://github.com/lima-vm/lima/pull/5751) | 2026-11-15 | [@jandubois](https://github.com/jandubois) | 🙏 [@jandubois](https://github.com/lima-vm/lima/pull/5751#pullrequestreview-5908833280): <i>"Thanks, LGTM"</i> |
| <img src="badges/a3d970d64c74f408.svg" alt="Lima: official repository of a CNCF incubating project" title="Lima: official repository of a CNCF incubating project"><br>[lima-vm/lima](https://github.com/lima-vm/lima) | [limatmpl: strip native arch aliases from image-derived instance names](https://github.com/lima-vm/lima/pull/5747) | 2026-11-15 | [@jandubois](https://github.com/jandubois) | 🙏 [@jandubois](https://github.com/lima-vm/lima/pull/5747#pullrequestreview-5908820167): <i>"Thanks, LGTM"</i> |
| <img src="badges/5d97640d55949dcd.svg" alt="OpenCost: official repository of a CNCF incubating project" title="OpenCost: official repository of a CNCF incubating project"><br>[opencost/opencost](https://github.com/opencost/opencost) | [fix(metrics): scale container_gpu_allocation on time-sliced and vGPU nodes](https://github.com/opencost/opencost/pull/4173) | 2026-11-13 | [@ameijer](https://github.com/ameijer) | 🙏 [@ameijer](https://github.com/opencost/opencost/pull/4173#pullrequestreview-5894171351): <i>"good catch!"</i> |
| <img src="badges/5d97640d55949dcd.svg" alt="OpenCost: official repository of a CNCF incubating project" title="OpenCost: official repository of a CNCF incubating project"><br>[opencost/opencost](https://github.com/opencost/opencost) | [fix(inferencecost): keep only grouped properties when aggregating](https://github.com/opencost/opencost/pull/4175) | 2026-11-10 | [@ameijer](https://github.com/ameijer) | 🙏 [@ameijer](https://github.com/opencost/opencost/pull/4175#pullrequestreview-5843570063): <i>"thank you cc @simanadler"</i> |
| <img src="badges/8f6922db595b1bff.svg" alt="Contour: official repository of a CNCF incubating project" title="Contour: official repository of a CNCF incubating project"><br>[projectcontour/contour](https://github.com/projectcontour/contour) | [Set alt_stat_name for DNS name clusters](https://github.com/projectcontour/contour/pull/7821) | 2026-11-09 | [@tsaarni](https://github.com/tsaarni) | 🙏 [@tsaarni](https://github.com/projectcontour/contour/pull/7821#pullrequestreview-5803527120): <i>"Thank you for contributing!"</i> |
| <img src="badges/a3d970d64c74f408.svg" alt="Lima: official repository of a CNCF incubating project" title="Lima: official repository of a CNCF incubating project"><br>[lima-vm/lima](https://github.com/lima-vm/lima) | [limactl edit: warn when changing the VM type of an existing instance](https://github.com/lima-vm/lima/pull/5743) | 2026-11-05 | [@AkihiroSuda](https://github.com/AkihiroSuda) |  |
| <img src="badges/a3d970d64c74f408.svg" alt="Lima: official repository of a CNCF incubating project" title="Lima: official repository of a CNCF incubating project"><br>[lima-vm/lima](https://github.com/lima-vm/lima) | [limayaml: don't panic when the latest config fails to load](https://github.com/lima-vm/lima/pull/5738) | 2026-11-05 | [@unsuman](https://github.com/unsuman) | 🙏 [@AkihiroSuda](https://github.com/lima-vm/lima/pull/5738#pullrequestreview-5784793825): <i>"Thanks"</i> |

</details>

<details open><summary><b>Official CNCF Sandbox projects</b> · 8 merged in 3 repos</summary>

| Project | Pull request | Merged | Merged by | Kind words |
|---|---|---|---|---|
| <img src="badges/1544ca4e025b6e25.svg" alt="K8sGPT: official repository of a CNCF sandbox project" title="K8sGPT: official repository of a CNCF sandbox project"><br>[k8sgpt-ai/k8sgpt](https://github.com/k8sgpt-ai/k8sgpt) | [fix: declare the limit parameter on the MCP list-resources tool](https://github.com/k8sgpt-ai/k8sgpt/pull/1923) | 2026-11-19 | [@AlexsJones](https://github.com/AlexsJones) | 🙏 [@AlexsJones](https://github.com/k8sgpt-ai/k8sgpt/pull/1923#pullrequestreview-5810724055): <i>"Nice find, : the handler already binds limit, so this is the missing half rather than…"</i> |
| <img src="badges/1544ca4e025b6e25.svg" alt="K8sGPT: official repository of a CNCF sandbox project" title="K8sGPT: official repository of a CNCF sandbox project"><br>[k8sgpt-ai/k8sgpt](https://github.com/k8sgpt-ai/k8sgpt) | [fix: require a namespace for namespaced kinds in MCP get-resource](https://github.com/k8sgpt-ai/k8sgpt/pull/1924) | 2026-11-17 | [@AlexsJones](https://github.com/AlexsJones) | 🙏 [@AlexsJones](https://github.com/k8sgpt-ai/k8sgpt/pull/1924#pullrequestreview-5810724210): <i>"Good catch, : a 404 that reads like 'the pod doesn't exist' is exactly the kind of…"</i> |
| <img src="badges/acabcf4c9fd668a4.svg" alt="kube-vip: official repository of a CNCF sandbox project" title="kube-vip: official repository of a CNCF sandbox project"><br>[kube-vip/kube-vip](https://github.com/kube-vip/kube-vip) | [fix(kubevip): write log level, on-demand election and egress backend into manifests](https://github.com/kube-vip/kube-vip/pull/1861) | 2026-11-17 | [@Cellebyte](https://github.com/Cellebyte) |  |
| <img src="badges/acabcf4c9fd668a4.svg" alt="kube-vip: official repository of a CNCF sandbox project" title="kube-vip: official repository of a CNCF sandbox project"><br>[kube-vip/kube-vip](https://github.com/kube-vip/kube-vip) | [fix(services): do not treat DHCP placeholder VIPs as shared](https://github.com/kube-vip/kube-vip/pull/1838) | 2026-11-09 | [@Cellebyte](https://github.com/Cellebyte) |  |
| <img src="badges/a68a46f27a4ecda8.svg" alt="Headlamp: official repository of a CNCF sandbox project" title="Headlamp: official repository of a CNCF sandbox project"><br>[kubernetes-sigs/headlamp](https://github.com/kubernetes-sigs/headlamp) | [backend: auth: Accept a single string groups claim in /me](https://github.com/kubernetes-sigs/headlamp/pull/8262) | 2026-11-05 | [@skoeva](https://github.com/skoeva) | 🙏 [@skoeva](https://github.com/kubernetes-sigs/headlamp/pull/8262#pullrequestreview-5785420953): <i>"lgtm, thanks"</i> |
| <img src="badges/a68a46f27a4ecda8.svg" alt="Headlamp: official repository of a CNCF sandbox project" title="Headlamp: official repository of a CNCF sandbox project"><br>[kubernetes-sigs/headlamp](https://github.com/kubernetes-sigs/headlamp) | [frontend: resourceMap: Resolve HTTPRoute parent and backend refs](https://github.com/kubernetes-sigs/headlamp/pull/8254) | 2026-11-04 | [@skoeva](https://github.com/skoeva) |  |
| <img src="badges/a68a46f27a4ecda8.svg" alt="Headlamp: official repository of a CNCF sandbox project" title="Headlamp: official repository of a CNCF sandbox project"><br>[kubernetes-sigs/headlamp](https://github.com/kubernetes-sigs/headlamp) | [frontend: util: Use desired DaemonSet pods as the total](https://github.com/kubernetes-sigs/headlamp/pull/8259) | 2026-11-04 | [@skoeva](https://github.com/skoeva) |  |
| <img src="badges/a68a46f27a4ecda8.svg" alt="Headlamp: official repository of a CNCF sandbox project" title="Headlamp: official repository of a CNCF sandbox project"><br>[kubernetes-sigs/headlamp](https://github.com/kubernetes-sigs/headlamp) | [frontend: resourceMap: Match NetworkPolicy podSelector fully](https://github.com/kubernetes-sigs/headlamp/pull/8245) | 2026-11-04 | [@skoeva](https://github.com/skoeva) |  |

</details>

<details><summary><b>Latest merges elsewhere</b> · 15 most recent of 537 (ecosystem, Terraform providers, Helm charts, tools)</summary>

| Project | Pull request | Merged | Merged by | Kind words |
|---|---|---|---|---|
| [kubecolor/kubecolor](https://github.com/kubecolor/kubecolor) | [feat: resolve kuberc aliases to color the command they run](https://github.com/kubecolor/kubecolor/pull/409) | 2026-12-12 | [@applejag](https://github.com/applejag) |  |
| [gestaogovbr/Ro-dou](https://github.com/gestaogovbr/Ro-dou) | [fix: codifica usuário e senha do PostgreSQL nas conexões do Helm](https://github.com/gestaogovbr/Ro-dou/pull/384) | 2026-12-11 | [@edulauer](https://github.com/edulauer) |  |
| [fluent-plugins-nursery/fluent-plugin-concat](https://github.com/fluent-plugins-nursery/fluent-plugin-concat) | [Remove the partial fields from records flushed by timeout or at shutdown](https://github.com/fluent-plugins-nursery/fluent-plugin-concat/pull/175) | 2026-12-11 | [@Watson1978](https://github.com/Watson1978) | 🙏 [@Watson1978](https://github.com/fluent-plugins-nursery/fluent-plugin-concat/pull/175#pullrequestreview-5884834057): <i>"Thanks for this."</i> |
| [fluent-plugins-nursery/fluent-plugin-out-http](https://github.com/fluent-plugins-nursery/fluent-plugin-out-http) | [Expand endpoint_url placeholders for every chunk](https://github.com/fluent-plugins-nursery/fluent-plugin-out-http/pull/97) | 2026-12-11 | [@Watson1978](https://github.com/Watson1978) | 🙏 [@Watson1978](https://github.com/fluent-plugins-nursery/fluent-plugin-out-http/pull/97#issuecomment-6790119046): <i>"Thanks for the fix."</i> |
| [equinix/cli](https://github.com/equinix/cli) | [fix: keep the API error body in equinix api errors](https://github.com/equinix/cli/pull/92) | 2026-12-10 | [@ctreatma](https://github.com/ctreatma) |  |
| [tsuru/kubernetes-router](https://github.com/tsuru/kubernetes-router) | [fix(ingress): remove certificate without panicking when ingress has multiple TLS entries](https://github.com/tsuru/kubernetes-router/pull/60) | 2026-12-08 | [@wpjunior](https://github.com/wpjunior) |  |
| [goauthentik/terraform-provider-authentik](https://github.com/goauthentik/terraform-provider-authentik) | [authentik_certificate_key_pair: fix perpetual key_data diff for certificates without a key](https://github.com/goauthentik/terraform-provider-authentik/pull/1008) | 2026-12-07 | [@BeryJu](https://github.com/BeryJu) |  |
| <img src="badges/54d60e1bd200caf0.svg" alt="Kubernetes SIG subproject: not the main Kubernetes repository" title="Kubernetes SIG subproject: not the main Kubernetes repository"><br>[kubernetes-sigs/kubebuilder](https://github.com/kubernetes-sigs/kubebuilder) | [🐛 (API): bind the fallback flags of external plugins so the user args can be parsed](https://github.com/kubernetes-sigs/kubebuilder/pull/6169) | 2026-12-07 | bot | 🙏 [@camilamacedo86](https://github.com/kubernetes-sigs/kubebuilder/pull/6169#issuecomment-6859785651): <i>"Thank you so much!!!"</i> |
| [dbt-labs/terraform-provider-dbtcloud](https://github.com/dbt-labs/terraform-provider-dbtcloud) | [fix: remove databricks and spark credentials from state on 404](https://github.com/dbt-labs/terraform-provider-dbtcloud/pull/797) | 2026-12-07 | [@majalegac](https://github.com/majalegac) |  |
| <img src="badges/9de60dc7c3e0f898.svg" alt="Prometheus ecosystem: not the main Prometheus repository" title="Prometheus ecosystem: not the main Prometheus repository"><br>[prometheus-community/helm-charts](https://github.com/prometheus-community/helm-charts) | [[prometheus-yet-another-cloudwatch-exporter] Add dnsPolicy and dnsConfig](https://github.com/prometheus-community/helm-charts/pull/7545) | 2026-12-07 | [@andriikushch](https://github.com/andriikushch) | 🙏 [@andriikushch](https://github.com/prometheus-community/helm-charts/pull/7545#issuecomment-7099186162): <i>"Hi and @somaz94 👋 Thanks for the clean PR!"</i> |
| [Flux159/mcp-server-kubernetes](https://github.com/Flux159/mcp-server-kubernetes) | [fix: find the jobs of a cronjob in kubectl_logs](https://github.com/Flux159/mcp-server-kubernetes/pull/400) | 2026-12-07 | [@rr-paras-patel](https://github.com/rr-paras-patel) | 🙏 [@rr-paras-patel](https://github.com/Flux159/mcp-server-kubernetes/pull/400#issuecomment-6889050365): <i>"Thanks for the fix, the owner-reference lookup is the right approach."</i> |
| [stakater/Reloader](https://github.com/stakater/Reloader) | [fix(handler): keep reloading other workloads when one update fails](https://github.com/stakater/Reloader/pull/1282) | 2026-12-06 | [@msafwankarim](https://github.com/msafwankarim) |  |
| <img src="badges/818560963278dc1e.svg" alt="Fluentd ecosystem: not the main Fluentd repository" title="Fluentd ecosystem: not the main Fluentd repository"><br>[fluent/fluent-plugin-kafka](https://github.com/fluent/fluent-plugin-kafka) | [out_kafka: Fix the record that hit BufferOverflow being dropped](https://github.com/fluent/fluent-plugin-kafka/pull/639) | 2026-12-05 | [@Watson1978](https://github.com/Watson1978) | 🙏 [@Watson1978](https://github.com/fluent/fluent-plugin-kafka/pull/639#pullrequestreview-6010668423): <i>"Thanks for the fix."</i> |
| <img src="badges/818560963278dc1e.svg" alt="Fluentd ecosystem: not the main Fluentd repository" title="Fluentd ecosystem: not the main Fluentd repository"><br>[fluent/fluentd-kubernetes-daemonset](https://github.com/fluent/fluentd-kubernetes-daemonset) | [Fix startupscript pos_file ignoring FLUENT_POS_EXTRA_DIR](https://github.com/fluent/fluentd-kubernetes-daemonset/pull/1706) | 2026-12-05 | [@Watson1978](https://github.com/Watson1978) | 🙏 [@Watson1978](https://github.com/fluent/fluentd-kubernetes-daemonset/pull/1706#pullrequestreview-6109962802): <i>"Thanks for reverting the generated files."</i> |
| <img src="badges/818560963278dc1e.svg" alt="Fluentd ecosystem: not the main Fluentd repository" title="Fluentd ecosystem: not the main Fluentd repository"><br>[fluent/fluentd-kubernetes-daemonset](https://github.com/fluent/fluentd-kubernetes-daemonset) | [Fix opensearch https failing with ENOENT when client cert env vars are unset](https://github.com/fluent/fluentd-kubernetes-daemonset/pull/1702) | 2026-12-05 | [@Watson1978](https://github.com/Watson1978) | 🙏 [@Watson1978](https://github.com/fluent/fluentd-kubernetes-daemonset/pull/1702#pullrequestreview-6109882303): <i>"Thanks for reverting the generated files."</i> |

[All 537 of them, with filters](https://lbarrosby.github.io/lbarrosby/)

</details>

**In review** · 314 open pull requests · [browse and filter](https://lbarrosby.github.io/lbarrosby/)

- Official CNCF Graduated: 34 in 16 repos
- Official CNCF Incubating: 6 in 5 repos
- Official CNCF Sandbox: 13 in 5 repos
- CNCF ecosystem: 104 in 56 repos
- Other: 157 in 107 repos

<!--END_SECTION:activity-->

**Projects**

- [helm-charts](https://github.com/lbarrosby/helm-charts): production-ready Helm charts with secure defaults, Gateway API, HPA/KEDA and schema-validated values, tested and released from CI
- [terraform-aws-platform](https://github.com/lbarrosby/terraform-aws-platform): opinionated Terraform modules for EKS platforms (VPC, EKS with access entries and Pod Identity, Karpenter), tested with mock providers and laid out for Terragrunt

<br>

<a href="https://www.linkedin.com/in/lucas-rbarros"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
<a href="mailto:lucasbarros.kam@gmail.com"><img src="https://img.shields.io/badge/Email-1F2937?style=flat-square&logo=gmail&logoColor=white" alt="Email"></a>
<img src="https://komarev.com/ghpvc/?username=lbarrosby&style=flat-square&color=1F2937&label=profile+views" alt="Profile views">

<br>

**Certifications**

<p>
<img src="https://img.shields.io/badge/CKA-Certified%20Kubernetes%20Administrator%20·%202024-326CE5?style=flat-square&logo=kubernetes&logoColor=white" alt="CKA">
<img src="https://img.shields.io/badge/HashiCorp-Terraform%20Associate%20·%202022-7B42BC?style=flat-square&logo=terraform&logoColor=white" alt="Terraform Associate">
<img src="https://img.shields.io/badge/AWS-Solutions%20Architect%20Associate%20·%202022-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white" alt="AWS Solutions Architect Associate">
<img src="https://img.shields.io/badge/Tigera-Calico%20Operator%20eBPF%20·%202024-FB8C00?style=flat-square" alt="Calico Operator eBPF">
<img src="https://img.shields.io/badge/VMware-Double%20VCP%20(DCV%20%2B%20CMA)%20·%202022-607078?style=flat-square&logo=vmware&logoColor=white" alt="VMware Double VCP">
<img src="https://img.shields.io/badge/AWS-Cloud%20Practitioner%20·%202022-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white" alt="AWS Cloud Practitioner">
<img src="https://img.shields.io/badge/Microsoft-Azure%20Fundamentals%20·%202022-0078D4?style=flat-square&logo=microsoftazure&logoColor=white" alt="Azure Fundamentals">
</p>

**Platform** &nbsp;
<img src="https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white" alt="Kubernetes">
<img src="https://img.shields.io/badge/Amazon%20EKS-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white" alt="EKS">
<img src="https://img.shields.io/badge/Rancher-0075A8?style=flat-square&logo=rancher&logoColor=white" alt="Rancher">
<img src="https://img.shields.io/badge/Envoy-AC6199?style=flat-square&logo=envoyproxy&logoColor=white" alt="Envoy">
<img src="https://img.shields.io/badge/Istio-466BB0?style=flat-square&logo=istio&logoColor=white" alt="Istio">
<img src="https://img.shields.io/badge/Cilium-F8C517?style=flat-square&logo=cilium&logoColor=black" alt="Cilium">

**Delivery** &nbsp;
<img src="https://img.shields.io/badge/Terraform-7B42BC?style=flat-square&logo=terraform&logoColor=white" alt="Terraform">
<img src="https://img.shields.io/badge/Atlantis-0A4D8C?style=flat-square" alt="Atlantis">
<img src="https://img.shields.io/badge/Argo%20CD-EF7B4D?style=flat-square&logo=argo&logoColor=white" alt="Argo CD">
<img src="https://img.shields.io/badge/Helm-0F1689?style=flat-square&logo=helm&logoColor=white" alt="Helm">
<img src="https://img.shields.io/badge/Jenkins-D24939?style=flat-square&logo=jenkins&logoColor=white" alt="Jenkins">
<img src="https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white" alt="GitHub Actions">
<img src="https://img.shields.io/badge/Ansible-EE0000?style=flat-square&logo=ansible&logoColor=white" alt="Ansible">

**Observability** &nbsp;
<img src="https://img.shields.io/badge/Prometheus-E6522C?style=flat-square&logo=prometheus&logoColor=white" alt="Prometheus">
<img src="https://img.shields.io/badge/Grafana-F46800?style=flat-square&logo=grafana&logoColor=white" alt="Grafana">
<img src="https://img.shields.io/badge/Datadog-632CA6?style=flat-square&logo=datadog&logoColor=white" alt="Datadog">

**Cloud & code** &nbsp;
<img src="https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white" alt="AWS">
<img src="https://img.shields.io/badge/Azure-0078D4?style=flat-square&logo=microsoftazure&logoColor=white" alt="Azure">
<img src="https://img.shields.io/badge/GCP-4285F4?style=flat-square&logo=googlecloud&logoColor=white" alt="GCP">
<img src="https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white" alt="Go">
<img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python">
<img src="https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black" alt="Linux">

<br>

<p>
  <img height="170" src="https://raw.githubusercontent.com/lbarrosby/lbarrosby/output/profile-summary-card-output/github_dark/0-profile-details.svg" alt="Profile details">
</p>
<p>
  <img height="170" src="https://raw.githubusercontent.com/lbarrosby/lbarrosby/output/profile-summary-card-output/github_dark/3-stats.svg" alt="Stats">
  <img height="170" src="https://raw.githubusercontent.com/lbarrosby/lbarrosby/output/profile-summary-card-output/github_dark/2-most-commit-language.svg" alt="Languages">
  <img height="170" src="https://streak-stats.demolab.com/?user=lbarrosby&theme=github-dark-blue&hide_border=true" alt="Streak">
</p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/lbarrosby/lbarrosby/output/github-contribution-grid-snake-dark.svg">
  <img alt="Contributions" src="https://raw.githubusercontent.com/lbarrosby/lbarrosby/output/github-contribution-grid-snake.svg">
</picture>
