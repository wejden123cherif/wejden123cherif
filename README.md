# Wejden Cherif

### Cybersecurity Engineering Student · Cloud Security · DevSecOps · AI-assisted SOC

I’m a cybersecurity engineering student at **TEK-UP University, Tunisia**, with hands-on internship experience in cloud infrastructure, DevSecOps, and AI-assisted security investigation. An **Erasmus+ semester at Hochschule Schmalkalden, Germany** strengthened my international academic experience and interest in secure, resilient systems.

I’m focused on **Cloud Security, DevSecOps, AI-assisted SOC, and Security Engineering**. Open to internship and early-career opportunities in these areas.

[![GitHub](https://img.shields.io/badge/GitHub-wejden123cherif-181717?logo=github&logoColor=white)](https://github.com/wejden123cherif)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-wejden--cherif-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/wejden-cherif)
[![Email](https://img.shields.io/badge/Email-Contact-D14836?logo=gmail&logoColor=white)](mailto:cherifwejden7@gmail.com)

## Focus areas & technologies

**Cloud security & platforms**

![AWS](https://img.shields.io/badge/AWS-Cloud-232F3E?logo=amazonwebservices&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?logo=kubernetes&logoColor=white)
![OpenStack](https://img.shields.io/badge/OpenStack-ED1944?logo=openstack&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)

**DevSecOps & infrastructure automation**

![Pulumi](https://img.shields.io/badge/Pulumi-8A3391?logo=pulumi&logoColor=white)
![Ansible](https://img.shields.io/badge/Ansible-EE0000?logo=ansible&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-844FBA?logo=terraform&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?logo=githubactions&logoColor=white)
![GitLab CI](https://img.shields.io/badge/GitLab_CI-FC6D26?logo=gitlab&logoColor=white)
![Trivy](https://img.shields.io/badge/Trivy-1904DA?logo=aquasecurity&logoColor=white)
![SonarQube](https://img.shields.io/badge/SonarQube-4E9BCD?logo=sonarqube&logoColor=white)

**Security engineering & SOC**

![Wazuh](https://img.shields.io/badge/Wazuh-005571)
![Suricata](https://img.shields.io/badge/Suricata-EF3B2D)
![Splunk](https://img.shields.io/badge/Splunk-SIEM-000000?logo=splunk&logoColor=white)
![Zeek](https://img.shields.io/badge/Zeek-Network_Monitoring-167D9A)
![Grafana](https://img.shields.io/badge/Grafana-Observability-F46800?logo=grafana&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?logo=prometheus&logoColor=white)
![Falco](https://img.shields.io/badge/Falco-00AEC7?logo=falco&logoColor=white)
![MITRE ATT&CK](https://img.shields.io/badge/MITRE_ATT%26CK-ED1C24)
![Prowler](https://img.shields.io/badge/Prowler-Cloud_Audit-111827)
![ScoutSuite](https://img.shields.io/badge/ScoutSuite-Cloud_Audit-374151)

**AI-assisted investigation & backend**

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-AI_Workflows-1F2937)
![ChromaDB](https://img.shields.io/badge/ChromaDB-RAG-5B21B6)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)

## Flagship projects

### Hybrid SOC — network and endpoint detection engineering

Designed and deployed a segmented four-VM security laboratory combining Suricata, Zeek, Wazuh and Splunk. Implemented custom network detections, centralized JSON ingestion, scheduled SPL alerts and real-time endpoint file integrity monitoring. Documented cross-source correlation and Grafana dashboard design, with reproducible configurations and operational screenshots. A recorded ingestion check captured 10,885 network telemetry events across two indexes.

`Suricata` `Zeek` `Wazuh` `Splunk` `SPL` `Linux` `VMware`

[View repository](https://github.com/wejden123cherif/Hybrid-SOC) · [Architecture](https://github.com/wejden123cherif/Hybrid-SOC/blob/main/docs/architecture.md) · [Implementation evidence](https://github.com/wejden123cherif/Hybrid-SOC/tree/main/evidence)

### PyHunter — threat hunting and digital investigation

Developed a local-first Python investigation toolkit for PCAP, Linux authentication logs and Windows EVTX. Combines configurable YAML detection rules, IOC matching, MITRE ATT&CK enrichment, evidence-linked timelines and case reporting through a Flask dashboard and CLI.

`Python` `Scapy` `Flask` `EVTX` `YAML` `MITRE ATT&CK`

[View repository](https://github.com/wejden123cherif/PyHunter)

### VulnBank — DevSecOps pipeline and Kubernetes hardening

Built an educational GitLab CI/CD workflow integrating SAST, secret detection, vulnerability scanning, security regression tests and OWASP ZAP. Deployed a containerized Flask/PostgreSQL workload in a local Minikube lab with security contexts, NetworkPolicies, restricted RBAC and Prometheus/Grafana monitoring.

`GitLab CI/CD` `Semgrep` `Gitleaks` `Trivy` `SonarQube` `Kubernetes` `Helm` `OWASP ZAP`

[View repository](https://github.com/wejden123cherif/vulnbank-devsecops)

### MedFlow AI — AI-assisted SOC investigation

Built an AI-assisted SOC investigation prototype that combines Wazuh and Suricata telemetry with ATT&CK-grounded RAG and human-reviewed response planning. Its 39-query evaluation measures retrieval quality, not analyst triage time or operational accuracy. The previously reported 96.7% faster-triage figure is not substantiated by repository evidence, and live containment is not verified.

`Python` `LangGraph` `ChromaDB` `FastAPI` `Wazuh` `Suricata`

[View repository](https://github.com/wejden123cherif/medflow-ai-cybersecurity-ecosystem)

### FelCloud — highly available OpenStack platform

Worked on an OpenStack infrastructure project using Pulumi and Ansible during my FelCloud internship. The linked repository is public and contains Pulumi networking, security-group, application/database VM, storage, and bastion configuration. Its current public branch does not include Ansible playbooks or a load-balancer implementation, so the repository does not demonstrate end-to-end high availability or substantiate the previously reported 20-minute provisioning time.

`OpenStack` `Pulumi` `Ansible` `HAProxy`

[Project repository](https://github.com/wejden123cherif/hackership-iac)

### AWS e-commerce microservices

Built a Flask microservices application with a custom API gateway and deployed it in an AWS Academy lab. The lab included Cognito authentication, AWS WAF, CloudTrail/CloudWatch detections, and a Step Functions/Systems Manager response path tested against an approved disposable instance. Co-authored a Prowler/ScoutSuite assessment with 467 Prowler check-resource results and 10 findings; these are lab audit results, not a certification or production assurance.

`AWS` `Python` `Flask` `PostgreSQL` `Cognito` `Prowler` `ScoutSuite`

[View repository](https://github.com/wejden123cherif/ecommerce-aws-deployment)

### Smartovate — DevOps internship

Collaborated on a certification platform with a Dockerized Next.js/Flask stack and AWS EKS deployment workflow. My recorded commits focus on homepage data/assets and shared frontend components; the backend and deployment pipeline were broader team work. The CV-reported release time of about five minutes is not independently measured in the repository and is not a production SLA.

`AWS EKS` `Docker` `GitHub Actions` `PostgreSQL` `CloudWatch`

[View repository](https://github.com/wejden123cherif/Summerinternship)

## Additional security and cloud-native projects

- **KubeSentinel — Kubernetes incident investigation:** K3s observability lab, Prometheus/Grafana monitoring, read-only FastAPI integration with least-privilege RBAC, and rule-based incident reporting. [Repository](https://github.com/wejden123cherif/KubeSentinel)
- **AmbuLink — cloud-native technical assessment:** FastAPI/PostgreSQL proof of concept with hardened containers, Docker Compose, integration tests, CI configuration and Kubernetes deployment references. [Repository](https://github.com/wejden123cherif/ambulink-ing06-cloud-native)
- **Orchestryx — cyber range platform:** repository featuring an AWS CDK platform architecture, Cognito authentication, FastAPI control plane and asynchronous Celery/SQS lifecycle workflows. [Repository](https://github.com/wejden123cherif/orchestryx-main)

- **OWASP Juice Shop assessment:** Isolated Docker lab assessment using Burp Suite and FoxyProxy. The academic report documented 12 findings (5 critical, 7 high), with CVSS ratings, evidence, proof of concepts, and remediation guidance. [Project post](https://www.linkedin.com/posts/wejden-cherif_owasp-juice-shop-report-activity-7442318146016911360-_yim)
- **Network intrusion detection system:** Python/Scapy project exploring ARP spoofing, ARP flooding, and TCP SYN flood detection with a Flask dashboard. [View repository](https://github.com/wejden123cherif/IDS_Project)

## Internship experience

- **Cybersecurity Intern — MedFlow** · Jul–Aug 2026: AI-assisted SOC investigation, RAG, MITRE ATT&CK enrichment, and human-reviewed response.
- **Cloud / DevOps Intern — FelCloud** · Jun 2026: OpenStack high availability and Pulumi/Ansible automation.
- **DevOps Intern — Smartovate** · Jun–Aug 2025: AWS EKS deployments, CI/CD, PostgreSQL, monitoring, and centralized logging.

## Education

- **Engineering Degree in Cybersecurity**, TEK-UP University · expected Jun 2027
- **Erasmus+ exchange semester**, Hochschule Schmalkalden, Germany · Apr–Aug 2026

## Certifications

- AWS Certified Solutions Architect – Associate (SAA-C03) · Sep 2026
- Red Hat Certified Engineer (RHCE) · Dec 2025
- Red Hat Certified System Administrator (RHCSA) · Feb 2025
- Certified Associate in Python Programming (PCAP) · Jun 2025
- eJPTv2 · Oct 2025 · 91% score

## Community & extracurriculars

- **Securinets TEK-UP:** member; CTF participation and event organization.
- **Fortum Junior Entreprise hackathon:** contributed to an AI-assisted, blockchain-backed resource-management platform concept for Tunisian SMEs; received a certificate of participation.
- **HANNOVER MESSE 2026:** attended during my Erasmus+ exchange, exploring industrial applications of AI, automation, cloud, and cybersecurity.
- **Student communities:** Google Developer Groups on Campus (FST), IEEE TEK-UP Student Branch, and Engineers Spark FST.

---

*Based in Tunisia · Arabic (native), French and English (fluent), German (basic)*
