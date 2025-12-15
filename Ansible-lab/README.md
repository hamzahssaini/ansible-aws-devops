# 🧪 Ansible Lab — Static Inventory

## 📌 Overview

**Ansible-lab** is a hands-on learning project focused on mastering **Ansible fundamentals** using a **static inventory**.

This lab represents the **first stage of an enterprise DevOps workflow**, where core automation concepts are validated in a controlled environment before moving to cloud-scale and dynamic infrastructures.

---

## 🎯 Objectives

* Understand Ansible core concepts (inventory, playbooks, tasks, modules)
* Work with **static inventory files**
* Automate common infrastructure services
* Gain confidence before transitioning to dynamic inventory (AWS EC2)

---

## 🧱 Scope of the Lab

This project uses a **static inventory** to deploy and manage the following services:

* **Nginx** – Web server automation
* **Docker** – Container runtime installation
* **Terraform** – Infrastructure as Code tooling setup

All hosts are defined manually using IP addresses or hostnames.

---

## 📁 Project Structure

```bash
Ansible-lab/
├── inventory/
│   └── hosts
├── playbooks/
│   ├── nginx.yml
│   ├── docker.yml
│   └── terraform.yml
└── README.md
```

---

## 🗂️ Static Inventory Example

```ini
[web]
192.168.1.10

[all:vars]
ansible_user=ubuntu
```

---

## ▶️ Usage Examples

Run a playbook using the static inventory:

```bash
ansible-playbook -i inventory/hosts playbooks/nginx.yml
```

Install Docker on all defined hosts:

```bash
ansible-playbook -i inventory/hosts playbooks/docker.yml
```

---

## ⚠️ Limitations of Static Inventory

* Manual IP address management
* Not suitable for auto-scaling environments
* Limited flexibility in cloud infrastructures

👉 These limitations justify the transition to **dynamic inventory**, addressed in the production project.

---

## 🎓 Learning Outcomes

Through this lab, the following skills were acquired:

* Writing clean and readable Ansible playbooks
* Understanding host targeting with static inventory
* Automating system-level services
* Applying basic Ansible best practices

---

## 🚀 Next Step

This lab serves as the foundation for:

➡️ **Ansible Production on AWS using Dynamic Inventory**

---

## 👤 Author

**Hamza Hssaini**
Cloud & DevOps Enthusiast
Ansible • AWS • Automation

---

> *From lab automation to production-ready DevOps architectures.*
