# Linux Systems Administration & IT Automation Infrastructure — Server Management, n8n Workflows, VPN Security & Microsoft 365 Operations

> **Production-grade IT infrastructure portfolio** covering Debian/Linux server management, n8n low-code automation, VoIP/3CX administration, WireGuard VPN security, Docker containerization, and Microsoft 365 operations — built for reliability, security, and scale.

[![Linux Expert](https://img.shields.io/badge/Linux-Debian_%7C_Ubuntu-orange)]()
[![n8n Automation](https://img.shields.io/badge/n8n-Automation_Expert-blue)]()
[![Docker](https://img.shields.io/badge/Docker-Containerization-2496ED)]()
[![Network Security](https://img.shields.io/badge/Security-WireGuard_%7C_Firewall-green)]()
[![Microsoft 365](https://img.shields.io/badge/M365-Administration-red)]()

---

## Table of Contents

- [Project Overview](#project-overview)
- [Infrastructure Architecture](#infrastructure-architecture)
- [Core Capabilities](#core-capabilities)
- [Technology Stack](#technology-stack)
- [Module Breakdown](#module-breakdown)
- [Automation Impact](#automation-impact)
- [Industry Applications](#industry-applications)
- [Hire Me](#-hire-me)
- [Keywords](#keywords)

---

## Project Overview

Modern IT operations require a systems administrator who can do more than maintain servers — they need to automate workflows, secure infrastructure, manage cloud identities, and keep business communications running 24/7.

This project documents a complete IT infrastructure management system covering:

- **Linux Server Management** — Debian-based servers and VPS instances across multiple providers, hardened and monitored
- **Low-Code Automation** — n8n and Activepieces workflows automating employee provisioning, monitoring alerts, and business processes
- **VoIP Administration** — 3CX PBX environments with failover and emergency recovery
- **Network Security** — WireGuard VPN, software firewalls (UFW/iptables/nftables), and security hardening
- **Identity Management** — Microsoft 365 user lifecycle, onboarding/offboarding, and access control
- **Containerization** — Docker and Docker Compose for reproducible, portable service deployments
- **Scripting & Automation** — Python and JavaScript scripts for task automation and system integration

```
┌─────────────────────────────────────────────────────────────────────┐
│                IT INFRASTRUCTURE MANAGEMENT SYSTEM                   │
│                                                                     │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────────────────┐  │
│  │   SERVERS    │  │   NETWORK    │  │    IDENTITY & ACCESS     │  │
│  │              │  │              │  │                          │  │
│  │ Debian VPS   │  │ WireGuard    │  │ Microsoft 365            │  │
│  │ Ubuntu LTS   │  │ UFW/iptables │  │ Onboard / Offboard      │  │
│  │ Multi-provider│  │ SSL/TLS     │  │ MFA / Conditional Access │  │
│  │ Monitoring   │  │ DNS/DDNS    │  │ License Management       │  │
│  └──────┬───────┘  └──────┬───────┘  └────────────┬─────────────┘  │
│         │                 │                       │                  │
│         └─────────────────┼───────────────────────┘                  │
│                           │                                          │
│  ┌────────────────────────▼────────────────────────────────────┐    │
│  │                   AUTOMATION LAYER                          │    │
│  │                                                             │    │
│  │  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐  │    │
│  │  │   n8n    │  │  Docker  │  │  Python  │  │   3CX    │  │    │
│  │  │ Workflows│  │ Compose  │  │  Scripts │  │  VoIP    │  │    │
│  │  └──────────┘  └──────────┘  └──────────┘  └──────────┘  │    │
│  └─────────────────────────────────────────────────────────────┘    │
│                                                                     │
│  ┌─────────────────────────────────────────────────────────────┐    │
│  │                  MONITORING & ALERTING                      │    │
│  │                                                             │    │
│  │  Uptime checks │ Resource alerts │ Security scans │ Logs   │    │
│  └─────────────────────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────────────────────┘
```

---

## Infrastructure Architecture

```
┌──────────────────────────────────────────────────────────────────┐
│                    MULTI-PROVIDER INFRASTRUCTURE                  │
│                                                                  │
│   VPS Provider A        VPS Provider B        VPS Provider C     │
│  ┌──────────────┐     ┌──────────────┐     ┌──────────────┐    │
│  │  Debian 12   │     │  Ubuntu 22   │     │  Debian 12   │    │
│  │              │     │              │     │              │    │
│  │  Web Server  │     │  App Server  │     │  DB Server   │    │
│  │  + Nginx     │     │  + Docker    │     │  + PostgreSQL│    │
│  │  + n8n       │     │  + 3CX       │     │  + Redis     │    │
│  │  + Certbot   │     │  + API       │     │  + Backups   │    │
│  └──────┬───────┘     └──────┬───────┘     └──────┬───────┘    │
│         │                    │                    │              │
│         └────────────────────┼────────────────────┘              │
│                              │                                   │
│                    ┌─────────▼─────────┐                        │
│                    │  WireGuard VPN    │                        │
│                    │  Mesh Network     │                        │
│                    │                   │                        │
│                    │  Encrypted tunnel │                        │
│                    │  between all VPS  │                        │
│                    │  + admin access   │                        │
│                    └───────────────────┘                        │
└──────────────────────────────────────────────────────────────────┘
```

---

## Core Capabilities

| Capability | Description | Tools |
|-----------|-------------|-------|
| **Server Administration** | Debian/Ubuntu server provisioning, patching, hardening, monitoring | apt, systemd, cron, fail2ban |
| **VPS Management** | Multi-provider VPS lifecycle across Hetzner, DigitalOcean, Linode, Vultr | SSH, Ansible, Terraform |
| **Network Security** | Firewall configuration, VPN tunnels, intrusion prevention | WireGuard, UFW, iptables, nftables |
| **VoIP/PBX** | 3CX administration, trunk management, emergency recovery | 3CX Management Console |
| **Identity Management** | M365 user provisioning, license assignment, MFA setup | Microsoft 365 Admin, PowerShell |
| **Low-Code Automation** | Business process automation with visual workflow builders | n8n, Activepieces |
| **Containerization** | Service deployment, orchestration, volume management | Docker, Docker Compose |
| **Scripting** | Custom automation scripts, API integrations, system tasks | Python, JavaScript, Bash |
| **Backup & Recovery** | Automated backups, disaster recovery, restore testing | rsync, restic, cron, S3 |
| **Monitoring** | Uptime monitoring, resource alerting, log aggregation | Uptime Kuma, Prometheus, Grafana |

---

## Technology Stack

| Layer | Technology | Purpose |
|-------|-----------|---------|
| **Operating System** | Debian 12 / Ubuntu 22.04 LTS | Server base |
| **VPS Providers** | Hetzner, DigitalOcean, Linode, Vultr, AWS Lightsail | Multi-provider infrastructure |
| **Web Server** | Nginx | Reverse proxy, SSL termination |
| **SSL/TLS** | Let's Encrypt / Certbot | Automated certificate management |
| **VPN** | WireGuard | Encrypted site-to-site and remote access |
| **Firewall** | UFW / iptables / nftables | Network access control |
| **VoIP** | 3CX PBX | Business phone system |
| **Automation** | n8n / Activepieces | Low-code workflow automation |
| **Containerization** | Docker / Docker Compose | Service isolation and deployment |
| **Identity** | Microsoft 365 / Azure AD | User management and collaboration |
| **Scripting** | Python 3.11+ / Node.js 20+ / Bash | Custom automation |
| **Monitoring** | Uptime Kuma / Prometheus / Grafana | Infrastructure monitoring |
| **Backup** | restic / rsync / S3-compatible storage | Automated backups |
| **DNS** | Cloudflare / Route53 | DNS management and DDoS protection |
| **Configuration** | Ansible | Infrastructure as code |
| **Version Control** | Git / GitHub | Configuration and script management |

---

## Module Breakdown

| Module | Description | Details |
|--------|------------|---------|
| [Architecture](./architecture/) | System design, network topology, security layers | Full infrastructure reference |
| [Linux Server Management](./linux-server-management/) | Debian admin, patching, hardening, backups | Server lifecycle management |
| [n8n Low-Code Automation](./n8n-low-code-automation/) | Workflow design, business process automation | IT automation workflows |
| [VoIP/3CX Administration](./voip-3cx-administration/) | PBX management, trunks, failover, recovery | Business communications |
| [Network Security](./network-security-vpn-firewall/) | WireGuard VPN, firewalls, security hardening | Network defense |
| [Microsoft 365 Admin](./microsoft-365-administration/) | User lifecycle, licensing, onboarding | Identity management |
| [Docker Containerization](./docker-containerization/) | Container deployment, compose stacks | Service management |
| [Scripting & Automation](./scripting-automation-python-js/) | Python, JS, Bash automation scripts | Custom tooling |
| [Onboarding/Offboarding](./it-onboarding-offboarding-automation/) | Employee IT lifecycle automation | Provisioning workflows |
| [Use Cases](./use-cases/) | Industry applications | Multi-sector IT operations |
| [Deployment & Monitoring](./deployment-monitoring/) | Monitoring, alerting, maintenance | Operational health |

---

## Automation Impact

| Process | Manual Time | Automated Time | Savings |
|---------|----------:|-------------:|--------:|
| New employee onboarding (IT) | 2–4 hours | 15 minutes | 87% |
| Employee offboarding (IT) | 1–2 hours | 10 minutes | 83% |
| Server patching (per server) | 30–60 min | 5 min (automated) | 90% |
| SSL certificate renewal | 15 min each | Fully automated | 100% |
| Backup verification | 30 min/day | Automated + alerts | 95% |
| Monitoring & alerts | Continuous manual | Automated dashboards | 90% |
| VPN user provisioning | 20 min | 3 min (scripted) | 85% |
| System health reporting | 1 hour/week | Auto-generated | 95% |

---

## Industry Applications

| Industry | IT Needs | Automation Focus |
|----------|---------|-----------------|
| **Professional Services** | M365, VPN, VoIP, file sharing | Onboarding/offboarding, device provisioning |
| **Healthcare** | HIPAA compliance, secure comms, access control | Audit logging, access reviews, encrypted backups |
| **Legal Firms** | Document management, secure email, compliance | M365 retention policies, encrypted file sharing |
| **Real Estate** | CRM integration, mobile VoIP, remote access | 3CX mobility, automated listing workflows |
| **E-Commerce** | Web hosting, database management, monitoring | Docker deployments, uptime monitoring, auto-scaling |
| **Education** | LMS hosting, user management, content delivery | Bulk user provisioning, automated access control |
| **Startups** | Cost-effective infra, rapid provisioning, CI/CD | Docker stacks, automated deployments, n8n workflows |
| **Nonprofits** | Budget hosting, volunteer onboarding, comms | M365 nonprofit licensing, simplified VoIP |

---

## 👋 Hire Me

I'm **Tanveer Hussain** — a Linux Systems Administrator and IT Automation Engineer specializing in Debian server management, n8n workflow automation, WireGuard VPN security, Docker containerization, and Microsoft 365 operations.

**What I deliver:**
- Debian/Ubuntu server provisioning, hardening, and maintenance across multi-provider environments
- n8n and Activepieces workflow automation for IT operations and business processes
- WireGuard VPN and firewall configuration for secure remote infrastructure
- 3CX VoIP administration with failover and emergency recovery
- Microsoft 365 user lifecycle management and onboarding automation
- Docker-based service deployments with monitoring and alerting
- Python, JavaScript, and Bash automation scripts

| Platform | Link |
|----------|------|
| **Upwork** | [Hire me on Upwork](https://www.upwork.com/freelancers/~01a14d825a9bd8689d) |
| **LinkedIn** | [Connect on LinkedIn](https://www.linkedin.com/in/tanveer-hussain-277119196/) |
| **GitHub** | [View all projects](https://github.com/tannu64) |

---

### Keywords

`Linux Systems Administrator` `Debian Server Management` `n8n Automation Expert` `WireGuard VPN Configuration` `Docker Deployment` `Microsoft 365 Administration` `3CX VoIP Administrator` `IT Infrastructure Engineer` `Server Hardening Security` `Low-Code Automation` `Python Automation Scripts` `IT Onboarding Automation` `VPS Management` `Firewall Configuration` `Network Security Engineer` `DevOps Engineer` `Cloud Infrastructure` `Remote IT Administrator` `Business Process Automation` `IT Operations Manager`
