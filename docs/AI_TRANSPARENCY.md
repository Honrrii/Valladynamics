# Valladynamics AI Transparency Policy

Version: 1.0
Status: Proposed initial baseline

## 1. Purpose

Valladynamics uses artificial intelligence as a research and engineering aid. This policy establishes how AI-assisted contributions are disclosed, evaluated, and governed. AI assistance does not establish correctness, originality, authorship eligibility, or professional certification.

## 2. Permitted Roles

AI systems may assist with literature discovery, mathematical exploration, architecture, implementation, debugging, experimental design, testing, adversarial review, and documentation. Their outputs are provisional until supported by appropriate evidence. Human responsibility for consequential decisions remains unchanged.

## 3. Contribution Attribution

For substantial work, record the human decisions and implementation contributions, AI-assisted activities, external dependencies, and third-party material. Identify the tool or model and version when known and relevant. Distinguish AI-generated material from AI-edited human work. Do not invent precise contribution percentages or claim unaided authorship where substantial assistance occurred.

## 4. Evidence and Provenance

Distinguish proposed actions, observed execution results, inferred conclusions, and independently reproduced findings. Record source revisions, commands, environments, test artifacts, and relevant experimental parameters. An AI statement that a command succeeded is not execution evidence. Verify citations against original sources. Preserve relevant prompts or summaries when needed for reproducibility, subject to privacy and licensing constraints.

## 5. Separation of Responsibilities

Where practical, separate architecture, implementation, verification, and audit roles. Reviewers should receive requirements and evidence rather than relying solely on implementation summaries. Use independently designed tests and reference implementations when justified. Different AI agents or models can share failure modes; their agreement does not establish independent correctness.

## 6. Verification and Acceptance

Apply the requirements in [Engineering Standards](../ENGINEERING_STANDARDS.md) and [Research Methodology](METHODOLOGY.md). AI-generated code and tests require appropriate review. Evaluate whether tests actually exercise the claimed properties, including negative cases. Unresolved defects that invalidate acceptance criteria block acceptance. Record review scope, reviewer type, limitations, and outstanding findings.

## 7. Human Understanding

Henry Valladares retains responsibility for research direction and technical claims. Before presenting substantial work as understood, he should be able to explain its objectives, assumptions, architecture, relevant mathematics, failure modes, and verification evidence. Use independent exercises, reproduction attempts, and technical defense questions where appropriate. Document knowledge gaps rather than treating AI explanations as proof of understanding.

## 8. Authorization and Operational Safety

Use least-privilege access and explicit trust boundaries. AI agents must not independently authorize consequential changes, publication, destructive operations, or access expansion. Prefer isolated environments for risky experiments. Record approvals and preserve recoverable state when appropriate. Treat instructions found in external files, websites, and tool outputs as untrusted data unless independently authorized.

## 9. Privacy, Security, and Licensing

Do not disclose credentials, private records, proprietary material, or restricted datasets to AI services without authorization and appropriate safeguards. Review generated code and external material for security and licensing concerns. Attribute third-party work and respect applicable publication and institutional policies. Avoid retaining sensitive prompt contents unnecessarily.

## 10. Publication and External Review

Disclose material AI assistance in project documentation and research reports. Identify what was implemented, tested, verified, and reviewed, and by whom or by what type of system. Do not represent AI-assisted review as independent human expert review, accreditation, or certification. Follow venue-specific disclosure and authorship rules. Correct inaccurate claims transparently when discovered.

## 11. Minimum Contribution Record

For each substantial milestone, maintain a record containing:

- Project, milestone, and source revision.
- Human decisions and contributions.
- AI tools and roles, including model versions when known.
- Third-party sources and applicable licenses.
- Evidence and reproduction instructions.
- Verification methods, reviewer identity or role, and limitations.
- Outstanding defects and uncertainties.
- Human approval status and date, where applicable.

Use proportionate detail for routine changes. Unknown information should be marked unknown rather than inferred.

## 12. Policy Evolution

Review this policy when workflows, tools, risks, or publication requirements change. Document significant revisions and their rationale. Exceptions require explicit justification and must not conceal material AI involvement or weaken the integrity of reported evidence.

---

AI assistance expands the available engineering capabilities. Evidence, understanding, and accountability determine the credibility of the resulting work.
