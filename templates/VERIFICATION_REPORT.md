# [Verification ID]: [Verification Title]

> Template: record actual evidence, not anticipated results. Mark unexecuted checks explicitly. Tailor verification depth to risk and claim scope.

## 1. Report Metadata

| Field | Value |
|---|---|
| Project and milestone | [ID] |
| Report ID and date | [ID; UTC date] |
| Target revision | [Commit, tag, artifact digest, dirty-tree status] |
| Author and reviewers | [Human and AI identities or roles] |
| Related decisions | [ADR and requirement IDs] |
| Report status | [Draft / Reviewed / Accepted / Superseded] |

## 2. Scope and Claims

Define the exact system, configuration, interfaces, operating conditions, and claims under examination. Identify excluded components and assumptions. Distinguish verification against requirements from validation against intended real-world use.

## 3. Acceptance Criteria

Define criteria before execution where practical. Record any subsequent changes, reasons, and authorization; distinguish exploratory checks from confirmatory checks.

| Criterion ID | Requirement or claim | Method | Threshold or oracle | Blocking? |
|---|---|---|---|---|
| [AC-01] | [Claim] | [Method] | [Expected result] | [Yes/No] |

## 4. Environment and Reproduction

Record operating system, hardware, toolchain, dependency versions, configuration, seeds, input datasets and their provenance, resource limits, and relevant environmental conditions. Provide exact commands, prerequisites, and artifact locations. Record timestamps and revision identifiers. Redact secrets and sensitive data without concealing material limitations.

## 5. Verification Strategy

Select applicable methods: unit, integration, regression, property-based, differential, fuzz, stress, concurrency, security, numerical, performance, fault injection, static analysis, or formal verification. Explain omissions and identify independent oracles. For proofs, state assumptions, theorem scope, and proof-checking method. For simulations, distinguish simulated behavior from physical validation.

## 6. Execution and Evidence

| Check ID | Criterion | Command or procedure | Expected | Observed | Verdict | Evidence reference |
|---|---|---|---|---|---|---|
| [T-01] | [AC-01] | [Procedure] | [Expected] | [Actual] | [Status] | [Path/digest] |

Allowed verdicts: PASS, FAIL, BLOCKED, NOT RUN, INCONCLUSIVE, NOT APPLICABLE (with justification). A skipped or blocked check is not a pass. Preserve raw logs, failures, exit codes, and relevant output. Report totals by verdict without silently excluding unsuccessful runs. Distinguish observed execution from third-party or AI-reported execution.

## 7. Adversarial and Independent Review

Identify threat models, boundary cases, invalid inputs, resource exhaustion, race conditions, recovery failures, and plausible counterexamples as applicable. Record how reviewers attempted to disprove claims. Disclose reviewer independence, shared tools or assumptions, and whether the implementation author performed the checks. AI agreement is not independent human certification.

## 8. Quantitative and Numerical Evidence

Where applicable, record baselines, workload selection, repetitions, warm-up, measurement method, units, variability, uncertainty, numerical tolerances, and confounders. Include raw data and analysis scripts. Report negative outcomes and distinguish exploratory findings from confirmed results. Avoid unsupported extrapolation or performance claims.

## 9. Findings and Defects

| Finding ID | Severity | Reproduction | Impact and affected scope | Evidence | Status |
|---|---|---|---|---|---|
| [F-01] | [Critical/High/Medium/Low] | [Steps] | [Impact] | [Reference] | [Open/Fixed/Verified] |

Justify severity using impact and likelihood in the intended operating context. Record remediation and residual risk. A fix is not verified until appropriate regression and adversarial checks are performed against the corrected revision.

## 10. Coverage and Limitations

State tested and untested conditions, coverage gaps, oracle weaknesses, environmental constraints, unresolved assumptions, and threats to validity. Coverage percentages do not establish correctness. Explain what evidence would change the conclusion.

## 11. Acceptance Decision

| Criterion ID | Verdict | Supporting evidence | Residual risk |
|---|---|---|---|
| [AC-01] | [Status] | [References] | [Risk] |

Overall disposition: [ACCEPT / REJECT / BLOCKED / INCONCLUSIVE]. Accept only the explicitly evaluated scope when all mandatory criteria are satisfied and no unresolved defect invalidates acceptance. Do not advance a blocked critical milestone. Record any authorized nonblocking exceptions, rationale, owner, and follow-up. Separate engineering maturity and research contribution classifications; justify any proposed change with evidence.

## 12. Remediation and Reverification

Record corrective actions, owners, dependencies, required regression tests, independent review needs, and exit conditions. Link subsequent reports to this report and preserve the original findings. Identify changes that invalidate existing evidence and require re-execution.

## 13. Attribution and Approval

Record human and AI contributions, actual execution responsibilities, evidence provenance, reviewer conflicts or limitations, and the human acceptance decision. Do not claim independent audit, external certification, or production readiness without supporting evidence. Record approver, date, accepted revision, and scope.

## 14. Evidence Manifest and Revision History

| Artifact | Location | SHA-256 or revision | Provenance |
|---|---|---|---|
| [Log/data/script/report] | [Relative path] | [Digest] | [Producer and procedure] |

Record revisions and reasons for changes. Preserve evidence in accessible, appropriately protected locations. A matching digest establishes artifact identity, not the truth of its contents.
