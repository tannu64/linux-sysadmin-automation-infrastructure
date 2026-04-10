# Linux Server Management — Debian Administration, Patching, Hardening & Multi-VPS Operations

> **Production guide for Debian/Ubuntu server administration** — covering provisioning, patching, security hardening, performance tuning, backup management, and multi-provider VPS operations at scale.

---

## Table of Contents

- [Server Lifecycle Management](#server-lifecycle-management)
- [Initial Server Provisioning](#initial-server-provisioning)
- [Security Hardening Checklist](#security-hardening-checklist)
- [Automated Patching](#automated-patching)
- [Performance Monitoring](#performance-monitoring)
- [Backup and Recovery](#backup-and-recovery)
- [Multi-Provider VPS Management](#multi-provider-vps-management)
- [Troubleshooting Playbook](#troubleshooting-playbook)
- [Hire Me](#-hire-me)
- [Keywords](#keywords)

---

## Server Lifecycle Management

```
┌────────────┐    ┌────────────┐    ┌────────────┐    ┌────────────┐
│ PROVISION  │───▶│  HARDEN    │───▶│  OPERATE   │───▶│  MAINTAIN  │
│            │    │            │    │            │    │            │
│ Deploy VPS │    │ Security   │    │ Run        │    │ Patch      │
│ Base config│    │ lockdown   │    │ services   │    │ Monitor    │
│ SSH keys   │    │ Firewall   │    │ Monitor    │    │ Backup     │
│ Users      │    │ fail2ban   │    │ Respond    │    │ Optimize   │
└────────────┘    └────────────┘    └────────────┘    └────────────┘
       │                                                     │
       └───────── DECOMMISSION (when lifecycle ends) ◄───────┘
                  Backup data → revoke access → destroy VPS
```

---

## Initial Server Provisioning

### Day-Zero Checklist

```
NEW DEBIAN VPS — FIRST 30 MINUTES
──────────────────────────────────

 1. ✓ SSH in as root (first and last time)
 2. ✓ Update system: apt update && apt upgrade -y
 3. ✓ Set timezone: timedatectl set-timezone UTC
 4. ✓ Set hostname: hostnamectl set-hostname server-name
 5. ✓ Create admin user with sudo privileges
 6. ✓ Copy SSH public key to admin user
 7. ✓ Disable root SSH login
 8. ✓ Disable password authentication
 9. ✓ Change SSH port from 22
10. ✓ Install and configure UFW firewall
11. ✓ Install fail2ban
12. ✓ Install unattended-upgrades
13. ✓ Configure NTP (systemd-timesyncd)
14. ✓ Set up basic monitoring agent
15. ✓ Take initial snapshot/backup
16. ✓ Document server in inventory
```

---

## Security Hardening Checklist

### SSH Hardening

| Setting | Value | Purpose |
|---------|-------|---------|
| `PermitRootLogin` | no | No direct root SSH access |
| `PasswordAuthentication` | no | Key-only authentication |
| `PubkeyAuthentication` | yes | SSH key authentication |
| `Port` | Custom (e.g., 2222) | Reduce automated attack surface |
| `AllowUsers` | admin-user | Restrict to specific users |
| `MaxAuthTries` | 3 | Limit failed attempts |
| `ClientAliveInterval` | 300 | Timeout idle sessions |
| `X11Forwarding` | no | Disable unused features |

### System Hardening

```
KERNEL & SYSTEM HARDENING
─────────────────────────

sysctl.conf optimizations:
  ├── net.ipv4.ip_forward = 0 (unless routing needed)
  ├── net.ipv4.conf.all.rp_filter = 1 (reverse path filter)
  ├── net.ipv4.conf.default.rp_filter = 1
  ├── net.ipv4.icmp_echo_ignore_broadcasts = 1
  ├── net.ipv4.conf.all.accept_redirects = 0
  ├── net.ipv4.conf.all.send_redirects = 0
  ├── net.ipv4.tcp_syncookies = 1 (SYN flood protection)
  ├── net.ipv6.conf.all.accept_redirects = 0
  └── kernel.sysrq = 0

Filesystem:
  ├── /tmp mounted with noexec, nosuid, nodev
  ├── /var/tmp mounted with noexec, nosuid, nodev
  └── Disk encryption for sensitive data volumes

Services:
  ├── Disable unused services (systemctl disable)
  ├── Remove unnecessary packages
  └── Audit running processes monthly
```

### fail2ban Configuration

| Jail | Trigger | Ban Duration | Action |
|------|---------|-------------|--------|
| sshd | 3 failed logins | 1 hour | iptables ban |
| sshd-aggressive | 5 fails in 1 day | 1 week | iptables ban |
| nginx-http-auth | 5 failed auths | 10 min | iptables ban |
| nginx-botsearch | 5 404s for common exploits | 1 day | iptables ban |
| recidive | Banned 3+ times | 1 week | iptables ban |

---

## Automated Patching

### Unattended Upgrades Configuration

```
AUTOMATED PATCHING STRATEGY
────────────────────────────

Daily (automatic):
  ├── Security updates (Debian-Security)
  ├── Critical bug fixes
  └── Automatic reboot if required (scheduled 3 AM)

Weekly (reviewed):
  ├── Stable updates (Debian main)
  ├── Package upgrades
  └── Review changelogs before applying

Monthly (maintenance window):
  ├── Kernel updates
  ├── Major package upgrades
  ├── Reboot and verification
  └── Post-update testing

Notifications:
  ├── Email summary of applied patches
  ├── Slack alert on reboot
  └── Alert on failed updates
```

---

## Performance Monitoring

### Key Metrics

```
SYSTEM HEALTH DASHBOARD
───────────────────────

  CPU Usage     [████████░░░░░░░░░░░░]  40%   ✓ Normal
  RAM Usage     [██████████░░░░░░░░░░]  52%   ✓ Normal
  Disk Usage    [██████████████░░░░░░]  68%   ⚠ Watch
  Swap Usage    [██░░░░░░░░░░░░░░░░░░]   8%   ✓ Normal
  Load Average  [████░░░░░░░░░░░░░░░░]  0.85  ✓ Normal
  Network I/O   [███████░░░░░░░░░░░░░]  34Mbps ✓ Normal
  Open Files    [████░░░░░░░░░░░░░░░░]  1,247  ✓ Normal
  Active Conn.  [██████░░░░░░░░░░░░░░]  312    ✓ Normal

Alert Thresholds:
  CPU > 85% for 5 min     → Warning
  RAM > 90%               → Warning
  Disk > 85%              → Critical
  Load > 2x CPU cores     → Warning
  Swap > 50%              → Warning
```

---

## Backup and Recovery

### Backup Strategy

| Tier | Frequency | Method | Retention | Storage |
|------|-----------|--------|-----------|---------|
| **Snapshots** | Hourly | DB dumps, config copies | 24 hours | Local |
| **Daily Backup** | Daily 2 AM | restic incremental | 30 days | S3 |
| **Weekly Archive** | Sunday 3 AM | Full compressed tar | 90 days | Offsite S3 |
| **VPS Snapshots** | Weekly | Provider snapshot API | 4 weeks | Provider storage |

### Recovery Time Objectives

| Scenario | RTO | RPO | Procedure |
|----------|-----|-----|-----------|
| Service crash | 5 min | 0 | systemd auto-restart |
| Config corruption | 15 min | 1 hour | Restore from hourly snapshot |
| Data loss | 30 min | 24 hours | Restore from daily backup |
| Full server failure | 2 hours | 24 hours | Provision new VPS + restore |
| Provider outage | 4 hours | 24 hours | Failover to different provider |

---

## Multi-Provider VPS Management

### Provider Inventory

```
SERVER INVENTORY
────────────────

Name         Provider       IP            Role          OS           Status
──────────   ────────────   ──────────    ────────────  ──────────   ──────
web-01       Hetzner        5.x.x.x      Web + n8n     Debian 12    Active
app-01       DigitalOcean   104.x.x.x    App + 3CX     Ubuntu 22    Active
db-01        Linode         172.x.x.x    Database      Debian 12    Active
staging-01   Vultr          45.x.x.x     Staging       Debian 12    Active
backup-01    Backblaze B2   —             Backup store  —            Active
```

---

## Troubleshooting Playbook

### Common Issues and Resolutions

| Issue | Diagnosis | Resolution |
|-------|-----------|-----------|
| SSH connection refused | Check port, firewall, fail2ban | `ufw status`, `fail2ban-client status sshd` |
| High CPU usage | Identify process | `htop`, `top -o %CPU`, investigate/restart service |
| Disk full | Find large files/logs | `du -sh /* \| sort -rh`, rotate logs, clean apt cache |
| Service won't start | Check logs | `journalctl -u service-name -n 50`, fix config |
| DNS not resolving | Check resolv.conf | Verify nameservers, test with `dig` |
| SSL cert expired | Certbot failure | `certbot renew --dry-run`, check Nginx config |
| High memory usage | Memory leak/cache | `free -m`, check OOM killer logs, restart service |
| Network timeout | Firewall/routing | `traceroute`, check UFW rules, VPN status |

---

## 👋 Hire Me

I'm **Tanveer Hussain** — a Linux Systems Administrator specializing in Debian server management, security hardening, and multi-provider VPS operations.

| Platform | Link |
|----------|------|
| **Upwork** | [Hire me on Upwork](https://www.upwork.com/freelancers/~01a14d825a9bd8689d) |
| **LinkedIn** | [Connect on LinkedIn](https://www.linkedin.com/in/tanveer-hussain-277119196/) |
| **GitHub** | [View all projects](https://github.com/tannu64) |

---

### Keywords

`Linux Server Management` `Debian Administration` `Ubuntu Server Admin` `Server Hardening` `VPS Management` `SSH Security` `fail2ban Configuration` `Automated Patching` `Server Backup Recovery` `Linux Performance Tuning` `Multi-Provider VPS` `Unattended Upgrades` `System Administration` `Linux Security Expert` `DevOps Server Management`