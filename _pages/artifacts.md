---
layout: archive
title: "Publications & Artifacts"
permalink: /artifacts/
redirect_from:
  - /publications/
author_profile: true
---

{% include base_path %}

<p class="research-lede">Everything I claim in a paper should regenerate from something you can download. This page lists each artifact, my role in it, and what it lets you verify.</p>

<div class="artifact-cards">

<div class="artifact-card">
<span class="artifact__kind">Open-source benchmark · sole author · CIDR 2027</span>
<h3>LoDE-Bench v1.2.0</h3>
<p>400 tasks (100 each: SQL optimization, data quality, schema matching, pipeline generation), stratified into validated easy/medium/hard tiers; deterministic scoring by execution, JSON, and AST checks; a released validation suite (every SQL gold execution-verified, gaming baselines scored at floor, measured 0.99/0.68/0.21 schema gradient); a harness with quantization axis, multi-run variance, and suite versioning; and a generator that produces the paper's tables directly from run outputs. Runs on one 16 GB GPU.</p>
<p class="artifact-links"><a href="https://github.com/dhiaamejdi/LoDE-Bench">GitHub</a> · <a href="https://doi.org/10.5281/zenodo.21470709">Zenodo DOI 10.5281/zenodo.21470709</a> · <a href="/files/LoDE-Bench.pdf">Paper (CIDR 2027 submission)</a></p>
</div>

<div class="artifact-card">
<span class="artifact__kind">Seeded ablation harness · first author · NeurIPS 2026 NewInML Workshop</span>
<h3>LLM-in-the-Loop Feedback-Driven ETL</h3>
<p>Worker/Checker ETL harness with seeded error injection, recursive batch-splitting, deterministic fast path ahead of the LLM slow path, and per-verdict path attribution. Ships every raw model output, per-seed report, pinned model commits, and the regeneration scripts (<code>audit_fps.py</code>, <code>mcnemar_tests.py</code>) from which every ablation and KramaBench number in the paper regenerates.</p>
<p class="artifact-links"><a href="https://anonymous.4open.science/r/LLM-in-the-Loop-Feedback-Driven-ETL-F31D">Anonymized repository</a> · <a href="https://openreview.net/forum?id=7t17nVjB6w">OpenReview</a> · <a href="/files/LLM-in-the-Loop-ETL.pdf">Paper (NeurIPS 2026 NewInML submission)</a></p>
</div>

<div class="artifact-card">
<span class="artifact__kind">Evaluation framework · co-first author · ACM SIGMOD 2027</span>
<h3>E-D-R Framework</h3>
<p>Four-pillar evaluation protocol (Efficiency &amp; Scalability, Reliability &amp; Robustness, Adaptivity &amp; Generalization, Governance &amp; Ethics) with an Evaluate–Diagnose–Remediate loop; metrics include structured-output rate, task correctness, MAPE, and a max-absolute-error-across-groups fairness metric. Validated on Llama-3.1-8B-Instruct over UCI Adult at two data scales.</p>
<p class="artifact-links"><a href="/files/EDR-Framework.pdf">Paper (SIGMOD 2027 submission)</a> · Code available on request</p>
</div>

<div class="artifact-card">
<span class="artifact__kind">Orchestration system · co-first author · Expert Systems with Applications</span>
<h3>HELIOS</h3>
<p>Three-stage hallucination-detection orchestrator: feature-based adaptive router, committee of four heterogeneous detectors (KGR, CoVE, Stitch-in-Time, InterrogateLLM) behind a common <code>DetectionResult</code> contract, and three fusion strategies. Evaluated on a 1,400-pair curated benchmark with a local Llama-3.1-8B backend.</p>
<p class="artifact-links"><a href="/files/HELIOS.pdf">Paper (ESWA submission)</a> · Code available on request</p>
</div>

<div class="artifact-card">
<span class="artifact__kind">Embedded systems · co-architect · IEEE DTTIS 2023</span>
<h3>STM32 Miner</h3>
<p>Blockchain application and miner in Rust on the STM32 Nucleo (ARM Cortex-M4, 84 MHz), with a hashing loop customized to the architecture. IEEE DTTIS 2023.</p>
<p class="artifact-links"><a href="https://ieeexplore.ieee.org/document/10348311">IEEE Xplore</a></p>
</div>

<div class="artifact-card">
<span class="artifact__kind">Applied ML system · co-first author · Zenodo 2022</span>
<h3>Social User Profiling</h3>
<p>Multi-modal profiling stack: TunBERT fine-tuning on Tunisian dialect, CNN/RNN/LSTM models, Selenium collection, React.js/Firebase/MongoDB application.</p>
<p class="artifact-links"><a href="https://doi.org/10.5281/zenodo.17183893">Zenodo</a></p>
</div>

<div class="artifact-card">
<span class="artifact__kind">Master's thesis · DAAD KOSPIE scholar · ENIS / Hahn-Schickard 2023</span>
<h3>DNN for product identification &amp; UV→VIS spectral reduction (Industry 4.0)</h3>
<p>80-page monograph, Hahn-Schickard / ENIS. Defended with High Honours and Jury Distinction.</p>
<p class="artifact-links"><a href="https://drive.google.com/file/d/1BoBTGIQBwNvqnChqjUyGdtuM_TZSROOF/view?usp=sharing">PDF</a></p>
</div>

</div>

<p>Profiles: <a href="https://github.com/dhiaamejdi">GitHub</a> · <a href="https://scholar.google.com/citations?user=ohZiy5oAAAAJ&hl=en">Google Scholar</a> · <a href="https://www.researchgate.net/profile/Dhiaa-Mejdi">ResearchGate</a></p>
