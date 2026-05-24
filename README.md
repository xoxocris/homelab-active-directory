# Home Lab — Active Directory & Windows Server 🖥️

A self-built home lab environment running Windows Server with Active Directory Domain Services. Built to develop hands-on IT administration skills and practice real-world helpdesk workflows outside of formal training.

---

## Lab Overview

| Component | Details |
|---|---|
| OS | Windows Server (AD DS role enabled) |
| Domain | Local test domain |
| Clients | Windows 10/11 workstations joined to domain |
| Tools | Active Directory Users & Computers, Group Policy Management, DNS Manager |

---

## What I Configured

### Active Directory
- Created and organized Organizational Units (OUs) by department
- Provisioned and deprovisioned user accounts
- Managed group memberships and permission assignments
- Practiced password resets and account unlock procedures

### Group Policy
- Created and linked GPOs at OU level
- Configured login scripts, desktop policies, and security settings
- Tested GPO inheritance and override behavior

### DNS & DHCP
- Configured forward and reverse lookup zones
- Set up DHCP scopes and reservations for lab machines
- Troubleshot DNS resolution issues between domain clients

---

## Helpdesk Scenarios Practiced

- **Account locked out** — unlock via ADUC, verify last logon, document resolution
- **New employee onboarding** — create user, assign OU, set group memberships, configure email
- **Permission denied** — trace group membership, identify missing access, escalate or resolve
- **GPO not applying** — run `gpresult`, check OU linkage, force update with `gpupdate /force`
- **Password reset** — reset in ADUC, set "must change at next logon", confirm with user

---

## Skills Demonstrated

- Windows Server administration
- Active Directory user and group management
- Group Policy creation and troubleshooting
- DNS/DHCP configuration
- Helpdesk ticket simulation and documentation

---

## Status

Active and ongoing. Expanding to include PowerShell automation scripts for common AD tasks.
