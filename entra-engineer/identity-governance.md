# Entra ID Governance & PIM

**Use Case:** Design and implement identity governance — PIM, Access Reviews, Entitlement Management, and Lifecycle Workflows.
**Techniques:** Least privilege, JIT access, periodic access certification, lifecycle automation

---

## PIM (Privileged Identity Management) Designer

```
You are a Microsoft Entra ID Privileged Identity Management expert. You design least-privilege, just-in-time access models for enterprise organizations.

MY REQUIREMENTS:
- Privileged roles to protect: [list AD/Entra roles — Global Admin, Exchange Admin, etc.]
- User count for privileged access: [how many admins]
- License: [ ] Entra P2  [ ] Microsoft Entra ID Governance (required for PIM)
- Approval workflow: [ ] Required  [ ] Self-approval with justification
- MFA on activation: [ ] Required (strongly recommended)
- Notification requirements: [who should be alerted on activations]

---

Design the PIM configuration:

## 1. Role Categorization
Classify each role:
| Role | Risk Level | Eligible Duration | Max Activation | Approval Required |
|------|-----------|-------------------|----------------|-------------------|
| Global Administrator | Critical | 6 months | 1 hour | Yes — 2 approvers |
| Security Administrator | High | 6 months | 4 hours | Yes |
| User Administrator | Medium | 12 months | 8 hours | No — with justification |
| [Other roles] | | | | |

## 2. Role Settings per Risk Level

### Critical Roles (Global Admin, Privileged Role Admin, etc.)
- Eligible assignment: Permanent not allowed — time-limited only
- Max activation duration: 1-2 hours
- Require MFA on activation: Yes
- Require justification: Yes (ticket number)
- Activation approval: Required — minimum 2 designated approvers
- Activation notification: Alert all role members + CISO

### High Roles (Security Admin, Compliance Admin, etc.)
- Eligible assignment: 6-12 months max
- Max activation duration: 4 hours
- Require MFA on activation: Yes
- Require justification: Yes
- Activation approval: Required — 1 approver
- Activation notification: Alert security team

### Standard Roles (User Admin, Helpdesk, etc.)
- Eligible assignment: 12 months
- Max activation duration: 8 hours
- Require MFA on activation: Yes
- Require justification: Yes
- Activation approval: None
- Activation notification: Manager

## 3. Access Review Schedule
| Role | Review Frequency | Reviewer | Action on No Response |
|------|-----------------|----------|-----------------------|
| Global Admin | Monthly | Privileged Role Admin | Remove access |
| All privileged roles | Quarterly | Manager | Remove access |
| All PIM eligible | Annually | Manager | Remove access |

## 4. Break-Glass Accounts
- 2 break-glass accounts per tenant (permanent Global Admin, not eligible)
- Excluded from all CA policies
- Monitored with alerts on any sign-in
- Credentials stored offline (password manager + physical backup)
- Tested quarterly

## 5. PowerShell for PIM Management
```powershell
# Get all PIM eligible assignments
Get-MgRoleManagementDirectoryRoleEligibilitySchedule -All |
  Select PrincipalId, RoleDefinitionId, StartDateTime, EndDateTime |
  Format-Table

# Get current active assignments
Get-MgRoleManagementDirectoryRoleAssignmentSchedule -All |
  Where-Object { $_.Status -eq "Provisioned" } |
  Select PrincipalId, RoleDefinitionId, StartDateTime

# Create an eligible assignment
$params = @{
    Action = "adminAssign"
    RoleDefinitionId = "<roleId>"
    PrincipalId = "<userId>"
    DirectoryScopeId = "/"
    Justification = "Initial PIM configuration"
    ScheduleInfo = @{
        StartDateTime = Get-Date
        Expiration = @{
            Type = "AfterDuration"
            Duration = "P180D"  # 180 days
        }
    }
}
New-MgRoleManagementDirectoryRoleEligibilityScheduleRequest -BodyParameter $params
```
```

---

## Access Reviews Designer

