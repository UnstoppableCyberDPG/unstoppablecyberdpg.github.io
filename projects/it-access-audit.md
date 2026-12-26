# Case Study 02: IT Access Control Audit
**Type:** Fictional educational simulation | **Role demonstrated:** IT Audit Associate

## Audit objective
Evaluate whether access to a fictional finance application is approved, periodically reviewed, and removed when no longer needed.

## Criteria (example internal policy)
All new access requires manager approval; privileged access requires system-owner approval; terminated-user access is disabled within 24 hours; access is reviewed quarterly. These are hypothetical policy criteria, not universal legal requirements.

## Test approach
Obtain the user population and HR status export; reconcile employee IDs; sample access requests; inspect approval evidence and timestamps; document deviations; discuss preliminary exceptions with control owners.

## Synthetic sample findings
| Test ID | Sample | Evidence reviewed | Result | Follow-up |
|---|---|---|---|---|
| AC-01 | User U-101 | Request and manager approval | Pass | None |
| AC-02 | User U-102 | Privileged role; no owner sign-off | Exception | Obtain approval or remove role |
| AC-03 | User U-103 | Termination 08:00; disabled 18:00 same day | Pass | None |
| AC-04 | Quarterly review | Review not signed | Exception | Complete and retain attestation |

## Finding statement
**Condition:** One privileged account lacks documented owner approval in the simulated sample. **Criteria:** Fictional access policy requires approval. **Risk:** Unauthorized elevated access may go undetected. **Recommendation:** Implement approval evidence checks and periodic privileged-role reconciliation. **Owner:** Application owner. **Validation:** Retest signed approvals and current entitlements.

## Limitations
Four illustrative samples cannot establish effectiveness across a real population. No actual audit opinion is issued.
