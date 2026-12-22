# EastSide Technologies — Privileged Access Assessment

## 1. Assessment Overview

This assessment documents a review of selected privileged directory roles within the simulated Microsoft Entra ID environment.

The objective was to identify existing privileged role assignments and evaluate the environment against the principle of least privilege.

## 2. Global Administrator Review

The review identified:

- One Global Administrator role assignment.
- The assignment belonged to the administrator account used to manage the lab environment.

For this simulated exercise, the administrator account was used to configure and manage the tenant.

## 3. Additional Privileged Roles Reviewed

The following six directory roles were reviewed:

| Directory Role | Assignments Found |
|---|---:|
| Privileged Role Administrator | 0 |
| User Administrator | 0 |
| Security Administrator | 0 |
| Authentication Administrator | 0 |
| Application Administrator | 0 |
| Cloud Application Administrator | 0 |

No assignments were identified for these six roles during the review.

## 4. Authentication Security Review

The following administrator security controls were also reviewed:

- Microsoft Entra Security Defaults enabled.
- Microsoft Authenticator registered for the administrator account.
- Successful administrator authentication tested.
- Sign-in activity reviewed, including failed authentication events.

## 5. Assessment Findings

The review identified one Global Administrator assignment and no assignments across the six additional privileged roles examined.

This provided a limited view of privileged access distribution within the lab environment.

The absence of assignments in the reviewed roles was consistent with the lab's limited administrative requirements.

## 6. Recommendations

For a production environment, the following practices would be recommended:

- Apply least privilege when assigning administrative roles.
- Avoid using Global Administrator for routine administrative tasks.
- Review privileged role assignments periodically.
- Use Privileged Identity Management (PIM) where licensing and organizational requirements support it.
- Maintain appropriately secured emergency access procedures.
- Monitor privileged account authentication activity.

## 7. Scope and Limitations

This assessment reviewed seven selected directory roles: Global Administrator and six additional privileged roles.

It was not a comprehensive review of every available Microsoft Entra directory role.

The assessment was performed in a simulated portfolio environment and does not represent a production security audit.
