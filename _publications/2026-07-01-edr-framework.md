---
title: "Closing the Loop: An Evaluate-Diagnose-Remediate Framework for LLM-Powered Data Engineering Tasks"
collection: publications
category: manuscripts
permalink: /publication/2026-edr-framework
excerpt: 'A four-pillar evaluation taxonomy (Efficiency, Reliability, Adaptivity, Governance) and an active Evaluate–Diagnose–Remediate loop for LLM-driven data pipelines. Co-first author with collaborators at IISc Bangalore and Microsoft.'
date: 2026-07-01
venue: 'Submitted to ACM SIGMOD 2027'
status: 'Under review'
status_kind: 'review'
paperurl: '/files/EDR-Framework.pdf'
citation: 'D. Mejdi*, P. Patil* (IISc Bangalore), S. Rodriguez (Microsoft), A. Agarkar. "Closing the Loop: An Evaluate-Diagnose-Remediate Framework for LLM-Powered Data Engineering Tasks." Submitted to ACM SIGMOD 2027. (*equal contribution)'
---
**Role:** co-first author — designed the four-pillar taxonomy and evaluation harness; remediation experiments joint with the Microsoft collaborator.

LLMs in data engineering face an *integration crisis*: inference optimization, agentic planning, and pipeline orchestration are evaluated in isolation, so cross-layer fragilities and cascading errors go unmeasured (ELT-Bench reports 3.9% end-to-end agent success despite 57% per-task success). E-D-R proposes a compact multi-axial evaluation — Efficiency & Scalability, Reliability & Robustness, Adaptivity & Generalization, Governance & Ethics — that makes such trade-offs explicit, and closes the loop with a prescriptive Remediate step.

**Findings.** On Llama-3.1-8B-Instruct over UCI Adult tasks of increasing complexity, baselines showed catastrophic logic failures on fairness computation (MAPE ≈ 98.9%) hidden behind valid-looking JSON; a targeted Chain-of-Thought remediation restored 100% correctness while cutting latency from ~60–79 s to ~2–4 s per task — a reliability intervention that produced an order-of-magnitude efficiency gain, visible only because pillars were measured together. Fairness metrics are shown to be uninformative until computational reliability is established.

**Artifacts.** [PDF](/files/EDR-Framework.pdf)
