# Hi, I'm Olalekan Alonge 👋

**Cloud Infrastructure & Administration | Azure · AWS · Microsoft 365**

I am a technology professional with 10+ years of experience in risk management and compliance, and specialized in Cloud Computing, Cloud Infrastructure, Infrastructure as Code (IaC), automation, and DevOps.



I hold a Bachelor’s degree in Actuarial Science, which developed my analytical, quantitative, problem-solving, and risk assessment skills. My professional background has strengthened my ability to evaluate processes, identify risks, improve controls, and develop practical solutions in complex business environments.

My professional background has built strong capabilities in enterprise technology, process improvement, and technical problem-solving, with a focus on reliability, accuracy, and efficient operations. This experience provides a strong foundation for my transition into cloud infrastructure, automation, and modern IT environments

I further developed my technical expertise through postgraduate studies in Cloud Computing Technologies at George Brown Polytechnic, gaining hands-on experience with AWS, Microsoft Azure, Linux, networking, virtualization, system administration, DevOps, containers, and cloud infrastructure.
A key area of my focus is Infrastructure as Code, particularly Terraform. I am developing practical skills in defining, provisioning, automating, and managing infrastructure through code, with an emphasis on consistency, scalability, repeatability, version control, and efficient cloud operations.

My technical toolkit includes Terraform, Docker, Kubernetes, Jenkins, GitHub Actions, Python, SQL, Go, Prometheus, and Grafana, along with experience in CI/CD, infrastructure monitoring, networking, APIs, virtualization, and automation.
I am focused on opportunities in Cloud Engineering, Cloud Infrastructure, Infrastructure as Code, Cloud Operations, Cloud Administration, Cloud Support, DevOps, Systems Administration, and IT Support.
My long-term goal is to build a career in Cloud Engineering and Cloud Solution Architect, combining my technical capabilities with my extensive background in risk, compliance, analysis, and enterprise operations.

