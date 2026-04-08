# ansible-aws-static-deploy

![Ansible](https://img.shields.io/badge/Ansible-EE0000?style=flat&logo=ansible&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat&logo=amazonaws&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![Apache](https://img.shields.io/badge/Apache-D22128?style=flat&logo=apache&logoColor=white)
![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)

An end-to-end Ansible automation project that provisions AWS infrastructure from scratch and deploys a static website — in a single command. No manual console steps, no pre-existing infrastructure required.

---

## Architecture & Execution Flow

```mermaid
flowchart TD
    A([deploy.yml]) --> B[aws.yml]
    A --> C[webserver.yaml]

    subgraph AWS Provisioning - aws.yml
        B --> B1[Create VPC\n10.15.0.0/16]
        B1 --> B2[Create Public Subnet\n10.15.0.0/28]
        B1 --> B3[Create Private Subnet\n10.15.0.16/28]
        B2 --> B4[Attach Internet Gateway]
        B4 --> B5[Configure Route Table\n0.0.0.0/0 and ::/0]
        B5 --> B6[Create Security Group\nSSH 22 / HTTP 80 / HTTPS 443]
        B6 --> B7[Launch 1 x EC2 t2.micro\nUbuntu 22.04 LTS]
        B7 --> B8[Add IPs to in-memory\nInventory Group: aws]
        B8 --> B9[Wait for SSH]
    end

    subgraph Web Server Configuration - webserver.yaml
        C --> C1[apt update + install\nApache2, unzip, wget]
        C1 --> C2[Create /var/www/web\nwww-data ownership]
        C2 --> C3[Download and unzip\nsite template]
        C3 --> C4[Copy content to\n/var/www/web]
        C4 --> C5[Configure UFW\nAllow 22 and 80]
        C5 --> C6[Update Apache vhost\nDocumentRoot to /var/www/web]
        C6 --> C7[Restart Apache2]
        C7 --> C8[Verify HTTP\nGET http://127.0.0.1]
    end

    B9 --> C
```

---

## What This Project Demonstrates

- **Infrastructure as Code** — Full VPC stack built and torn down via Ansible, with zero manual steps
- **Dynamic inventory** — EC2 IPs are registered at runtime using `add_host`; no static inventory file needed
- **Idempotent design** — All tasks use `state: present/absent`; safe to run multiple times
- **Separation of concerns** — Infrastructure provisioning and application configuration are decoupled into independent playbooks
- **Teardown automation** — `destroy.yml` cleanly removes all created resources in dependency order

---

## Project Structure

```
.
├── deploy.yml          # Entry point — runs aws.yml then webserver.yaml in sequence
├── aws.yml             # Provisions VPC, subnets, IGW, route table, SG, and EC2 instances
├── webserver.yaml      # Installs Apache2, deploys static content, configures firewall
├── destroy.yml         # Tears down all AWS resources created by aws.yml
├── vars.yml            # All configurable variables (region, AMI, ports, tags, CIDRs)
└── inventory.ini       # Static inventory placeholder (hosts populated dynamically at runtime)
```

---

## Prerequisites

| Requirement | Version / Notes |
|---|---|
| Ansible | Full `ansible` package recommended (not `ansible-core`) |
| Python | 3.8+ |
| boto3 / botocore | 1.35.0+ — install in a virtual environment (see Setup) |
| `amazon.aws` collection | Install via `ansible-galaxy` |
| `community.general` collection | Required for UFW management |
| AWS CLI | Configured with EC2 and VPC permissions |
| EC2 key pair | Pre-created in your target region; `.pem` file accessible locally |

**Required IAM permissions:** `ec2:*` scoped to VPC, subnet, IGW, route table, security group, and instance actions.

---

## Setup

### 1. Clone the repository

```bash
git clone https://github.com/iykay-47/ansible-aws-static-deploy.git
cd ansible-aws-static-deploy
```

### 2. Create a Python virtual environment

Newer Ubuntu/Debian systems block system-wide pip installs. Use a venv:

```bash
python3 -m venv ~/ansible-venv
source ~/ansible-venv/bin/activate
pip install --upgrade boto3 botocore packaging
```

### 3. Install required Ansible collections

```bash
ansible-galaxy collection install amazon.aws community.general
```

### 4. Configure ansible.cfg

Create `ansible.cfg` in the project root:

```ini
[defaults]
interpreter_python = /home/<your-user>/ansible-venv/bin/python3
deprecation_warnings = False
```

### 5. Export AWS credentials

```bash
export AWS_ACCESS_KEY_ID=your-access-key
export AWS_SECRET_ACCESS_KEY=your-secret-key
export AWS_DEFAULT_REGION=us-east-2
```

Or use a named profile:

```bash
export AWS_PROFILE=your-profile-name
```

### 6. Update vars.yml

```yaml
region: us-east-2
access_key: your-ec2-keypair-name       # Key pair name in AWS
ami_id: ami-0f5fcdfbd140e4ab7           # Ubuntu 22.04 LTS — update if changing region
```

> If you change region, find the matching Ubuntu AMI at [Ubuntu AMI Locator](https://cloud-images.ubuntu.com/locator/ec2/).

---

## Usage

### Deploy everything (infrastructure + web server)

```bash
ansible-playbook deploy.yml
```
![alt text](snapshots/01.png)


This runs `aws.yml` then `webserver.yaml` in sequence. On completion, the public IP addresses of both instances are printed to stdout. Open any of them on port 80 to verify the deployment.

![alt text](snapshots/02.png)


### Run playbooks individually

```bash
# Infrastructure provisioning only
ansible-playbook aws.yml

# Web server configuration only (requires hosts already in inventory)
ansible-playbook -i inventory.ini webserver.yaml
```

### Tear down all resources
First get the instance ids from your aws console or by running the aws script.

If problems inrunning script, remeber to make script executable

```bash
chmod +x .awsi_info.sh
```

![alt text](snapshots/04.png)
![alt text](snapshots/03.png)

```bash
ansible-playbook destroy.yml
```

Removes instances, security groups, route tables, IGW, subnets, and the VPC — in dependency order.
![alt text](snapshots/05.png)
---

## Configuration Reference

All variables are centralised in `vars.yml`:

| Variable | Default | Description |
|---|---|---|
| `region` | `us-east-2` | AWS region |
| `ami_id` | `ami-0f5fcdfbd140e4ab7` | Ubuntu 22.04 LTS AMI ID |
| `access_key` | — | EC2 key pair name |
| `public_subnet_cidr` | `10.15.0.0/28` | Public subnet CIDR |
| `private_subnet_cidr` | `10.15.0.16/28` | Private subnet CIDR |
| `ports` | `[22, 80, 443]` | Security group ingress ports |
| `main_tags` | `Managed_by, Environment, Stack` | Tags applied to all resources |
| `instance_ids` | — | Used by `destroy.yml` to target specific instances |

---

## Static Web Content

By default, `webserver.yaml` downloads a placeholder HTML template. Replace the `src` in the `unarchive` task with your own content:

```yaml
- name: unzip
  ansible.builtin.unarchive:
    src: https://your-host.com/your-site.zip   # Replace this URL
    dest: /tmp/web/
    remote_src: yes
```

Any valid `index.html` placed at `/var/www/web/` will be served by Apache on port 80.

---

## Notes

- One EC2 instance (`t2.micro`) are launched by default. Adjust `count` in `aws.yml` to change this.
- `StrictHostKeyChecking` is disabled to allow immediate SSH to new instances. Enable host key verification for production use.
- Standard AWS EC2 costs apply. Run `destroy.yml` when done to avoid unnecessary charges.

---
