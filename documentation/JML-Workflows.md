# EastSide Technologies — Joiner-Mover-Leaver Workflows

## 1. Overview

This document describes three simulated Identity Lifecycle Management scenarios performed in Microsoft Entra ID.

The exercises demonstrate how employee access is provisioned, modified, and removed as users join, transfer within, or leave an organization.

## 2. Joiner — New Employee Onboarding

**Employee:** Daniel Brooks  
**Department:** Finance  
**Job Title:** Finance Analyst

### Actions Performed

1. Created a new employee identity in Microsoft Entra ID.
2. Configured the employee's department and job title attributes.
3. Added the employee to the Finance-Department security group.
4. Assigned the Finance Reader application role.

### Outcome

Daniel Brooks was successfully provisioned with the simulated Finance department identity attributes, group membership, and application role assignment.

## 3. Mover — Department Transfer

**Employee:** James Carter  
**Previous Department:** Information Technology  
**New Department:** Finance

### Actions Performed

1. Updated the employee's department attribute to Finance.
2. Added the employee to Finance-Department.
3. Removed the employee from IT-Department.
4. Removed the IT Support application role assignment.
5. Assigned the Finance Reader application role.

### Outcome

James Carter's department membership and application role assignment were updated to reflect the simulated department transfer.

## 4. Leaver — Employee Offboarding

**Employee:** Daniel Brooks

### Actions Performed

1. Disabled the employee's account.
2. Revoked active sign-in sessions.
3. Removed the Finance Reader application role assignment.
4. Removed the employee from Finance-Department.

### Outcome

Daniel Brooks was disabled and removed from the simulated department and application access assignments.

The account was retained in the directory in a disabled state rather than deleted.

## 5. Security and Access Management Considerations

These exercises demonstrate several important identity lifecycle practices:

- Provisioning access based on employee responsibilities.
- Updating access when an employee changes departments.
- Removing unnecessary access during offboarding.
- Disabling accounts rather than immediately deleting identity records.
- Revoking sessions as part of the offboarding process.

## 6. Project Scope and Limitations

All workflows were performed manually in a simulated Microsoft Entra ID environment.

No automated HR integration, provisioning workflow, or lifecycle automation was implemented.

The exercises demonstrate administrative identity lifecycle operations rather than a production deployment.
