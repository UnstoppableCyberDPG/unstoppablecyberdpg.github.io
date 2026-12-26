# Case Study 05: SOC Tier 1 Suspicious Sign-in Triage
**Type:** Fictional educational simulation | **Role demonstrated:** SOC Analyst (Tier 1)

## Alert
Synthetic identity alert: multiple failed sign-ins followed by a successful sign-in for the same user from an unfamiliar location.

## Synthetic event timeline (UTC)
| Time | Event | Detail |
|---|---|---|
| 09:12 | Failed sign-in | User demo.user@example.test; IP 203.0.113.24 |
| 09:13 | Failed sign-in | Same user and source |
| 09:14 | Successful sign-in | Same user and source |
| 09:15 | MFA challenge | Result not present in synthetic log |

`203.0.113.24` is a documentation-only example IP; it is not an actual malicious indicator.

## Triage steps
1. Confirm alert timestamps, identity, and source consistency.
2. Review sign-in risk, device identity, MFA outcome, and known travel or VPN context if authorized.
3. Check for correlated account changes and unusual activity.
4. Preserve relevant event IDs and escalate if compromise indicators remain unresolved.

## Analyst note
**Initial severity:** Medium, provisional. **Observed:** Two failures followed by success from the same example source. **Unknown:** MFA result, device posture, user confirmation. **Disposition:** Needs further investigation, not confirmed compromise. **Escalation request:** Tier 2 to validate identity and investigate post-authentication activity under approved playbooks.

## Limitations
Events are fabricated for learning; no SIEM, tenant, or real user account was accessed.
