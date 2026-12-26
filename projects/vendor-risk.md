# Case Study 03: Third-Party SaaS Risk Review
**Type:** Fictional educational simulation | **Role demonstrated:** Third-Party Risk Analyst

## Scenario
A fictional organization considers a SaaS ticketing provider that will process employee names, work email addresses, and support messages.

## Inherent risk factors
Data sensitivity: Moderate; operational dependency: Moderate; internet exposure: Yes; subcontractor dependency: Unknown. Initial classification: Moderate, subject to validation.

## Synthetic questionnaire review
| Domain | Hypothetical response | Assessment | Evidence requested |
|---|---|---|---|
| MFA | Enforced for admins only | Gap | Identity policy and configuration |
| Encryption | Encryption at rest and in transit claimed | Unverified | Architecture/security documentation |
| Incident response | Written plan claimed | Unverified | Plan summary and notification terms |
| Business continuity | Annual restore test claimed | Unverified | Recent test summary |
| Subprocessors | List not provided | Gap | Current subprocessor list |

## Recommendation
**Conditional review, not approval:** Ask for evidence of broader MFA coverage, a subprocessor list, security documentation, and contractual incident-notification commitments before onboarding. Escalate unresolved high-impact gaps to the risk owner for a documented decision.

## Key distinction
Questionnaire answers are claims, not independently verified controls. Residual risk should be scored only after evidence review and treatment decisions.
