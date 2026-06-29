# Ansible Infrastructure Automation

Infrastructure automation using Ansible to configure EC2 servers, deploy applications, and set up monitoring — all from a single command. Demonstrates the separation between infrastructure provisioning (Terraform) and configuration management (Ansible).

## Architecture

```
Local Machine (WSL/Linux)
        │
        │ SSH
        ▼
AWS EC2 (Target Server)
        ├── setup.yml         → Install Docker, Python, packages
        ├── deploy-app.yml    → Deploy FastAPI app via Docker
        └── monitoring-setup.yml → Setup Prometheus + Grafana stack
```

## Playbooks

| Playbook | Description |
|----------|-------------|
| setup.yml | Install Docker, Python, git, system packages |
| deploy-app.yml | Build and deploy FastAPI app in Docker container |
| monitoring-setup.yml | Clone and start monitoring stack (Prometheus + Grafana) |

## Tech Stack
- **Ansible** - Configuration management and automation
- **AWS EC2** - Target server
- **Docker** - Application containerization
- **FastAPI** - Demo application
- **Prometheus + Grafana** - Monitoring stack

## Quick Start

```bash
# Install Ansible (WSL/Linux)
pip3 install ansible

# Clone repo
git clone https://github.com/IvanLuketic2002/ansible-automation.git
cd ansible-automation

# Copy SSH key
cp /path/to/key.pem ~/.ssh/key.pem
chmod 600 ~/.ssh/key.pem

# Update inventory with your server IP
nano inventory/hosts.ini

# Test connection
ansible monitoring -i inventory/hosts.ini -m ping

# Run playbooks
ansible-playbook -i inventory/hosts.ini playbooks/setup.yml
ansible-playbook -i inventory/hosts.ini playbooks/deploy-app.yml
ansible-playbook -i inventory/hosts.ini playbooks/monitoring-setup.yml
```

## Inventory Structure

```ini
[monitoring]
monitoring-server ansible_host=YOUR_IP ansible_user=ubuntu ansible_ssh_private_key_file=~/.ssh/key.pem

[all:vars]
ansible_python_interpreter=/usr/bin/python3
```

## Key Concepts Demonstrated

**Idempotency** — Running playbooks multiple times produces the same result. Safe to re-run anytime.

**Infrastructure as Code** — Server configuration is version-controlled, repeatable, and documented.

**Separation of concerns:**
- Terraform provisions the EC2 instance
- Ansible configures it and deploys applications

## Cost
$0 — Uses existing EC2 instance from portfolio-infrastructure
