# DMI with Agentic AI — Cohort 3

# Final Project Submission

Part of the DevOps Micro Internship (DMI) with Agentic AI

**Individual Cloud Deployment · Claude Code · Portfolio Evidence**

**Submission deadline:** 28 Nov 2026  

**Submission link:** [To be added by the DMI team]

## Student Details

| Field | Your response |
| --- | --- |
| Full name | Anthonia Akwuohia |
| Cohort 3 group | Group 3 |
| GitHub username | https://github.com/Tonia-onyeka |
| LinkedIn profile URL | www.linkedin.com/in/anthonia-akwuohia-5b00681b0 |
| Individual platform repository URL | https://github.com/Tonia-onyeka/petclinic-platform |

## Purpose

Build and deploy a platform for the existing Spring Petclinic Microservices application on your selected cloud platform individually. Use **Claude Code** to support platform engineering, review, and troubleshooting, while keeping infrastructure-changing decisions under human control.

## How to Complete This Document

Complete **Part A**. Submit **one completed document per student**. 

| Part | Required outcome |
| --- | --- |
| **Part A — Individual Project Deployment** | Personally build and deploy your own platform on your selected cloud platform using Claude Code, verify the application, and document your work. |


**Cloud deployment on AWS or Azure and Claude Code use are mandatory in both parts.** A local-only Docker Compose deployment does not satisfy either part. Local runs may be included as preparation evidence. 


### Cloud and Architecture Choices

Choose **AWS or Azure** for each project and record your choice in A1. You do not need to deploy to both cloud providers or submit separate dev and prod evidence. Both projects must run on Kubernetes and use Claude Code.

You may adapt the networking, services, resource sizes, deployment tools, and monitoring design to suit your project. NAT gateways and higher-cost resources are allowed. Record significant decisions and their trade-offs in the architecture decision section for each project. No additional screenshots are required for those decisions.


### Repository Responsibilities

