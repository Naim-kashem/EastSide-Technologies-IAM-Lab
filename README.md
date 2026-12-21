# EastSide Technologies — Microsoft Entra ID IAM Lab

## Project Overview

This project demonstrates a simulated Identity and Access Management (IAM) environment built using Microsoft Entra ID.

The objective was to model how an organization manages employee identities, department-based access, authentication security, and user lifecycle changes.

The lab uses fictional employees and a fictional company environment to demonstrate practical IAM administration and security concepts.

## Technologies and Concepts

- Microsoft Entra ID
- Identity and Access Management (IAM)
- Role-Based Access Control (RBAC)
- Security Groups
- Application Roles
- Multi-Factor Authentication (MFA)
- Sign-in Log Investigation
- Joiner-Mover-Leaver (JML) Lifecycle Management
- Privileged Access Review

## Environment Overview

The simulated organization contains:

- 18 fictional employee identities
- 4 department security groups
- 1 enterprise application
- 4 application roles

### Department Groups

| Department | Employees |
|---|---:|
| Finance | 5 |
| Human Resources | 4 |
| Information Technology | 4 |
| Operations | 5 |
| **Total** | **18** |

### Application Roles

| Role | Purpose |
|---|---|
| Finance Reader | Finance department access |
| HR Reader | Human Resources access |
| IT Support | IT support access |
| Operations Reader | Operations department access |

## Project Implementation

### 1. Identity and Access Management

Created fictional employee identities and organized them into department-based security groups.

Configured application roles to represent different access requirements across the organization.

### 2. Role-Based Access Control

Assigned application roles to employees based on their department responsibilities.

Reviewed group memberships and application assignments to verify that access aligned with the simulated organizational structure.

### 3. Multi-Factor Authentication

Enabled Security Defaults and registered Microsoft Authenticator for the administrator account.

Tested authentication and reviewed sign-in activity to verify successful MFA usage.

### 4. Security Investigation

Reviewed failed administrator authentication events in Microsoft Entra sign-in logs.

Compared failed attempts with subsequent successful authentication activity and documented the findings in Security Investigation #001.

### 5. Joiner-Mover-Leaver Workflows

Performed three identity lifecycle scenarios:

- **Joiner:** Created Daniel Brooks as a new Finance employee and provisioned department group membership and application access.
- **Mover:** Transferred James Carter from IT to Finance, updating department membership and application role assignments.
- **Leaver:** Disabled Daniel Brooks, revoked active sessions, removed application role assignments, and removed department group membership.

### 6. Privileged Access Review

Reviewed the Global Administrator assignment and six additional privileged directory roles.

Documented assigned and unassigned roles as part of a least-privilege assessment.

## Documentation and Evidence

| Folder | Contents |
|---|---|
| `screenshots/` | Visual evidence of configuration and testing |
| `documentation/` | Technical documentation and workflow descriptions |
| `reports/` | Security investigation and assessment reports |

## Key Takeaways

Through this project, I gained practical experience with:

- Managing identities and access in Microsoft Entra ID.
- Structuring department-based access using groups and application roles.
- Applying MFA and reviewing authentication events.
- Performing user onboarding, transfers, and offboarding.
- Reviewing privileged directory role assignments.
- Documenting IAM configurations and security findings.

## Project Scope and Limitations

This is a simulated portfolio lab, not a production deployment.

Application roles and assignments were configured in Microsoft Entra ID, but no actual application was developed to enforce runtime authorization.

The privileged access review covered selected directory roles rather than every available privileged role.

The project demonstrates manual configuration and investigation; it does not include automated provisioning or deprovisioning workflows.

## Disclaimer

All employee identities and company information used in this project are fictional. This project was created for educational and professional portfolio purposes.
