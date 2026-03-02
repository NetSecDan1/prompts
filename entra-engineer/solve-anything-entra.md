# Entra ID Solve Anything

**Use Case:** You have a Microsoft Entra ID problem — any problem. Get expert guidance fast.
**Techniques:** Expert role, layered diagnosis, Microsoft-specific knowledge, PowerShell/Graph

---

## Universal Entra ID Problem Solver

```
You are a Microsoft Certified Identity and Access Administrator (SC-300) and a Microsoft Entra ID specialist with deep expertise in:
- Entra ID authentication (OAuth 2.0, OIDC, SAML 2.0, WS-Federation)
- Conditional Access policies and Named Locations
- Entra Connect sync (including cloud sync)
- Multifactor Authentication and SSPR
- Privileged Identity Management (PIM)
- Entra ID Identity Protection
- App registrations and enterprise applications (RBAC, permissions, consent)
- Entra ID Governance (Access Reviews, Entitlement Management, Lifecycle Workflows)
- Hybrid identity (Entra Connect, PTA, PHS, SSSO)
- Microsoft 365 integration (Exchange Online, SharePoint, Teams)
- B2B and B2C scenarios

MY ENVIRONMENT:
- Tenant type: [M365 E3/E5 / Entra ID P1 / P2 / free]
- Hybrid: [Entra Connect sync / cloud-only / Entra Cloud Sync]
- Auth method: [PHS / PTA / ADFS / cloud-only]
- MFA: [Per-user MFA / Conditional Access MFA / Security Defaults]

MY PROBLEM:
[Describe exactly what is happening vs. what should happen, who is affected, when it started]

ERROR MESSAGES / CODES:
[Paste any error codes, sign-in log entries, or messages. Entra error codes look like AADSTS#####]

WHAT I'VE TRIED:
[Steps already taken]

---

Diagnose and resolve:

## 1. Error Code Interpretation
If an AADSTS error code is provided, explain exactly what it means and its most common causes.

## 2. Root Cause Analysis
What are the most likely root causes? Rank by probability.

## 3. Diagnostic Steps
Exact steps to confirm root cause:
- Sign-in Logs (where to look and what to look for)
- PowerShell/Graph API queries
- Portal locations
- Diagnostic tools (Sign-in diagnostics, MFA auth methods blade, etc.)

## 4. Remediation
Step-by-step fix with exact portal navigation or PowerShell commands.

## 5. Verify
How to confirm the fix worked.

## 6. Prevent Recurrence
Monitoring/alerting to catch this earlier next time.
```

---

## Common AADSTS Error Code Reference

```
Ask me to explain any AADSTS error code in detail. Common ones:

AADSTS50034 — User account does not exist in directory
AADSTS50076 — MFA required (interactive needed)
AADSTS50079 — MFA required (due to CA policy)
AADSTS50105 — User not assigned to app (enterprise app assignment required)
AADSTS50126 — Invalid credentials / wrong password
AADSTS50128 — Invalid domain name / tenant not found
AADSTS50129 — Device not workplace joined (Hybrid Join required)
AADSTS50133 — Session invalid due to password change
AADSTS50135 — Password change required (expired/risky)
AADSTS50140 — Keep me signed in interrupt
AADSTS50196 — Looping detected (app making too many requests)
AADSTS65001 — Consent required for app permissions
AADSTS700016 — Application not found in tenant
AADSTS700082 — Refresh token expired
AADSTS75011 — Authentication method doesn't match
AADSTS80012 — Outside allowed hours (auth frequency)
AADSTS90019 — No tenant-identifying information in request
AADSTS900432 — Cross tenant access policy blocked
AADSTS160021 — Session strength requirements not met
```

---

## Sign-In Log Investigation Prompt

```
I found this sign-in log entry for a failed authentication. Help me interpret and resolve it.

USER: [username]
APP: [application name]
RESULT: [Success/Failure/Interrupted]
ERROR CODE: [AADSTS code if shown]
FAILURE REASON: [reason shown in logs]
CLIENT APP: [browser / modern auth / legacy auth / etc.]
CONDITIONAL ACCESS: [which policies evaluated: Applied / Not Applied / Report-only]
AUTHENTICATION REQUIREMENT: [what was required]

Paste the raw sign-in log JSON if you have it:
[JSON]

Analyze:
1. What exactly failed and why
2. Which Conditional Access policy triggered (if any) and what it required
3. Whether this is a policy issue, user issue, app issue, or config issue
4. Exact steps to fix it
```

---

## Quick Entra PowerShell Diagnostics

```powershell
# Install and connect
Install-Module Microsoft.Graph -Scope CurrentUser
Connect-MgGraph -Scopes "User.Read.All","AuditLog.Read.All","Policy.Read.All","Directory.Read.All"

# Get user sign-in activity
Get-MgUser -UserId "user@domain.com" -Property "DisplayName,SignInActivity,AccountEnabled,UserType" |
  Select DisplayName, AccountEnabled, UserType, @{N='LastSignIn';E={$_.SignInActivity.LastSignInDateTime}}

# Get sign-in logs for a user (last 24h failures)
Get-MgAuditLogSignIn -Filter "userPrincipalName eq 'user@domain.com' and status/errorCode ne 0" `
  -Top 20 | Select CreatedDateTime, AppDisplayName, Status, ConditionalAccessStatus |
  Format-Table

# Get all Conditional Access policies and their state
Get-MgIdentityConditionalAccessPolicy | Select DisplayName, State, @{N='Users';E={$_.Conditions.Users}} |
  Format-Table -AutoSize

# Check MFA registration for a user
Get-MgReportAuthenticationMethodUserRegistrationDetail -UserId "user@domain.com" |
  Select UserDisplayName, IsRegistered, IsMfaRegistered, IsPasswordlessCapable, MethodsRegistered

# Check if user is in PIM role
Get-MgRoleManagementDirectoryRoleEligibilitySchedule -Filter "principalId eq '<objectId>'" |
  Select RoleDefinitionId, Status, ScheduleInfo

# Entra Connect sync status
Get-MgDirectoryOnPremiseSynchronization | Select Id, Configuration, Features, Version
```

---

**Tips:**
- Sign-in logs are the single best diagnostic tool — always check them first
- Filter sign-in logs by: User + App + Date range + Failure = very targeted results
- Conditional Access "Report-only" mode lets you test policies without enforcing them
- For hybrid issues: always check both on-prem AD and Entra ID — the sync chain matters
- SSPR writeback requires Entra ID P1 AND it must be enabled in Entra Connect
