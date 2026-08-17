---
layout: archive
title: "Research Interests"
permalink: /research/
author_profile: true
---

{% include base_path %}

<p class="research-lede">A schema is a claim about what data means. Production databases revise that claim constantly — renaming, splitting, merging, recoding — and keep only the latest version. I study what it would take for a database to keep <em>all</em> of them, and to reason over them.</p>

## The gap

Two research traditions come close to this problem and stop short of it.

**Temporal, versioning, and schema-evolution systems** are good at history of *values*. Bitemporal SQL tracks what a cell contained at a given time; dataset-versioning systems and lakehouse time-travel snapshot whole tables; schema-evolution tools help migrate an application from one schema to the next. What none of them provides is a query that ranges over structural history itself — a join whose two sides live under different schema versions, with a defined answer and a stated guarantee. History of *meaning* is left to documentation, or lost.

**Semantic query engines** — the LOTUS / Palimpzest / DocETL family — have moved LLMs inside the query plan as first-class operators. But they are snapshot-oriented: the model sees the schema as it is now, flat, with no record of how attributes came to be and no explicit entity-relationship structure to anchor its reasoning. In my own experiments the hallucinations of LLM data agents cluster exactly here: the model reconstructing entity identity, relationships, and lost schema history from a shape that no longer encodes them.

The two literatures are complementary halves of one missing thing: a data substrate in which semantics persist across change, and a model that can read it.

## Direction: four connected pillars

<div class="pillars">
<div class="pillar"><h3>Schema evolution as a queryable dimension</h3><p>Kernel-level operators that treat structural history as data — including cross-version joins with formal consistency guarantees. Extends PRISM/PRIMA and co-existing-schema-version work, which manage <em>transitions</em> but offer no cross-version query target.</p></div>
<div class="pillar"><h3>Version-aware data models</h3><p>Records as temporally versioned objects carrying provenance signatures, with a query algebra offering monotonicity guarantees and storage that avoids full historical copies. Extends bitemporal SQL:2011, which versions rows, not schemas.</p></div>
<div class="pillar"><h3>The ER abstraction as a semantic anchor</h3><p>An entity-relationship layer preserved across schema versions, with a compiler from ER-level queries to relational plans — the contract between a model and the data that semantic query engines (LOTUS, Palimpzest, DocETL) currently lack.</p></div>
<div class="pillar"><h3>LLMs as semantic reasoners over that substrate</h3><p>A falsifiable hypothesis: queryable schema history and explicit ER structure measurably reduce hallucination on schema-reasoning tasks relative to flat-schema baselines.</p></div>
</div>

<p class="adjacent"><span class="adjacent__label">Adjacent interests</span> I do not confine myself to the four pillars. I am broadly interested in intelligent data systems and LLM-for-Data — semantic operators and their optimization, LLM-assisted data preparation and integration, evaluation methodology for data agents, and efficient local inference — and much of my current output ([LoDE-Bench](/publication/2026-lode-bench), [E-D-R](/publication/2026-edr-framework), [HELIOS](/publication/2026-helios), [LLM-in-the-Loop ETL](/publication/2026-llm-in-the-loop-etl)) is in that wider area.</p>

The pillars build on one another: the first two define what the kernel stores and how it can be queried; the third gives that history a semantic vocabulary; the fourth tests whether models reason better when handed that vocabulary instead of inferring it. Evaluation throughout follows the standard I argued for in [LoDE-Bench](/publication/2026-lode-bench): executable ground truth, deterministic scoring, and benchmarks anyone can run on commodity hardware.

## How I got here

The conviction that this belongs in the kernel — not in a wrapper above it — comes from having worked at both ends of the stack.

- **Constraints at the foundation.** Building a blockchain miner on an 84 MHz microcontroller ([STM32 Miner](/publication/2023-stm32-miner), IEEE DTTIS 2023) taught me that reliability is won by confronting a system's limits where they live, not by patching symptoms above them.
- **Models need structure in the input.** Fine-tuning BERT for Tunisian dialect ([social user profiling](/publication/2022-social-user-profiling)) failed wherever the domain's structure was missing from the input — the same pattern I later saw in LLM data agents, and the reason the ER pillar exists.
- **Evaluation and deployment are one problem.** My [thesis at Hahn-Schickard](/publication/2023-masters-thesis), on noisy industrial data, and my production work at ERGO both taught the same lesson: throughput is rarely the failure mode; silent semantic drift is.
- **Checking is not enough.** In [LLM-in-the-Loop ETL](/publication/2026-llm-in-the-loop-etl) I first placed an LLM checker at every pipeline stage, then asked what validates the checker, and redesigned around deterministic rules and human gating. The controlled ablation that followed overturned my own initial hypothesis. The residual errors were semantic reconstruction errors — which is why my agenda moved from better checkers to a better substrate.
- **Measure what you claim.** [E-D-R](/publication/2026-edr-framework) and [HELIOS](/publication/2026-helios) are both frameworks for making LLM system behavior legible across dimensions that single metrics hide; [LoDE-Bench](/publication/2026-lode-bench) showed that pattern-based grading can overstate a model's SQL ability by 0.80 relative to execution verification. Studying semantic drift requires evaluation that cannot be gamed.

## Collaboration

No group at my company works on these questions, so I assembled one through cold outreach: an ongoing research network spanning Microsoft, Carnegie Mellon University, IISc Bangalore, KTH Royal Institute of Technology, Worcester Polytechnic Institute, and the University of Johannesburg, alongside my advisors at ENIS. Every line of work is released with [preprints and artifacts](/artifacts/) and its review status stated plainly.

<p class="research-foot">I am seeking a doctoral position in database systems / data management. A full statement of purpose is available on request · <a href="/files/Dhiaa_Mejdi_Resume.pdf">CV (PDF)</a> · <a href="mailto:dhiaamejdide@gmail.com">dhiaamejdide@gmail.com</a></p>
