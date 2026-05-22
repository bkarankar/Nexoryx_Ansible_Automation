# Nexoryx_Ansible_Automation

Production-ready infrastructure automation platform using Ansible for Linux servers, Kubernetes, Docker, AWS, NGINX, monitoring, and DevOps workloads.

## Features

- Linux server automation
- Docker installation automation
- Kubernetes node provisioning
- NGINX reverse proxy automation
- PostgreSQL deployment
- Redis deployment
- Monitoring stack automation
- AWS EC2 provisioning support
- Idempotent Ansible playbooks
- Inventory-based deployments
- Secrets management
- Production-ready role structure

## Stack

- Ansible
- Linux
- Docker
- Kubernetes
- AWS
- PostgreSQL
- Redis
- NGINX
- Prometheus
- Grafana

## Structure

- inventories/
- playbooks/
- roles/
- group_vars/
- host_vars/

## Deployment

```bash
ansible-playbook -i inventories/production/hosts.ini playbooks/site.yml
```

## Notes

Update inventory IPs, SSH keys, passwords, and secrets before production deployment.
