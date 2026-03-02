# Entra Engineer Prompts

Specialized prompts for Microsoft Entra ID (formerly Azure AD), hybrid identity, conditional access, Entra ID governance, and the broader Microsoft identity platform.

## Files

| File | Use Case |
|------|----------|
| [solve-anything-entra.md](./solve-anything-entra.md) | Universal Entra ID problem solver |
| [conditional-access.md](./conditional-access.md) | Design and troubleshoot Conditional Access policies |
| [entra-connect.md](./entra-connect.md) | Entra Connect sync design and troubleshooting |
| [identity-governance.md](./identity-governance.md) | Entitlement management, access reviews, PIM |
| [app-registrations.md](./app-registrations.md) | App registrations, enterprise apps, permissions |
| [troubleshooting.md](./troubleshooting.md) | Diagnose sign-in failures, MFA issues, sync errors |

## Quick Reference — Entra ID Key Concepts

| Concept | Description |
|---------|-------------|
| Tenant | Your Entra ID instance tied to a domain |
| Directory | The store of identities, groups, devices |
| User Principal Name (UPN) | user@domain.com — must match on-prem UPN for sync |
| Object ID | Immutable GUID for every Entra ID object |
| Entra Connect | Sync engine between on-prem AD and Entra ID |
| Pass-through Auth (PTA) | Auth happens on-prem, not in cloud |
| Password Hash Sync (PHS) | Hash of hash synced to cloud |
| SSPR | Self-Service Password Reset |
| PIM | Privileged Identity Management — JIT admin access |
| Conditional Access | Policy engine: if [signal] then [grant/block/require MFA] |
| Entra ID P1 | CA, SSPR, group-based licensing, hybrid join |
| Entra ID P2 | PIM, Identity Protection, Access Reviews |

## Quick Reference — Useful Graph PowerShell & Portal Locations

```powershell
# Connect
Connect-MgGraph -Scopes "User.Read.All","Group.Read.All","Policy.Read.All"

# Get a user
Get-MgUser -UserId user@domain.com -Property DisplayName,SignInActivity,AssignedLicenses

# Get all CA policies
Get-MgIdentityConditionalAccessPolicy | Select DisplayName, State

# Get MFA registration status
Get-MgReportAuthenticationMethodUserRegistrationDetail -UserId user@domain.com

# Get PIM assignments
Get-MgRoleManagementDirectoryRoleAssignment -Filter "roleDefinitionId eq '<roleId>'"

# Get sync errors
Get-MgDirectoryOnPremiseSynchronization
```
