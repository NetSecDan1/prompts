# Conditional Access Policy Designer

**Use Case:** Design, troubleshoot, and optimize Conditional Access policies in Microsoft Entra ID.
**Techniques:** Signal-based access control, policy layering, what-if analysis, zero trust

---

## CA Policy Design Prompt

```
You are a Microsoft Entra ID Conditional Access expert who has designed Zero Trust access policies for enterprise organizations. You understand the interaction between CA policies, authentication strengths, compliance states, and session controls.

WHAT I NEED TO ACHIEVE:
[Describe the security requirement or access scenario in plain English]

ENVIRONMENT:
- License: [ ] P1  [ ] P2  [ ] E3  [ ] E5
- Devices: [ ] Hybrid Joined  [ ] Entra Joined  [ ] BYOD/unmanaged  [ ] All of above
- Apps: [which apps need this policy — M365, specific app, all cloud apps]
- Users: [which users/groups/roles this applies to]
- MFA status: [per-user MFA / Security Defaults / CA-managed / mixed]

EXISTING CA POLICIES (if any):
[Brief description of current policies to avoid conflicts]

---

Design the Conditional Access policy:

## 1. Policy Intent Statement
In one sentence: what is this policy trying to achieve?

## 2. Policy Configuration
| Field | Setting |
|-------|---------|
| **Name** | [suggested name following convention] |
| **State** | Report-only (test first) |
| **Users** | Include: / Exclude: |
| **Target resources** | Which apps |
| **Conditions — Sign-in risk** | Low/Medium/High/None |
| **Conditions — User risk** | Low/Medium/High/None |
| **Conditions — Platforms** | Windows/iOS/Android/All |
| **Conditions — Locations** | Named locations/Any |
| **Conditions — Client apps** | Browser/Modern auth/Legacy |
| **Conditions — Device filter** | Filter expression if needed |
| **Grant controls** | Require MFA / Compliant device / Hybrid join / Terms of use |
| **Session controls** | Sign-in frequency / Persistent browser session / App enforced |

## 3. Grant vs. Block Recommendation
Should this policy GRANT with requirements or BLOCK entirely?

## 4. Exclusions (Important!)
What must be excluded to avoid lockout?
- Break-glass accounts (always)
- Service accounts (if applicable)
- Specific apps that will break (if applicable)
- Legacy auth requirements (if applicable)

## 5. Testing Plan
1. Set to Report-only mode
2. Use What-If tool: [specific test scenarios]
3. Test with pilot user
4. Monitor Sign-in logs for 48h
5. Move to On

## 6. Conflict Analysis
Will this policy conflict with other common CA configurations?
```

---

## CA Policy Templates

### Require MFA for All Users (Baseline)

```
Policy: "BASELINE — Require MFA for All Users"
Assignments:
  Users: All users
  Exclude: Break-glass accounts, Directory Sync Account
  Target resources: All cloud apps
  Exclude apps: None (or Windows Azure Service Management if needed)
  Conditions: None (catch-all)
Grant: Require MFA (or Authentication Strength: Phishing-resistant if P2)
Session: None
State: Report-only first, then On
```

### Block Legacy Authentication

```
Policy: "BLOCK — Legacy Authentication Protocols"
Assignments:
  Users: All users
  Exclude: Break-glass accounts only
  Target resources: All cloud apps
  Conditions:
    Client apps: Exchange ActiveSync clients, Other clients
Grant: BLOCK
Rationale: Legacy auth cannot do MFA — massive attack surface
Note: Monitor closely first — may break old devices/apps
```

### Require Compliant Device (Corporate Resources)

```
Policy: "REQUIRE — Compliant Device for Corporate Apps"
Assignments:
  Users: All users
  Exclude: Break-glass, service accounts
  Target resources: [specific corporate apps] OR All cloud apps
  Conditions:
    Platforms: Windows, macOS, iOS, Android
    Client apps: Browser, Mobile apps and desktop clients
Grant: Require: Compliant device OR Hybrid Azure AD joined (for on-prem machines)
Session: None
Note: Requires Intune enrollment for compliant device state
```

### High-Risk Sign-In Block

```
Policy: "BLOCK — High Risk Sign-ins"
Requires: Entra ID P2 + Identity Protection
Assignments:
  Users: All users
  Exclude: Break-glass only
  Target resources: All cloud apps
  Conditions:
    Sign-in risk: High
Grant: BLOCK or Require MFA + password change
Rationale: High-risk means Microsoft's ML detected likely compromise
```

### Admin Accounts — Phishing-Resistant MFA

```
Policy: "ADMINS — Require Phishing-Resistant MFA"
Assignments:
  Users: Roles: all privileged roles (Global Admin, etc.)
  Exclude: Break-glass accounts
  Target resources: All cloud apps
  Conditions: None
Grant: Require Authentication Strength: Phishing-resistant MFA
       (FIDO2 keys, Windows Hello for Business, Certificate-based auth)
Rationale: Admins are the #1 target — SMS/phone MFA is not enough
```

---

## The CA What-If Diagnostic

```
I need to understand why a user's sign-in was blocked/required something unexpected.

USER: [username or role]
APP: [application they were accessing]
DEVICE: [device state — compliant/non-compliant/hybrid joined/unmanaged]
LOCATION: [IP or named location]
AUTH METHOD: [what they used — password only, MFA, etc.]
RESULT: [what happened]

Help me:
1. Which CA policy likely triggered this?
2. What signal caused the policy to apply?
3. Is this the intended behavior?
4. If not intended: what change is needed — policy fix or user/device remediation?

And walk me through using the CA What-If tool in the portal to verify.
```

---

## CA Policy Audit

```
Review my Conditional Access policies for gaps, conflicts, and risks.

My current policies:
[List or paste your CA policy configurations]

Assess:
1. Coverage gaps — what scenarios are NOT covered?
2. Legacy auth exposure — is it fully blocked?
3. Break-glass — are emergency accounts properly excluded?
4. Admin protection — do privileged roles have stronger requirements?
5. Risk-based policies — are Identity Protection signals being used (if P2)?
6. Policy conflicts — do any policies contradict each other?
7. Overly broad blocks — anything that might cause widespread user impact?

Priority recommendations for improvement.
```

---

**Tips:**
- ALWAYS create break-glass (emergency) accounts and ALWAYS exclude them from every CA policy
- Test every policy in Report-only mode for at least 48 hours before enforcing
- The What-If tool in the CA portal is invaluable for predicting policy behavior
- CA policies are evaluated AND combined — a user can be affected by multiple policies simultaneously
- "All cloud apps" includes Entra ID itself — be careful not to lock everyone out
- Start with a baseline MFA policy and iterate — don't try to build everything at once
