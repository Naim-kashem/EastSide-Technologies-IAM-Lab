# EastSide Technologies — IAM Architecture

## 1. Project Purpose

This document describes the simulated Identity and Access Management architecture configured for EastSide Technologies using Microsoft Entra ID.

The objective was to organize employee identities, establish department-based security groups, and configure application roles that represent access requirements across the organization.

## 2. Environment Overview

The lab contains:

- 18 fictional employee identities
- 4 department security groups
- 1 enterprise application
- 4 application roles
- 1 Global Administrator assignment reviewed

## 3. Department Security Groups

| Security Group | Members |
|---|---:|
| Finance-Department | 5 |
| HR-Department | 4 |
| IT-Department | 4 |
| Operations-Department | 5 |

All four groups use assigned membership.

## 4. Application Roles

The EastSide Technologies enterprise application contains four configured application roles:

| Application Role | Role Value | Intended Access |
|---|---|---|
| Finance Reader | Finance.Reader | Finance |
| HR Reader | HR.Reader | Human Resources |
| IT Support | IT.Support | IT |
| Operations Reader | Operations.Reader | Operations |

The roles were configured to allow users and groups as member types. Individual employee assignments were used in this lab.

## 5. Access Management Approach

Department security groups were used to organize identities by department.

Application roles were assigned directly to individual users based on their department responsibilities.

Group membership and application role assignments were reviewed to verify alignment.

## 6. Authentication Security

Security Defaults were enabled in Microsoft Entra ID.

Microsoft Authenticator was registered for the administrator account, and successful authentication activity was reviewed in the sign-in logs.

## 7. Architecture Limitations

This was a simulated IAM configuration exercise.

The enterprise application was configured with application roles and assignments, but no application was developed to enforce runtime authorization.

The lab demonstrates identity organization and access configuration rather than a complete production IAM architecture.
