# Network Security — WireGuard VPN, Firewall Configuration & Infrastructure Security Hardening

> **Production security reference** for building secure network infrastructure with WireGuard VPN mesh networks, UFW/iptables/nftables firewall configurations, intrusion prevention, and defense-in-depth security postures.

---

## Table of Contents

- [Security Architecture](#security-architecture)
- [WireGuard VPN Configuration](#wireguard-vpn-configuration)
- [Firewall Management](#firewall-management)
- [Intrusion Prevention](#intrusion-prevention)
- [SSL/TLS Management](#ssltls-management)
- [Security Audit Checklist](#security-audit-checklist)
- [Hire Me](#-hire-me)
- [Keywords](#keywords)

---

## Security Architecture

```
DEFENSE IN DEPTH — NETWORK SECURITY LAYERS
───────────────────────────────────────────

LAYER 1: EDGE PROTECTION
  ├── Cloudflare proxy (DDoS, WAF, bot protection)
  ├── DNS-level filtering
  └── Geo-blocking for admin interfaces

LAYER 2: FIREWALL
  ├── UFW / nftables — default deny incoming
  ├── Allowlisted ports only (443, 80, 51820)
  ├── Rate limiting per source IP
  └── Logging all denied connections

LAYER 3: VPN
  ├── WireGuard for all admin access
  ├── No public SSH (SSH only via VPN)
  ├── Encrypted inter-server communication
  └── Per-user VPN credentials (revocable)

LAYER 4: APPLICATION
  ├── Nginx with security headers
  ├── fail2ban for brute-force protection
  ├── Rate limiting at application level
  └── Input validation on all endpoints

LAYER 5: IDENTITY
  ├── SSH key-only authentication
  ├── MFA on all admin accounts
  ├── Principle of least privilege
  └── Regular access audits
```

---

## WireGuard VPN Configuration

### VPN Topology

```
WIREGUARD MESH NETWORK
──────────────────────

           ┌──────────────────────┐
           │   VPN Hub Server     │
           │   (VPS #1)           │
           │   10.0.0.1/24        │
           │   Port: 51820/UDP    │
           └───────────┬──────────┘
                       │
          ┌────────────┼────────────┐
          ▼            ▼            ▼
   ┌──────────┐ ┌──────────┐ ┌──────────┐
   │  VPS #2  │ │  VPS #3  │ │  Admin   │
   │ 10.0.0.2 │ │ 10.0.0.3 │ │ 10.0.0.10│
   │          │ │          │ │ Laptop   │
   └──────────┘ └──────────┘ └──────────┘

All traffic between nodes: Encrypted (ChaCha20)
Key exchange: Curve25519
Authentication: Pre-shared keys + public keys
```

### Peer Management

| Peer | IP Address | Allowed IPs | Purpose |
|------|-----------|------------|---------|
| VPS Hub | 10.0.0.1 | 10.0.0.0/24 | Central VPN server |
| VPS App | 10.0.0.2 | 10.0.0.2/32 | Application server |
| VPS DB | 10.0.0.3 | 10.0.0.3/32 | Database server |
| Admin 1 | 10.0.0.10 | 10.0.0.10/32 | Sysadmin access |
| Admin 2 | 10.0.0.11 | 10.0.0.11/32 | Backup admin |

### VPN User Lifecycle

```
ADD USER:
  1. Generate key pair on user device
  2. Add peer config to VPN server
  3. Add firewall rules for new peer
  4. Share config securely (encrypted)
  5. Test connectivity
  6. Log in access inventory

REVOKE USER:
  1. Remove peer from VPN server config
  2. Restart WireGuard interface
  3. Remove firewall rules for peer IP
  4. Remove from access inventory
  5. Audit for any remaining access
```

---

## Firewall Management

### UFW Rule Set

```
DEFAULT POLICIES:
  Default incoming: DENY
  Default outgoing: ALLOW
  Default routed: DENY

ALLOWLIST RULES:
  ┌────────────────────────────────────────────────────────┐
  │  Port    Protocol   Source           Purpose           │
  │  ─────   ────────   ──────────────   ──────────────    │
  │  443     TCP        Cloudflare IPs   HTTPS traffic     │
  │  80      TCP        Cloudflare IPs   HTTP → redirect   │
  │  51820   UDP        Anywhere         WireGuard VPN     │
  │  22      TCP        10.0.0.0/24      SSH (VPN only)    │
  │  5678    TCP        10.0.0.0/24      n8n (VPN only)    │
  │  5432    TCP        10.0.0.0/24      PostgreSQL (VPN)  │
  │  6379    TCP        10.0.0.0/24      Redis (VPN only)  │
  └────────────────────────────────────────────────────────┘
```

### nftables Advanced Rules

```
ADVANCED RULES:
  ├── Rate limit SSH: max 3 connections/minute per IP
  ├── Rate limit HTTP: max 100 requests/minute per IP
  ├── SYN flood protection: limit new connections
  ├── Port scan detection: log and drop scan patterns
  ├── GeoIP blocking: block countries not in allowlist
  └── Connection tracking: stateful firewall rules
```

---

## Intrusion Prevention

### fail2ban Configuration

```
JAIL CONFIGURATION:
───────────────────

[sshd]
  maxretry = 3
  bantime = 3600 (1 hour)
  findtime = 600 (10 minutes)
  action = ufw (add UFW deny rule)

[sshd-aggressive]
  maxretry = 5
  bantime = 604800 (1 week)
  findtime = 86400 (1 day)

[nginx-http-auth]
  maxretry = 5
  bantime = 600

[nginx-botsearch]
  maxretry = 5
  bantime = 86400

[recidive]
  bantime = 604800
  findtime = 86400
  maxretry = 3
  (bans IPs that keep getting banned)
```

### Automated Security Scanning

| Scan Type | Tool | Frequency | Alert |
|-----------|------|-----------|-------|
| Port scan detection | nftables logging | Continuous | Slack + Email |
| Rootkit check | rkhunter | Weekly | Email report |
| File integrity | AIDE | Daily | Alert on changes |
| Log analysis | logwatch | Daily | Email summary |
| Vulnerability scan | OpenVAS/Trivy | Monthly | Report to admin |
| SSL/TLS check | testssl.sh | Weekly | Alert on issues |

---

## SSL/TLS Management

```
CERTIFICATE LIFECYCLE
─────────────────────

Certbot (Let's Encrypt):
  ├── Auto-issue certificates for all domains
  ├── Auto-renewal via cron (twice daily check)
  ├── Nginx reload on renewal (--deploy-hook)
  ├── Certificate expiry monitoring (n8n workflow)
  └── Wildcard certificates via DNS challenge

TLS Configuration (Nginx):
  ├── TLS 1.2 and 1.3 only (disable TLS 1.0, 1.1)
  ├── Strong cipher suites
  ├── HSTS enabled (max-age: 31536000)
  ├── OCSP stapling enabled
  └── A+ rating on SSL Labs
```

---

## Security Audit Checklist

```
QUARTERLY SECURITY AUDIT
─────────────────────────

Access Review:
  ✓ Audit all SSH authorized_keys
  ✓ Review VPN peer list — remove unused
  ✓ Verify sudo access list
  ✓ Check M365 admin accounts
  ✓ Review service account permissions

Network Review:
  ✓ Verify firewall rules match documentation
  ✓ Check for unexpected open ports (nmap)
  ✓ Review fail2ban ban history
  ✓ Analyze failed login patterns
  ✓ Verify VPN encryption and key rotation

System Review:
  ✓ Verify all packages up to date
  ✓ Check for known vulnerabilities (CVE)
  ✓ Review system logs for anomalies
  ✓ Test backup restoration
  ✓ Verify monitoring coverage
```

---

## 👋 Hire Me

I'm **Tanveer Hussain** — a Network Security Engineer specializing in WireGuard VPN configuration, firewall management, and infrastructure security hardening.

| Platform | Link |
|----------|------|
| **Upwork** | [Hire me on Upwork](https://www.upwork.com/freelancers/~01a14d825a9bd8689d) |
| **LinkedIn** | [Connect on LinkedIn](https://www.linkedin.com/in/tanveer-hussain-277119196/) |
| **GitHub** | [View all projects](https://github.com/tannu64) |

---

### Keywords

`WireGuard VPN Configuration` `Network Security Engineer` `Firewall Configuration` `UFW iptables nftables` `fail2ban Configuration` `Linux Security Hardening` `VPN Mesh Network` `Intrusion Prevention` `SSL TLS Management` `Defense in Depth` `Infrastructure Security` `Server Hardening` `Security Audit` `Network Access Control` `VPN Administration`
