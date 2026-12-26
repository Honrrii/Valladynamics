# Valladynamics Research Methodology

Version: 1.0\
Status: Proposed initial baseline

## 1. Purpose

Establish a reproducible process for investigating scientific and engineering questions. Apply the process proportionally to uncertainty, risk, and project maturity. The engineering requirements in [Engineering Standards](../ENGINEERING_STANDARDS.md) remain applicable.

## 2. Discovery and Problem Definition

Identify the problem, affected systems, intended use, constraints, and significance. Separate observed limitations from assumed limitations. Define what is outside scope and why the investigation is worth pursuing.

Record the research question, available resources, expected contribution, and conditions under which the investigation should stop.

## 3. Prior-Art Investigation

Search relevant publications, patents, standards, technical documentation, and open-source implementations. Record search terms, dates, sources, and inclusion criteria. Prefer primary evidence and distinguish peer-reviewed work from preliminary claims.

Identify established methods, competing approaches, unresolved limitations, and opportunities for improvement. Absence of discovered prior art is not proof of novelty. Record uncertainty and classify the proposed contribution using the research classifications in the engineering standards.

## 4. Hypotheses and Competing Explanations

For empirical research, formulate a falsifiable hypothesis and specify the expected observations if it is correct or incorrect. Identify competing explanations and the strongest counterargument.

For mathematical research, state definitions, assumptions, conjectures, and proof obligations. Numerical examples may support exploration but do not establish a general theorem.

For engineering development, define requirements and measurable acceptance criteria even when a scientific hypothesis is not appropriate.

## 5. Design and Experimental Planning

Compare candidate approaches, including a simple established baseline. Document architectural decisions, mathematical foundations, complexity, resource constraints, and expected failure modes.

Before confirmatory experiments, record:

- Independent, dependent, and controlled variables.
- Baselines and their configurations.
- Workloads, datasets, and sampling procedures.
- Metrics, tolerances, and success criteria.
- Trial counts or stopping rules and their justification.
- Statistical analysis methods and anticipated confounders.
- Hardware, software, and environmental requirements.

Distinguish exploratory experiments from confirmatory experiments. Record deviations from the original plan and their rationale; do not retroactively present exploratory findings as preregistered hypotheses.

## 6. Implementation and Evidence Collection

Develop the smallest implementation capable of testing the research question. Isolate risky experiments from established systems. Preserve source revisions, configurations, commands, dependency versions, seeds, raw measurements, and relevant logs.

Validate measurement instruments and reference implementations where practical. Use equivalent workloads and correctness requirements for comparisons. Avoid tuning the proposed method on held-out evaluation data.

## 7. Verification and Adversarial Evaluation

Test requirements, invariants, boundary conditions, invalid inputs, and relevant failure modes. Select verification methods based on risk and the nature of the claim.

Separate implementation from review where practical. Reviewers should attempt to reproduce results and challenge assumptions, baselines, experimental design, and conclusions. Identify AI-assisted review explicitly; it does not establish independent human certification.

Do not accept a milestone when unresolved defects invalidate its acceptance criteria.

## 8. Analysis and Interpretation

Report measured outcomes, variability, effect sizes, and uncertainty using methods appropriate to the experiment. Explain assumptions behind statistical procedures. Distinguish statistical significance from practical engineering significance.

Investigate alternative explanations, measurement bias, confounders, and sensitivity to parameters. Report negative and inconclusive results alongside positive findings. Limit conclusions to the tested conditions and justified theoretical scope.

## 9. Reproducibility and Publication

Prepare a research record containing the question, prior art, hypothesis or requirements, design, procedures, source revision, environment, raw evidence or its location, analysis, results, limitations, and contribution attribution.

Provide instructions for reproducing the results without private conversations. Document any unavailable data, hardware, proprietary dependencies, or nondeterministic behavior.

Before publication, review claims against evidence, licensing, privacy, security, and applicable ethical requirements. Obtain the project owner's approval for consequential publication decisions.

## 10. Research Decisions and Iteration

Conclude each investigation with a documented decision: continue, refine, reproduce, redesign, suspend, or discontinue. Explain the evidence supporting the decision, remaining uncertainty, and the next research question.

A failed hypothesis is not an engineering failure when the investigation was rigorous. Preserve useful negative findings and reusable experimental infrastructure.

## 11. Human Understanding and Accountability

The project owner should be able to explain the research question, assumptions, mathematical foundations, design choices, evidence, and limitations. Record relevant knowledge gaps and address them through independent study or exercises.

Attribute human, AI, and third-party contributions. AI-generated claims require verification appropriate to their significance.

## 12. Minimum Research Record

For substantial investigations, maintain a research identifier, dated plan, source revision, acceptance criteria, evidence references, analysis, limitations, review status, and final decision. Smaller exploratory tasks may use a concise development log.

---

Question deeply. Experiment rigorously. Follow the evidence.