Open to connecting with recruiters, hiring managers, technology professionals, and organizations seeking professionals who can bridge business experience with practical cloud and infrastructure skills.
[Portfolio](https://olalekan.cloud) · [LinkedIn](https://www.linkedin.com/in/olalekanalonge/)

---

## 🎓 Education

### George Brown Polytechnic · Toronto, Canada

**Postgraduate Diploma in Cloud Computing Technologies**  
2026–2027 · In progress · GPA 3.90/4.00

Coursework includes Microsoft 365 enterprise administration, Azure administration and security, AWS infrastructure, Linux, Windows Server, networking, and endpoint management. Hands-on projects use Hyper-V, PowerShell, Terraform, Docker, Kubernetes, GitHub Actions, and Azure DevOps.

### University of Lagos · Lagos, Nigeria

**Bachelor of Science in Actuarial Science**  
2001–2005

## 🏆 Certifications and Training

### Earned credentials

- **Microsoft Certified: Azure Administrator Associate (AZ-104)** · Microsoft
- **Microsoft Certified: Azure Fundamentals (AZ-900)** · Microsoft
- **CompTIA A+ ce** · CompTIA · [Verify on Credly](https://www.credly.com/badges/3b6e8e65-339d-44bd-b65b-9cbee8b8c657)
- **AWS Academy Graduate – Cloud Architecting** · Certificate of completion · [Verify on Credly](https://www.credly.com/go/lQ0swcCv)

### In progress

- **Microsoft Certified: Azure Solutions Architect Expert (AZ-305)** · Microsoft
- **AWS Certified Solutions Architect – Associate (SAA-C03)** · Amazon Web Services
- **Microsoft 365 Certified: Microsoft 365 and AI Services Administrator Associate** · Microsoft

### AWS training completion certificates

**AWS Certified Cloud Practitioner (CLF-C02) exam review** · AWS Training & Certification

- [Domain 1 Review](https://github.com/Olalekan-Alonge/olalekanalonge-portfolio/blob/main/aws-review-domain-1.png)
- [Domain 2 Review](https://github.com/Olalekan-Alonge/olalekanalonge-portfolio/blob/main/aws-review-domain-2.png)
- [Domain 3 Review](https://github.com/Olalekan-Alonge/olalekanalonge-portfolio/blob/main/aws-review-domain-3.png)
- [Domain 4 Review](https://github.com/Olalekan-Alonge/olalekanalonge-portfolio/blob/main/aws-review-domain-4.png)

## ☁️ Featured Projects

### 1. [Larkspur Parcel Services — Azure VM Data Protection](https://github.com/Olalekan-Alonge/larkspur-parcel-services-azure-vm-data-protection)

An Azure Backup pilot for a Windows Server VM. I deployed the VM and a Recovery Services vault and documented the daily backup policy. VM enrollment, a successful backup, and a restore test remain unverified.

### 2. [Atelier Nord — Retail E-Commerce Infrastructure on AWS](https://github.com/Olalekan-Alonge/atelier-nord-retail-e-commerce-infrastructure-on-aws)

A guided infrastructure project for an e-commerce storefront. I used Terraform to provision a multi-AZ AWS deployment with EC2, an Application Load Balancer, and EC2 Auto Scaling. I documented scale-out, AWS WAF blocking, restoration from an S3 release, and CloudWatch alerting and recovery. The repository contains the architecture and test evidence.

### [TechSolutions — Microsoft 365 Enterprise Administration](https://github.com/Olalekan-Alonge/m365-enterprise-administration)

A hands-on tenant administration lab covering Microsoft 365 tenant branding, user and license automation with PowerShell and Microsoft Graph, Microsoft 365 Apps deployment, and Exchange Online shared mailboxes.

### [Windows Server Failover Clustering](https://github.com/Olalekan-Alonge/windows-server-failover-clustering)

A Windows Server 2019 high-availability lab on Hyper-V. It documents Active Directory setup, node provisioning, cluster validation, and cluster creation with both the GUI and PowerShell.

## 🛠️ Technical Skills

### Amazon Web Services (AWS)

| Tool or service | How I used it |
| --- | --- |
| **Amazon VPC** | Designed a network across two Availability Zones. Used public subnets for the load balancer and NAT, private subnets for application instances, route tables for traffic paths, and security groups to control access. |
| **Amazon EC2** | Hosted the storefront on private instances and checked instance health, CPU utilization, network activity, and CPU credit metrics during testing. |
| **Elastic Load Balancing (Application Load Balancer)** | Configured listeners, a target group, and health checks to route HTTPS traffic to healthy instances. Tested how the load balancer behaved when no targets could serve requests. |
| **Amazon EC2 Auto Scaling** | Configured CPU-based target tracking and verified that the group added a third instance under load. |
| **AWS Certificate Manager (ACM)** | Validated the TLS certificate through DNS and attached it to the load balancer's HTTPS listener. |
| **AWS WAF** | Associated a web ACL with the load balancer, configured managed rules, and compared rule metrics with controlled allowed and blocked requests. |
| **Amazon S3** | Stored the approved storefront release, restored it to one instance, and verified the restored file and served response with checksums. |
| **AWS Identity and Access Management (IAM)** | Used IAM roles and EC2 instance profiles for administration and service access. |
| **AWS Systems Manager** | Administered private EC2 instances and supported the storefront restoration workflow. |
| **Amazon CloudWatch** | Reviewed EC2 and load balancer metrics and tested an alarm using actual load balancer HTTP 503 responses. Verified that the alarm recovered after service was restored. |
| **Amazon SNS** | Verified email delivery when the load balancer alarm triggered and when it returned to OK. |
| **Terraform** | Provisioned infrastructure as code, reviewed plans for drift, and verified the project resources were removed during teardown. |

### Microsoft Azure

| Tool or service | How I used it |
| --- | --- |
| **Azure Resource Manager (ARM)** | Documented a repeatable VM and network deployment with an ARM template and parameters. Used a resource group to organize the pilot resources. |
| **Azure Virtual Machines** | Deployed a Windows Server 2022 VM to model a dispatch application workload for an Azure Backup pilot. |
| **Azure Virtual Network (VNet)** | Documented how the virtual network, subnet, network interface, and public IP connect the pilot VM. |
| **Azure Network Security Groups (NSGs)** | Documented subnet-level filtering and the lab's inbound RDP configuration. |
| **Azure Managed Disks** | Configured a Premium LRS managed OS disk in the VM deployment template. |
| **Azure Backup** | Selected a daily Standard policy and documented Instant Restore snapshot retention, vault recovery-point retention, and the proposed recovery drill. |
| **Recovery Services vault** | Deployed the vault and documented geo-redundant storage and soft delete. VM enrollment, a successful backup, and a restore drill remain to be validated. |

### Other technical skills

- **Microsoft 365** · Tenant administration, Exchange Online, licensing, Microsoft Graph
- **Systems and networking** · Windows Server, Active Directory, Hyper-V, Failover Clustering, Linux
- **Infrastructure as code and automation** · Terraform, PowerShell, Git, GitHub Actions
