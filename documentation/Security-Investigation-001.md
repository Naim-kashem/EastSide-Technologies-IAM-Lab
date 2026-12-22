# EastSide Technologies — Security Investigation #001

## Failed Administrator Authentication Events

**Investigation Type:** Authentication Log Review  
**Platform:** Microsoft Entra ID  
**Status:** Reviewed

## 1. Investigation Overview

During the IAM lab, Microsoft Entra ID sign-in logs were reviewed to investigate failed authentication attempts involving the administrator account.

The objective was to examine the available authentication evidence, identify potential security concerns, and document the observed activity.

## 2. Observed Activity

The sign-in log review identified:

- Two failed administrator authentication attempts.
- Both attempts reported password authentication failure.
- Both events showed the Microsoft Authenticator Broker application.
- The failed events shared the same recorded IP address and location.
- A subsequent successful administrator sign-in was observed following a password reset.
- The successful event originated from the same recorded IP address and location.

## 3. Investigation and Analysis

The failed authentication events were reviewed alongside the subsequent successful sign-in activity.

The sequence was consistent with possible administrator account setup or password-recovery issues.

The matching IP address and location provided useful context, but they do not independently establish that the failed and successful activity came from the same person or device.

No confirmed unauthorized successful sign-in was identified in the events reviewed.

## 4. Findings

**Finding 1 — Failed Authentication**

Two administrator authentication attempts failed because of password authentication errors.

**Finding 2 — Subsequent Successful Authentication**

A later successful administrator sign-in was recorded following the password reset.

**Finding 3 — Assessment**

Based on the limited events reviewed, the failed attempts appeared consistent with a potential account setup or password-recovery issue. However, the available evidence was insufficient to conclusively determine the cause.

## 5. Recommended Security Practices

- Continue monitoring administrator sign-in activity.
- Maintain MFA protection for privileged accounts.
- Investigate repeated or unexpected authentication failures.
- Review unfamiliar locations, devices, and authentication patterns.
- Use least-privilege access for administrative accounts.

## 6. Conclusion

The investigation documented two failed administrator authentication events and a subsequent successful sign-in.

The available evidence did not confirm unauthorized account access. Continued monitoring and appropriate authentication controls remain important for protecting privileged identities.

## 7. Scope and Limitations

This investigation was conducted in a simulated Microsoft Entra ID environment.

The assessment was limited to the sign-in events available during the lab exercise. It does not represent a comprehensive forensic investigation or establish the identity of the person responsible for the failed attempts.
