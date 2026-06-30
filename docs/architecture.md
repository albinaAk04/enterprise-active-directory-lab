# Enterprise Architecture

## Overview

The lab simulates a small enterprise environment for **Akhadova Technologies**.

The infrastructure includes a Windows domain controller, enterprise networking services, Windows client management, and PowerShell administration.

---

## Network Architecture

```text
                    Internet
                        │
                 Home Network
                        │
                 ┌───────────────┐
                 │   MacBook Pro │
                 └───────┬───────┘
                         │
                    UTM Virtual Lab
                         │
          ┌──────────────┴──────────────┐
          │                             │
   Domain Controller             Windows Client
          │                             │
    Active Directory            Domain Joined
          │
      DNS Server
          │
     DHCP Server
          │
     Group Policy
```

---

## Components

| Component | Purpose |
|-----------|---------|
| Active Directory | User and computer management |
| DNS | Name resolution |
| DHCP | Automatic IP assignment |
| Group Policy | Centralized security configuration |
| Windows Client | Domain joined workstation |
| PowerShell | Administrative automation |

---

## Future Expansion

- Microsoft Entra ID
- Microsoft 365
- Intune
- Defender for Endpoint
- Microsoft Sentinel
