# Terraform + Ansible — AWS Homelab DevOps

A hands-on DevOps lab that provisions a web infrastructure stack on Amazon Web Services (AWS) using Terraform and configures the compute instance with Ansible. It explores Infrastructure as Code (IaC), networking, managed databases, object storage, and configuration management.

## Architecture

```text
AWS (us-east-1)
└── VPC (10.0.0.0/16)
    ├── Public subnet (10.0.1.0/24) — us-east-1a
    │   ├── Ubuntu 22.04 EC2 instance (t3.micro)
    │   └── Internet Gateway
    ├── Private subnet A (10.0.2.0/24) — us-east-1a
    ├── Private subnet B (10.0.3.0/24) — us-east-1b
    │   └── RDS DB subnet group (spanning two availability zones)
    ├── RDS PostgreSQL 16 (db.t3.micro, private access)
    ├── EC2 security group — SSH (22) and HTTP (80)
    ├── RDS security group — PostgreSQL (5432) from EC2 only
    └── S3 bucket (private, versioned)
```

The database subnet group spans two availability zones; this does not imply a Multi-AZ database deployment.

After provisioning, Ansible configures the EC2 instance using these roles:

| Role | Purpose |
| --- | --- |
| `common` | Update packages and install essential tools and AWS CLI. |
| `docker` | Install Docker CE and add the user to the docker group. |
| `nginx` | Install Nginx and create a welcome page. |
| `s3_notify` | Generate a deployment log and upload it to S3. |

## Prerequisites

- [Terraform](https://developer.hashicorp.com/terraform/install) >= 1.0
- [Ansible](https://docs.ansible.com/ansible/latest/installation_guide/) >= 2.12
- [AWS CLI](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html), authenticated for the target account (e.g. `aws configure` or an appropriate profile).
- An SSH key pair (`~/.ssh/id_rsa` and `~/.ssh/id_rsa.pub` by default).
- An AWS account with appropriate EC2, VPC, S3 and RDS permissions.

## Getting started

### 1. Clone the repository

```bash
git clone https://github.com/Luckers1/Terraform-AWS.git
cd Terraform-AWS
```

### 2. Configure Terraform variables

```bash
cp terraform.tfvars.example terraform.tfvars
```

Edit the local variables file (region, bucket name, database password and other settings). The S3 bucket name must be globally unique. Never commit credentials or real environment configuration.

### 3. Review and provision AWS resources

```bash
terraform init
terraform plan
terraform apply
```

Review the plan before applying it; resources can incur charges. The outputs include the EC2 public IP, the RDS endpoint and the S3 bucket name. Allow time for RDS provisioning to complete.

### 4. Configure the Ansible inventory

```bash
cp ansible/inventory.ini.example ansible/inventory.ini
```

Replace the placeholder IP with the EC2 public IP from Terraform and verify SSH access.

### 5. Run Ansible

```bash
cd ansible
ansible-playbook -i inventory.ini playbook.yml
```

Ensure the deployment log upload has the required AWS permissions.

### 6. Clean up

```bash
cd ..
terraform destroy
```

Review the destruction plan, confirm only if you no longer need the resources, and check for retained database or bucket data and remaining billable resources.

## Repository structure

```text
.
├── main.tf                      # VPC, EC2, RDS, S3 and security groups
├── variables.tf                 # Input variables
├── outputs.tf                   # EC2 IP, RDS endpoint and S3 bucket
├── terraform.tfvars.example     # Example variables
├── .gitignore                    # Local state, variables and inventory exclusions
└── ansible/
    ├── playbook.yml              # Main playbook
    ├── inventory.ini.example     # Example inventory
    ├── group_vars/
    │   └── all.yml               # Global variables
    └── roles/
        ├── common/tasks/main.yml
        ├── docker/tasks/main.yml
        ├── nginx/
        │   ├── tasks/main.yml
        │   └── handlers/main.yml
        └── s3_notify/tasks/main.yml
```

## Technology stack

- Terraform (AWS provider ~> 5.0)
- Ansible
- Amazon VPC, EC2, RDS PostgreSQL 16 and S3
- Ubuntu 22.04 LTS
- Docker CE, Nginx and AWS CLI

## Security and scope

- Keep credentials, database passwords, SSH private keys, actual IPs and Terraform state out of Git. For production, use an encrypted remote state backend with appropriate state locking and access controls.
- RDS uses private subnets and permits database access from the EC2 security group only. S3 blocks public access.
- Restrict SSH ingress and review IAM permissions before any public deployment.
- This is a learning lab, not a production-ready reference architecture. The documentation describes the repository configuration; a current cloud deployment is not claimed.