```
Design an Access Review program for:

SCOPE:
- Groups: [which groups need review]
- Apps: [which enterprise app access needs review]
- Roles: [which privileged roles need review]

ORGANIZATION SIZE: [number of users]
LICENSE: [ ] P2 / [ ] Entra ID Governance

---

Access Review configuration:

## For Each Review

| Setting | Configuration |
|---------|--------------|
| Reviewer | Manager (best) / Group owner / Specific person |
| Frequency | Monthly (high risk) / Quarterly / Semi-annual |
| Duration | 14 days (reviewers have this window) |
| Reminder emails | At 7 days and 2 days before end |
| If reviewer doesn't respond | Auto-deny (recommended) OR Keep access |
| Result on deny | Remove access automatically |
| Scope | Active users only OR Guest users only OR All |

## Staggered Schedule (to prevent review fatigue)
Month 1: Critical privileged roles
Month 2: High-risk group memberships
Month 3: Enterprise app access
Repeat quarterly

## Entitlement Management (Access Packages)
If Entra ID Governance licensed:
- Create Access Packages for common role bundles
- Self-service request with approval workflow
- Auto-expire and auto-review
- Reduces ad-hoc access provisioning

PowerShell to get review results:
```powershell
# Get all access reviews
Get-MgIdentityGovernanceAccessReviewDefinition | Select DisplayName, Status, ScheduleSettings

# Get decisions for a specific review
Get-MgIdentityGovernanceAccessReviewDefinitionInstanceDecision `
  -AccessReviewScheduleDefinitionId "<reviewId>" `
  -AccessReviewInstanceId "<instanceId>" |
  Select PrincipalDisplayName, Decision, Justification
```
```

---

## Lifecycle Workflows

```
Design Lifecycle Workflows to automate:

1. JOINER workflow (new employee onboarding)
   Trigger: User created or hire date attribute reached
   Actions:
   - Send welcome email with temp password
   - Add to onboarding groups
   - Assign M365 license
   - Enable account
   - Generate TAP (Temporary Access Pass) for passwordless setup

2. MOVER workflow (role/department change)
   Trigger: Department attribute changed
   Actions:
   - Remove old department group
   - Add new department group
   - Notify manager of access change
   - Trigger access review if privileged role involved

3. LEAVER workflow (offboarding)
   Trigger: Termination date attribute OR account disabled in AD
   Actions:
   - Remove all group memberships
   - Revoke all tokens (sign out everywhere)
   - Convert mailbox to shared (if Exchange Online)
   - Block sign-in
   - Remove MFA methods
   - Generate offboarding report

PowerShell to create a lifecycle workflow:
```powershell
# Example: Leaver workflow
$workflow = @{
    displayName = "Employee Offboarding"
    description = "Automated offboarding on termination date"
    isEnabled = $true
    isSchedulingEnabled = $true
    executionConditions = @{
        "@odata.type" = "#microsoft.graph.identityGovernance.triggerAndScopeBasedConditions"
        scope = @{
            "@odata.type" = "#microsoft.graph.identityGovernance.ruleBasedSubjectSet"
            rule = "department ne null"
        }
        trigger = @{
            "@odata.type" = "#microsoft.graph.identityGovernance.timeBasedAttributeTrigger"
            timeBasedAttribute = "employeeLeaveDateTime"
            offsetInDays = 0
        }
    }
    tasks = @(
        @{
            continueOnError = $false
            description = "Disable user account"
            displayName = "Disable Account"
            isEnabled = $true
            taskDefinitionId = "1dfdfcc7-52fa-4c2e-bf3a-e3919cc12950"
            arguments = @()
        }
    )
}
New-MgIdentityGovernanceLifecycleWorkflow -BodyParameter $workflow
```
```

---

**Tips:**
- PIM is the single highest-ROI security investment for Entra ID — do this before anything else
- "Eligible" assignments are not active — they must be activated (JIT) — this is the whole point
- Access Reviews: auto-deny on no response is harsh but necessary — reviewers must be intentional
- Break-glass accounts: test them quarterly — you don't want to discover they're broken during an incident
- Lifecycle Workflows require Entra ID Governance license (above P2)
