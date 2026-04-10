# Scripting & Automation — Python, JavaScript & Bash Scripts for IT Operations

> **Practical scripting reference** for systems administrators — covering Python, JavaScript (Node.js), and Bash automation scripts for server management, API integration, monitoring, and IT task automation.

---

## Table of Contents

- [Scripting in IT Operations](#scripting-in-it-operations)
- [Bash Automation Scripts](#bash-automation-scripts)
- [Python Automation Scripts](#python-automation-scripts)
- [JavaScript (Node.js) Automation](#javascript-nodejs-automation)
- [API Integration Patterns](#api-integration-patterns)
- [Script Management Best Practices](#script-management-best-practices)
- [Hire Me](#-hire-me)
- [Keywords](#keywords)

---

## Scripting in IT Operations

```
WHEN TO USE EACH LANGUAGE
─────────────────────────

BASH:
  ├── System administration tasks
  ├── File operations and backups
  ├── Service management (systemctl)
  ├── Cron jobs and scheduled tasks
  ├── Quick one-off automation
  └── Pipeline and text processing

PYTHON:
  ├── API integrations (REST, GraphQL)
  ├── Data processing and reporting
  ├── Complex business logic
  ├── Database operations
  ├── Email/notification systems
  ├── Configuration management
  └── Multi-step automation workflows

JAVASCRIPT (Node.js):
  ├── n8n custom function nodes
  ├── Webhook handlers
  ├── Real-time event processing
  ├── API gateway scripts
  ├── Frontend tooling
  └── Integration with web services
```

---

## Bash Automation Scripts

### Common IT Automation Tasks

| Script | Purpose | Schedule |
|--------|---------|----------|
| `server-health-check.sh` | Check CPU, RAM, disk, services | Every 5 min (cron) |
| `backup-databases.sh` | Dump PostgreSQL/MySQL databases | Daily 2 AM |
| `rotate-logs.sh` | Compress and archive old logs | Daily 3 AM |
| `ssl-cert-check.sh` | Check SSL certificate expiry | Daily 8 AM |
| `update-system.sh` | Apply security updates | Weekly Sunday 3 AM |
| `wireguard-add-peer.sh` | Add new VPN user | On-demand |
| `disk-cleanup.sh` | Remove temp files, clean apt cache | Weekly |
| `firewall-audit.sh` | Export current firewall rules | Monthly |

### Script Design Patterns

```
ROBUST BASH SCRIPT TEMPLATE
────────────────────────────

#!/bin/bash
set -euo pipefail    # Exit on error, undefined vars, pipe fails

# Constants
LOG_FILE="/var/log/script-name.log"
ALERT_EMAIL="admin@company.com"
SLACK_WEBHOOK="https://hooks.slack.com/..."

# Functions
log()   { echo "$(date '+%Y-%m-%d %H:%M:%S') $1" >> "$LOG_FILE"; }
alert() { curl -s -X POST "$SLACK_WEBHOOK" -d "{\"text\":\"$1\"}"; }
die()   { log "ERROR: $1"; alert "ALERT: $1"; exit 1; }

# Main logic with error handling
main() {
    log "Starting script"
    # ... task logic ...
    log "Completed successfully"
}

# Execute
main "$@"
```

---

## Python Automation Scripts

### IT Automation Catalog

| Script | Purpose | Integration |
|--------|---------|-------------|
| `m365_user_provisioner.py` | Create M365 users via Graph API | Microsoft Graph |
| `server_inventory_sync.py` | Sync server list with CMDB | Supabase/Notion |
| `backup_verifier.py` | Check backup integrity and report | S3/Restic API |
| `ssl_monitor.py` | Monitor all SSL certs, alert on expiry | Slack/Email |
| `vpn_user_manager.py` | Manage WireGuard peers programmatically | WireGuard config |
| `incident_reporter.py` | Generate incident reports from logs | Log files + API |
| `license_auditor.py` | Track M365 license usage | Microsoft Graph |
| `dns_health_checker.py` | Verify DNS records match expected | DNS lookup |

### API Integration Patterns

```
COMMON API PATTERNS FOR SYSADMINS
──────────────────────────────────

Pattern 1: REST API Client
  HTTP GET/POST → Parse JSON → Act on data → Log result

Pattern 2: Webhook Handler
  Receive HTTP POST → Validate payload → Trigger action → Respond

Pattern 3: Polling Monitor
  Loop: Query API → Compare with baseline → Alert if changed → Sleep

Pattern 4: Data Sync
  Source API → Transform data → Target API → Verify → Log

Pattern 5: Report Generator
  Multiple API calls → Aggregate data → Format report → Deliver
```

---

## JavaScript (Node.js) Automation

### n8n Custom Functions

```
n8n Code Node Patterns:

// Data transformation
const items = $input.all();
const transformed = items.map(item => ({
  name: item.json.full_name.toLowerCase(),
  email: item.json.email,
  department: item.json.dept || 'Unknown',
  created: new Date().toISOString()
}));
return transformed.map(t => ({ json: t }));

// Conditional routing
const severity = $input.first().json.severity;
if (severity === 'critical') {
  return [{ json: { route: 'immediate', ...item } }];
}
return [{ json: { route: 'queue', ...item } }];

// API response parsing
const response = $input.first().json;
const users = response.value.map(u => ({
  displayName: u.displayName,
  email: u.mail,
  lastSignIn: u.signInActivity?.lastSignInDateTime,
  isActive: u.accountEnabled
}));
return users.map(u => ({ json: u }));
```

### Webhook Handlers

```
WEBHOOK HANDLER PATTERNS
────────────────────────

Pattern: Receive → Validate → Process → Respond

Use cases:
  ├── Git push → trigger deployment pipeline
  ├── Form submission → process new hire request
  ├── Alert webhook → create incident ticket
  ├── CRM update → sync to internal database
  └── Monitor alert → notify on-call engineer
```

---

## API Integration Patterns

### Common IT APIs

| API | Authentication | Use Case |
|-----|---------------|----------|
| **Microsoft Graph** | OAuth 2.0 (client credentials) | M365 user management |
| **Slack API** | Bot token | Notifications and alerts |
| **SendGrid** | API key | Email delivery |
| **Twilio** | Account SID + Auth Token | SMS alerts |
| **DigitalOcean** | Personal access token | VPS management |
| **Hetzner** | API token | VPS management |
| **Cloudflare** | API token | DNS management |
| **GitHub** | Personal access token | Repo and CI/CD |
| **Supabase** | Service role key | Database operations |

---

## Script Management Best Practices

| Practice | Description |
|----------|------------|
| **Version control** | All scripts in Git repository |
| **Environment variables** | Never hardcode credentials |
| **Error handling** | Catch errors, log, and alert |
| **Logging** | Timestamp every action |
| **Idempotent** | Running twice produces same result |
| **Documentation** | Header comment explaining purpose |
| **Testing** | Test in staging before production |
| **Permissions** | Scripts with minimum required permissions |
| **Dependencies** | requirements.txt / package.json tracked |
| **Scheduling** | Managed via cron with monitoring |

---

## 👋 Hire Me

I'm **Tanveer Hussain** — a Python and JavaScript developer who builds automation scripts and API integrations for IT operations and systems administration.

| Platform | Link |
|----------|------|
| **Upwork** | [Hire me on Upwork](https://www.upwork.com/freelancers/~01a14d825a9bd8689d) |
| **LinkedIn** | [Connect on LinkedIn](https://www.linkedin.com/in/tanveer-hussain-277119196/) |
| **GitHub** | [View all projects](https://github.com/tannu64) |

---

### Keywords

`Python Automation Scripts` `JavaScript Automation` `Bash Scripting` `IT Automation Scripts` `API Integration Developer` `Python IT Tools` `Node.js Automation` `System Administration Scripts` `REST API Integration` `Microsoft Graph API` `DevOps Scripting` `Server Automation` `Cron Job Scripts` `Python Developer` `IT Operations Scripting`
