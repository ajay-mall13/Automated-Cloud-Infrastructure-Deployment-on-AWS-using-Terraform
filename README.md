# 🚀 Automated Cloud Infrastructure Deployment on AWS using Terraform

![Terraform](https://img.shields.io/badge/Terraform-v1.x-7B42BC?style=for-the-badge&logo=terraform)
![AWS](https://img.shields.io/badge/AWS-Cloud-FF9900?style=for-the-badge&logo=amazonaws)
![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)

> Yeh project **Terraform** ka use karke AWS par **multi-environment** (Dev, Staging, Production) cloud infrastructure automatically deploy karta hai.

---

## 📋 Table of Contents

1. [Project Overview](#-project-overview)
2. [Architecture Diagram](#-architecture-diagram)
3. [Project Structure](#-project-structure)
4. [AWS Resources Created](#-aws-resources-created)
5. [Prerequisites](#-prerequisites)
6. [Variables Explained](#-variables-explained)
7. [Step-by-Step Setup Guide](#-step-by-step-setup-guide)
8. [Environments](#-environments)
9. [Outputs](#-outputs)
10. [Cleanup](#-cleanup)

---

## 📖 Project Overview

Is project mein hum **Terraform Modules** ka use karke ek reusable infrastructure template banate hain jo teen environments mein deploy hoti hai:

| Environment | Purpose | Instances | Type |
|---|---|---|---|
| **dev** | Development testing | 2 | t2.micro |
| **stg** | Staging / QA | 2 | t2.small |
| **prd** | Production | 3 | t2.micro |

Har environment mein automatically create hote hain:
- ✅ EC2 Instances (with SSH key)
- ✅ Security Group (ports 22, 80, 443)
- ✅ S3 Bucket
- ✅ DynamoDB Table

---

## 🏗️ Architecture Diagram

```
┌─────────────────────────────────────────────────────┐
│                    AWS Cloud (eu-west-1)             │
│                                                     │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐ │
│  │  dev-infra  │  │  stg-infra  │  │  prd-infra  │ │
│  │             │  │             │  │             │ │
│  │ 2x EC2      │  │ 2x EC2      │  │ 3x EC2      │ │
│  │ t2.micro    │  │ t2.small    │  │ t2.micro    │ │
│  │ SG (22/80)  │  │ SG (22/80)  │  │ SG (22/80)  │ │
│  │ S3 Bucket   │  │ S3 Bucket   │  │ S3 Bucket   │ │
│  │ DynamoDB    │  │ DynamoDB    │  │ DynamoDB    │ │
│  └─────────────┘  └─────────────┘  └─────────────┘ │
└─────────────────────────────────────────────────────┘
         ↑
    Managed by Terraform Modules (./infra)
```

---

## 📁 Project Structure

```
Automated-Cloud-Infrastructure-Deployment-on-AWS-using-Terraform/
│
├── main.tf            # Root module - teen environments define karta hai
├── providers.tf       # AWS provider aur region configure karta hai
├── terraform.tf       # Terraform version aur required providers
├── terra-key.pub      # SSH public key for EC2 access
│
└── infra/             # Reusable Terraform Module
    ├── ec2.tf         # EC2, Security Group, Key Pair resources
    ├── bucket.tf      # S3 Bucket resource
    ├── dynmo.tf       # DynamoDB Table resource
    ├── variable.tf    # Module ke input variables
    └── output.tf      # EC2 public IPs output karta hai
```

---

## ☁️ AWS Resources Created

### 1. 🔑 Key Pair (`aws_key_pair`)
- **Kya karta hai:** EC2 instances mein SSH login ke liye public key upload karta hai.
- **Key name format:** `{env}-terra-automate-key` (e.g., `dev-terra-automate-key`)

### 2. 🛡️ Security Group (`aws_security_group`)
- **Kya karta hai:** EC2 instances ke liye firewall rules set karta hai.
- **Inbound (Ingress) Rules:**
  - Port **22** (SSH) — remote login ke liye
  - Port **80** (HTTP) — web traffic ke liye
  - Port **443** (HTTPS) — secure web traffic ke liye
- **Outbound (Egress):** Sab kuch allow hai

### 3. 💻 EC2 Instances (`aws_instance`)
- **Kya karta hai:** Virtual machines (servers) create karta hai AWS par.
- `count` variable se multiple instances ek saath ban jaate hain
- **Root disk:** 10 GB `gp3` type ka EBS volume
- **Tags:** environment aur naam se identify hota hai

### 4. 🗄️ S3 Bucket (`aws_s3_bucket`)
- **Kya karta hai:** Object storage bucket create karta hai (files, backups, logs store karne ke liye).
- **Name format:** `{env}-tws-junoon-app-bucket`

### 5. 📊 DynamoDB Table (`aws_dynamodb_table`)
- **Kya karta hai:** NoSQL database table create karta hai.
- **Billing:** PAY_PER_REQUEST (sirf use ke hisaab se charge hoga)
- **Primary Key:** `userID` (String type)

---

## ✅ Prerequisites

Shuru karne se pehle yeh cheezein install aur configure karein:

### 1. Terraform Install Karein
```bash
# Windows (Chocolatey)
choco install terraform

# Ya official site se download karein:
# https://developer.hashicorp.com/terraform/downloads
```

### 2. AWS CLI Install aur Configure Karein
```bash
# AWS CLI install karein
# https://aws.amazon.com/cli/

# AWS credentials configure karein
aws configure
# Enter karein:
#   AWS Access Key ID: [apni key yahan]
#   AWS Secret Access Key: [apna secret yahan]
#   Default region name: eu-west-1
#   Default output format: json
```

### 3. SSH Key Pair Generate Karein
```bash
# terra-key naam se key pair generate karein
ssh-keygen -t rsa -b 4096 -f terra-key

# Yeh do files banengi:
# terra-key      (private key - kabhi share mat karo!)
# terra-key.pub  (public key - project mein use hoti hai)
```

> ⚠️ **Important:** `terra-key.pub` file project ke root folder mein honi chahiye.

---

## 🔧 Variables Explained

Yeh variables `infra/variable.tf` mein defined hain aur `main.tf` se pass hote hain:

| Variable | Type | Description | Example |
|---|---|---|---|
| `env` | string | Environment ka naam | `dev`, `stg`, `prd` |
| `instance_type` | string | EC2 instance ka type | `t2.micro`, `t2.small` |
| `instance_count` | number | Kitne EC2 instances chahiye | `2`, `3` |
| `ami` | string | EC2 ka Amazon Machine Image ID | `ami-0d64bb532e0502c46` |
| `volume_size` | number | Root disk ka size (GB mein) | `10` |

---

## 🚀 Step-by-Step Setup Guide

### Step 1: Repository Clone Karein
```bash
git clone https://github.com/ajay-mall13/Automated-Cloud-Infrastructure-Deployment-on-AWS-using-Terraform.git
cd Automated-Cloud-Infrastructure-Deployment-on-AWS-using-Terraform
```

---

### Step 2: SSH Key Place Karein
Apni `terra-key.pub` file project root mein already rakhi hui honi chahiye.
```bash
# Check karein ki file exist karto hai
ls terra-key.pub
```

---

### Step 3: Terraform Initialize Karein
```bash
terraform init
```
**Kya hota hai:**
- Required providers (AWS) download hote hain
- `.terraform` folder aur `.terraform.lock.hcl` file create hoti hai
- Module (`./infra`) initialize hota hai

**Expected Output:**
```
Initializing modules...
Initializing provider plugins...
- Finding hashicorp/aws versions matching "5.80.0"...
- Installing hashicorp/aws v5.80.0...
Terraform has been successfully initialized!
```

---

### Step 4: Plan Dekhen (Dry Run)
```bash
terraform plan
```
**Kya hota hai:**
- Terraform calculate karta hai ki kya-kya resources create/modify/delete honge
- Koi bhi actual change **nahi** hota is step mein
- Aap dekh sakte ho kitne resources banenge

**Expected Output:**
```
Plan: 21 to add, 0 to change, 0 to destroy.
# (7 resources × 3 environments)
```

---

### Step 5: Infrastructure Deploy Karein
```bash
terraform apply
```
Ya bina confirmation ke:
```bash
terraform apply -auto-approve
```
**Kya hota hai:**
- Terraform AWS par sab resources actually create karta hai
- Dev, Stg, Prd teeno environments ek saath deploy ho jaati hain
- `terraform.tfstate` file save hoti hai (state tracking ke liye)

**Expected Output:**
```
Apply complete! Resources: 21 added, 0 changed, 0 destroyed.

Outputs:
dev_infra_ec2_public_ips = ["x.x.x.x", "x.x.x.x"]
stg_infra_ec2_public_ips = ["x.x.x.x", "x.x.x.x"]
prd_infra_ec2_public_ips = ["x.x.x.x", "x.x.x.x", "x.x.x.x"]
```

---

### Step 6: EC2 mein SSH Karein
Output mein jo IP mile, us par SSH karein:
```bash
ssh -i terra-key ec2-user@<public-ip>
```

---

### Step 7: Output Dobara Dekhein
```bash
terraform output
```

---

## 🌍 Environments

### Development (`dev`)
```hcl
module "dev-infra" {
    source         = "./infra"
    env            = "dev"
    instance_count = 2
    instance_type  = "t2.micro"    # Sabse chhota, cheapest
    ami            = "ami-0d64bb532e0502c46"
    volume_size    = 10
}
```

### Staging (`stg`)
```hcl
module "stg-infra" {
    source         = "./infra"
    env            = "stg"
    instance_count = 2
    instance_type  = "t2.small"    # Thoda bada, production jaisi testing ke liye
    ami            = "ami-0d64bb532e0502c46"
    volume_size    = 10
}
```

### Production (`prd`)
```hcl
module "prd-infra" {
    source         = "./infra"
    env            = "prd"
    instance_count = 3             # Zyada instances for high availability
    instance_type  = "t2.micro"
    ami            = "ami-0d64bb532e0502c46"
    volume_size    = 10
}
```

---

## 📤 Outputs

Deploy hone ke baad yeh outputs milenge:

| Output | Description |
|---|---|
| `dev_infra_ec2_public_ips` | Dev environment ke EC2 instances ke public IPs |
| `stg_infra_ec2_public_ips` | Stg environment ke EC2 instances ke public IPs |
| `prd_infra_ec2_public_ips` | Prd environment ke EC2 instances ke public IPs |

---

## 🗑️ Cleanup (Resources Delete Karein)

Jab kaam ho jaye, sab AWS resources delete karne ke liye:
```bash
terraform destroy
```
Ya bina confirmation ke:
```bash
terraform destroy -auto-approve
```

> ⚠️ **Warning:** Yeh command sab kuch delete kar deta hai — EC2, S3, DynamoDB sab. Dhyan se use karein production mein!

---

## 🔄 Terraform Workflow Summary

```
terraform init     →  Providers & modules download karo
      ↓
terraform plan     →  Check karo kya banega (dry run)
      ↓
terraform apply    →  Actually AWS par deploy karo
      ↓
terraform output   →  IPs aur outputs dekho
      ↓
terraform destroy  →  Sab delete karo (cleanup)
```

---

## 👨‍💻 Author

**Ajay** — [@ajay-mall13](https://github.com/ajay-mall13)

---

## 📄 License

This project is licensed under the MIT License.
