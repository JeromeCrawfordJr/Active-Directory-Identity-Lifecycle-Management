# Active Directory Identity Lifecycle Management

**Author:** Jerome Crawford Jr.  
**Project type:** Simulated IAM training lab  
**Technologies:** Windows Server 2025 Server Core | AD DS | PowerShell | CSV

## Project overview

Simulated approved service-desk onboarding, department transfer, offboarding and account auditing.

[Open the annotated evidence portfolio (PDF)](Evidence-Portfolio.pdf)

## Selected implementation evidence

### 01. Provision a Finance identity

**What I did:** I created Marcus Johnson and retrieved the directory record.

**Verification / result:** The output shows Finance department and Enabled = False at initial provisioning.

![Provision a Finance identity](screenshots/01-finance-user-provisioning.png)

*Source: submitted Lab 06 PDF, page 2.*

### 02. Verify Finance security group

**What I did:** I created and queried Finance-Team for department-based administration.

**Verification / result:** GroupCategory = Security and GroupScope = Global.

![Verify Finance security group](screenshots/02-finance-security-group.png)

*Source: submitted Lab 06 PDF, page 2.*

### 03. Verify account state and lockout status

**What I did:** I set a temporary password and enabled the account, then queried account properties.

**Verification / result:** Enabled = True, LockedOut = False and BadPwdCount = 0. The screenshot does not display the change-password-at-logon flag.

![Verify account state and lockout status](screenshots/03-account-activation.png)

*Source: submitted Lab 06 PDF, page 3.*

### 04. Inspect domain password policy

**What I did:** I queried the default domain password and account lockout settings.

**Verification / result:** Get-ADDefaultDomainPasswordPolicy displays the configured complexity, age and lockout values; inspection is not a claim of hardening.

![Inspect domain password policy](screenshots/04-password-policy.png)

*Source: submitted Lab 06 PDF, page 3.*

### 05. Verify Finance-to-HR transfer

**What I did:** I updated the employee department as part of a simulated mover request.

**Verification / result:** Department = Human Resources. The source report describes Finance-Team removal and HR-Team assignment; this screenshot verifies the attribute only.

![Verify Finance-to-HR transfer](screenshots/05-department-transfer.png)

*Source: submitted Lab 06 PDF, page 4.*

### 06. Verify offboarded account status

**What I did:** I disabled Marcus Johnson without deleting the directory object.

**Verification / result:** Get-ADUser returns Enabled = False.

![Verify offboarded account status](screenshots/06-disable-user.png)

*Source: submitted Lab 06 PDF, page 5.*

### 07. Verify final group membership

**What I did:** I removed department-specific group membership and queried remaining groups.

**Verification / result:** The result lists only Domain Users; neither Finance-Team nor HR-Team appears.

![Verify final group membership](screenshots/07-remove-entitlements.png)

*Source: submitted Lab 06 PDF, page 5.*

### 08. Audit disabled user accounts

**What I did:** I used Search-ADAccount and Select-Object to list disabled user identities.

**Verification / result:** Five records are returned, including Marcus Johnson. Guest and krbtgt were not modified.

![Audit disabled user accounts](screenshots/08-disabled-account-audit.png)

*Source: submitted Lab 06 PDF, page 6.*

### 09. Validate exported CSV evidence

**What I did:** I re-imported the disabled-account CSV and displayed its contents.

**Verification / result:** The five records match the prior disabled-user query.

![Validate exported CSV evidence](screenshots/09-csv-validation.png)

*Source: submitted Lab 06 PDF, page 6.*

## Scope and validation boundaries

No production users or external sessions were tested. The supplied transfer screenshot verifies department attributes but does not independently display HR group membership at transfer; the report describes the group changes.

## Evidence handling

Images are extracted from the submitted lab reports. Some screenshots are cropped or masked for privacy and clarity; no command output or application result was generated or altered. Review all files before making the repository public.
