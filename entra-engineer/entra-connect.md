# Entra Connect Expert

**Use Case:** Design, configure, and troubleshoot Microsoft Entra Connect (formerly Azure AD Connect) sync.
**Techniques:** Sync architecture, attribute flow, filtering, troubleshooting sync errors

---

## Entra Connect Design Prompt

```
You are a Microsoft Entra Connect expert who has designed hybrid identity solutions for organizations from 500 to 500,000 users.

MY ENVIRONMENT:
- On-prem AD domains: [list them — single or multi-domain/forest?]
- User count: [total users to sync]
- Entra tenant: [single tenant? multi-geo?]
- M365 licenses: [E3/E5/F3 — affects which features matter]
- Current state: [new deployment / migration from older connector / reconfiguration]

REQUIREMENTS:
- Authentication: [ ] Password Hash Sync (PHS)  [ ] Pass-Through Auth (PTA)  [ ] ADFS
- SSPR Writeback: [ ] Required  [ ] Not needed
- Device Writeback: [ ] Required (Hybrid Join)  [ ] Not needed
- Group Writeback: [ ] Required  [ ] Not needed
- Exchange Hybrid: [ ] Yes  [ ] No

---

Design the Entra Connect deployment:

## 1. Authentication Method Recommendation
Compare PHS vs. PTA vs. ADFS for my requirements:
| Factor | PHS | PTA | ADFS |
|--------|-----|-----|------|
| On-prem dependency | Low | Medium | High |
| MFA support | Full | Full | Requires federation |
| Leaked credential detection | Yes | No | No |
| SSPR | Full writeback | Writeback needed | Complex |
| Recommendation for my scenario | | | |

Recommended: [recommendation with rationale]

## 2. Topology Design
- Staging server (always recommended): [where to place it]
- High availability: [active/passive with staging]
- Connector accounts: [what accounts are needed and permissions]

## 3. Sync Scope & Filtering
What should be synced:
- OU filtering: [which OUs to include/exclude]
- Domain filtering: [if multi-domain]
- Attribute filtering: [which attributes — important for data privacy]
- Object type filtering: [users only? users + groups + computers?]

## 4. Attribute Mapping
Key attribute decisions:
- sourceAnchor (immutableId): [objectGUID recommended for new, employeeID for migrations]
- UPN mapping: [mail vs. userPrincipalName — they should match]
- ProxyAddresses: [Exchange considerations]
- Custom attributes to sync (extensionAttributes)

## 5. Writeback Features
If enabled, what configuration is needed:
- Password writeback: requires Entra P1, specific connector account permissions
- Group writeback: which group types, target OU
- Device writeback: OU for device objects

## 6. Post-Install Verification
Checklist to verify sync is working correctly.
```

---

## Entra Connect Troubleshooting Prompt

```
My Entra Connect sync is having issues.

SYMPTOM:
[Describe: object not syncing, attribute not updating, sync errors, full sync triggered unexpectedly, etc.]

SYNC RULE DIRECTION: [ ] Inbound (AD → Entra)  [ ] Outbound (Entra → AD)

ERROR (if any):
[Paste from Synchronization Service Manager or portal]

WHAT I'VE CHECKED:
[Steps already taken]

---

Diagnose the Entra Connect issue:

## Step 1 — Check Synchronization Service Manager
Walk me through reading the Sync Service Manager:
- Operations tab: look for export errors, import errors
- Connectors tab: check connector state and pending exports

## Step 2 — Common Sync Errors

### AttributeValueMustBeUnique
Duplicate value in attribute (usually proxyAddresses or userPrincipalName):
```powershell
# Find the conflicting object
Get-MsolUser -HasErrorsOnly | Where-Object { $_.Errors[0].ErrorDetail -like "*AttributeValueMustBeUnique*" } |
  Select UserPrincipalName, Errors
```

### InvalidSoftMatch / ObjectTypeMismatch
Object exists in cloud with wrong type or wrong anchor value:
```powershell
# Force re-sync of specific object
Invoke-ADSyncRunProfile -ConnectorName "<domain.com>" -RunProfileName "Delta Synchronization"
```

### ExportedEntryCountExceeded (Accidental Delete Prevention)
Sync stopped because too many objects would be deleted:
```powershell
# Check the threshold
Get-ADSyncAADPasswordSyncConfiguration -SourceConnector "<connector>"

# Disable accidentally (CAREFULLY — only if you're SURE)
Disable-ADSyncExportDeletionThreshold
# Run sync
Start-ADSyncSyncCycle -PolicyType Delta
# Re-enable immediately
Enable-ADSyncExportDeletionThreshold -DeletionThreshold 500
```

## Step 3 — Specific Object Troubleshooting
```powershell
# Check what Entra Connect sees for a specific user
Import-Module ADSync
$user = Get-ADSyncMVObject -ObjectType person |
  Where-Object { $_.Attributes["accountName"].Values -contains "<samAccountName>" }
$user.Attributes

# Check connector space for an object
$cs = Get-ADSyncCSObject -DistinguishedName "<DN>" -ConnectorName "<domain.com>"
$cs.Attributes
```

## Step 4 — Force Sync
```powershell
# Delta sync (normal — only changed objects)
Start-ADSyncSyncCycle -PolicyType Delta

# Full sync (ALL objects — slow, use sparingly)
Start-ADSyncSyncCycle -PolicyType Initial

# Sync specific object
Invoke-ADSyncRunProfile -ConnectorName "<domain.com>" -RunProfileName "Delta Synchronization"
```

## Step 5 — Check Entra Portal
- Entra Admin Center → Identity → Hybrid Management → Entra Connect
- Check: Last sync time, Sync status, Entra Connect Health (if installed)
```

---

## Sync Rule Customization

```
I need to customize an Entra Connect sync rule to:
[Describe: sync a custom attribute / filter specific objects / change attribute flow]

CURRENT BEHAVIOR: [what happens now]
DESIRED BEHAVIOR: [what should happen]

Walk me through:
1. Whether to create an Inbound or Outbound custom rule
2. The precedence to set (lower = higher priority; keep below 100 to stay above built-in)
3. The scoping filter (which objects this rule applies to)
4. The join rules (how this connects to metaverse objects)
5. The transformations (the actual attribute mapping/expression)

Common sync rule expressions:
```
# Constant value
"Active"

# Direct mapping
[displayName]

# If/then
IIF(IsNullOrEmpty([department]),"Unknown",[department])

# String concatenation
[givenName] & " " & [sn]

# Lookup (map values)
Switch([userType], "Member", "Member", "Guest", "Guest", "")

# BitAnd (check a flag)
IIF(BitAnd([userAccountControl],2)=2,"Disabled","Enabled")
```
```

---

**Tips:**
- Never modify built-in sync rules — always create custom rules with precedence < 100
- Staging server is not optional — you need it for upgrades and disaster recovery
- Entra Connect Health (separate agent) is free and provides critical monitoring
- After any configuration change: run a Full Import + Full Sync, then verify before Delta
- SourceAnchor: if you choose objectGUID, set it correctly from the start — changing later is painful
- PHS is the recommended default — it enables leaked credential detection and is more resilient
