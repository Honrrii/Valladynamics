# Valladynamics Project Index

Version: 1.0
Status: Proposed initial baseline

## 1. Purpose

Maintain a traceable registry of research and engineering initiatives. This index summarizes project status; project repositories and revision-specific evidence remain authoritative. See [Engineering Standards](ENGINEERING_STANDARDS.md) and [Research Methodology](docs/METHODOLOGY.md).

## 2. Registration and Classification

Assign each admitted project a stable identifier (VD-P001, VD-P002, and so on). Record its research question, scope, owner, repository, target revision, dependencies, and next acceptance gate. Identifiers are never reused.

Engineering maturity (E0-E6) and research contribution (R0-R5) are separate dimensions defined in the engineering standards. Assign classifications only after reviewing evidence for the stated scope and revision. Use Unassessed when evidence has not been reviewed. Do not infer novelty from implementation complexity or maturity from test counts.

Lifecycle states: Candidate, Planned, Active, Blocked, Paused, Completed, Archived. Lifecycle state does not establish engineering maturity or novelty.

## 3. Registered Projects

No research projects have been formally admitted at this baseline. The foundation repository provides governance and documentation infrastructure; it is not itself a validated research contribution.

| ID | Project | Lifecycle | Maturity | Contribution | Repository / revision | Evidence | Next gate |
|---|---|---|---|---|---|---|---|
| None | No registered projects | N/A | N/A | N/A | N/A | N/A | Admission review |

## 4. Candidate Research Initiatives

The following are proposed candidates for review, not approved project registrations or claims of novelty. Existing work must be inventoried before classification.

| Candidate | Domain | Proposed investigation | Admission prerequisite |
|---|---|---|---|
| OMNI | AI systems | Reliable local agent orchestration with deterministic validation | Inspect architecture, baselines, and failure evidence |
| Velocity | Compilers and languages | Performance and safety trade-offs in language implementation | Review semantics, implementation scope, and tests |
| Quantum neural decoder | Quantum computing and HPC | Decoder accuracy, latency, and throughput trade-offs | Establish comparable workloads, accuracy metrics, and reproducible benchmarks |
| Annihila Foundry | Developer infrastructure | Controlled AI-assisted engineering operations and transaction integrity | Review security boundaries, audit findings, and remediation status |

Additional candidates may be proposed without committing development resources.

## 5. Admission and Prioritization

Before registration, define a meaningful research question, review relevant prior art, identify feasible resources, specify measurable outcomes, and document major risks. Evaluate scientific significance, educational value, feasibility, verification cost, extensibility, and dependencies. Henry Valladares approves admission and consequential priority changes.

## 6. Evidence and Maintenance

Each registered project should link its README, decision records, development logs, and verification reports where applicable. Use the [project README template](templates/PROJECT_README.md) and related templates. Record unresolved defects and blocked gates without concealing negative results. Update classifications when evidence changes; preserve historical decisions in version control.

## 7. Strategic Coordination

Consult the [roadmap](ROADMAP.md) for sequencing and resource allocation. Avoid treating candidate order as priority. Prefer reusable research infrastructure and manageable experiments over uncontrolled parallel development.

## 8. Revision History

| Version | Date | Change |
|---|---|---|
| 1.0 | 2026-12-25 | Proposed registry structure and initial candidate inventory |
