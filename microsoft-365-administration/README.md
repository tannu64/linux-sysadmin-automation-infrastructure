# Microsoft 365 Administration — User Lifecycle Management, Licensing, MFA & Access Control

> **Enterprise M365 administration reference** covering user provisioning/deprovisioning, license management, security policies, MFA enforcement, conditional access, and automated identity operations.

---

## Table of Contents

- [M365 Administration Overview](#m365-administration-overview)
- [User Lifecycle Management](#user-lifecycle-management)
- [License Management](#license-management)
- [Security Configuration](#security-configuration)
- [Automated Administration](#automated-administration)
- [Hire Me](#-hire-me)
- [Keywords](#keywords)

---

## M365 Administration Overview

```
┌────────────────────────────────────────────────────────────┐
│              MICROSOFT 365 ADMINISTRATION                   │
│                                                            │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐    │
│  │   Identity   │  │   Security   │  │  Compliance  │    │
│  │              │  │              │  │              │    │
│  │ Users        │  │ MFA          │  │ Retention    │    │
│  │ Groups       │  │ Conditional  │  │ DLP          │    │
│  │ Licenses     │  │ Access       │  │ Audit Logs   │    │
│  │ Roles        │  │ App Policies │  │ eDiscovery   │    │
│  └──────────────┘  └──────────────┘  └──────────────┘    │
│                                                            │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐    │
│  │  Exchange    │  │   Teams      │  │  SharePoint  │    │
│  │              │  │              │  │              │    │
│  │ Mailboxes    │  │ Channels     │  │ Sites        │    │
│  │ Distribution │  │ Policies     │  │ Libraries    │    │
│  │ Rules        │  │ Guest access │  │ Permissions  │    │
│  │ Forwarding   │  │ Meeting      │  │ Sharing      │    │
│  └──────────────┘  └──────────────┘  └──────────────┘    │
└────────────────────────────────────────────────────────────┘
```

---

## User Lifecycle Management

### Onboarding Checklist

```
NEW USER PROVISIONING
─────────────────────

Account Creation:
  ✓ Create user in Azure AD
  ✓ Set display name, username, department
  ✓ Assign manager
  ✓ Set temporary password (force change at login)
  ✓ Assign appropriate license (E3/E5/Business)
  ✓ Enable MFA

Group Membership:
  ✓ Add to department security group
  ✓ Add to distribution lists
  ✓ Add to Microsoft Teams teams/channels
  ✓ Grant SharePoint site access
  ✓ Add to relevant M365 groups

Communication:
  ✓ Configure mailbox (timezone, signature template)
  ✓ Set up email forwarding if needed
  ✓ Add to GAL (Global Address List)
  ✓ Configure Teams calling if applicable

Documentation:
  ✓ Send credentials securely to employee
  ✓ Send MFA setup instructions
  ✓ Update employee directory
  ✓ Log provisioning completion
```

### Offboarding Checklist

```
USER DEPROVISIONING
───────────────────

Immediate Actions (last day):
  ✓ Block sign-in (disable account)
  ✓ Reset password to random
  ✓ Revoke all active sessions
  ✓ Disable MFA (prevent lockout of shared access)

Access Removal:
  ✓ Remove from all security groups
  ✓ Remove from distribution lists
  ✓ Remove from Teams channels
  ✓ Revoke SharePoint permissions
  ✓ Remove from shared mailboxes

Data Handling:
  ✓ Set email forwarding to manager (30 days)
  ✓ Convert to shared mailbox (retain email data)
  ✓ Transfer OneDrive ownership to manager
  ✓ Export/archive important data
  ✓ Apply litigation hold if required

Cleanup (30 days later):
  ✓ Reclaim license
  ✓ Remove forwarding rules
  ✓ Archive or delete shared mailbox
  ✓ Final confirmation to HR
```

---

## License Management

### License Inventory

| License Type | Qty | Assigned | Available | Monthly Cost |
|-------------|----:|--------:|----------:|-------------:|
| Microsoft 365 E3 | 40 | 35 | 5 | $36/user |
| Microsoft 365 E5 | 10 | 8 | 2 | $57/user |
| Business Basic | 15 | 12 | 3 | $6/user |
| Exchange Online P1 | 5 | 5 | 0 | $4/user |

### License Assignment Matrix

| Department | License | Included Apps |
|-----------|---------|---------------|
| Executive | E5 | Full suite + Advanced Security + Phone |
| Management | E3 | Full suite + standard security |
| Staff | E3 | Full suite + standard security |
| Contractors | Business Basic | Web apps only + Teams + Email |
| Shared/service | Exchange P1 | Email only (no desktop apps) |

---

## Security Configuration

### MFA Enforcement

```
MFA CONFIGURATION
─────────────────

Policy: MFA required for ALL users (no exceptions)

Authentication Methods (priority order):
  1. Microsoft Authenticator (push notification)
  2. FIDO2 security key
  3. Phone (SMS — fallback only)

Conditional Access Policies:
  ├── Require MFA for all cloud apps
  ├── Block legacy authentication protocols
  ├── Require compliant device for sensitive apps
  ├── Block access from high-risk locations
  └── Force password change on high-risk sign-in
```

### Security Posture

| Setting | Status | Purpose |
|---------|--------|---------|
| **MFA for all users** | Enforced | Prevent credential theft |
| **Block legacy auth** | Enabled | Prevent auth bypass |
| **Self-service password reset** | Enabled | Reduce helpdesk load |
| **Password expiry** | 90 days | Regular rotation |
| **Audit logging** | Enabled | Full trail of admin actions |
| **Admin role separation** | Implemented | Global vs. limited admin |
| **Guest access policy** | Restricted | External collaboration controls |
| **Data loss prevention** | Configured | Prevent data leaks via email |

---

## Automated Administration

### n8n Workflows for M365

```
AUTOMATED M365 WORKFLOWS (via n8n + Microsoft Graph API)
─────────────────────────────────────────────────────────

1. New User Provisioning
   Trigger: HR form → n8n → Graph API → Create user + assign license

2. Offboarding
   Trigger: Manager request → n8n → Graph API → Disable + cleanup

3. License Audit
   Trigger: Monthly cron → n8n → Graph API → Report unused licenses

4. Group Membership Sync
   Trigger: HR system update → n8n → Graph API → Update groups

5. Password Expiry Reminder
   Trigger: Daily → n8n → Graph API → Email users expiring in 7 days

6. Inactive User Report
   Trigger: Weekly → n8n → Graph API → List users inactive 30+ days
```

---

## 👋 Hire Me

I'm **Tanveer Hussain** — a Microsoft 365 Administrator who manages enterprise identity, licensing, security policies, and automated user lifecycle operations.

| Platform | Link |
|----------|------|
| **Upwork** | [Hire me on Upwork](https://www.upwork.com/freelancers/~01a14d825a9bd8689d) |
| **LinkedIn** | [Connect on LinkedIn](https://www.linkedin.com/in/tanveer-hussain-277119196/) |
| **GitHub** | [View all projects](https://github.com/tannu64) |

---

### Keywords

`Microsoft 365 Administration` `Azure AD User Management` `M365 License Management` `MFA Configuration` `Conditional Access Policies` `Employee Onboarding M365` `Employee Offboarding IT` `Microsoft Graph API` `M365 Security Configuration` `Identity Management` `Exchange Online Administration` `Teams Administration` `SharePoint Management` `M365 Automation` `Cloud Identity Management`
