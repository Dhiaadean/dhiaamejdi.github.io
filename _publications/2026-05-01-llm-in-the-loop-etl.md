---
title: "LLM-in-the-Loop Feedback-Driven ETL: Toward Trustworthy Data Pipelines"
collection: publications
category: manuscripts
permalink: /publication/2026-llm-in-the-loop-etl
excerpt: 'Worker/Checker LLM stages with human-in-the-loop gating, and a controlled six-configuration checker ablation that overturned our own circular-validation hypothesis. First author.'
date: 2026-05-01
venue: 'Submitted to the NewInML Workshop at NeurIPS 2026'
status: 'Under review'
status_kind: 'review'
paperurl: '/files/LLM-in-the-Loop-ETL.pdf'
codeurl: 'https://anonymous.4open.science/r/LLM-in-the-Loop-Feedback-Driven-ETL-F31D'
citation: 'D. Mejdi, A. M. Alimi. "LLM-in-the-Loop Feedback-Driven ETL: Toward Trustworthy Data Pipelines." Submitted to the NewInML Workshop, NeurIPS 2026. OpenReview: https://openreview.net/forum?id=7t17nVjB6w'
---
**Role:** first author — architecture, seeded harness, ablation design and analysis.

Each ETL stage (schema understanding, semantic transformation, feature engineering, cleaning) is executed by an LLM *Worker* and validated by a paired *Checker*, with human review organized into three bounded queues (flagged rows, audit sample, rule queue). An early pilot suggested *circular validation*: a same-family checker blind to its own family's errors. We subjected that hypothesis to a controlled ablation — six checker configurations, three seeds, explicit ground truth, on UCI Adult and real KramaBench data-lake files.

**Findings.** Family blindness did not reproduce. Under a balanced checker prompt the same-family checker *over-flags* (recall 0.84–0.93 at precision 0.49–0.64), cross-architecture checkers are conservative but precise (recall 0.22–0.28 at precision 0.94–1.00), self-critique adds nothing detectable, and only the rules + cross-architecture hybrid raises coverage at ≥0.96 precision — the operating point that minimizes wasted human review. The pilot's apparent effect traced to an under-specified checker prompt; prompt specification is a first-order variable LLM-validation studies must control. Every reported number regenerates from the released seeded harness with per-verdict path attribution.

**Why it matters for my agenda.** The errors that survived every checker configuration were semantic: the model rebuilding entity identity, relationships, and prior schema states from a flat, current-only schema. That pointed me away from stronger checkers and toward a data substrate that keeps this information in the first place — see [research interests](/research/).

**Artifacts.** [Seeded harness & artifacts (anonymized)](https://anonymous.4open.science/r/LLM-in-the-Loop-Feedback-Driven-ETL-F31D) · [OpenReview](https://openreview.net/forum?id=7t17nVjB6w) · [PDF](/files/LLM-in-the-Loop-ETL.pdf)
