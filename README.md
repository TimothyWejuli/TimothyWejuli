# Hi, I'm Timothy Wejuli

**Cloud Engineering | Infrastructure as Code | System Administration**

I deploy, secure, and troubleshoot Azure infrastructure with Terraform, and I administer Windows Server, Active Directory, and Linux environments. Each project below starts with a real business problem, is built hands-on from zero, and documents what broke and how I fixed it. My work covers access control (RBAC), patch management, security monitoring with a SIEM, ServiceNow ITSM workflows, and PowerShell automation.

## Recent Cloud Projects

My most recent hands-on cloud labs, newest first.

### HIPAA-Aligned Hub and Spoke Network

[View the project repository](https://github.com/TimothyWejuli/azure-hipaa-hub-spoke-network) · [Watch the video walkthrough](https://www.loom.com/share/91026117218f47b28dc4e8413374fb1a)

**Business problem:** On a flat network, one infected machine can become a path toward patient records, and without logs nobody can say what was attempted. This lab uses Terraform to put clinical and analytics systems on separate Azure networks, send traffic between them and out to the internet through one firewall, and log what was refused. It is HIPAA-aligned, not a certified or fully compliant environment.

| Focus | Tools and technologies |
| --- | --- |
| Build the network from code, with a switch for the hourly services | Terraform, AzureRM 4.x, virtual networks, network security groups |
| Block clinical systems from reaching analytics (tested and logged) | Azure Firewall Standard, route tables |
| Limit outbound traffic to approved sites (tested and logged) | Azure Firewall application rules, HTTPS only |
| Sign in to servers that have no public IP | Azure Bastion, VNet peering |
| Refuse outside access to the secrets vault (tested and logged) | Azure Key Vault network rules, RBAC |
| Keep firewall and vault logs for 90 days, with flow logs turned on | Log Analytics, KQL, VNet flow logs |
| Troubleshoot deployment errors | VM capacity and quota limits, failed flow log, firewall platform error |

### DFS File Migration and Replication

[View the project repository](https://github.com/TimothyWejuli/dfs-file-migration-replication-lab) · [Watch the video walkthrough](https://www.loom.com/share/825d5dea095d47428c991d88c22073df)

**Business problem:** Many organizations map users' drives straight to a file server name, so replacing that server means touching every desktop, scheduling downtime, and risking lost access to files people need. This lab uses Terraform to build the environment on Azure, then moves a Finance file share to a new server behind a DFS namespace, so the user keeps the same F: drive through the cutover.

**Status:** The migration and cutover work end to end. Rolling back to the original server hasn't been tested yet.

| Focus | Tools and technologies |
| --- | --- |
| Deploy a domain controller, two file servers, and a Windows 11 client | Terraform, AzureRM, network security group, nightly auto-shutdown |
| Limit the Finance share to one security group and back up its permissions | Active Directory, SMB, NTFS permissions, `icacls` |
| Give users a path that isn't tied to one server | DFS Namespaces, `\\lab.local\Files\Finance` |
| Copy 501 files (200 MB) to the new server with 0 failures | `robocopy` with file security preserved |
| Keep both servers in sync (tested with a new file) | DFS Replication, `RG-Finance` replication group |
| Switch users to the new server without changing their drive | DFS folder targets, 300-second referral cache |
| Confirm replication is healthy after cutover | DFS Replication health report, 0 errors and 0 warnings |
| Troubleshoot name resolution, remoting, and deployment errors | DNS records, Kerberos, WinRM, Azure quota and capacity limits |

### AI Inventory Tracker with Azure Functions

[View the project repository](https://github.com/TimothyWejuli/inventory-tracker) · [Watch the video walkthrough](https://www.loom.com/share/c0df3e09f24e49dcbf747e2fd1a233bf)

**Business problem:** Small retailers often track stock in a spreadsheet that someone updates after the fact. Counts drift, nobody notices a product running low until the shelf is empty, and reordering is a guess. This lab uses Terraform to build an inventory system on Azure. A Logic App, set to run every morning, reads stock, asks an Azure OpenAI model which products to reorder, and emails the recommendation.

**Status:** The restock email works end to end. The function that updates stock after each sale is written but not deployed yet, so a sale hasn't been tested end to end.

| Focus | Tools and technologies |
| --- | --- |
| Deploy the whole environment with one apply | Terraform, AzureRM 4.x, variables, sensitive values, outputs |
| Provide a queue for sale messages (created, not yet tested with a sale) | Azure Service Bus queue `sale-events`, max 3 deliveries |
| Update stock and flag low stock from each sale (code written, not yet deployed) | Python Azure Function (Service Bus trigger), pyodbc |
| Keep inventory in a real database | Azure SQL Database, TLS 1.2, firewall rules |
| Keep passwords and keys out of code | Azure Key Vault (RBAC), managed identities, Key Vault Secrets User |
| Email an AI restock recommendation every morning | Logic Apps recurrence, SQL connector, HTTP action, Azure OpenAI `gpt-5-mini`, Office 365 Outlook |
| Troubleshoot deployment and workflow errors | Region and quota limits, retired models, `terraform import`, 401/404 HTTP errors, GPT-5 `max_completion_tokens` |

### Azure Backup System

[View the project repository](https://github.com/TimothyWejuli/azure-backup-system) · [Watch the video walkthrough](https://www.loom.com/share/a2d66aea173c41c593a9f5e4b8e7437f)

**Business problem:** Many small businesses still back up by hand by copying files to an external drive when someone remembers to. That fails quietly: the drive sits in the same office as the original data, nobody notices missed backups, and an overwritten file is gone for good. This lab uses Terraform to replace that process with geo-redundant Azure storage that keeps version history, tiers aging data to cheaper storage, emails a daily confirmation and alerts the owner if backups stop.

| Focus | Tools and technologies |
| --- | --- |
| Deploy the backup system with one apply | Terraform, `azurerm` provider, variables, tfvars, sensitive outputs |
| Keep a copy of business files in a second region | Azure Storage, GRS replication, TLS 1.2 minimum, private containers |
| Recover overwritten or deleted files | Blob versioning, 30-day blob and container soft delete |
| Cut storage costs as data ages | Lifecycle policy: Cool at 30 days, Archive at 90, delete at 365 |
| Alert the owner if no backups arrive for 24 hours | Azure Monitor metric alert on PutBlob/PutBlock, action group |
| Email a daily confirmation at 8 AM | Logic Apps recurrence trigger, Azure Blob Storage and Office 365 connectors |
| Log who reads, writes and deletes backup data | Diagnostic settings, Log Analytics |
| Troubleshoot workflow errors and recover a deleted container | Recurrence validation, `Lists_blobsV2` expression fix, `yyyy-MM-dd` format, container undelete |

### Cost Dashboard with Terraform

[View the project repository](https://github.com/TimothyWejuli/cost-dashboard-with-terraform) · [Watch the video walkthrough](https://www.loom.com/share/cdaa2501aae549e1852485cb4497f94e)

**Business problem:** Teams running many Azure resources often don't notice overspending until the invoice arrives. This lab uses Terraform to deploy a monthly budget with alerts at set thresholds, routes those alerts to email and a Logic App, and adds a workbook that shows which resource groups are driving the spend.

| Focus | Tools and technologies |
| --- | --- |
| Deploy the cost controls with one apply | Terraform, `azurerm` provider, 6 resources |
| Set a $200 monthly budget with alerts at 25%, 50% and 100% of actual cost | Cost Management budgets |
| Send alerts to the owner's email and a Logic App | Azure Monitor action group, Common Alert Schema |
| Send a custom alert email with the full alert payload | Logic Apps, HTTP request trigger, Office 365 Outlook, `string(triggerBody())` |
| Show month-to-date cost by resource group | Azure Workbooks, Cost Management Query API, JSON Path |
| Stream subscription activity logs to a workspace | Diagnostic settings, Log Analytics |
| Troubleshoot trigger, email body and workbook query errors | `TriggerRequestMethodNotValid`, workbook parameters, Resource Graph vs Cost Management |

### Lift & Shift Migration: AWS to Azure

[View the project repository](https://github.com/TimothyWejuli/lift-and-shift-migration) · [Watch the video walkthrough](https://www.loom.com/share/06f5448dfb4940d08986754f81430198)

**Business problem:** Moving a production server between clouds by hand is risky. The server can end up undersized, cost more than planned or go down during cutover, and nobody can prove it will work until it is live. This lab builds both clouds with Terraform, then uses Azure Migrate to discover, assess, replicate, test and cut over a running Windows Server from AWS EC2 to Azure.

| Focus | Tools and technologies |
| --- | --- |
| Build the AWS source and Azure target from my PC | Terraform (AWS and AzureRM providers), PowerShell |
| Deploy a Windows Server 2022 source server in AWS | AWS EC2, VPC, security groups, IAM, AWS CLI |
| Discover the running server over WinRM | Azure Migrate discovery appliance, WinRM, Windows Firewall |
| Confirm it is ready for Azure and estimate the monthly cost | Azure Migrate assessment, Ready for lift and shift, $41.78/month |
| Copy the server while it keeps running | Replication appliance, Mobility agent, Recovery Services vault |
| Test the copy, then cut over | Test migration, cleanup, migrate to `rg-migrate-target-timothy` |
| Troubleshoot deployment and replication errors | Azure CLI, Quotas, `Test-NetConnection`, Terraform |

### Implementing Governance and Security Hardening

[View the project repository](https://github.com/TimothyWejuli/implementing-governance-and-security-hardening) · [Watch the video walkthrough](https://www.loom.com/share/f1a71965c3be4a1684d708f59747fd54)

**Business problem:** A new team member with too much access, an oversized VM, or a forgotten resource can each cause a security incident or a surprise bill. This lab puts three controls on one resource group so a new user can look but not change anything, only an approved VM size can be deployed, and the admin gets an email before spending gets out of hand. Each control is mapped to the NIST Cybersecurity Framework.

| Focus | Tools and technologies |
| --- | --- |
| Create a test user with no access by default | Microsoft Entra ID |
| Give the user view-only access to one resource group | Azure RBAC, built-in Reader role |
| Prove the user cannot create resources | Separate browser session, `AuthorizationFailed` |
| Allow only one approved VM size | Azure Policy, "Allowed virtual machine size SKUs", `Standard_B1s` |
| Prove the policy blocks other sizes, even for the Owner | VM Review + create, `RequestDisallowedByPolicy` |
| Alert before spending reaches $50 a month | Cost Management budget, 80% actual and 100% forecasted alerts |
| Remove the resource group and test user after testing | Azure Portal, Microsoft Entra ID |

### Modernize to SQL PaaS

[View the project repository](https://github.com/TimothyWejuli/azure-sql-keyvault-managed-identity-lab) · [Watch the video walkthrough](https://www.loom.com/share/b808c626ccc44ec2b4497085ea4515ab)

**Business problem:** A web server that keeps the database password in a file hands that password to anyone who gets onto the server. This lab moves the database to Azure SQL, stores the password in Key Vault, and gives the web server read-only access to it without any stored credentials.

| Focus | Tools and technologies |
| --- | --- |
| Replace a self-managed database VM with a managed database | Azure SQL Database, logical SQL server |
| Store the database admin password as a secret | Azure Key Vault, Azure RBAC, Key Vault Administrator |
| Give the web server its own identity with read-only secret access | System-assigned managed identity, Key Vault Secrets User |
| Prove the identity can read the secret but not change it | `curl`, Azure Instance Metadata Service, HTTP 200 and 403 |
| Check that the web server can reach the SQL server | Bash `/dev/tcp` test on port 1433 |
| Troubleshoot SSH key and vault name errors | OpenSSH, PowerShell, `ssh -i` |

## Infrastructure as Code and Cloud Labs

Azure environments deployed and managed with Terraform, focused on access control, security, cost governance, and patch management.

### Virtual Machines and RBAC (Azure + Terraform)

[View the project repository](https://github.com/TimothyWejuli/Virtual-Machines-and-RBAC)

| Focus | Tools and technologies |
| --- | --- |
| Deploy a Linux VM with network, subnet, and NIC | Terraform, `azurerm` provider |
| Encrypt the OS disk with a customer-managed key | Azure Key Vault, disk encryption set |
| Create a custom role limited to reading and restarting one VM | Azure RBAC, custom role definitions |
| Scope the role assignment to a single resource | Role assignments, VM scope |
| Require a `CostCenter` tag on resources | Azure Policy |
| Set a monthly cost budget with an 80% alert | Azure Cost Management budgets |
| Troubleshoot SKU capacity, hypervisor generation, and state errors | Azure CLI, `terraform plan` / `apply` / `destroy` |

### NTFS File Server Lab (Azure + Terraform)

[View the project repository](https://github.com/TimothyWejuli/ntfs-lab-terraform)

| Focus | Tools and technologies |
| --- | --- |
| Deploy a domain controller, file server, and Windows 11 client | Terraform, `azurerm` provider |
| Store the admin password and Terraform state securely | Azure Key Vault, Azure Blob Storage remote state |
| Create OUs, security groups, and test users | Active Directory, PowerShell |
| Create SMB shares on the file server | `New-SmbShare`, SMB |
| Apply NTFS permissions per department group | `icacls`, NTFS inheritance |
| Configure VMs without RDP | Azure CLI, `az vm run-command` |
| Join servers and a client to the domain and allow RDP with Group Policy | AD DS, DNS, Group Policy |
| Verify access as five test users and troubleshoot errors | `whoami`, `nslookup`, `Get-ChildItem`, `New-Item` |

### Azure RBAC Access Control Lab (Azure + Terraform)

[View the project repository](https://github.com/TimothyWejuli/azure-rbac-lab-terraform)

| Focus | Tools and technologies |
| --- | --- |
| Assign Owner, Virtual Machine Contributor, and Reader roles scoped to one VM | Azure RBAC, Terraform `azurerm_role_assignment` |
| Read existing infrastructure instead of recreating it | Terraform data sources |
| Keep this lab's state separate from Part 1 | Azure Blob Storage remote state, separate state key |
| Look up Microsoft Entra ID Object IDs for test users | Azure CLI, PowerShell |
| Validate live role assignments and export a report | PowerShell, `az role assignment list` |
| Prove least privilege by signing in as each persona | Azure CLI, `AuthorizationFailed` testing |

### Azure Update Manager Patch Management Lab (Azure + Terraform)

[View the project repository](https://github.com/TimothyWejuli/azure-update-manager-lab)

**Business problem:** Unpatched servers are a leading cause of security incidents. At scale, the hard part is knowing which machines are missing which patches, enforcing a consistent schedule, and proving compliance to auditors. This lab replaces the WSUS model with a cloud-native patch pipeline built from zero in Terraform.

| Focus | Tools and technologies |
| --- | --- |
| Deploy a domain controller and two domain-joined servers | Terraform modules, `azurerm` provider, AD DS, DNS |
| Enroll VMs automatically in periodic patch assessment | Azure Policy, managed identity |
| Schedule a weekly patch window for Critical, Security, and UpdateRollup updates | Azure Update Manager, maintenance configurations |
| Assign the schedule to each VM with platform patch orchestration | `AutomaticByPlatform` patch mode, maintenance assignments |
| Run on-demand assessments and find missing updates (4 per server) | Update Manager, `az vm assess-patches` |
| Validate compliance and export an audit report | PowerShell, `Invoke-AzVMPatchAssessment`, JSON |
| Troubleshoot vCPU quota limits and VM delete errors | Azure CLI, `terraform plan` / `apply` / `destroy` |

## Azure Platform Labs (Portal)

Azure services deployed and tested through the Azure portal, each with a video walkthrough, architecture diagram, and screenshot evidence.

### Static Website on Azure Blob Storage

[View the project repository](https://github.com/TimothyWejuli/azure-static-website-blob-storage) · [Watch the video walkthrough](https://www.loom.com/share/279edbc7aeb345e38c348704a3ba55b2)

**Business problem:** Running a VM just to serve a simple web page means patching an operating system, configuring a web server, and paying for compute that sits idle. This lab serves the site straight from Blob Storage, so there is no server to manage.

| Focus | Tools and technologies |
| --- | --- |
| Create a low-cost storage account in its own resource group | Azure Storage, Standard performance, LRS |
| Turn on static website hosting with an index and error document | Static website hosting, `$web` container |
| Confirm the endpoint was live before adding content | Browser test, HTTP 404 `WebContentNotFound` |
| Upload the site and confirm it loads over HTTPS | Blob upload, `index.html`, primary endpoint |

## System Administration and Security Labs

Hands-on administration of Windows Server, Active Directory, Linux, and security monitoring tools.

### SIEM Home Lab: Endpoint Detection and Security Monitoring

[View the project repository](https://github.com/TimothyWejuli/siem-home-lab)

**Business problem:** Most breaches leave evidence in logs, like a new admin account nobody requested or a run of failed logons, but those logs sit on individual machines where nobody reads them. This lab builds a central security monitoring pipeline from zero with open-source tools, so suspicious activity triggers an alert instead of being found weeks later.

| Focus | Tools and technologies |
| --- | --- |
| Build a SIEM server on a Linux VM | Ubuntu Server 24.04, VirtualBox, Wazuh 4.14 (indexer, manager, dashboard) |
| Fix VM networking so endpoints can reach the SIEM | Bridged adapter, `ip a`, `Test-NetConnection` |
| Administer the server remotely | OpenSSH, PowerShell SSH client, `systemctl` |
| Enroll a Windows endpoint and forward Security event logs | Wazuh agent, `ossec.conf`, `agent-auth.exe`, `NET START WAZUH` |
| Simulate attacker account activity and confirm detections | Event IDs 4720, 4732, 4625, 4726, `net user`, `net localgroup` |
| Triage alerts by severity and review their MITRE ATT&CK technique tags | Wazuh rules, DQL queries, T1136.001, T1098, T1110, T1531 |
| Review baseline security posture | CIS benchmark (SCA), vulnerability detection |
| Troubleshoot virtualization, networking, SSH, and agent enrollment | UEFI SVM mode, port tests on 1514/1515, manual agent enrollment |

### Active Directory Domain Lab (Azure)

[View the project repository](https://github.com/TimothyWejuli/Active-Directory-Lab)

| Focus | Tools and technologies |
| --- | --- |
| Promote a Windows Server to a domain controller | Server Manager, AD DS, DNS |
| Create organizational units (OUs) | Active Directory Users and Computers, PowerShell |
| Create users, groups, and group memberships | `New-ADUser`, `New-ADGroup`, `Add-ADGroupMember` |
| Configure Group Policy Objects (GPOs) | Group Policy Management Console |
| Configure role-based access with security groups | Active Directory security groups |
| Reset passwords and manage account lifecycles | `Set-ADAccountPassword`, `Disable-ADAccount`, `Enable-ADAccount` |
