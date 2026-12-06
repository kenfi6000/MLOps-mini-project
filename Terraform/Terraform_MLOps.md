# Terraform: A Practical MLOps Review

**Author:** Joel Gabriel Kenfack Mbogning  
**Language:** English  
**Date:** December 2, 2026  
**Email Address:** joel.kenfi@gmail.com

## 1. Executive summary

Terraform is an infrastructure-as-code (IaC) tool that lets teams define, provision, and manage cloud and platform resources using declarative configuration files. Instead of manually creating infrastructure through a cloud console, an MLOps team can describe networks, storage, compute, Kubernetes clusters, identities, and managed services as version-controlled code. Terraform compares the desired configuration with the current infrastructure and proposes a plan before applying changes. In an ML lifecycle, it provides a repeatable foundation for development, testing, and production environments, helping teams deploy consistent infrastructure for data pipelines, model training, model serving, and monitoring. Terraform manages infrastructure; it does not train, evaluate, or monitor models by itself.

## 2. Problem and MLOps role

Machine-learning systems depend on infrastructure that is often spread across multiple services: object storage for datasets and model artifacts, compute for training, managed databases or feature stores, container registries, Kubernetes clusters, networking, secrets, and monitoring services. Creating these resources manually can lead to configuration drift, inconsistent environments, undocumented dependencies, and difficult disaster recovery.

Terraform addresses this problem through declarative infrastructure as code. A team describes the resources it wants, selects a provider (for example, Azure, AWS, Google Cloud, or Kubernetes), and uses Terraform to plan and apply the required changes. The configuration can be reviewed in Git, tested in CI, and reused across environments through modules and variables.

| MLOps lifecycle stage | Terraform's contribution |
|---|---|
| Data and platform foundation | Provision object storage, databases, networks, identities, and access policies. |
| Experimentation | Create repeatable development and sandbox environments for notebooks and training jobs. |
| Training | Provision compute, storage, networking, and permissions required by training workloads. |
| Deployment | Create container registries, Kubernetes clusters, inference infrastructure, load balancers, and service identities. |
| Monitoring and governance | Provision monitoring workspaces, dashboards-related infrastructure, logging resources, and policy controls. |
| Operations | Review infrastructure changes, detect drift, reproduce environments, and manage controlled updates. |

Terraform is complementary to tools such as MLflow, Airflow, Kubeflow, Docker, and Kubernetes. Those tools manage experiments, workflows, containers, or workloads; Terraform provisions the infrastructure on which they run.

## 3. How it works in practice

### 3.1 Basic workflow

1. **Define infrastructure.** Write `.tf` files describing resources, variables, outputs, and provider configuration.
2. **Initialize.** Run `terraform init` to download the required provider plugins and configure the working directory.
3. **Validate and format.** Run `terraform fmt` and `terraform validate` to check formatting and configuration structure.
4. **Plan.** Run `terraform plan` to preview proposed infrastructure changes.
5. **Review.** Inspect the plan, ideally through a pull request and an automated policy/security check.
6. **Apply.** Run `terraform apply` to create or update resources after approval.
7. **Manage state.** Store Terraform state securely, with access control, encryption, locking where supported, and backups.

### 3.2 Example MLOps architecture

```text
             Git repository
          Terraform configuration
                    |
              CI/CD pipeline
          fmt -> validate -> plan
                    |
               Approval gate
                    |
               terraform apply
                    |
       +------------+-------------+
       |            |             |
       v            v             v
  Object storage  Compute      Kubernetes
  datasets and    training     inference
  model artifacts resources    services
       |            |             |
       +------------+-------------+
                    |
          Monitoring / logging
          identities / networking
```

Terraform provisions the platform resources. The ML application and its pipelines run on those resources and are generally deployed by separate application-delivery processes.

### 3.3 Example: AWS infrastructure for an ML project

The following simplified Terraform configuration provisions an S3 bucket for ML artifacts. It uses variables and enables versioning. The example is intentionally small; a production setup should also configure encryption, public-access blocking, lifecycle rules, least-privilege IAM policies, logging, and organization-specific naming.

```hcl
terraform {
  required_version = ">= 1.5.0"

  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }
}

provider "aws" {
  region = var.aws_region
}

variable "aws_region" {
  type    = string
  default = "ca-central-1"
}

variable "artifact_bucket_name" {
  type = string
}

resource "aws_s3_bucket" "ml_artifacts" {
  bucket = var.artifact_bucket_name

  tags = {
    Project     = "mlops-platform"
    Environment = "development"
    ManagedBy   = "Terraform"
  }
}

resource "aws_s3_bucket_versioning" "ml_artifacts" {
  bucket = aws_s3_bucket.ml_artifacts.id

  versioning_configuration {
    status = "Enabled"
  }
}

output "artifact_bucket" {
  value = aws_s3_bucket.ml_artifacts.bucket
}
```

Typical commands:

```bash
terraform init
terraform fmt -check
terraform validate
terraform plan -out=tfplan
terraform apply tfplan
```