| Repository | Purpose | Student responsibility |
| --- | --- | --- |
| [Spring Petclinic Microservices](https://github.com/spring-petclinic/spring-petclinic-microservices) | Existing application source code | Use the supplied application without modifying its application code. |
| Team platform repository | Team infrastructure, deployment automation, platform configuration, documentation, and Claude Code setup | One team member forks the [platform starter repository](https://github.com/pravinmishraaws/petclinic-platform) and adds all team members as collaborators. Use this shared repository, work on separate branches, and review changes through pull requests before merging into `main`. |
| Individual platform repository | Individual infrastructure, deployment automation, platform configuration, documentation, and Claude Code setup | Keep your individual implementation and deployment in a separate repository. |

Platform starter repository: [Petclinic Platform](https://github.com/pravinmishraaws/petclinic-platform). Adapt its cloud-specific configuration for Azure if you choose Azure.

Keep platform code and configuration in your platform repository. Use the project guidelines as your starting point and document architecture changes in the decision section below.


### Evidence Instructions

1. Replace every response placeholder with your own answer or link.

2. Include the required repository URLs, presentation links, and evidence.

3. Record the cloud region and deployment date for the project.

4. Remove credentials, tokens, private keys, and sensitive values from screenshots and logs. Do not commit secrets or Terraform state files.

5. Capture deployment evidence before cleanup. If the application is unavailable after cleanup, include dated screenshots and verification output.

6. Check that mentors can access your repositories, presentation, recording, screenshots, and published posts.


### Mandatory Agentic AI Evidence — Both Parts

Use Claude Code throughout your platform engineering workflow to support planning, infrastructure development, deployment, review, and troubleshooting. Include screenshots and brief explanations showing how you used Claude Code, reviewed its recommendations, and validated the results.

For **individual projects**, include focused evidence showing:

- A platform task you completed using Claude Code.

- How Claude Code assisted with implementation, review, or troubleshooting.

- How you reviewed its recommendations and verified the results.

Include relevant screenshots and brief explanations. Review and approve infrastructure changes before applying them.

---

# Part A — Individual Cloud Deployment

Complete this part personally. Include evidence of your own platform work, Claude Code workflow, cloud deployment, and verification.

## Task A1 — Deployment Details

### Goal

Record your individual platform repository and cloud deployment details.

### Evidence

| Field | Your response |
| --- | --- |
| Individual platform repository URL | https://github.com/Tonia-onyeka/petclinic-platform |
| Cloud platform |Amazon Web Services (AWS)|
| Cloud region | eu-central-1 |
| Cloud services used | AWS Services Used: Amazon VPC, Amazon EKS, Amazon EC2, Amazon ECR, Amazon RDS for MySQL, Amazon S3, Amazon DynamoDB, AWS IAM, AWS Secrets Manager, Amazon EBS, Amazon Route 53, AWS Certificate Manager (ACM), and Elastic Load Balancing (Application Load Balancer).  Supporting Technologies: Kubernetes, Helm, AWS Load Balancer Controller, EBS CSI Driver, VPC CNI, CoreDNS and kube-proxy |
| Deployment date | 02 December 2026 |
| Application URL | https://petclinic-dev.tonettech.name.ng |

---

## Task A2 — Platform Repository and Architecture

### Goal

Show your individual platform architecture and explain how your repository is organized.

### Evidence

### Architecture Diagram

Add your architecture diagram showing the cloud resources, Kubernetes cluster, application traffic flow, deployment tools, and monitoring components.

![Screenshot](screenshots/A2-architecture-diagram-v2.png)

### Architecture Decisions and Changes

Record significant architecture decisions, including changes from the proposed design. Copy the table for each decision you want to explain.

| Field | Your response |
| --- | --- |
| Decision name | AWS VPC Networking Design |
| Decision status | Accepted |
| Context | The project required an AWS network architecture that could support the PetClinic application while keeping infrastructure costs within the available budget and project constraints. The starter architecture provided a public-subnet design. |
| Decision | Retain the starter architecture's VPC design, using two public subnets across separate Availability Zones, an Internet Gateway and security groups. No NAT Gateway or private subnets were provisioned in the Dev environment. |
| Consequences | This reduced infrastructure costs by avoiding NAT Gateway charges and simplified network management. Security groups provide traffic restrictions between the ALB, EKS workloads and RDS. However, worker nodes in public subnets require careful access controls, and the environment does not have private-subnet isolation. |

| Field | Your response |
| --- | --- |
| Decision name | EKS Worker Node Instance Size |
| Decision status | Accepted |
| Context | The proposed architecture specified `t4g.small` worker nodes. During implementation, I considered the resource requirements of the Kubernetes workloads and the limited time available for the project. |
| Decision | I used `t4g.medium` instances for all three Dev EKS worker nodes instead of the originally proposed `t4g.small` instances. This provided additional computing resources to support the application and platform workloads and helped avoid potential capacity-related troubleshooting during implementation. |
| Consequences | The larger instances provided more CPU and memory capacity for running the application and supporting platform services. This helped reduce the risk of resource constraints and saved implementation time. The trade-off was higher AWS infrastructure cost compared with using `t4g.small` instances. |

| Field | Your response |
|---|---|
| Decision name | Application Load Balancer and HTTPS Configuration |
| Decision status | Accepted |
| Context | The application needed a reliable and secure entry point for external users to access PetClinic. The proposed architecture specified an Application Load Balancer with DNS and HTTPS access. |
| Decision | I followed the proposed architecture by using an AWS Application Load Balancer (ALB), Route 53 DNS and an ACM-managed TLS certificate. HTTP traffic is redirected to HTTPS, allowing users to access the PetClinic application securely through its domain name. |
| Consequences | This provides a central entry point for application traffic, encrypted communication between users and the ALB, and a consistent domain-based access method. It also introduces AWS costs for the load balancer and related services, as well as certificate and DNS configuration requirements. |

| Field | Your response |
| --- | --- |
| Decision name | Helm and Argo CD Deployment Strategy |
| Decision status | Accepted |
| Context | The project required a consistent and manageable approach for deploying and maintaining the Spring PetClinic microservices on Amazon EKS. The platform needed to support repeatable deployments and GitOps-based application management. |
| Decision | I adopted Helm charts for packaging and configuring the PetClinic microservices, with Argo CD managing deployments to the Dev EKS cluster. A shared Helm chart is used with service-specific values files. Argo CD monitors the platform repository and synchronises the desired application configuration with the Dev cluster. |
| Consequences | This approach provides consistent deployment configurations, reduces manual deployment effort and supports GitOps practices. Service-specific Helm values make it easier to manage individual microservices. Argo CD provides deployment visibility and helps maintain the desired cluster state. The trade-offs include additional configuration and operational complexity when maintaining Helm charts, values files and Argo CD Applications. |

| Field | Your response |
| --- | --- |
| Decision name | CI/CD Pipeline and GitOps Automation |
| Decision status | Accepted |
| Context | The project required an automated and secure process for building, scanning, publishing and deploying Spring PetClinic microservice images. The deployment workflow also needed to separate application image creation from Kubernetes deployment management. |
| Decision | I implemented a CI/CD workflow using GitHub Actions to build application container images, scan them with Trivy and publish them to Amazon ECR. After an image is published, an image-built event triggers a workflow in the platform repository to update the corresponding image tag in the Helm values file. Argo CD monitors the platform repository and synchronises the updated configuration with the Dev EKS cluster. GitHub Actions uses GitHub OIDC for AWS authentication, while Argo CD handles GitOps-based deployment. |
| Consequences | This approach automates image delivery, introduces vulnerability scanning into the build process and separates CI responsibilities from CD. GitOps provides version-controlled deployment changes and improves traceability and consistency. The trade-offs include maintaining workflows across two repositories, configuring secure OIDC access and troubleshooting event delivery and synchronisation between GitHub Actions and Argo CD. |

| Field | Your response |
| --- | --- |
| Decision name | Secrets Management Using AWS Secrets Manager and External Secrets Operator |
| Decision status | Accepted |
| Context | The PetClinic application required secure management of database credentials used by Kubernetes workloads. Storing sensitive credentials directly in application configuration files or Kubernetes manifests would introduce security risks. |
| Decision | I adopted AWS Secrets Manager as the central store for database credentials and configured External Secrets Operator (ESO) to retrieve the credentials and make them available to the relevant Kubernetes workloads as Kubernetes Secrets. This approach separates sensitive configuration from application deployment manifests. |
| Consequences | This improves credential management by avoiding hardcoded database passwords in application configuration and supports centralised secret storage and retrieval. It also introduces dependencies on AWS IAM permissions, External Secrets Operator configuration and the availability of AWS Secrets Manager. Additional care is required when managing secret access, rotation and troubleshooting synchronisation. |

| Field | Your response |
| --- | --- |
| Decision name | Monitoring and Observability Implementation |
| Decision status | Accepted |
| Context | The project architecture specified a monitoring and observability stack to provide visibility into application performance, infrastructure health, application logs and distributed traces across the Spring PetClinic platform. |
| Decision | I implemented the monitoring and observability tools provided by the project architecture, using Prometheus for metrics collection, Grafana for monitoring dashboards, Fluent Bit for log collection, Loki for log aggregation and Zipkin for distributed tracing. |
| Consequences | This provides visibility into application and Kubernetes performance, centralised log collection and distributed request tracing. Grafana dashboards make monitoring information easier to analyse. The trade-offs include additional resource consumption within the EKS cluster and the operational effort required to maintain the monitoring components. |

| Field | Your response |
| --- | --- |
| Decision name | Amazon RDS Database Architecture |
| Decision status | Accepted |
| Context | The Spring PetClinic application requires a persistent database to store application data. A managed database service was selected to simplify database administration and support connectivity from the application workloads running in Amazon EKS. |
| Decision | Use Amazon RDS for MySQL as the managed database for the Dev environment. The database runs on a `db.t4g.micro` instance, uses 20 GB of initial storage, with autoscaling up to 100 GB, and is configured as not publicly accessible. Database access is restricted to the EKS worker-node security group on port 3306. The RDS subnet group uses the VPC's two public subnets. |
| Consequences | Simplifies database management through a managed AWS service. Provides persistent storage for the application. Restricts direct database access through public accessibility settings and security-group rules. Keeps development costs lower with a small database instance. Using public subnets provides less network isolation than private subnets. |

| Field | Your response |
| --- | --- |
| Decision name | Development and Production Environment Strategy |
| Decision status | Accepted |
| Context | The project architecture included Dev and Prod environments. However, considering the other project activities, available time, AWS costs and the project delivery requirements, the implementation focused on establishing one fully functional environment while preparing the Production configuration for future deployment. |
| Decision | Deploy the Dev environment on Amazon EKS and prepare the Production configuration without deploying its resources. One functional environment was considered sufficient to demonstrate the project's implementation and deployment workflows. |
| Consequences | Provides a working environment for application deployment and testing. Reduces AWS costs and operational workload. Keeps the Production configuration available for future deployment. Production workloads are not yet available. |

| Field | Your response |
| --- | --- |
| Decision name | Infrastructure Provisioning Using Terraform |
| Decision status | Accepted |
| Context | The project required a consistent and repeatable way to provision and manage AWS infrastructure while reducing manual configuration. |
| Decision | Use Terraform as the Infrastructure as Code (IaC) tool to provision and manage the AWS infrastructure, including the VPC, EKS cluster, worker nodes and RDS database. Terraform remote state is stored in Amazon S3, with DynamoDB used for state locking. |
| Consequences | Enables repeatable and consistent infrastructure provisioning. Makes infrastructure changes easier to review and manage. Supports collaboration through remote state and state locking. Requires proper state management and Terraform configuration maintenance. |

| Field | Your response |
|---|---|
| Decision name | Security and Compliance Controls |
| Decision status | Accepted (implemented Dev controls) |
| Context | The platform required security controls to protect its infrastructure, applications, sensitive data and communication between services. |
| Decision | I adopted a layered security approach for Dev using least-privilege IAM permissions and IRSA roles. I enabled encryption for RDS, EKS node volumes and ECR, and used AWS Secrets Manager with External Secrets Operator to manage database credentials. HTTPS was configured through ACM, while Kubernetes Network Policies controlled communication between workloads. Pod Security Admission was configured for the `external-secrets` namespace. |
| Consequences | These controls improve access management, protect sensitive data and strengthen workload security. However, some controls still need attention. Network Policies are not yet managed by Argo CD, Production policies remain untested, and Pod Security Admission labels for the application namespaces have not yet been applied. Some IAM permissions also require further review. |

| Field | Your response |
|---|---|
| Decision name | Kubernetes Node Autoscaling Using Karpenter |
| Decision status | Accepted (Dev only) |
| Context | The EKS platform needed a flexible way to add and remove worker nodes based on application workload requirements while managing AWS costs. |
| Decision | I implemented Karpenter 1.14.5 for the Dev EKS cluster. Terraform provisions its IAM role, permissions, instance profile, SQS interruption queue and EventBridge rules. Helm deploys the Karpenter controller, while the EC2NodeClass and NodePool define node settings. The NodePool uses On-Demand capacity with limits of 2 vCPU and 4Gi of memory. |
| Consequences | Karpenter supports automatic node provisioning and consolidation, improving resource utilisation. Scale-up and scale-down were tested successfully. However, it adds configuration and management requirements, while interruption-event delivery and live environment start/stop operations still need verification. |


| Field | Your response |
|---|---|
| Decision name | GenAI Service Integration |
| Decision status | Accepted |
| Context | The platform included a GenAI service that required an OpenAI API key to provide AI features. |
| Decision | I deployed the GenAI service to Kubernetes, but it could not connect to the OpenAI API because the API key was not configured. |
| Consequences | The GenAI features could not be fully tested. Completing the integration requires securely adding the API key and syncing the application through Argo CD. |

---

#### Screenshot A2-1 — Platform Repository Structure

Add a screenshot of your platform repository’s folder structure in VS Code or GitHub.

Below the screenshot, identify the folders containing:

- Terraform infrastructure code.

- Kubernetes deployment files, Helm charts, and Helm values where used.

- CI/CD and ArgoCD configuration, or the deployment tools you selected.

- Claude Code configuration.

- Project documentation.

![Screenshot](screenshots/A2-01-repository-structure2.png)

**Platform Repository Structure**

The `petclinic-platform` repository contains the infrastructure, deployment configurations, automation and documentation required to deploy and manage the Spring PetClinic application on AWS. The application source code is maintained in a separate repository.

- **`terraform/`** – Contains Terraform infrastructure code for provisioning AWS resources, including the VPC, EKS cluster, worker nodes, ECR, RDS, DNS, secrets management and supporting platform components. The `environments/` directory contains environment-specific configurations, while `modules/` contains reusable Terraform modules.

- **`k8s/`** – Contains Kubernetes manifests, environment-specific configurations and platform component deployments, including Argo CD applications and supporting services.

- **`helm/`** – Contains the shared `petclinic-service` Helm chart used to package and deploy the application services.

- **`helm-values/`** – Contains service-specific Helm values, together with environment-specific values for Dev (`dev.yaml`) and Prod (`prod.yaml`).

- **`.github/workflows/`** – Contains GitHub Actions workflows for platform CI/CD automation, including updating application image tags in the Helm values files.

- **`.claude/` and `CLAUDE.md`** – Contain Claude Code project configuration, including instructions, agents, skills, rules and safety settings used to support development and automation.

- **`docs/`** – Contains project documentation, including architecture decision records (ADRs), technical specifications, runbooks, backlog and setup guides.

- **`scripts/`** – Contains automation scripts for infrastructure setup, image building, platform installation, environment management and validation.

---

## Task A3 — Individual Agentic AI Evidence — Required

### Goal

Demonstrate how you used Claude Code during your individual project and verified its work.

### Task You Worked On

Choose **one task** you completed using Claude Code—for example, configuring Terraform, reviewing Kubernetes manifests, or troubleshooting a deployment.

**Task: PETPLAT-110 — Validate Helm Charts for the Dev Environment**

**What was the task, and how did Claude Code help?**

My task was to validate the generic Helm chart and service-specific configurations for all eight Spring PetClinic microservices in the Dev environment.

I used Claude Code to coordinate and execute the validation process while maintaining strict boundaries around the existing infrastructure.

I provided Claude Code with the expected AWS profile, region, EKS cluster and namespace. I instructed it to:

- Create a temporary kubeconfig outside the project directory without modifying my existing kubeconfig or changing its current context.
- Verify connectivity to the Dev EKS cluster using `kubectl get namespace petclinic-dev`.
- Run the Helm validation script using `bash scripts/validate-helm.sh --env dev --kube-dry-run`.
- Perform Kubernetes client-side dry-run validation only, without deploying or applying resources to the cluster.
- Restrict the work to Dev and avoid Production, Terraform, Git and unrelated project changes.
- Remove only the temporary kubeconfig created for the task.

Claude Code successfully established temporary cluster connectivity, confirmed that the `petclinic-dev` namespace was accessible and ran the validation script.

It reported that all eight Dev services passed, with 260 assertions and zero failures. It also confirmed that the Kubernetes client-side dry-run checks passed.

### Evidence

#### Screenshot A3-1 — Working with Claude Code

Add a screenshot showing your request to Claude Code and its response or actions for the chosen task. Use additional screenshots if needed.

![Screenshot](screenshots/A3-1a-claude-code-request.png)

![Screenshot](screenshots/A3-1ai-claude-code-request.png)


---

#### Screenshot A3-2 — Verification Result

Add a screenshot showing how you verified the result—for example, successful Terraform validation, a successful pipeline run, or Kubernetes pods showing `Running` with all containers ready.

![Screenshot](screenshots/A3-1b-claude-code-response.png)

![Screenshot](screenshots/A3-1bi-claude-code-response.png)

**What did you check before accepting Claude Code’s work? Mention any recommendation you corrected or rejected, if applicable.**

Before accepting the result, I checked that Claude Code followed the task scope and the safety restrictions I provided.

My checks included:

1. **Environment scope:** I confirmed that the work was restricted to the Dev environment, using the specified AWS profile, eu-central-1 region, `petclinic-dev` cluster and `petclinic-dev` namespace.
2. **Kubeconfig protection:** I instructed Claude Code to use a temporary kubeconfig outside the project directory and leave my existing kubeconfig and current context unchanged.
3. **Connectivity:** I required a successful namespace check before proceeding with validation.
4. **Validation method:** I checked that the Kubernetes check was a client-side dry-run and not a server-side dry-run or an actual deployment.
5. **Project protection:** I prohibited changes to the Helm charts, values files, application source code and project configuration, as well as Terraform, Git and Production operations.
6. **Cleanup:** I checked Claude Code's confirmation that only the temporary kubeconfig directory created for the task had been removed.

I also reviewed the validation results for all eight services rather than relying only on the overall success message.

No infrastructure changes or application deployments were approved or performed during this validation task. The work was limited to validation and client-side dry-run checks.

**How did you confirm that the result worked?**

I confirmed the result using the output of:

`bash scripts/validate-helm.sh --env dev --kube-dry-run`

The validation checked Helm linting, template rendering, service-specific assertions and Kubernetes client-side dry-run compatibility.

The results were:

| Dev service | Assertions | Result |
|---|---:|---|
| config-server | 31 | PASS |
| discovery-server | 31 | PASS |
| api-gateway | 32 | PASS |
| customers-service | 34 | PASS |
| visits-service | 35 | PASS |
| vets-service | 34 | PASS |
| genai-service | 32 | PASS |
| admin-server | 31 | PASS |
| **Total** | **260** | **8 PASS, 0 FAIL** |

Claude Code reported:

- Helm lint passed for all eight services.
- Helm template rendering passed for all eight services.
- Kubernetes client-side dry-run passed for all eight services.
- The script completed with exit code 0.
- No validation errors were reported.
- Helm version used: v4.3.2.

The initial connectivity check also confirmed that the `petclinic-dev` namespace was Active. The temporary kubeconfig was removed after validation.

This confirmed that the Dev Helm configurations passed the validation checks. It did not mean that Helm releases were deployed to the cluster.

### Claude Code Features Used

Which features supported your chosen task: `CLAUDE.md`, skills, subagents, MCP connections, or hooks?

Name the features used and briefly explain how they helped. You do not need to attach their configuration files.

The following features and capabilities supported my work:

- **Claude Code terminal workflow:** I used Claude Code to interpret my instructions, execute the validation commands, report the results and explain the actions taken.
- **Hooks:** Command-safety hooks supported the controlled execution of shell commands. Claude Code specifically followed the hook's requirement to use a literal path when removing the temporary kubeconfig directory.
- **Project instructions and rules:** The project-level instructions and safety restrictions helped establish boundaries for infrastructure, Kubernetes and project-file operations.

I did not rely on subagents or MCP connections for this specific validation task, and I am not claiming that they contributed to its execution.

**Final outcome:** PETPLAT-110 Dev validation was completed successfully. All eight Dev services passed Helm linting, template rendering, 260 assertions and Kubernetes client-side dry-run checks, with zero failures.

The validation was performed without deploying application resources or making changes to the running Dev environment. Production validation was deliberately excluded and remains a separate task.

**Use evidence from your individual project for this section.**

---

## Task A4 — Cloud Provisioning and Deployment

### Goal

Create the required cloud infrastructure and deploy Spring Petclinic to Kubernetes using your platform.

### Step 1 — Prepare the Environment

#### Prerequisites and Configuration

List the tools and configuration needed to run your deployment. Include the relevant configuration file names and required variable names. Do not include secret values.

The individual project was deployed using AWS, Terraform, Kubernetes, Helm and ArgoCD. The following tools and configuration were required:

**Tools and technologies**
- AWS CLI
- Terraform
- kubectl
- Helm
- Docker
- Kubernetes
- ArgoCD
- GitHub Actions for CI image build, security scanning and push to Amazon ECR.

**Platform repository configuration**

The platform repository contains the following important configuration files and directories:

- `terraform/environments/dev/` — Dev infrastructure configuration.
- `terraform/environments/dev/backend.tf` — Terraform remote state backend configuration.
- `terraform/environments/dev/providers.tf` — AWS provider configuration.
- `terraform/environments/dev/variables.tf` — Terraform input variable declarations.
- `k8s/overlays/dev/` — Dev Kubernetes overlay configuration.
- `helm/petclinic-service/` — Reusable Helm chart.
- `helm-values/` — Individual service and environment-specific Helm values.
- `k8s/argocd/applications/dev/` — ArgoCD application definitions for Dev.
- `scripts/` — Infrastructure support, image build, environment management and validation scripts.

**Required Terraform variables**

The Dev environment uses variables including:

`aws_region`, `environment`, `project`, `cluster_version`, `public_access_cidrs`, `access_entries`, `addon_versions` and `domain_name`.

Sensitive inputs are supplied through environment variables rather than included in the submission. These include:

- `TF_VAR_openai_api_key`
- `TF_VAR_config_server_git_username`
- `TF_VAR_config_server_git_password`

The AWS profile used for the deployment is `petclinic-bootstrap`.

#### Commands Used

Paste the commands you used to obtain your platform repository and prepare the application source or container images. If your pipeline performs these steps, provide the pipeline file link instead.

The platform repository was obtained from GitHub. The application container images were prepared through the CI build-and-push workflow in the application repository.

The following commands were used as part of the infrastructure preparation and deployment workflow:

```bash
# Initialise the Dev Terraform environment
terraform -chdir=terraform/environments/dev init \
  -backend-config="bucket=<terraform-state-bucket>"

# Format and validate Terraform configuration
terraform -chdir=terraform/environments/dev fmt -check
terraform -chdir=terraform/environments/dev validate

# Review infrastructure changes
terraform -chdir=terraform/environments/dev plan

# Provision the approved infrastructure changes
terraform -chdir=terraform/environments/dev apply

# Configure kubectl access to the Dev EKS cluster
aws eks update-kubeconfig \
  --name petclinic-dev \
  --region eu-central-1 \
  --profile petclinic-bootstrap
```

The CI workflow builds the application images, performs HIGH and CRITICAL vulnerability scans using Trivy, and pushes the images to Amazon ECR. The workflow file is maintained in the application repository at:

`.github/workflows/build-push.yml`

The platform repository's `scripts/build-push.sh` also provides an image build-and-push mechanism.

### Step 2 — Provision your selected cloud platform Resources

### Infrastructure Provisioning

Briefly explain how you created the cloud infrastructure. Include the commands you ran or the provisioning pipeline link.

I provisioned the individual Dev infrastructure on AWS using Terraform. The Terraform configuration was organised into reusable modules for networking, EKS, ECR, RDS, DNS, AWS Load Balancer Controller IAM permissions, secrets and External Secrets Operator IAM permissions.

Terraform was configured to use a remote backend in Amazon S3, with DynamoDB state locking and encryption enabled.

The infrastructure was provisioned in the Frankfurt AWS region (`eu-central-1`).

The main resources included:

- Amazon VPC and public subnets.
- Amazon EKS cluster named `petclinic-dev`.
- Managed EKS worker node group with three `t4g.medium` instances.
- Amazon ECR repositories for the application services.
- Amazon RDS MySQL database.
- AWS IAM roles and policies.
- Amazon S3 and DynamoDB for Terraform remote state and locking.
- Amazon Route 53 and AWS Certificate Manager.
- Application Load Balancer managed through the AWS Load Balancer Controller.

The Terraform apply completed successfully, reporting **16 resources added, 0 changed and 0 destroyed** in the captured provisioning evidence.

**Evidence:**
- A4-1 — Successful Infrastructure Provisioning.
- A4-2a to A4-2e — EKS cluster, EC2 worker nodes, RDS, ECR repositories and Application Load Balancer.

#### Screenshot A4-1 — Successful Infrastructure Provisioning

Add a screenshot showing successful infrastructure provisioning. For Terraform, show the completed `terraform apply` output. If provisioning runs through a pipeline, show the successful run.

Include the reviewed plan summary if your workflow uses a plan and approval step.

![Screenshot](screenshots/A4-1-infrastructure-provisioning1.png)

![Screenshot](screenshots/A4-1-infrastructure-provisioningApply%20(1).png)

![Screenshot](screenshots/A4-1-infrastructure-provisioningApply%20(2).png)
---

#### Screenshot A4-2 — Cloud Resources

Add screenshots showing the cloud resources created for your individual project, with the cloud region visible. Use additional screenshots where needed.

![Screenshot](screenshots/A4-2-ALB-aws-cloud-resources.png)

![Screenshot](screenshots/A4-2-Compute-aws-cloud-resources2.png)

![Screenshot](screenshots/A4-2-EC2-aws-cloud-resources2.png)

![Screenshot](screenshots/A4-2-ECR-aws-cloud-resources.png)

![Screenshot](screenshots/A4-2-EKS-aws-cloud-resources1.png)

![Screenshot](screenshots/A4-2-EKS-iaws-cloud-resources1.png)

![Screenshot](screenshots/A4-2-RDS-aws-cloud-resources.png)

![Screenshot](screenshots/A4-2-VPC-aws-cloud-resources.png)

![Screenshot](screenshots/Route%2053.png)

![Screenshot](screenshots/A4-2-Add-on-Cloud.png)

![Screenshot](screenshots/A4-2-ALB-aws-cloud-resources.png)

![Screenshot](screenshots/A4-2-IAM-Cloud.png)

![Screenshot](screenshots/Dynamodb.png)




### Step 3 — Deploy the Application

### Deployment Method

Briefly explain how you deployed Spring Petclinic to Kubernetes. Include the commands you ran or the deployment pipeline link.

I used a CI and GitOps-based deployment approach.

First, the application container images were built and scanned through the GitHub Actions workflow. Trivy was used to perform HIGH and CRITICAL vulnerability scans before the images were pushed to Amazon ECR.

The platform repository contains a reusable Helm chart at `helm/petclinic-service/`, with individual service values under `helm-values/`.

ArgoCD was configured using application manifests under `k8s/argocd/applications/dev/`. Each application references the platform repository, uses the `main` branch, and deploys the Helm chart to the `petclinic-dev` namespace.

Automated synchronisation and self-healing were configured for the Dev applications. This allows ArgoCD to reconcile the Kubernetes resources with the desired configuration stored in the platform repository.

Seven application services were deployed and verified in the Dev environment:

- Config Server
- Discovery Server
- API Gateway
- Customers Service
- Visits Service
- Vets Service
- Admin Server

The GenAI service is defined in the platform configuration but was not deployed because its required OpenAI API secret was not configured.

**Evidence:**
- A4-3a — CI image build, security scanning and push to ECR.
- A4-3b — ArgoCD application deployment and synchronisation.
- A4-4 — Kubernetes pod status.

#### Screenshots A4-3 — Build and Application Deployment

Add a screenshot of your successful image build-and-push workflow and a screenshot showing the application deployment succeeded. For the reference workflow, show GitHub Actions and ArgoCD applications marked `Synced` and `Healthy`. If you chose different tools, show equivalent results and explain the choice in your architecture decisions.

![Screenshot](screenshots/A4-3a-CI-Build-and-Push.png)


![Screenshot](screenshots/A4-3a-ci-build-and-push-details-ECR.png)


![Screenshot](screenshots/A4-3b-argocd-deployment.png)


![Screenshot](screenshots/A4-3b-argocd-resource-tree.png)


![Screenshot](screenshots/A4-3bi-argocd-deployment.png)


---

#### Screenshot A4-4 — Kubernetes Pod Status

Run:

```bash
kubectl get pods -n <application-namespace>
```

Replace `<application-namespace>` with your application’s namespace.

Add a screenshot showing the application pods in the `Running` state, with all containers ready in the `READY` column. Explain any pods that are not running or ready.

I verified the deployed application workloads using:

```bash
kubectl get pods -n petclinic-dev -o wide
```

This command displays the pod names, readiness status, running status, restart counts and worker nodes hosting the pods.

The deployed application pods were checked to confirm that they were running and their containers were ready.

![Screenshot](screenshots/A4-4-1-kubernetes-pod-status.png)


![Screenshot](screenshots/A4-4-2-kubernetes-pod-status.png)


![Screenshot](screenshots/A4-4-3-kubernetes-pod-status.png)


![Screenshot](screenshots/A4-4-kubernetes-pod-1-status.png)


![Screenshot](screenshots/A4-4-kubernetes-pod-wide.png)


### Startup Dependencies

Briefly explain:

1. How the application services receive their configuration.

The application services use Spring Cloud Config Server to obtain their externalised configuration. The Config Server runs on port `8888` and provides configuration to the other Spring Boot services.

The Kubernetes deployment configuration supplies the relevant environment settings and service connection details. The database-backed services use their configured MySQL connection settings.

2. How services discover and connect to one another.

Spring Cloud Netflix Eureka is used for service discovery. The Discovery Server runs on port `8761`, allowing application services to register themselves and discover other registered services.

The API Gateway routes incoming application requests to the appropriate backend services through the service discovery mechanism.

The Customers, Visits and Vets services connect to the MySQL database hosted on Amazon RDS.

3. How your deployment checks that services are ready to receive traffic.

The deployment uses Kubernetes startup, readiness and liveness probes, configured through the reusable Helm chart at `helm/petclinic-service/`.

The probes use the named HTTP container port, which maps to each service's configured application port.

The default health-check configuration is:

| Probe | Health-check path | Period | Timeout | Failure threshold |
|---|---|---:|---:|---:|
| Startup | `/actuator/health` | 10 seconds | 5 seconds | 30 |
| Readiness | `/actuator/health/readiness` | 10 seconds | 5 seconds | 3 |
| Liveness | `/actuator/health/liveness` | 15 seconds | 5 seconds | 3 |

No initial delay is explicitly configured. The startup probe allows the application time to initialise before Kubernetes begins relying on readiness and liveness checks.

The Config Server has a service-specific override because its readiness and liveness sub-paths return 404. Its readiness and liveness checks therefore use `/actuator/health`.

Kubernetes uses these checks to determine whether containers have started successfully, are ready to receive traffic and need restarting when they become unhealthy.

I also verified the deployed workloads using:

```bash
kubectl get pods -n petclinic-dev -o wide
```

This displays pod readiness, running status, restart counts and node placement.

The GenAI service has the default probe configuration in the Helm values, but it was not deployed because its required `openai-api-key` Kubernetes Secret was not configured. Therefore, it is not included among the seven deployed and verified application services.

---

## Task A5 — Application Verification in the Cloud

### Goal

Verify that Spring Petclinic works correctly through your individual cloud deployment.

### Application URL

**Application URL:** https://petclinic-dev.tonettech.name.ng

Complete the following checks using this deployment.

### Evidence

#### Screenshot A5-1 — Application Homepage

Open your application URL and add a screenshot showing the Spring Petclinic homepage, with the URL visible in the browser.

![Screenshot](screenshots/A5-1-Homepage.png)

![Screenshot](screenshots/A4-2-HomepageCert.png)

---

#### Screenshot A5-2 — Owners List

Navigate to **Find Owners** and search without entering a name. Add a screenshot showing the returned owners list.

![Screenshot](screenshots/A5-2-owners-list.png)


---

#### Screenshot A5-3 — Pet Details and Visit History

Open an owner’s details. Add a screenshot showing their pets and visit history.

![Screenshot](screenshots/A5-3-pet-details-visit-history.png)

---

#### Screenshot A5-4 — Add a Visit

Add a visit for a pet using demonstration data. Submit it, then capture a screenshot showing the new visit in the pet’s visit history.

![Screenshot](screenshots/A5-4-add-visit.png)

![Screenshot](screenshots/A5-4i-add-visit.png)

---

#### Screenshot A5-5 — Veterinarians List

Open the **Veterinarians** page. Add a screenshot showing the veterinarians and their specialties.

![Screenshot](screenshots/A5-5-veterinarians-list.png)


### Functional Test Summary

Briefly state whether all five checks passed. If any check failed, describe the issue and its current status.

**Functional Test Summary**

All five application verification checks passed against the deployed Spring PetClinic application at `https://petclinic-dev.tonettech.name.ng`.

1. **Homepage:** The application homepage loaded successfully.
2. **Owners List:** Searching without entering an owner name returned the owners list.
3. **Pet Details and Visit History:** Owner details displayed registered pets and visit history.
4. **Add a Visit:** A demonstration visit was submitted successfully and appeared in the pet's visit history after submission.
5. **Veterinarians List:** The veterinarians page displayed the veterinarian records and their specialties.

The application was accessible through its public HTTPS endpoint, and the functional checks confirmed that the main user-facing features were working.

---

## Task A6 — Observability Verification

### Goal

Verify service registration, application health, metrics, dashboards, and request traces for your individual cloud deployment.

### Evidence

Use the tools listed below, or the equivalent tools selected for your architecture. If you used an alternative, name it and provide evidence of the same check. Explain the change in your architecture decisions.

#### Screenshot A6-1 — Eureka Service Registration

Open the Eureka dashboard. Take a screenshot showing the registered application services.

![Screenshot](screenshots/A6-1-eureka-service-registrations.png)

**List the registered services. If an expected service is missing, explain why.**

The Eureka Discovery Server is running in the `petclinic-dev` namespace. Five application instances were registered and reported as `UP`:

- API-GATEWAY
- CUSTOMERS-SERVICE
- VETS-SERVICE
- VISITS-SERVICE
- ADMIN-SERVER

The following services do not appear in the registry, for these reasons:

- **GENAI-SERVICE:** It has not been deployed, so there is no instance to register.
- **CONFIG-SERVER:** It is running, but it does not register with Eureka in this application configuration.
- **DISCOVERY-SERVER:** It is the Eureka server itself and does not register itself.

The absence of these services from the registry is therefore not a sign that they are unhealthy.

---

#### Screenshot A6-2 — Application Health

Open Spring Boot Admin. Take a screenshot showing the application services and their health status.

![Screenshot](screenshots/A6-2-spring-boot-admin-health.png)

**Are the services healthy? Explain any service reporting a problem.**

Yes. All five monitored instances were healthy at the time of verification. Spring Boot Admin was running, its health endpoint returned `UP`, and the dashboard showed an overall status of **ALL UP** with the following registered instances:

| Instance | Status |
|---|---|
| ADMIN-SERVER | UP |
| API-GATEWAY | UP |
| CUSTOMERS-SERVICE | UP |
| VETS-SERVICE | UP |
| VISITS-SERVICE | UP |

No monitored instance reported a problem.

GENAI-SERVICE does not appear because it was not deployed. CONFIG-SERVER and DISCOVERY-SERVER were not included in the registered instances, so this dashboard does not report a health status for them. Their absence does not indicate that they are unhealthy.

---

#### Screenshot A6-3 — Prometheus Metrics

Generate application traffic by browsing owners, pet details, or veterinarians. Open Prometheus and run a query for an application request metric, such as `http_server_requests_seconds_count`, if available.

Take a screenshot showing the query and its result.

![Screenshot](screenshots/A6-3a-prometheus-targets.png)

![Screenshot](screenshots/A6-3-prometheus-http-request-metrics.png)

![Screenshot](screenshots/A6-3-prometheus-http-request-metrics1.png)

**What does this metric measure, and what does your result show?**

The `http_server_requests_seconds_count` metric measures the cumulative number of HTTP requests handled by each Spring Boot application. Its labels include the service, HTTP method, endpoint, response status and outcome, so request counts can be broken down by each of these.

The Prometheus results confirm that all four application services expose HTTP server request metrics:

- API Gateway
- Customers Service
- Visits Service
- Vets Service

The results include successful HTTP 200 responses from application endpoints such as `/owners`, `/petTypes`, `/pets/visits` and `/vets`. These show that requests to those endpoints were handled successfully and counted.

Some HTTP 404 responses are also recorded. A 404 means that the requested resource or path was not found. Their presence shows that Prometheus captures unsuccessful requests as well as successful ones.

This verification establishes that Prometheus is collecting application-level HTTP request metrics across all four monitored services. Monitoring therefore covers the requests each application handles and their response results.

---

#### Screenshot A6-4 — Grafana Dashboard

Open a Grafana dashboard displaying metrics from your cloud deployment. Take a screenshot showing panels with data.

![Screenshot](screenshots/A6-4-grafana-dashboard.png)

**Choose one panel and briefly explain what it shows about your application.**

The Grafana PetClinic Service Overview dashboard provides application-level and Kubernetes-level monitoring for the Dev environment.

The dashboard displays request rates, HTTP 5xx error rates, average latency and Prometheus target status for API Gateway, Customers Service, Vets Service and Visits Service.

The average latency panel showed the following latest values: API Gateway 32.9 ms, Customers Service 16.6 ms, Vets Service 31.8 ms and Visits Service 9.73 ms. API Gateway recorded a maximum latency of 910 ms during the selected period.

The target status panel showed a value of 1 for all four services, confirming that all four Prometheus application targets were up at the time of verification.

The dashboard also includes Kubernetes monitoring panels for available replicas, memory working set and CPU usage across seven deployed components: Admin Server, API Gateway, Config Server, Customers Service, Discovery Server, Vets Service and Visits Service.

Following the deployment of Loki and Fluent Bit under PETPLAT-59, Grafana can also connect to Loki and query application logs. This extends the observability platform beyond metrics to centralised log collection.

Overall, the dashboard provides visibility into application performance, target availability and Kubernetes resource monitoring in the PetClinic Dev environment.

---

#### Screenshot A6-5 — Zipkin Request Trace

Perform an action in Spring Petclinic, such as searching for owners. Open Zipkin, find a trace from that activity, and open its details.

Take a screenshot showing the trace and the services involved.

![Screenshot](screenshots/A6-5-zipkin-distributed-trace.png)

![Screenshot](screenshots/A6-5-zipkin-trace-details.png)

![Screenshot](screenshots/A6-5-zipkin-trace-details1.png)

**Which services appear in the trace, and what does it show about the request’s flow?**

Zipkin is deployed and successfully collecting distributed tracing data from the PetClinic Dev environment.

I verified tracing by inspecting a Customers Service request for `GET /owners/5`. The trace contained four spans and reported two services: `customers-service` and `petclinic`, where the `petclinic` spans represent database query and result-set activity. It recorded a total request duration of 52.438 ms, including a database connection span of 44.664 ms, a database query span of 3.183 ms and a result-set span of 827 microseconds.

The trace showed the request entering Customers Service, followed by database operations. It recorded no exception and a successful outcome. This demonstrates how Zipkin provides visibility into application request processing and database activity, helping identify where time is spent during a request.

I also observed API Gateway health-check traces in Zipkin. The Customers Service trace provides stronger evidence of application-level tracing and database interaction. The inspected trace contains four spans; it does not establish that every backend service participated in the same request.

---

## Task A7 — Troubleshooting and Validation

### Goal

Describe one issue you investigated during your individual project, how you resolved it, and how you verified the result.

### Issue and Resolution

Briefly answer the following:

1. **What went wrong?** Describe the problem and any error message you received.

During the deployment and scaling of my Spring PetClinic Dev environment, I experienced Kubernetes worker-node availability and capacity issues.

Two of the three AWS EKS worker nodes running t4g.small instances became NotReady. The remaining node reached its pod capacity limit of 11 pods. As a result, important workloads, including the Prometheus pod (prometheus-0) and the Argo CD application controller, remained in the Pending state.

This affected the cluster's ability to schedule and run the required application and monitoring workloads. The exact kubelet error message was not captured because I did not retain the kubelet logs.

2. **How did you investigate it?** Explain which logs, Kubernetes events, or command outputs you checked and what you found.

I investigated the issue by checking the AWS environment and reviewing the condition of the EKS worker nodes. I also used Claude Code to assist with troubleshooting and analysing the infrastructure configuration.

The investigation identified that two of the three worker nodes had become NotReady, while the remaining node had reached its 11-pod capacity limit. I also found that Prometheus and the Argo CD application controller were unable to start because they remained in the Pending state.

A review of the available project records and infrastructure configuration indicated that CPU and memory constraints were the likely cause. However, I could not conclusively confirm this because kubelet logs were not captured.

3. **What caused the problem, and how did you fix it?**

The likely root cause was insufficient worker-node capacity, particularly CPU and memory resources, on the existing t4g.small instances.

To resolve the issue, I upgraded the EKS worker-node group from three t4g.small instances to three t4g.medium instances using Terraform.

The larger instances provided additional memory and increased the available pod capacity per node. The node group had to be replaced to apply the instance-type change, resulting in approximately 19 minutes of downtime in the Dev environment.

After the replacement, the cluster recovered and was able to schedule and run the application and observability workloads successfully.

4. **How did Claude Code help?** Explain its role and how you reviewed its recommendations. If you solved this issue without Claude Code, state that.

I used Claude Code as an AI-assisted troubleshooting and infrastructure automation tool. It helped me investigate the Kubernetes worker-node availability and capacity issues, review the Terraform configuration and identify the worker-node instance size as a likely constraint.

Claude Code recommended upgrading the worker nodes from t4g.small to t4g.medium. I reviewed the proposed Terraform changes before approving their implementation. I also used Claude Code to assist with executing the infrastructure changes and checking the resulting cluster status.

I reviewed the results rather than relying solely on the AI-generated recommendations. This helped me understand the issue, make an informed infrastructure change and verify that the cluster recovered.

### Evidence

#### Screenshot A7-1 — Problem or Investigation

Add a screenshot showing the error or the logs, events, or command output you used to investigate it.

![Screenshot](screenshots/A7-1%20Screenhots.png)

![Screenshot](screenshots/A7-1%20screenshot-1.png)

---

#### Screenshot A7-2 — Verification After the Fix

Add a screenshot showing that the issue was resolved—for example, a successful pipeline run, application functionality restored, or Kubernetes pods running with all containers ready.

![Screenshot](screenshots/A7-2.png)

![Screenshot](screenshots/A7-2-cluster-recovery.png)

![Screenshot](screenshots/A7-2-cluster-recovery1.png)


**Briefly explain how this result confirms the fix worked.**

The post-resolution validation performed on 17 December 2026 confirmed that all three EKS worker nodes were running t4g.medium instances and had returned to the Ready state.

The cluster also had 36 pods, all in the Running state and fully ready, with zero restarts. The previously pending Prometheus pod and Argo CD application controller were also running successfully.

These results demonstrate that the worker-node capacity upgrade resolved the scheduling and availability problems observed during the incident and restored the cluster's ability to run the deployed application and observability workloads.

---

If you did not encounter an issue, describe one validation check you performed, what you investigated, and what the result confirmed. Include screenshots of the check and its result.

---

## Task A8 — Cleanup and Cost Control

### Goal

Remove the cloud resources created for your individual project and check for any remaining resources that could incur charges.

### Cleanup

Capture all required deployment screenshots before removing resources.

**What commands or automation did you use to remove your resources?**

I used Terraform to safely destroy the AWS infrastructure created for the Spring PetClinic project.

The cleanup process involved:

1. Reviewing the Terraform destroy plan and confirming the resources scheduled for deletion.
2. Excluding the AWS Spot service-linked IAM role and GitHub Actions OIDC identity provider because they were intentionally retained.
3. Executing the approved Terraform destroy plan using Terraform v1.16.0.
4. Verifying cleanup through Terraform state checks and AWS CLI commands.

**Main cleanup command:**

```bash
/tmp/terraform-1.16.0/terraform apply \
  plan-dev-destroy-retain-slr-oidc-20261218T175612Z.out
```

**Verification commands:**

```bash
/tmp/terraform-1.16.0/terraform state list

aws eks describe-cluster \
  --name petclinic-dev \
  --region eu-central-1

aws rds describe-db-instances \
  --db-instance-identifier petclinic-dev-mysql \
  --region eu-central-1

aws elbv2 describe-load-balancers \
  --region eu-central-1

aws ec2 describe-nat-gateways \
  --region eu-central-1

aws ec2 describe-addresses \
  --region eu-central-1

aws s3api list-buckets

aws dynamodb describe-table \
  --table-name petclinic-terraform-locks \
  --region eu-central-1
```

### Evidence

#### Screenshot A8-1 — Cleanup Result

Add a screenshot showing successful cleanup—for example, completed `terraform destroy` output or a successful cleanup pipeline run.

The approved Terraform destroy operation completed successfully.

```text
Apply complete! Resources: 0 added, 0 changed, 96 destroyed.
```

![Screenshot](screenshots/A8-1-Terraform-Destroy.png)

![Screenshot](screenshots/A8-1-Terraform-Destroy2.png)

![Screenshot](screenshots/A8-1-Terraform-Destroy5.png)

![Screenshot](screenshots/A8-1-Terraform-Destroy7.png)

![Screenshot](screenshots/A8-1-Terraform-Destroy9.png)


---

#### Screenshot A8-2 — Remaining Resources

Check the AWS or Azure portal for any remaining project resources, including:

- Kubernetes clusters and worker nodes, such as EKS or AKS.

- Load balancers.

- Disks, volumes, and snapshots.

- NAT gateways, if created, and allocated public IP addresses.

- Databases, container registries, and any other resources created for your project.

Add screenshots showing the results of your checks.

Post-cleanup verification confirmed:

- **EKS cluster:** Deleted.
- **RDS database:** Deleted.
- **Load balancers and target groups:** No project resources found.
- **NAT gateways:** None remaining.
- **Elastic IP addresses:** None remaining.
- **PetClinic-tagged EBS volumes:** None remaining.
- **ECR repositories:** No project repositories found.
- **PetClinic-tagged EC2 instances:** Three records found, all terminated.
- **Manual Prometheus EBS snapshot:** Deleted.
- **Terraform managed state:** Empty.


![Screenshot](screenshots/A8-1-Evidence.png)

![Screenshot](screenshots/A8-1-Evidence2.png)

![Screenshot](screenshots/A8-2-ALB-petclinic.png)

![Screenshot](screenshots/A8-2-EC2-petclinic.png)

![Screenshot](screenshots/A8-2-ECR-petclinic.png)

![Screenshot](screenshots/A8-2-EKS-petclinic-dev.png)

![Screenshot](screenshots/A8-2-RDS-petclinic.png)

![Screenshot](screenshots/A8-2-Route53-petclinic.png)

![Screenshot](screenshots/A8-2-Volumes-petclinic.png)

![Screenshot](screenshots/A8-2-VPC-petclinic.png)


**Did any project resources remain?** If yes, list them, explain why they remain, whether they could incur charges, and when you will remove them. Otherwise, state that no project resources remain.

Yes. A few supporting resources were intentionally retained:

1. **S3 Terraform state bucket:** Retained to preserve Terraform state history and support future deployments. Versioning is enabled.
2. **DynamoDB Terraform lock table:** Retained for Terraform state locking.
3. **AWS Spot service-linked IAM role:** Retained for potential future EC2 Spot operations.
4. **GitHub Actions OIDC identity provider:** Retained for secure AWS authentication from GitHub Actions without long-lived credentials.

The S3 bucket and DynamoDB table may incur small storage and request charges. The IAM role and OIDC identity provider do not normally incur direct charges.

The retained resources will be reviewed before the next deployment. And can be deleted after my project has been reviewed.

**Conclusion**

The approved Terraform cleanup successfully destroyed all 96 resources in the plan. The main PetClinic infrastructure was removed, while selected supporting resources were retained intentionally for future use and state preservation.

---

## Task A9 — Personal Reflection

### Goal

Reflect on your individual project, technical decisions, and experience using Claude Code.

### Reflection Questions

Answer each question briefly in your own words.

#### 1. What was the most challenging part of deploying your platform to your selected cloud platform, and how did you handle it?

One of the most challenging parts of deploying my platform to AWS was managing capacity and maintaining the availability of my Amazon EKS cluster. During deployment, two of the three worker nodes running `t4g.small` instances became NotReady, while the remaining node reached its pod capacity. As a result, Prometheus and the Argo CD application controller remained Pending because the cluster could not schedule them.

I investigated the issue by checking the Kubernetes node and pod status and reviewing the Terraform configuration with the assistance of Claude Code. Based on the investigation, insufficient worker-node capacity was identified as the likely cause. I upgraded the worker nodes from `t4g.small` to `t4g.medium` through Terraform. Although replacing the node group resulted in approximately 19 minutes of downtime, the cluster recovered successfully.

I subsequently verified that all three worker nodes were Ready and that all 36 observed pods were Running, with no Pending or unready workloads. This experience strengthened my understanding of Kubernetes resource capacity, infrastructure troubleshooting, Terraform and the importance of validating changes after deployment.

#### 2. What belongs in your platform repository, and how is it different from the application repository?

My platform repository contains the infrastructure and deployment configurations required to provision, manage and operate the application platform. This includes Terraform configurations for AWS resources, Kubernetes manifests, Helm configurations, CI/CD pipeline definitions, monitoring and observability configurations, security settings and supporting documentation.

The application repository contains the Spring Petclinic application source code, including its microservices, application logic and related development files.

The main difference is that the application repository focuses on building and maintaining the software, while the platform repository focuses on providing the infrastructure, automation, deployment processes and operational tools needed to run that software. Keeping them separate makes the platform easier to manage, maintain and reuse without unnecessarily modifying the application source code.

#### 3. How did Claude Code help you, and which decisions did you make yourself?

I used Claude Code as an AI-assisted development tool throughout the project. It helped me create and review Terraform configurations, Kubernetes manifests, deployment workflows and supporting documentation. It also assisted with troubleshooting infrastructure and deployment issues, explaining errors, suggesting solutions and validating configurations.

During the EKS capacity issue, Claude Code helped investigate why two worker nodes became NotReady, reviewed the Terraform configuration and recommended upgrading the worker nodes from `t4g.small` to `t4g.medium`. I reviewed the recommendations, considered their impact, approved the changes and verified the results after implementation.

I remained responsible for the architecture, technical decisions, reviewing suggested changes, approving infrastructure updates and confirming that the deployed application and platform worked as expected. Claude Code accelerated my work, but I maintained oversight of the implementation.

#### 4. How did you verify that the application worked beyond checking that the Kubernetes pods were running?

I verified the deployed Spring Petclinic application through functional testing rather than relying only on Kubernetes pod status. I accessed the application homepage and tested the Owners section, viewed individual pet details, checked visit history, added a new visit and accessed the Veterinarians section.

These tests confirmed that the application was accessible and that its key user-facing features were working as expected. This helped me validate the application from an end-user perspective, beyond simply confirming that the Kubernetes workloads were running.

#### 5. How did you manage secrets, control network access, and provide configuration to the application?

I implemented security measures to protect sensitive information, control access and manage application configuration across the platform. I used AWS IAM roles and permissions to control access to cloud resources and Kubernetes Secrets to manage sensitive application information.

Database credentials were stored in AWS Secrets Manager and synchronised into the Kubernetes cluster using External Secrets Operator. Application settings were provided through Config Server and Helm values, allowing configuration to be managed separately from the application code.

I also used AWS security groups and Kubernetes networking configurations to control communication between resources and restrict access to the required services and endpoints. HTTPS/TLS certificates were configured to secure application traffic. These measures helped improve the security, access control and reliability of the platform.

#### 6. What would you improve before using this platform for a real production workload, and why?

Before using this platform for a real production workload, I would improve its availability, scalability, data protection and security.

I would run multiple replicas of critical services with autoscaling and Pod Disruption Budgets, and use a Multi-AZ RDS database to reduce the risk of downtime caused by individual failures. I would also increase database backup retention, maintain final snapshots and enable deletion protection to reduce the risk of data loss.

Additionally, I would give the application its own database user with limited permissions instead of using the master database user, and require TLS for database connections. I would improve monitoring and alerting to detect infrastructure and application issues earlier. Finally, I would review node capacity and collect node and kubelet logs so that capacity problems can be detected early and their causes properly investigated.

These improvements would make the platform more resilient, secure, scalable and reliable for production workloads.

---

## Task A10 — LinkedIn Post — Individual Cloud Deployment

### Goal

Publish a separate LinkedIn post sharing your individual cloud deployment, what you learned, and how you used Claude Code.

### Post Requirements

Write the post in your own words. Suggested length: **150–300 words**.

Include:

- What you personally built and deployed to AWS or Azure using Kubernetes.
- The main tools used and any architecture decision you want to highlight.
- How you used Claude Code and verified its work.
- A challenge you resolved or a technical lesson you learned.
- A screenshot of your working application.
- Your platform architecture diagram.
- Your individual platform repository link and application URL.
- Tags for Pravin Mishra and your co-mentors.

If you removed the cloud resources after verification, mention that the deployment was cleaned up.

Include these hashtags and add **#AWS** or **#Azure** for your selected cloud platform:

**#DMIByPravinMishra #DevOps #AgenticAI**

### Required Credit Note

Add the following at the end of your post. Replace `YOUR-GITHUB-USERNAME` with your GitHub username and tag Pravin Mishra using LinkedIn’s tagging feature.

**P.S. This post is part of the DevOps Micro Internship (DMI) with Agentic AI — Cohort 3 — by [Pravin Mishra](https://www.linkedin.com/in/pravin-mishra-aws-trainer/). My graded progress is public: https://dmi.pravinmishra.com/s/YOUR-GITHUB-USERNAME.html · Start your DevOps journey: https://dmi.pravinmishra.com/?utm_source=student&utm_medium=ps-linkedin&utm_campaign=cohort3**

**Interested in joining DMI Cohort 4?** Join the waiting list to receive program details and next steps: [https://docs.google.com/forms/d/e/1FAIpQLSdJTrzJi33PvpccoAiPOaN2RuYpPEk_ltzRQsEqM6YbkYEBCg/viewform](https://docs.google.com/forms/d/e/1FAIpQLSdJTrzJi33PvpccoAiPOaN2RuYpPEk_ltzRQsEqM6YbkYEBCg/viewform)

### Evidence

#### LinkedIn Post URL

Paste your published LinkedIn post URL here:

https://www.linkedin.com/posts/anthonia-akwuohia-5b00681b0_dmibypravinmishra-devops-agenticai-ugcPost-7539713596587565056-rrkn/?utm_source=share&utm_medium=member_desktop&rcm=ACoAADEhX1QBTHiW-kQPmKjn3MVixQzj4IzJO1Q

---

#### Screenshot A10-1 — Published LinkedIn Post

Add a screenshot showing your published caption, project image, and required credit note. Use additional screenshots if the full post does not fit in one image.

![Screenshot](screenshots/LinkedInPostImage.png)

![Screenshot](screenshots/LinkedInPostImage2.png)

---

## Task A11 — Blog — Individual Cloud Deployment

### Goal

Publish a technical walkthrough explaining your individual cloud deployment, architecture decisions, and experience using Claude Code.

### Blog Requirements

Write the blog in your own words. Suggested length: **700–1,200 words**.

Include:

- An overview of Spring Petclinic and the purpose of your platform repository.
- Your AWS or Azure architecture diagram and the prerequisites for deployment.
- Any significant architecture changes, why you made them, and their trade-offs.
- Infrastructure provisioning and Kubernetes deployment steps, with relevant commands and configuration examples.
- How you used Claude Code, reviewed its recommendations, and verified the results.
- Screenshots of the working application, functionality checks, and monitoring results.
- A challenge you resolved and what you learned.
- How you cleaned up cloud resources and checked for remaining costs.
- Your individual platform repository link and application URL, if publicly accessible.

### Required Credit Note

Add the following at the end of your blog. Replace `YOUR-GITHUB-USERNAME` with your GitHub username.

**P.S. This post is part of the DevOps Micro Internship (DMI) with Agentic AI — Cohort 3 — by [Pravin Mishra](https://www.linkedin.com/in/pravin-mishra-aws-trainer/). My graded progress is public: https://dmi.pravinmishra.com/s/YOUR-GITHUB-USERNAME.html · Start your DevOps journey: https://dmi.pravinmishra.com/?utm_source=student&utm_medium=ps-blog&utm_campaign=cohort3**

**Interested in joining DMI Cohort 4?** Join the waiting list to receive program details and next steps: [https://docs.google.com/forms/d/e/1FAIpQLSdJTrzJi33PvpccoAiPOaN2RuYpPEk_ltzRQsEqM6YbkYEBCg/viewform](https://docs.google.com/forms/d/e/1FAIpQLSdJTrzJi33PvpccoAiPOaN2RuYpPEk_ltzRQsEqM6YbkYEBCg/viewform)

### Evidence

**Blog platform:** Medium

**Blog title:** Building and Deploying Spring Petclinic on AWS EKS: My DevOps Journey with Terraform and Claude Code


#### Published Blog URL

Paste your published blog URL here:

https://medium.com/@anthoniaakwuohia/building-and-deploying-spring-petclinic-on-aws-eks-my-devops-journey-with-terraform-and-claude-e9b0e9f6aa9d?sharedUserId=anthoniaakwuohia

Ensure that the published blog and its images can be viewed by the submission reviewer.

---

## Submission Instructions

- Complete Tasks A1–A11.

- Submit one completed Markdown document per student through the assignment submission GitHub repository, following the cohort folder and filename instructions.

- Include all requested screenshots, answers, architecture diagrams, repository links, presentation slides, and presentation recording.

- Include **LinkedIn post URL and blog URL** for the ndividual project.

- Add the required credit note. Replace `YOUR-GITHUB-USERNAME` with your GitHub username.

- Store screenshots in an accessible evidence folder and use working image links.

- Review all screenshots, logs, and files for credentials and sensitive information before submitting.

## Completion Checklist

### Part A — Individual Project

- [ ] My individual platform repository, cloud region, deployment date, cloud services, and application URL are recorded.

- [ ] My architecture diagram, repository structure screenshot, and architecture decisions or no-change statement are included.

- [ ] Claude Code evidence shows my own workflow, review, and verification.

- [ ] Cloud provisioning, application deployment, and Kubernetes pod status screenshots are included.

- [ ] Homepage, owners, pet details, visit history, newly added visit, and veterinarians checks are complete.

- [ ] Service discovery, application health, metrics, dashboard, and tracing evidence and explanations are included.

- [ ] Troubleshooting or validation evidence is included.

- [ ] Cleanup evidence and any remaining resources are documented.

- [ ] All personal reflection questions are answered.

- [ ] My individual-project LinkedIn post is published, with its URL and screenshot included.

- [ ] My individual-project blog is published and linked.

### Document Quality

- [ ] Application code was not modified; platform changes are in the platform repositories.

- [ ] All response placeholders have been replaced.

- [ ] Screenshots are readable, labelled, and accessible.

- [ ] Repository links, presentation links, published posts, and images are accessible to reviewers.

- [ ] Both LinkedIn posts and both blogs include the required credit note.

- [ ] My GitHub username is correctly inserted in each graded-progress URL.

- [ ] No credentials, secrets, or sensitive information are exposed.

- [ ] I have completed the submission requirements and explained significant architecture decisions or changes.

## Student Declaration

I confirm that this submission accurately represents my individual deployment. I have documented my use of Claude Code, reviewed its outputs, and can explain the platform configuration, technical decisions, and verification evidence submitted.

**Full name:** Anthonia Akwuohia  

**Date:** 18 December 2026

---

## 📌 About DMI & CloudAdvisory

DevOps Micro Internship (DMI) is a project-based DevOps program run by Pravin Mishra (The CloudAdvisory) focused on real-world execution, systems thinking, and career readiness.

It helps learners build strong DevOps foundations with hands-on experience.

---

## 📌 Resources

- 🌐 DMI Official Website: https://dmi.pravinmishra.com?utm_source=github&utm_medium=readme  
- 🎓 University: https://university.pravinmishra.com?utm_source=github&utm_medium=readme  
- 💬 Discord Community: https://discord.pravinmishra.com?utm_source=github&utm_medium=readme  
- 📝 Blog: https://dmi.pravinmishra.com/blog?utm_source=github&utm_medium=readme  
- ▶️ YouTube Playlist: https://www.youtube.com/playlist?list=PLFeSNDtI4Cho  
- 🔗 Pravin Mishra (LinkedIn): https://www.linkedin.com/in/pravin-mishra-aws-trainer/  
- 🏢 CloudAdvisory (LinkedIn): https://www.linkedin.com/company/thecloudadvisory/

---

*This submission is part of DevOps Micro Internship (DMI) — Agentic AI Track.*
