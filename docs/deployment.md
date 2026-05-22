# Deployment

Install Ansible:

sudo apt install ansible -y

Run deployment:

ansible-playbook -i inventories/production/hosts.ini playbooks/site.yml
