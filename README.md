# Active-Directory-Identity-Lifecycle-Management
Enterprise Active Directory IAM lab demonstrating identity lifecycle management, RBAC, user provisioning, deprovisioning, and PowerShell auditing using Windows Server 2025.
# Active Directory Identity Lifecycle Management

![Active Directory](https://img.shields.io/badge/Active%20Directory-IAM-0078D4?style=for-the-badge)
![PowerShell](https://img.shields.io/badge/PowerShell-Automation-5391FE?style=for-the-badge)
![Windows Server](https://img.shields.io/badge/Windows%20Server-2025-0078D6?style=for-the-badge)

## Project Overview

This project demonstrates enterprise Identity and Access Management (IAM) operations within a simulated Active Directory service desk environment.

The project focuses on employee identity lifecycle management, secure account provisioning, departmental access modifications, account deprovisioning, least privilege, and PowerShell-based auditing.

All employee identities and service requests are fictional training examples.

## Technologies Used

- Windows Server 2025 Server Core
- Active Directory Domain Services (AD DS)
- PowerShell
- Active Directory Security Groups
- CSV Reporting

## Security Concepts

- Identity Lifecycle Management
- Joiner-Mover-Leaver (JML)
- Role-Based Access Control (RBAC)
- Least Privilege
- User Provisioning and Deprovisioning
- Password Policy Management
- Access Auditing
- Security Group Administration

## Lab Environment

| Component | Configuration |
|---|---|
| Operating System | Windows Server 2025 |
| Installation | Server Core |
| Directory Service | Active Directory |
| Lab Domain | iamlab.test |
| Administration | PowerShell |
| Environment | Private simulated enterprise lab |

## Project Implementation

### Phase 1: Employee Provisioning

- Verified the Active Directory domain.
- Created a fictional employee account for Marcus Johnson.
- Configured employee attributes and department information.
- Created and verified the Finance-Team security group.

### Phase 2: Account Activation

- Configured a temporary password.
- Required a password change at the next sign-in.
- Enabled the employee account.
- Reviewed the domain password policy.
- Verified the account status.

### Phase 3: Department Transfer

Simulated an employee transfer from Finance to Human Resources.

- Removed outdated Finance security group membership.
- Assigned appropriate HR security group membership.
- Verified updated group memberships.
- Applied least privilege principles.

### Phase 4: Employee Offboarding

- Disabled the employee account.
- Removed department-specific security group membership.
- Verified that the account was disabled.
- Confirmed that only the default Domain Users group remained.

### Phase 5: Disabled Account Audit

- Identified disabled Active Directory user accounts.
- Selected relevant identity attributes.
- Exported audit results into CSV format.
- Re-imported the CSV report to verify its contents.

## PowerShell Commands

The following commands were used throughout the project:

| Command | Purpose |
|---|---|
| Get-ADDomain | Verify the Active Directory domain |
| New-ADUser | Create employee accounts |
| Get-ADUser | Retrieve and verify user information |
| New-ADGroup | Create security groups |
| Set-ADAccountPassword | Configure account passwords |
| Set-ADUser | Modify user account properties |
| Enable-ADAccount | Activate user accounts |
| Get-ADDefaultDomainPasswordPolicy | Review domain password requirements |
| Disable-ADAccount | Disable employee accounts |
| Remove-ADGroupMember | Remove outdated group memberships |
| Get-ADPrincipalGroupMembership | Verify group memberships |
| Search-ADAccount | Identify disabled accounts |
| Export-Csv | Export audit evidence |
| Import-Csv | Validate exported audit reports |

## Verified Results

- Successfully provisioned and enabled a fictional employee account.
- Verified password-change-at-logon requirements.
- Completed a simulated Finance-to-HR department transfer.
- Removed outdated departmental group memberships.
- Disabled an offboarded employee account.
- Verified final security group memberships.
- Identified five disabled user accounts.
- Successfully exported and re-imported disabled-account audit evidence.

## Project Scope

This project demonstrates Active Directory account and group administration in a controlled training environment.

Cloud session revocation, external application entitlements, and permissions outside the lab were not within the project scope.

## Lessons Learned

- Identity lifecycle management requires verification at every stage.
- Department transfers require removal of outdated permissions.
- Account disablement and group membership removal are separate security actions.
- PowerShell supports repeatable identity administration and auditing.
- Documentation and verification are essential to IAM operations.

## Author

Jerome Crawford Jr.

CompTIA Security+ | CompTIA Network+

Identity & Access Management | Cybersecurity | IAM/PAM
