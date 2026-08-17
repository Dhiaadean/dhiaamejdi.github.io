---
title: "LoDE-Bench: A Lightweight, Deterministic Benchmark for Core Data Engineering Tasks on Commodity Hardware"
collection: publications
category: manuscripts
permalink: /publication/2026-lode-bench
excerpt: '400 deterministic tasks across SQL optimization, data quality, schema matching, and pipeline generation, scored by execution and AST equivalence, runnable on a single 16 GB GPU. Sole author. Open-source (GitHub + Zenodo DOI).'
date: 2026-08-01
venue: 'Submitted to CIDR 2027'
status: 'Under review'
status_kind: 'review'
paperurl: '/files/LoDE-Bench.pdf'
codeurl: 'https://github.com/dhiaamejdi/LoDE-Bench'
doiurl: 'https://doi.org/10.5281/zenodo.21470709'
citation: 'D. Mejdi. "LoDE-Bench: A Lightweight, Deterministic Benchmark for Core Data Engineering Tasks on Commodity Hardware." Submitted to CIDR 2027. Benchmark v1.2.0, Zenodo, doi:10.5281/zenodo.21470709.'
---
**Role:** sole author — designed the benchmark, wrote the harness, validation suite, and paper.

Teams under governance constraints cannot route schemas, data profiles, and queries through external APIs, yet nearly all LLM evaluation assumes exactly that. LoDE-Bench asks what such a team can measure and deploy *locally* for core data engineering: 400 tasks (100 per competency: SQL optimization, data quality, schema matching, pipeline generation), stratified into validated easy/medium/hard tiers and scored deterministically by execution, JSON, and AST checks. Every SQL gold is an execution-verified reachable ceiling; gaming baselines score at floor; a string matcher measures the 0.99/0.68/0.21 schema-tier gradient so that hard-tier headroom reflects non-lexical ability.

**Findings.** Pattern-based grading inflates a baseline model's SQL score by 0.80 over execution verification (0.83 → 0.03), a cheap audit that should be standard wherever ground truth is executable. The 2023 difficulty hierarchy has inverted: schema matching, once the universal strict-contract failure, is solved on every tier by every 2024+ family (Phi-4, LLaMA-3.1, Qwen3, Gemma-4), while structural SQL rewriting (hard tier: 0.32–0.80) and keyword-free evidence reading (0.17–0.76) now separate local models. Everything runs in 3.0–10.5 GB on one 16 GB T4.

**Artifacts.** [Code, tasks, harness, validation suite](https://github.com/dhiaamejdi/LoDE-Bench) · [Zenodo v1.2.0 (DOI 10.5281/zenodo.21470709)](https://doi.org/10.5281/zenodo.21470709) · [PDF](/files/LoDE-Bench.pdf)
