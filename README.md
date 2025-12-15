# 🚀 Ansible AWS DevOps — From Lab to Production

## 📌 Overview

This repository demonstrates a **complete DevOps learning-to-production journey** using **Ansible** and **AWS EC2**.

It is structured in **two clear stages**:

1. **Ansible-lab** → Static inventory (foundations & learning)
2. **Ansible-prod-aws** → Dynamic inventory (production-ready cloud automation)

This approach reflects how DevOps skills are built and applied in **real enterprise environments**.

---

## 🧭 Project Journey

### 🧪 Phase 1 — Ansible Lab (Static Inventory)

📁 `Ansible-lab/`

Focus:

* Ansible fundamentals
* Static inventory management
* Service automation basics

Automated services:

* Nginx
* Docker
* Terraform

🎯 Goal:

> Build strong automation foundations before moving to cloud-scale environments.

---

### 🚀 Phase 2 — Ansible Production on AWS (Dynamic Inventory)

📁 `Ansible-prod-aws/`

Focus:

* AWS EC2 Dynamic Inventory
* Tag-based infrastructure targeting
* Production-grade Ansible architecture
* Security and scalability

Automated services:

* MySQL (Database)
* Redis (Cache)
* Nginx (Web layer)

🎯 Goal:

> Deploy critical backend services on dynamic cloud infrastructure using enterprise DevOps best practices.

---

## 🏗️ High-Level Architecture

```
[ AWS EC2 Instances ]
        |
        |  (Dynamic Inventory via Tags)
        v
[ Ansible Control Node ]
        |
        +--> MySQL (DB)
        +--> Redis (Cache)
        +--> Nginx (Web)
```

---

## 📁 Repository Structure

```bash
ansible-aws-devops/
├── Ansible-lab/
│   └── README.md
├── Ansible-prod-aws/
│   └── README.md
└── README.md
```

---

## 🔐 Security & Best Practices

* No AWS root account usage
* Dedicated IAM user with Least Privilege
* SSH-based authentication
* No secrets committed to GitHub
* Clear separation between lab and production

---

## 🎓 What This Repository Demonstrates

* Progressive DevOps learning path
* Difference between static and dynamic inventory
* Real-world cloud automation patterns
* Production-ready Ansible project structure

This workflow is commonly adopted by **professional Cloud & DevOps teams**.

---

## 🚀 Future Enhancements

* Ansible Vault for secrets management
* CI/CD pipelines with GitHub Actions
* High Availability & Multi-AZ deployment
* Monitoring and logging integration

---

## 👤 Author

**Hamza Hssaini**
Cloud & DevOps Enthusiast
AWS • Ansible • Automation

---

> *From learning automation in the lab to deploying production-ready infrastructure in the cloud.*
