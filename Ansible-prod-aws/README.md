# 🚀 Ansible Prod AWS — Dynamic Inventory (Production-Ready)

## 📌 Overview

**Ansible-prod-aws** is a **production-ready DevOps project** that demonstrates how to automate backend services deployment on **AWS EC2** using **Ansible Dynamic Inventory**.

This project reflects **real enterprise practices**, where infrastructure is **dynamic, scalable, and secured**, and where IP addresses are never hard-coded.

---

## 🎯 Project Objectives

* Use **AWS EC2 Dynamic Inventory** with Ansible
* Deploy critical backend services automatically
* Apply **Cloud & DevOps best practices**
* Implement a secure and scalable architecture
* Transition from lab automation to **production-grade automation**

---

## 🏗️ Architecture Overview

```
EC2-DB     → MySQL (Database)
EC2-CACHE  → Redis (Cache)
EC2-WEB    → Nginx (Web / Reverse Proxy)
```

Each service is deployed on a **dedicated EC2 instance**, ensuring:

* Resource isolation
* Security
* Independent scalability

---

## 🏷️ AWS Tag-Based Automation

Instances are dynamically discovered and grouped using **AWS Tags**.

### Example Tags

| Tag Key     | Value                   | Purpose                     |
| ----------- | ----------------------- | --------------------------- |
| Environment | prod                    | Target production instances |
| Role        | db / cache / web        | Service-based targeting     |
| Name        | mysql-serv / redis-serv | Instance identification     |

### Generated Ansible Groups

* `tag_Environment_prod`
* `tag_Role_db`
* `tag_Role_cache`
* `tag_Role_web`

---

## 📁 Project Structure

```bash
Ansible-prod-aws/
├── inventory/
│   └── aws_ec2.yml
├── group_vars/
│   └── tag_Environment_prod.yml
├── roles/
│   ├── common/
│   ├── mysql/
│   ├── redis/
│   └── nginx/
├── site.yml
└── README.md
```

---

## ⚙️ Dynamic Inventory Configuration

The project uses the official AWS inventory plugin:

```yaml
plugin: amazon.aws.aws_ec2
regions:
  - eu-west-1
filters:
  instance-state-name: running
keyed_groups:
  - key: tags.Environment
    prefix: tag_Environment
  - key: tags.Role
    prefix: tag_Role
hostnames:
  - private-ip-address
compose:
  ansible_host: public_ip_address
```

---

## 🧩 Ansible Roles

### 🔹 Common

* System preparation
* Base packages

### 🔹 MySQL

* Database installation
* Service enablement
* Firewall rules

### 🔹 Redis

* Cache service deployment
* Secure port exposure

### 🔹 Nginx

* Web server installation
* Foundation for reverse proxy

---

## ▶️ Usage

### Verify dynamic inventory

```bash
ansible-inventory -i inventory/aws_ec2.yml --graph
```

### Deploy full production stack

```bash
ansible-playbook -i inventory/aws_ec2.yml site.yml
```

### Deploy a specific service

```bash
ansible-playbook -i inventory/aws_ec2.yml site.yml --tags mysql
```

---

## 🔐 Security Best Practices

* No AWS root account usage
* Dedicated IAM User (Least Privilege)
* Read-only EC2 permissions for inventory
* SSH-based Git authentication
* No secrets committed to GitHub

---

## 📈 Why This Project Matters

This repository demonstrates the ability to:

* Work with **real cloud infrastructure**
* Use **dynamic inventory at scale**
* Apply **production-grade Ansible patterns**
* Build secure and maintainable DevOps solutions

This approach is commonly used in **professional cloud and DevOps teams**.

---

## 🚀 Future Improvements

* Ansible Vault for secrets management
* CI/CD with GitHub Actions
* High Availability (Multi-AZ)
* Monitoring and logging integration

---

## 👤 Author

**Hamza Hssaini**
Cloud & DevOps Enthusiast
AWS • Ansible • Automation

---

> *Dynamic inventory is the foundation of scalable and production-ready cloud automation.*
