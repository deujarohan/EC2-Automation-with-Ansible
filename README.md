# EC2 Automation with Ansible

Automate AWS EC2 instance creation and management using Ansible.

---

## What This Project Does

- Creates **3 EC2 instances** using Ansible loops
- Sets up **passwordless SSH authentication**
- Shuts down **Ubuntu instances only**
- Uses **Ansible Vault** to secure AWS credentials

---

## Setup & Installation

### Install Ansible

```bash
sudo apt update -y
sudo apt install ansible -y
```

### Install Python & pip

```bash
sudo apt install python3-pip -y
```

### Install AWS SDK

```bash
pip install boto3
```

### Install AWS Ansible Collection

```bash
ansible-galaxy collection install amazon.aws
```

---

## AWS Authentication (Secure)

### Create Vault Password

```bash
openssl rand -base64 2048 > vault.pass
```

### Store AWS Credentials in Vault

```bash
ansible-vault create group_vars/all/pass.yml --vault-password-file vault.pass
```

> Add your `AWS_ACCESS_KEY_ID` and `AWS_SECRET_ACCESS_KEY` inside this file.

---

## Run the Playbook

### Create EC2 Instances

```bash
ansible-playbook create_ec2.yml --vault-password-file vault.pass
```

### Shutdown Ubuntu Instances Only

```bash
ansible-playbook shutdown_ubuntu.yml --vault-password-file vault.pass
```

---

## SSH into EC2

```bash
ssh -i key.pem ubuntu@<EC2_PUBLIC_IP>
```

---

## Tools Used

- Ansible
- AWS EC2
- Python (boto3)
- Ansible Vault

---

## Author

**Rohan Deuja**
