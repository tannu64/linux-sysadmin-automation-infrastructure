# IT Infrastructure Architecture — Network Topology, Security Layers & Multi-Provider Design

> **Complete architecture reference** for multi-provider Linux infrastructure with VPN mesh networking, layered security, identity management, and automated monitoring.

---

## Table of Contents

- [Architecture Overview](#architecture-overview)
- [Network Topology](#network-topology)
- [Security Layer Design](#security-layer-design)
- [Service Distribution](#service-distribution)
- [Backup Architecture](#backup-architecture)
- [Monitoring Architecture](#monitoring-architecture)
- [Hire Me](#-hire-me)
- [Keywords](#keywords)

---

## Architecture Overview

```
┌──────────────────────────────────────────────────────────────────────┐
│                MULTI-PROVIDER IT INFRASTRUCTURE                       │
│                                                                      │
│  ═══════════════════ PUBLIC LAYER ═══════════════════════════════    │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────────────┐   │
│  │Cloudflare│  │DNS/DDNS  │  │CDN       │  │ DDoS Protection  │   │
│  │Proxy     │  │Records   │  │Caching   │  │ WAF Rules        │   │
│  └────┬─────┘  └────┬─────┘  └────┬─────┘  └────────┬─────────┘   │
│       └──────────────┴─────────────┴─────────────────┘              │
│                              │                                       │
│  ═══════════════════ EDGE LAYER ════════════════════════════════    │
│                              ▼                                       │
│  ┌────────────────────────────────────────────────────────────────┐  │
│  │                      NGINX REVERSE PROXY                       │  │
│  │                                                                │  │
│  │  SSL Termination │ Rate Limiting │ Request Routing             │  │
│  │  Let's Encrypt   │ IP Allowlists │ Health Checks               │  │
│  └────────────────────────────┬───────────────────────────────────┘  │
│                               │                                      │
│  ═══════════════════ APPLICATION LAYER ═════════════════════════    │
│                               ▼                                      │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐              │
│  │   VPS #1     │  │   VPS #2     │  │   VPS #3     │              │
│  │  (Hetzner)   │  │ (DigitalOcean)│  │   (Linode)   │              │
│  │              │  │              │  │              │              │
│  │  Web + n8n   │  │  App + 3CX   │  │  DB + Backup │              │
│  └──────┬───────┘  └──────┬───────┘  └──────┬───────┘              │
│         │                 │                 │                        │
│         └─────────────────┼─────────────────┘                        │
│                           │                                          │
│  ═══════════════════ PRIVATE LAYER ═════════════════════════════    │
│                           ▼                                          │
│  ┌────────────────────────────────────────────────────────────────┐  │
│  │                    WIREGUARD VPN MESH                           │  │
│  │                                                                │  │
│  │  VPS #1 ◄────────► VPS #2 ◄────────► VPS #3                  │  │
│  │    │                  │                  │                      │  │
│  │    └──────────────────┼──────────────────┘                     │  │
│  │                       │                                        │  │
│  │              Admin Workstations                                │  │
│  │              (remote access via VPN)                            │  │
│  └────────────────────────────────────────────────────────────────┘  │
│                                                                      │
│  ═══════════════════ IDENTITY LAYER ════════════════════════════    │
│  ┌────────────────────────────────────────────────────────────────┐  │
│  │                  MICROSOFT 365 / AZURE AD                      │  │
│  │                                                                │  │
│  │  User Accounts │ Groups │ MFA │ Conditional Access │ Licenses  │  │
│  └────────────────────────────────────────────────────────────────┘  │
└──────────────────────────────────────────────────────────────────────┘
```

---

## Network Topology

### WireGuard VPN Mesh

```
┌──────────────────────────────────────────────────────────┐
│                  WIREGUARD VPN MESH                        │
│                                                          │
│         VPS #1 (10.0.0.1)                                │
│            │          │                                   │
│     Tunnel A│    Tunnel B│                                │
│            │          │                                   │
│   VPS #2 (10.0.0.2)  VPS #3 (10.0.0.3)                  │
│            │                                              │
│     Tunnel C│                                             │
│            │                                              │
│   Admin Laptop (10.0.0.10)                               │
│                                                          │
│   All inter-server traffic encrypted                     │
│   Admin access ONLY through VPN                          │
│   Public SSH disabled on all servers                     │
└──────────────────────────────────────────────────────────┘
```

---

## Security Layer Design

```
DEFENSE IN DEPTH — 7 SECURITY LAYERS
──────────────────────────────────────

Layer 1: CLOUDFLARE (Edge)
  ├── DDoS mitigation
  ├── WAF rules
  ├── Bot protection
  └── SSL/TLS enforcement

Layer 2: FIREWALL (Network)
  ├── UFW / nftables rules
  ├── Default deny all incoming
  ├── Allowlist specific ports/IPs
  └── Rate limiting per source

Layer 3: VPN (Transport)
  ├── WireGuard for admin access
  ├── No public SSH
  ├── Encrypted inter-server comms
  └── Certificate-based auth

Layer 4: SSH HARDENING (Access)
  ├── Key-only authentication
  ├── Non-standard port
  ├── fail2ban auto-ban
  └── AllowUsers directive

Layer 5: APPLICATION (Service)
  ├── Nginx request filtering
  ├── CORS / CSP headers
  ├── Rate limiting
  └── Input validation

Layer 6: IDENTITY (User)
  ├── Microsoft 365 MFA
  ├── Conditional Access policies
  ├── Role-based permissions
  └── Session management

Layer 7: MONITORING (Detection)
  ├── Log aggregation
  ├── Anomaly alerting
  ├── Audit trail
  └── Incident response
```

### Firewall Rules Matrix

| Source | Destination | Port | Protocol | Action | Purpose |
|--------|------------|------|----------|--------|---------|
| Cloudflare IPs | VPS | 443 | TCP | Allow | Web traffic (HTTPS) |
| Cloudflare IPs | VPS | 80 | TCP | Allow | HTTP → HTTPS redirect |
| VPN (10.0.0.0/24) | VPS | 22 | TCP | Allow | SSH via VPN only |
| VPN | VPS | 5678 | TCP | Allow | n8n dashboard |
| VPN | VPS | 5015 | TCP | Allow | 3CX management |
| Any | VPS | 51820 | UDP | Allow | WireGuard VPN |
| VPS | VPS | 10.0.0.0/24 | All | Allow | Inter-server VPN traffic |
| Any | VPS | * | * | Deny | Default deny |

---

## Service Distribution

| Server | Provider | Services | Resources |
|--------|---------|----------|-----------|
| **VPS #1** (Web) | Hetzner | Nginx, n8n, Certbot, Monitoring | 2 vCPU, 4GB RAM, 80GB |
| **VPS #2** (App) | DigitalOcean | Docker, 3CX, API services | 2 vCPU, 4GB RAM, 80GB |
| **VPS #3** (Data) | Linode | PostgreSQL, Redis, Backups | 2 vCPU, 8GB RAM, 160GB |

---

## Backup Architecture

```
┌────────────────────────────────────────────────────────────┐
│                    BACKUP STRATEGY                          │
│                                                            │
│  TIER 1: Local Snapshots (hourly)                          │
│  ├── Database dumps → /var/backups/db/                     │
│  ├── Config snapshots → /var/backups/config/               │
│  └── Retention: 24 hours                                   │
│                                                            │
│  TIER 2: Remote Backup (daily)                             │
│  ├── restic → S3-compatible storage                        │
│  ├── Encrypted at rest + in transit                        │
│  ├── Incremental (only changes)                            │
│  └── Retention: 30 days                                    │
│                                                            │
│  TIER 3: Offsite Archive (weekly)                          │
│  ├── Full backup to separate provider                      │
│  ├── Geographic redundancy                                 │
│  └── Retention: 90 days                                    │
│                                                            │
│  VERIFICATION: Monthly restore test                        │
│  ├── Restore to test VM                                    │
│  ├── Validate data integrity                               │
│  └── Document restore time (RTO)                           │
└────────────────────────────────────────────────────────────┘
```

---

## Monitoring Architecture

```
┌────────────────────────────────────────────────────────────┐
│                  MONITORING STACK                           │
│                                                            │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐    │
│  │ Uptime Kuma  │  │  Prometheus  │  │   Grafana    │    │
│  │              │  │              │  │              │    │
│  │ HTTP checks  │  │ System      │  │ Dashboards   │    │
│  │ TCP checks   │  │ metrics     │  │ Visualize    │    │
│  │ Ping checks  │  │ Container   │  │ Alert        │    │
│  │ DNS checks   │  │ metrics     │  │ history      │    │
│  └──────┬───────┘  └──────┬───────┘  └──────┬───────┘    │
│         │                 │                 │             │
│         └─────────────────┼─────────────────┘             │
│                           │                               │
│                    ┌──────▼───────┐                       │
│                    │  ALERTING    │                       │
│                    │              │                       │
│                    │ Slack        │                       │
│                    │ Email        │                       │
│                    │ SMS (Twilio) │                       │
│                    │ PagerDuty    │                       │
│                    └──────────────┘                       │
└────────────────────────────────────────────────────────────┘
```

---

## 👋 Hire Me

I'm **Tanveer Hussain** — a Linux Systems Administrator who designs secure, multi-provider infrastructure with layered security and automated monitoring.

| Platform | Link |
|----------|------|
| **Upwork** | [Hire me on Upwork](https://www.upwork.com/freelancers/~01a14d825a9bd8689d) |
| **LinkedIn** | [Connect on LinkedIn](https://www.linkedin.com/in/tanveer-hussain-277119196/) |
| **GitHub** | [View all projects](https://github.com/tannu64) |

---

### Keywords

`IT Infrastructure Architecture` `Multi-Provider VPS Design` `WireGuard VPN Mesh` `Defense in Depth Security` `Linux Server Architecture` `Backup Strategy Design` `Monitoring Stack Architecture` `Firewall Rules Matrix` `Network Topology Design` `Cloud Infrastructure Architecture` `DevOps Infrastructure` `Server Security Hardening` `Nginx Reverse Proxy` `Infrastructure as Code`
