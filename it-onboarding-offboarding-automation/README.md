# IT Onboarding & Offboarding Automation — Employee Lifecycle Management with n8n, M365 & Scripting

> **End-to-end automated IT provisioning and deprovisioning workflows** for employee onboarding and offboarding — integrating Microsoft 365, VPN access, internal tools, and communication systems.

---

## Table of Contents

- [Overview](#overview)
- [Onboarding Pipeline](#onboarding-pipeline)
- [Offboarding Pipeline](#offboarding-pipeline)
- [Access Matrix](#access-matrix)
- [Automation Architecture](#automation-architecture)
- [Compliance and Audit](#compliance-and-audit)
- [Hire Me](#-hire-me)
- [Keywords](#keywords)

---

## Overview

```
EMPLOYEE IT LIFECYCLE
─────────────────────

PRE-HIRE           DAY 1              ACTIVE           DEPARTURE
─────────          ──────             ──────           ─────────

Request      →   Provision     →   Manage       →   Deprovision
received          accounts          access            accounts

HR submits        M365 account      Group changes     Block sign-in
form              License           Role updates      Revoke access
                  VPN access        Password resets   Forward email
IT validates      Tool accounts     MFA support       Archive data
                  Welcome email     Equipment         Reclaim license
IT schedules      Slack/Teams       IT support        Document
                  Training                            Confirm to HR

TIME: 2-4 hrs     TIME: 15 min      ONGOING          TIME: 10 min
(manual)          (automated)                         (automated)
```

---

## Onboarding Pipeline

```
┌─────────────────────────────────────────────────────────────────┐
│              AUTOMATED ONBOARDING PIPELINE                       │
│                                                                 │
│  TRIGGER: HR submits new hire form (Typeform/Google Form/Email) │
│                                                                 │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │ PHASE 1: VALIDATE (n8n)                                 │   │
│  │ ├── Parse form data                                     │   │
│  │ ├── Validate required fields                            │   │
│  │ ├── Check for existing account (duplicate prevention)   │   │
│  │ └── Determine department → access template              │   │
│  └──────────────────────────┬──────────────────────────────┘   │
│                             ▼                                   │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │ PHASE 2: PROVISION IDENTITY (n8n + Graph API)           │   │
│  │ ├── Create Microsoft 365 user account                   │   │
│  │ ├── Assign license based on role                        │   │
│  │ ├── Set temporary password                              │   │
│  │ ├── Enable MFA registration                             │   │
│  │ ├── Add to department security groups                   │   │
│  │ └── Add to Microsoft Teams teams/channels               │   │
│  └──────────────────────────┬──────────────────────────────┘   │
│                             ▼                                   │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │ PHASE 3: PROVISION ACCESS (n8n + Scripts)               │   │
│  │ ├── Generate WireGuard VPN config (if remote)           │   │
│  │ ├── Create accounts in internal tools (CRM, PM, etc.)   │   │
│  │ ├── Grant SharePoint site access                        │   │
│  │ ├── Create 3CX extension (if phone needed)              │   │
│  │ └── Set up email signature template                     │   │
│  └──────────────────────────┬──────────────────────────────┘   │
│                             ▼                                   │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │ PHASE 4: COMMUNICATE (n8n)                              │   │
│  │ ├── Send welcome email to employee (credentials + MFA)  │   │
│  │ ├── Send IT summary to manager                          │   │
│  │ ├── Send confirmation to HR                             │   │
│  │ ├── Post in #new-hires Slack channel                    │   │
│  │ └── Schedule 1-week IT check-in reminder                │   │
│  └──────────────────────────┬──────────────────────────────┘   │
│                             ▼                                   │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │ PHASE 5: DOCUMENT (n8n)                                 │   │
│  │ ├── Log all provisioned accounts and access             │   │
│  │ ├── Update employee inventory                           │   │
│  │ ├── Create employee IT profile in Notion/Supabase       │   │
│  │ └── Generate onboarding completion report               │   │
│  └─────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────┘
```

---

## Offboarding Pipeline

```
┌─────────────────────────────────────────────────────────────────┐
│              AUTOMATED OFFBOARDING PIPELINE                      │
│                                                                 │
│  TRIGGER: Manager submits offboard request                      │
│                                                                 │
│  PHASE 1: IMMEDIATE LOCKDOWN                                   │
│  ├── Block M365 sign-in                                        │
│  ├── Reset password to random                                  │
│  ├── Revoke all active sessions and tokens                     │
│  ├── Remove from VPN (delete WireGuard peer)                   │
│  └── Disable 3CX extension                                     │
│                                                                 │
│  PHASE 2: ACCESS REMOVAL                                       │
│  ├── Remove from all M365 security groups                      │
│  ├── Remove from distribution lists                            │
│  ├── Remove from Teams channels                                │
│  ├── Revoke SharePoint permissions                             │
│  ├── Disable internal tool accounts                            │
│  └── Remove from shared mailboxes                              │
│                                                                 │
│  PHASE 3: DATA HANDLING                                        │
│  ├── Set email forwarding to manager (30 days)                 │
│  ├── Convert mailbox to shared (retain data)                   │
│  ├── Transfer OneDrive ownership to manager                    │
│  ├── Export any critical data                                  │
│  └── Apply litigation hold if required by legal                │
│                                                                 │
│  PHASE 4: CLEANUP (scheduled 30 days later)                    │
│  ├── Reclaim M365 license                                      │
│  ├── Remove email forwarding                                   │
│  ├── Archive or delete shared mailbox                          │
│  ├── Delete user account (if policy allows)                    │
│  └── Final report to HR                                        │
│                                                                 │
│  PHASE 5: DOCUMENTATION                                       │
│  ├── Log all deprovisioning actions                            │
│  ├── Update employee inventory (status: offboarded)            │
│  ├── Send completion confirmation to HR + manager              │
│  └── Generate offboarding audit report                         │
└─────────────────────────────────────────────────────────────────┘
```

---

## Access Matrix

### Department-Based Access Templates

| System | Engineering | Sales | Marketing | Finance | Executive |
|--------|:-----------:|:-----:|:---------:|:-------:|:---------:|
| M365 E3/E5 | E3 | E3 | E3 | E3 | E5 |
| Teams - General | Yes | Yes | Yes | Yes | Yes |
| Teams - Engineering | Yes | — | — | — | Yes |
| Teams - Sales | — | Yes | — | — | Yes |
| SharePoint - Company | Read | Read | Read | Read | Full |
| SharePoint - Finance | — | — | — | Full | Full |
| VPN Access | Yes | — | — | — | Yes |
| 3CX Extension | Optional | Yes | — | Optional | Yes |
| CRM | — | Yes | Yes | — | Yes |
| GitHub | Yes | — | — | — | — |

---

## Automation Architecture

```
┌────────────────────────────────────────────────────────────┐
│            ONBOARDING/OFFBOARDING AUTOMATION                │
│                                                            │
│  TRIGGER LAYER:                                            │
│  ├── HR form (Typeform/Google Forms)                       │
│  ├── Email to IT inbox (parsed by n8n)                     │
│  └── Manager request via Slack command                     │
│                                                            │
│  ORCHESTRATION LAYER:                                      │
│  ├── n8n workflow (main pipeline)                          │
│  ├── Conditional routing (by department/role)              │
│  └── Error handling with retry and alerting                │
│                                                            │
│  EXECUTION LAYER:                                          │
│  ├── Microsoft Graph API (M365 provisioning)               │
│  ├── Python scripts (VPN, internal tools)                  │
│  ├── SSH commands (server access provisioning)             │
│  └── API calls (Slack, 3CX, CRM)                          │
│                                                            │
│  NOTIFICATION LAYER:                                       │
│  ├── Email to employee (credentials)                       │
│  ├── Email to HR (confirmation)                            │
│  ├── Slack post (team notification)                        │
│  └── Log to inventory database                             │
└────────────────────────────────────────────────────────────┘
```

---

## Compliance and Audit

### Audit Trail

```
Every onboarding/offboarding action is logged:

{
  "action_id": "onboard_2026-04-10_001",
  "type": "onboard",
  "employee": "Jane Doe",
  "department": "Engineering",
  "triggered_by": "HR Manager",
  "timestamp": "2026-04-10T09:15:00Z",
  "actions_completed": [
    { "action": "create_m365_account", "status": "success" },
    { "action": "assign_e3_license", "status": "success" },
    { "action": "enable_mfa", "status": "success" },
    { "action": "add_to_groups", "status": "success", "groups": 4 },
    { "action": "provision_vpn", "status": "success" },
    { "action": "send_welcome_email", "status": "success" }
  ],
  "total_time": "3 minutes 42 seconds",
  "completed_by": "automated (n8n)"
}
```

---

## 👋 Hire Me

I'm **Tanveer Hussain** — an IT Automation Engineer who builds automated employee onboarding and offboarding pipelines with n8n, Microsoft 365, and custom scripting.

| Platform | Link |
|----------|------|
| **Upwork** | [Hire me on Upwork](https://www.upwork.com/freelancers/~01a14d825a9bd8689d) |
| **LinkedIn** | [Connect on LinkedIn](https://www.linkedin.com/in/tanveer-hussain-277119196/) |
| **GitHub** | [View all projects](https://github.com/tannu64) |

---

### Keywords

`IT Onboarding Automation` `Employee Offboarding Automation` `User Provisioning Workflow` `M365 User Lifecycle` `n8n Employee Automation` `IT Deprovisioning` `Access Management Automation` `Employee IT Lifecycle` `Automated User Provisioning` `Identity Lifecycle Management` `IT Operations Automation` `HR IT Integration` `Compliance Audit Trail` `Microsoft Graph Automation` `IT Process Automation`