The plan file should be handled securely because plans and state can contain sensitive values. Credentials should come from a secure identity mechanism or secrets manager, not be committed to Git.

### 3.4 State, modules, and environments

Terraform state maps configuration to real infrastructure objects. It is essential for Terraform to understand what it manages, but it can contain sensitive information. Teams should use a secure remote backend, restrict access, enable encryption and versioning, and use state locking when supported by the chosen backend.

Reusable modules help standardize common components such as an ML storage bucket, a training environment, or an inference service. Separate environment configurations and variables can support development, staging, and production. Teams should avoid sharing one mutable state file across unrelated environments or teams without a deliberate ownership and locking strategy.

## 4. Strengths and limitations

### Strengths

- **Reproducibility:** infrastructure can be recreated from reviewed configuration rather than manual console steps.
- **Version control and review:** changes can be peer-reviewed, audited, and linked to application releases.
- **Multi-provider ecosystem:** Terraform supports many cloud and platform providers, including AWS, Azure, Google Cloud, and Kubernetes.
- **Automation:** plans and applies can be integrated into CI/CD workflows with approval gates.
- **Reuse and consistency:** modules and variables reduce duplication across projects and environments.
- **Drift awareness:** refresh and plan operations help identify differences between configuration, state, and real infrastructure.

### Limitations and operational risks

- **State is sensitive and critical.** Loss, corruption, exposure, or concurrent modification of state can disrupt infrastructure management. Use secure remote state, backups, access controls, and locking.
- **Not all changes are harmless.** A plan may include resource replacement or deletion. Review destructive changes carefully and use approval gates.
- **Provider behavior varies.** Provider versions and cloud APIs can change; pin versions appropriately and test upgrades.
- **Secrets require special handling.** Marking a value as sensitive limits display in some outputs but does not automatically remove it from state. Avoid storing secrets directly in configuration or state where possible.
- **Terraform does not manage application logic.** It can provision a Kubernetes cluster or cloud service, but model code, data pipelines, container images, and model evaluation need their own tools and release processes.
- **Infrastructure drift can still occur.** Manual changes outside Terraform may create differences that require investigation and reconciliation.

A safe operating model uses least-privilege credentials, remote state, code review, automated validation, plan review, policy checks, and controlled applies. Production infrastructure should not be modified from an unreviewed local workstation.

## 5. Practical example: provisioning a churn-prediction platform

A telecom team wants to deploy a customer-churn model in three environments: development, staging, and production.

1. **Define reusable components.** Create Terraform modules for an artifact bucket, container registry, network, model-serving compute, and monitoring resources.
2. **Separate environments.** Use separate environment configurations and state backends so development changes cannot accidentally alter production.
3. **Automate review.** A pull request triggers formatting, validation, security checks, and `terraform plan`. The reviewer inspects whether resources will be created, updated, or destroyed.
4. **Provision infrastructure.** After approval, the pipeline applies the reviewed plan using a controlled deployment identity.
5. **Deploy ML workloads separately.** A model pipeline trains and evaluates the model, publishes an artifact and container image, and deploys the selected version to the provisioned serving platform.
6. **Update safely.** When capacity or architecture must change, the team modifies Terraform code, reviews the plan, applies it through CI/CD, and monitors the resulting service.

This separation is important: Terraform creates and maintains the infrastructure foundation, while ML and application delivery systems manage model artifacts, inference code, and releases.

## 6. Conclusion

I recommend Terraform for MLOps teams that need repeatable, auditable, and consistent infrastructure across cloud environments. It is particularly valuable when ML platforms use multiple services or environments and when infrastructure changes must be reviewed and automated. I would not use Terraform as a substitute for ML workflow orchestration, experiment tracking, model registries, or application deployment. Its role is to provision and manage the reliable infrastructure that those MLOps tools and workloads depend on.

## References

1. HashiCorp, “Terraform Overview,” https://developer.hashicorp.com/terraform/intro (accessed December 2, 2026).
2. HashiCorp, “Terraform CLI Documentation,” https://developer.hashicorp.com/terraform/cli (accessed December 2, 2026).
3. HashiCorp, “Terraform State,” https://developer.hashicorp.com/terraform/language/state (accessed December 2, 2026).
4. HashiCorp, “Backend Configuration,” https://developer.hashicorp.com/terraform/language/backend (accessed December 2, 2026).
5. HashiCorp, “Modules Overview,” https://developer.hashicorp.com/terraform/language/modules (accessed December 2, 2026).
6. HashiCorp AWS Provider Documentation, “aws_s3_bucket,” https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/s3_bucket (accessed December 2, 2026).
7. HashiCorp, “Sensitive Data in State,” https://developer.hashicorp.com/terraform/language/state/sensitive-data (accessed December 2, 2026).

## Disclosure

I used ChatGPT (OpenAI) as a generative AI assistant to help organize the report,prepare the illustrative Terraform configuration and architecture diagram. I reviewed and edited the content and references. I take responsibility for verifying the technical details, adapting the example to an actual implementation, and ensuring that the final submission reflects my understanding.
