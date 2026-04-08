# ansible-aws-static-deploy

An Ansible project that provisions AWS infrastructure and deploys a static website to EC2 in a single command. The project handles VPC creation, security groups, EC2 instance provisioning, Apache2 installation, firewall configuration, and content deployment — fully automated from a local machine to a live web server.

---

## Overview

Running the entry-point playbook (`deploy.yml`) executes two playbooks in sequence:

**`aws.yml` — Infrastructure provisioning**
- Creates a VPC with public and private subnets
- Attaches an Internet Gateway and configures a route table for public internet access
- Creates a security group allowing SSH (22), HTTP (80), and HTTPS (443)
- Launches two EC2 instances into the public subnet and waits for SSH to become available
- Dynamically adds the new instances to the in-memory inventory under the `aws` group

**`webserver.yaml` — Web server configuration**
- Updates system packages and installs Apache2, `unzip`, and `wget`
- Creates a dedicated web root at `/var/www/web` with correct ownership
- Downloads and deploys static web content
- Configures the Apache virtual host to serve from `/var/www/web`
- Enables UFW and allows SSH and HTTP traffic
- Verifies the web server is responding on `http://127.0.0.1`

---

## Prerequisites

| Requirement | Notes |
|---|---|
| [Ansible](https://docs.ansible.com/ansible/latest/installation_guide/index.html) | Full `ansible` package recommended (not `ansible-core`) |
| [Python boto3 / botocore](https://boto3.amazonaws.com/v1/documentation/api/latest/guide/quickstart.html) | Required by the `amazon.aws` collection |
| AWS CLI | Configured with credentials that have EC2 and VPC permissions |
| AWS IAM permissions | `ec2:*`, `ec2:CreateVpc`, `ec2:CreateSubnet`, `ec2:CreateInternetGateway`, `ec2:CreateRouteTable`, `ec2:AuthorizeSecurityGroupIngress`, `ec2:RunInstances` |
| An existing EC2 key pair | Created in your target AWS region; `.pem` file accessible locally |
| Ubuntu-based source AMI | Tested with Ubuntu 22.04 LTS; update `ami_id` in `vars.yml` if needed |

**AWS credentials** must be available in your environment before running any playbook:

```bash
export AWS_ACCESS_KEY_ID=your-key
export AWS_SECRET_ACCESS_KEY=your-secret
export AWS_DEFAULT_REGION=us-east-2
```

Or use a named profile:

```bash
export AWS_PROFILE=your-profile-name
```

---

## Project Structure

```
.
├── deploy.yml          # Entry point — runs aws.yml then webserver.yaml
├── aws.yml             # Provisions VPC, subnets, security groups, and EC2 instances
├── webserver.yaml      # Installs and configures Apache2, deploys static content
├── vars.yml            # All configurable variables (region, AMI, ports, tags, etc.)
└── inventory.ini       # Placeholder static inventory (hosts added dynamically at runtime)
```

---

## Configuration

All user-specific values are centralised in `vars.yml`. Update this file before running the project.

```yaml
# vars.yml

region: us-east-2

key_name: your-key-pair-name               # Name of your EC2 key pair in AWS
key_file: ~/your-key-pair-name.pem         # Path to your local .pem file

ami_id: ami-0f5fcdfbd140e4ab7              # Ubuntu 22.04 LTS in us-east-2

main_tags:
  managed_by: ansible
  env: test
  stack: webserver

ports:
  - 22
  - 80
  - 443

access_key: your_key_name
```

> **Note:** The default AMI targets `us-east-2`. If you change region, update `ami_id` to a matching Ubuntu AMI ID. You can find current IDs on the [Ubuntu AMI Locator](https://cloud-images.ubuntu.com/locator/ec2/).

After updating `vars.yml`, reference the key variables in `aws.yml` under the `ec2_instance` task:

```yaml
key_name: "{{ key_name }}"
```

And in `aws.yml` under the `add_host` task:

```yaml
ansible_ssh_private_key_file: "{{ key_file }}"
```

---

## Inventory

`inventory.ini` is intentionally left as a placeholder. EC2 instances are added to the in-memory `aws` group dynamically during the `aws.yml` run using Ansible's `add_host` module. No manual inventory editing is required for a standard run.

If you want to run `webserver.yaml` against pre-existing hosts independently, populate `inventory.ini` with your target IPs:

```ini
[aws]
1.2.3.4 ansible_user=ubuntu ansible_ssh_private_key_file=~/your-key.pem
```

---

## Static Web Content

By default, `webserver.yaml` downloads a placeholder HTML template. Replace the download source in the `unarchive` task with your own content before running:

**From a URL (zip archive):**
```yaml
src: https://your-host.com/your-site.zip
```

**From a GitHub release:**
```yaml
src: https://github.com/your-org/your-repo/archive/refs/heads/main.zip
```

**From a local file** (add a `copy` provisioner before the `unarchive` task):
```yaml
- name: Copy local site archive
  ansible.builtin.copy:
    src: ./your-site.zip
    dest: /tmp/web/
```

Any valid `index.html` placed in `/var/www/web/` will be served by Apache on port 80.

---

## Usage

**1. Install required Ansible collections:**

```bash
ansible-galaxy collection install amazon.aws
```

The `community.general` collection (used for UFW management) is included with the full `ansible` package. If you installed `ansible-core` instead, install it separately:

```bash
ansible-galaxy collection install community.general
```

**2. Update `vars.yml`** with your key pair name, key file path, and AMI ID.

**3. Run the full deployment:**

```bash
ansible-playbook deploy.yml
```

**4. To run playbooks individually:**

```bash
# Infrastructure only
ansible-playbook aws.yml

# Web server configuration only (requires hosts already in inventory)
ansible-playbook -i inventory.ini webserver.yaml
```

On completion, Ansible will print the public IP addresses of the provisioned instances. Open any of them in a browser on port 80 to verify the deployment.

---

## Notes

- Two EC2 instances are launched by default. Adjust the `count` value in `aws.yml` under the `ec2_instance` task to change this.
- Standard AWS EC2 costs apply for any instances that remain running after the playbook completes. Terminate instances through the AWS Console or CLI when no longer needed.
- The `community.general.ufw` module is used for firewall management in `webserver.yaml`, which is the [current recommended approach](https://docs.ansible.com/projects/ansible/latest/collections/community/general/ufw_module.html) per the Ansible community documentation.
- `StrictHostKeyChecking` is disabled in `aws.yml` to allow immediate SSH access to newly provisioned instances. For production use, consider enabling host key verification after the first connection.

---

## License

MIT