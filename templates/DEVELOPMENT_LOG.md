# [Project ID]: Development Log

> Template: create one entry per meaningful work session or investigation. Keep entries chronological, preserve negative results, and link evidence rather than duplicating entire reports. Replace placeholders; mark unknowns explicitly.

## 1. Entry Metadata

| Field | Value |
|---|---|
| Entry ID | [LOG-0001] |
| Date and time | [ISO 8601 with timezone] |
| Project and milestone | [IDs] |
| Participants | [Human and AI roles] |
| Starting revision | [Commit and dirty-tree status] |
| Ending revision | [Commit and dirty-tree status] |
| Status | [In progress / Completed / Blocked] |

## 2. Objectives and Scope

- Intended outcome: [Objective]
- Research question or hypothesis: [Question, if applicable]
- Acceptance criteria: [Requirement or verification IDs]
- Constraints and exclusions: [Resources, time, scope]
- Prerequisites: [Dependencies and their status]

## 3. Starting State

Record the known capabilities, outstanding defects, relevant prior decisions, and baseline measurements. Distinguish observed facts from assumptions. Link the preceding entry and relevant evidence.

## 4. Work Performed

| Sequence | Action | Rationale | Observed result | Evidence |
|---|---|---|---|---|
| [1] | [Actual action] | [Reason] | [Observed outcome] | [Artifact or commit] |

Record meaningful commands, configuration changes, dependency versions, and affected components when necessary for reproduction. Mark proposed but unexecuted actions separately. Never include secrets or private credentials.

## 5. Technical Reasoning and Decisions

Explain the mathematical or architectural reasoning behind consequential changes. Identify alternatives, assumptions, trade-offs, and conditions that would invalidate the chosen approach. Link design decision records rather than silently changing accepted architecture.

## 6. Experiments and Observations

| Experiment ID | Hypothesis or question | Method and controls | Actual result | Evidence |
|---|---|---|---|---|
| [EXP-0001] | [Question] | [Procedure] | [Measurement and uncertainty] | [Raw data or report] |

Record environment, seeds, baselines, units, and relevant confounding variables. Distinguish exploratory observations from confirmatory experiments. Retain failed runs and explain exclusions. Do not invent measurements or infer causation from correlation alone.

## 7. Verification and Regression Status

| Criterion | Check | Verdict | Evidence |
|---|---|---|---|
| [REQ-0001] | [Executed method] | [PASS / FAIL / BLOCKED / NOT RUN / INCONCLUSIVE / NOT APPLICABLE] | [Report or output] |

Identify untested conditions, regressions, and independent review requirements. A successful build or test run does not establish correctness beyond its scope. Link the verification report for consequential acceptance decisions.

## 8. Failures, Defects, and Unexpected Results

| Finding ID | Observation | Severity or impact | Reproduction | Disposition |
|---|---|---|---|---|
| [DEF-0001] | [Observed failure] | [Impact] | [Steps or evidence] | [Open / Mitigated / Verified closed] |

Preserve unsuccessful approaches and distinguish suspected root causes from confirmed ones. Record corrective actions and required reverification. Do not advance milestones with unresolved acceptance-blocking defects.

## 9. Human Learning and Technical Understanding

- Concepts studied: [Theory, algorithms, or engineering principles]
- Independent explanation: [Human explanation of why the approach works]
- Knowledge gaps: [Unresolved questions]
- Independent exercise or reproduction: [Task and actual outcome]
- Technical defense questions: [Questions and evidence-backed answers]

Distinguish human-demonstrated understanding from AI-generated explanations. Record gaps without treating them as failures of the research itself.

## 10. Contributions and AI Transparency

| Contributor or role | Contribution | Evidence or reference | Review status |
|---|---|---|---|
| [Human, AI system, or third party] | [Actual contribution] | [Commit, prompt summary, or source] | [Status] |

Record consequential human authorizations, AI-assisted changes, independent checks, and external sources. Identify model or tool versions when known; mark unknowns. Do not publish sensitive transcripts or proprietary material without authorization.

## 11. Closing State and Next Actions

Summarize demonstrated progress, outstanding blockers, changed assumptions, and current maturity within the verified scope. Distinguish implementation from verification and acceptance.

| Next action | Owner | Prerequisite | Completion criterion |
|---|---|---|---|
| [Action] | [Owner] | [Dependency] | [Measurable outcome] |

Record whether to continue, revise, suspend, or terminate the investigation and why. Obtain human approval for consequential changes.

## 12. Evidence and Record Integrity

Link relevant commits, design decisions, verification reports, experiment data, and external references. Record artifact digests when integrity matters. Store large or sensitive evidence in appropriate controlled locations with a reproducible retrieval procedure.

Correct historical entries through dated amendments rather than silently rewriting findings. Record the reason, author, and affected evidence. A digest establishes artifact identity, not scientific validity.
