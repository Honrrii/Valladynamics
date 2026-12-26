# Valladynamics Strategic Research Roadmap

Version: 1.0
Status: Proposed initial baseline

## 1. Purpose

Guide the development of Valladynamics as an independent research and engineering initiative. Prioritize scientific significance, intellectual development, reproducibility, and useful technological contributions over project counts or prestige.

This roadmap is a decision framework, not a promise of discoveries or delivery dates. Consult the [Engineering Standards](ENGINEERING_STANDARDS.md), [Research Methodology](docs/METHODOLOGY.md), and [Project Index](PROJECT_INDEX.md).

## 2. Phase I: Establish the Foundation

Objective: complete VD-001 and establish a maintainable public research hub.

- Populate and review the foundational documents and templates.
- Verify local file integrity, internal links, and consistency of terminology.
- Review public disclosure, licensing, and repository contents before publication.
- Commit and publish the approved baseline.

Exit condition: the approved baseline is committed, published, and checked against the intended revision. Documentation completion alone does not establish research maturity.

## 3. Phase II: Assess and Admit Research Projects

Assess existing candidates and new proposals against the admission criteria in the project index. Inspect actual repositories, identify reproducible baselines, document known defects, and establish a bounded research question for each candidate.

Candidate directions include reliable AI orchestration (OMNI), compiler and language engineering (Velocity), quantum error correction (Quantum Neural Decoder), and controlled agent engineering infrastructure (Annihila Foundry). These are unranked candidates, not approved commitments or novelty claims.

Exit condition: at least one candidate has an approved scope, stable identifier, evidence-backed starting state, resource estimate, and measurable first milestone.

## 4. Phase III: Establish Reproducible Baselines

For each admitted project, record the environment, dependencies, revision, reference implementation, workloads, metrics, and known limitations. Reproduce relevant prior work when practical. Establish correctness and measurement procedures before claiming improvement.

Exit condition: a documented baseline can be reproduced within stated tolerances, or a justified alternative baseline has been approved. Unresolved acceptance-blocking defects prevent advancement.

## 5. Phase IV: Investigate and Experiment

Investigate limitations identified through prior art and baseline measurements. Develop competing hypotheses and compare alternative designs. Separate exploratory experiments from confirmatory evaluation. Record negative findings and changes to experimental protocols.

Potential interdisciplinary directions include verified AI tool execution, adaptive parallel algorithms, compiler-assisted numerical computation, and efficient quantum decoding. These are exploratory directions; novelty and feasibility require investigation.

Exit condition: a bounded investigation yields reproducible evidence sufficient to support, reject, or revise its hypothesis, with limitations and competing explanations documented.

## 6. Phase V: Verify, Review, and Disseminate

Perform risk-appropriate adversarial verification and independent review where practical. Publish reproducible artifacts, methods, limitations, attribution, and evidence only after human approval and licensing and privacy checks. Seek qualified external feedback without implying endorsement or certification.

Exit condition: claims are traceable to evidence for a specified revision and scope. Unverified capabilities and unresolved defects are explicitly disclosed. Publication is not contingent on positive findings.

## 7. Research Selection and Resource Allocation

Evaluate proposals by scientific significance, originality potential, educational value, feasibility, verifiability, extensibility, and opportunity cost. Record the reasoning rather than treating a numerical score as objective truth.

Prefer free and open-source tools, local computation, accessible literature, and public datasets. Estimate compute, storage, time, and external dependencies before commitment. Begin with one primary investigation and limit concurrent implementation work unless additional capacity is demonstrated. Safety-critical remediation may take precedence over new features.

Do not substitute simulation for physical validation or reduce evidentiary standards because resources are constrained.

## 8. Milestone Governance

Every significant milestone must specify its objective, scope, prerequisites, implementation strategy, acceptance criteria, verification plan, deliverables, risks, and exit conditions. Track status as proposed, active, blocked, accepted, or discontinued, with supporting evidence and decision ownership.

Use the [Design Decision](templates/DESIGN_DECISION.md), [Verification Report](templates/VERIFICATION_REPORT.md), and [Development Log](templates/DEVELOPMENT_LOG.md) templates proportionally to risk and complexity. Human approval is required for consequential scope changes and publication.

## 9. Human Development and Collaboration

Include technical learning objectives in project plans. Require the project owner to understand and defend important mathematical foundations, architectural choices, experimental methods, and limitations. Use AI collaborators according to the [AI Transparency Policy](docs/AI_TRANSPARENCY.md). Separate implementation and verification roles where practical; AI agreement is not independent human certification.

## 10. Review and Reprioritization

Review active investigations at milestone boundaries and when material evidence, constraints, or dependencies change. Consider continuing, narrowing, redesigning, pausing, or discontinuing each investigation. Preserve useful negative results and reusable infrastructure. Avoid sunk-cost reasoning.

Dates and resource commitments remain unset until project admission and planning. Phases II-V may repeat or overlap across projects; their exit conditions apply to the relevant scope rather than the entire initiative.

## 11. Current State and Next Actions

VD-001 is the initial foundation milestone. At drafting, final repository review, commit, publication, and formal project admission remain pending. After foundation acceptance, assess candidate projects and new research proposals before selecting the first primary investigation.

## 12. Revision History

| Version | Description | Status |
|---|---|---|
| 1.0 | Initial strategic research roadmap | Proposed |
