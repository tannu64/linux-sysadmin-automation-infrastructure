# VoIP & 3CX PBX Administration — Business Phone System Management, Failover & Emergency Recovery

> **Complete 3CX PBX administration reference** covering installation, trunk configuration, extension management, failover planning, emergency recovery procedures, and VoIP troubleshooting for business communications.

---

## Table of Contents

- [3CX Overview](#3cx-overview)
- [System Architecture](#system-architecture)
- [Administration Tasks](#administration-tasks)
- [Trunk Configuration](#trunk-configuration)
- [Emergency Recovery](#emergency-recovery)
- [Troubleshooting Guide](#troubleshooting-guide)
- [Hire Me](#-hire-me)
- [Keywords](#keywords)

---

## 3CX Overview

```
┌────────────────────────────────────────────────────────────┐
│                    3CX PBX SYSTEM                          │
│                                                            │
│  ┌──────────────┐    ┌──────────────┐   ┌──────────────┐  │
│  │ SIP Trunks   │    │  Extensions  │   │  IVR Menus   │  │
│  │ (PSTN link)  │    │  (users)     │   │  (auto-att.) │  │
│  │              │    │              │   │              │  │
│  │ • Provider A │    │ • Desk phones│   │ • Welcome    │  │
│  │ • Provider B │    │ • Softphones │   │ • Dept route │  │
│  │   (backup)   │    │ • Mobile app │   │ • After hrs  │  │
│  └──────┬───────┘    └──────┬───────┘   └──────┬───────┘  │
│         │                   │                  │           │
│         └───────────────────┼──────────────────┘           │
│                             │                              │
│              ┌──────────────▼──────────────┐               │
│              │      3CX PBX ENGINE         │               │
│              │                             │               │
│              │  Call Routing │ Voicemail    │               │
│              │  Call Queue   │ Recording    │               │
│              │  Ring Groups  │ CDR/Reports  │               │
│              │  Conference   │ Fax          │               │
│              └─────────────────────────────┘               │
└────────────────────────────────────────────────────────────┘
```

---

## System Architecture

```
PSTN Network ──▶ SIP Trunk Provider ──▶ 3CX PBX Server ──▶ Endpoints
                                            │
                                    ┌───────┼───────┐
                                    ▼       ▼       ▼
                              IP Phones  Softphone  Mobile App
                              (desk)     (PC/Mac)   (iOS/Android)

Infrastructure:
  ├── 3CX runs on Debian Linux VPS
  ├── SIP trunk(s) for PSTN connectivity
  ├── WireGuard VPN for remote phone registration
  ├── Nginx reverse proxy for web client
  └── Automated backup to remote storage
```

---

## Administration Tasks

### Routine Administration

| Task | Frequency | Procedure |
|------|-----------|-----------|
| **Extension management** | As needed | Add/modify/remove user extensions |
| **Ring group updates** | Monthly | Adjust department ring groups |
| **IVR updates** | Quarterly | Update menu recordings and routing |
| **Trunk monitoring** | Daily (automated) | Check trunk registration status |
| **CDR review** | Weekly | Analyze call patterns, identify issues |
| **Backup verification** | Daily (automated) | Verify backup completion |
| **System updates** | Monthly | Apply 3CX updates in maintenance window |
| **Certificate renewal** | Auto (Certbot) | SSL for web client and SIP TLS |

### Extension Provisioning Workflow

```
New Employee Needs Phone:
  1. Create extension in 3CX Management Console
  2. Assign to department ring group
  3. Configure voicemail (PIN, greeting, email notification)
  4. Provision desk phone (auto-provision URL) or
     send mobile app setup instructions
  5. Test inbound and outbound calling
  6. Document in extension directory
```

---

## Trunk Configuration

### Primary + Failover Trunks

```
TRUNK FAILOVER ARCHITECTURE
────────────────────────────

Outbound Calls:
  Primary Trunk (Provider A) ──┬── Active
                               │
                               │ (if unavailable)
                               ▼
  Backup Trunk (Provider B)  ──── Failover (automatic)

Inbound Calls:
  DID Numbers → Primary Trunk → 3CX
  If Primary down → DNS failover → Backup Trunk → 3CX
```

| Trunk | Provider | Type | DID Numbers | Status |
|-------|----------|------|-------------|--------|
| Primary | SIP Provider A | SIP/TLS | +1-555-0100 to 0199 | Active |
| Backup | SIP Provider B | SIP/TLS | +1-555-0100 (failover) | Standby |

---

## Emergency Recovery

### Recovery Procedures

```
SCENARIO 1: 3CX Service Crash
──────────────────────────────
Detection: Monitoring alert (service down)
Response time: 5 minutes
Steps:
  1. SSH to server
  2. Check service status: systemctl status 3cxpbx
  3. Check logs: journalctl -u 3cxpbx -n 100
  4. Restart service: systemctl restart 3cxpbx
  5. Verify trunk registration
  6. Test inbound/outbound calls
  7. Monitor for 30 minutes

SCENARIO 2: Server Failure (unrecoverable)
──────────────────────────────────────────
Detection: Server unreachable
Response time: 2 hours
Steps:
  1. Provision new VPS (same provider or different)
  2. Install Debian + 3CX
  3. Restore from latest backup
  4. Update DNS records
  5. Re-register SIP trunks
  6. Verify all extensions
  7. Test call flow end-to-end
  8. Notify users

SCENARIO 3: SIP Trunk Provider Outage
─────────────────────────────────────
Detection: Trunk unregistered alert
Response time: 15 minutes
Steps:
  1. Verify provider status page
  2. Activate backup trunk
  3. Update outbound routing to use backup
  4. Notify team of temporary number changes
  5. Monitor primary trunk for recovery
  6. Failback when primary restored
```

---

## Troubleshooting Guide

| Issue | Possible Cause | Diagnosis | Fix |
|-------|---------------|-----------|-----|
| No inbound calls | Trunk unregistered | Check trunk status in 3CX | Re-register trunk, check firewall |
| One-way audio | NAT/firewall issue | Check RTP port range | Open UDP ports 9000-10999 |
| Echo on calls | Network latency | Check ping to SIP provider | Adjust jitter buffer, check codec |
| Dropped calls | SIP timeout | Check SIP ALG on router | Disable SIP ALG, use TLS |
| Poor call quality | Bandwidth/QoS | Run speed test, check MOS | Enable QoS, upgrade bandwidth |
| Extension offline | Network/firewall | Ping phone, check registration | Check network, re-provision |
| Voicemail not delivering | Email config | Check SMTP settings | Update SMTP credentials |

---

## 👋 Hire Me

I'm **Tanveer Hussain** — a VoIP/3CX Administrator who manages business phone systems with failover planning and emergency recovery.

| Platform | Link |
|----------|------|
| **Upwork** | [Hire me on Upwork](https://www.upwork.com/freelancers/~01a14d825a9bd8689d) |
| **LinkedIn** | [Connect on LinkedIn](https://www.linkedin.com/in/tanveer-hussain-277119196/) |
| **GitHub** | [View all projects](https://github.com/tannu64) |

---

### Keywords

`3CX PBX Administration` `VoIP System Management` `SIP Trunk Configuration` `3CX Emergency Recovery` `Business Phone System` `VoIP Troubleshooting` `3CX Failover Setup` `PBX System Administrator` `SIP Protocol Expert` `3CX Linux Installation` `VoIP Network Configuration` `Call Routing Management` `3CX Backup Recovery` `Business Communications` `PBX Infrastructure`
