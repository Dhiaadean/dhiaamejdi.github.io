---
permalink: /
title: "Dhiaa Mejdi — Semantically Persistent Data Systems"
author_profile: true
redirect_from:
  - /about/
  - /about.html
---

<div class="thesis">
<p class="thesis__eyebrow">Research thesis</p>
<p class="thesis__lead">Every production database treats a renamed column or a revised code set as a <em>destructive</em> event: the old schema is overwritten and its meaning discarded. My goal is to make <strong>structural history, semantic meaning, and provenance first-class, queryable primitives in the database kernel</strong> — the way concurrency control and referential integrity became kernel guarantees rather than application-layer conventions.</p>
<p class="thesis__questions"><span>Q1</span> Can a database formally guarantee the semantics of a query that crosses a schema boundary? <span>Q2</span> Does a queryable schema history measurably reduce LLM hallucination on schema-reasoning tasks?</p>
<p class="thesis__links"><a href="/research/" class="btn btn--primary">Research interests →</a> <a href="/artifacts/" class="btn btn--inverse">Publications &amp; artifacts</a> <a href="/files/Dhiaa_Mejdi_Resume.pdf" class="btn btn--inverse">CV (PDF)</a></p>
</div>

I am a Senior Data Engineer and Data Systems Researcher at **ERGO Group AG** (Düsseldorf) and an independent researcher working where database systems meet LLM-for-Data. The problem I study is one I meet in production: pipelines moving tens of terabytes a month across more than a dozen databases that change shape hundreds of times a year, with no principled way to ask what a table meant at an earlier revision. My interest is not "intelligent data systems" in the sense of attaching an LLM to a query engine; it is making the *semantics* of data persist through evolution, so that both queries and models have something stable to stand on.

I hold a Master's of science and engineering degree in Computer Science & Applied Mathematics from the National Engineering School of Sfax (ENIS; 4.0 GPA in the Master's phase; advisor Prof. Adel M. Alimi), and conducted my thesis research at Hochshule Offenburg within the Hahn-Schickard Research Institute in Germany as a **DAAD KOSPIE scholar** — a research-excellence award with a ~5% acceptance rate.

Outside the kernel I read fantasy, lose chess games with dignity, and occasionally host or sing for a hall of a few thousand engineers — more in [Beyond the terminal](#beyond-the-terminal) and [On stage](#on-stage). If you work on data systems, cloud data management architectures, LLM-for-Data, or evaluation and want to compare notes or collaborate, [write to me](mailto:dhiaamejdide@gmail.com).


## Research direction: four connected pillars

<div class="pillars">
<div class="pillar"><h3>Schema evolution as a queryable dimension</h3><p>Kernel-level operators that treat structural history as data — including cross-version joins with formal consistency guarantees. Extends PRISM/PRIMA and co-existing-schema-version work, which manage <em>transitions</em> but offer no cross-version query target.</p></div>
<div class="pillar"><h3>Version-aware data models</h3><p>Records as temporally versioned objects carrying provenance signatures, with a query algebra offering monotonicity guarantees and storage that avoids full historical copies. Extends bitemporal SQL:2011, which versions rows, not schemas.</p></div>
<div class="pillar"><h3>The ER abstraction as a semantic anchor</h3><p>An entity-relationship layer preserved across schema versions, with a compiler from ER-level queries to relational plans — the contract between a model and the data that semantic query engines (LOTUS, Palimpzest, DocETL) currently lack.</p></div>
<div class="pillar"><h3>LLMs as semantic reasoners over that substrate</h3><p>A falsifiable hypothesis: queryable schema history and explicit ER structure measurably reduce hallucination on schema-reasoning tasks relative to flat-schema baselines.</p></div>
</div>

<p class="collab"><span class="collab__label">Research collaborators</span> Microsoft · Carnegie Mellon University · IISc Bangalore · KTH Royal Institute of Technology · Worcester Polytechnic Institute · University of Johannesburg · ENIS (Prof. Adel M. Alimi, Prof. Tarak Frikha) · Hahn-Schickard</p>

<p class="adjacent"><span class="adjacent__label">Adjacent interests</span> The core agenda sits inside a broader curiosity about intelligent data systems and LLM-for-Data: semantic query engines and their optimizers, LLM-driven data preparation and integration, evaluation methodology for LLM data agents, and local/quantized inference under governance constraints. My published work so far ([LoDE-Bench](/publication/2026-lode-bench), [E-D-R](/publication/2026-edr-framework), [HELIOS](/publication/2026-helios), [LLM-in-the-Loop ETL](/publication/2026-llm-in-the-loop-etl)) lives in this wider space.</p>

## Research experience

<div class="timeline">
<div class="tl-item"><span class="tl-date">2023 – present</span><div><strong>Independent research network, self-assembled.</strong> No group at my company works on these questions, so I built one through cold outreach. I now collaborate with researchers at <strong>Microsoft</strong>, <strong>Carnegie Mellon University</strong>, <strong>IISc Bangalore</strong>, <strong>KTH Royal Institute of Technology</strong>, <strong>Worcester Polytechnic Institute</strong>, and the <strong>University of Johannesburg</strong> (South Africa). Result so far: four manuscripts under review (CIDR 2027, ACM SIGMOD 2027, Expert Systems with Applications, NeurIPS 2026 NewInML workshop) and one open-source benchmark with a Zenodo DOI. <a href="/artifacts/">Publications &amp; artifacts →</a></div></div>
<div class="tl-item"><span class="tl-date">03/2023 – 08/2023</span><div><strong>Deep Learning Research Intern, Hahn-Schickard Gesellschaft für Angewandte Forschung e.V.</strong> (Villingen-Schwenningen, Germany; DAAD KOSPIE scholar; advisor Prof. Adel M. Alimi). Designed and integrated a DNN for product identification and UV→VIS spectral reduction inside a live Industry 4.0 line, on noisy industrial data. Thesis defended with High Honours and Jury Distinction (4.0 GPA). <a href="/publication/2023-masters-thesis">Monograph →</a></div></div>
<div class="tl-item"><span class="tl-date">09/2022 – 01/2023</span><div><strong>Research Assistant, Data Engineering &amp; Semantics Research Unit</strong> (ENIS; advisor Prof. Tarak Frikha). Co-architected <em>STM32 Miner</em>, a blockchain miner on an 84 MHz ARM Cortex-M4 — memory layout, hashing loop, Rust implementation. Peer-reviewed at <strong>IEEE DTTIS 2023</strong>. <a href="/publication/2023-stm32-miner">Paper →</a></div></div>
<div class="tl-item"><span class="tl-date">06/2022 – 09/2022</span><div><strong>MLOps Research Intern, Udini / DeepSmile Lab</strong> (Aix-en-Provence, France). Quantization and model compilation (ONNX, TensorRT) to cut GPU memory footprint and inference latency; AWS deployment workflows. The seed of the quantization axis in LoDE-Bench.</div></div>
<div class="tl-item"><span class="tl-date">09/2021 – 05/2022</span><div><strong>Student Research Assistant, ENIS</strong> (advisor Prof. Adel M. Alimi). Multi-modal social user profiling; fine-tuned BERT on Tunisian-dialect data (23% over baselines). Ranked first in cohort; presented to a doctoral jury. <a href="/publication/2022-social-user-profiling">Report →</a></div></div>
</div>

## Systems building & industry

**Senior Data Engineer, ERGO Group AG** (09/2023 – present). Batch and streaming pipelines over health-insurance data into AWS S3 data lakes (Spark/PySpark, Kafka, EMR, Glue); an ETL redesign that cut data-preparation time from one month to one day (~30× throughput); model training, deployment, and endpoint management on SageMaker/Docker; CI/CD for MLOps (versioning, monitoring, retraining). The lesson that reshaped my agenda: throughput was never the real danger — *silent semantic drift* was.

Earlier: DevOps engineer &amp; Atlassian consultant for Céline and the LVMH Group (OliveSoft, Paris); technology-unit lead building an ESG-analytics search engine (Rouge International, Hong Kong).

## Publications & artifacts

<div class="artifacts">
<a class="artifact" href="https://github.com/dhiaamejdi/LoDE-Bench"><span class="artifact__kind">Open-source benchmark</span><strong>LoDE-Bench v1.2.0</strong><span>400 tasks · deterministic scoring · harness · validation suite · table generator · DOI 10.5281/zenodo.21470709</span></a>
<a class="artifact" href="https://anonymous.4open.science/r/LLM-in-the-Loop-Feedback-Driven-ETL-F31D"><span class="artifact__kind">Seeded harness</span><strong>LLM-in-the-Loop ETL</strong><span>six-configuration checker ablation · per-verdict path attribution · every reported number regenerates</span></a>
<a class="artifact" href="/files/EDR-Framework.pdf"><span class="artifact__kind">Preprint</span><strong>E-D-R Framework</strong><span>four-pillar taxonomy · evaluate–diagnose–remediate protocol · SIGMOD 2027 submission</span></a>
<a class="artifact" href="/files/HELIOS.pdf"><span class="artifact__kind">Preprint</span><strong>HELIOS</strong><span>three-stage orchestration · four heterogeneous detectors · ESWA submission</span></a>
</div>
<p><a href="/artifacts/">All publications and artifacts, with roles and reproducibility notes →</a></p>

## Selected honors

<ul class="honors">
<li><strong>DAAD KOSPIE Scholarship</strong> (German Academic Exchange Service, 2022) — awarded for academic excellence and research potential; ~5% acceptance rate. Funded my thesis research at Hahn-Schickard.</li>
<li><strong>IEEE Regional Exemplary Student Branch Award</strong> (2023) — as Chair of the IEEE ENIS Student Branch; founded Tunisia's first IEEE Solid-State Circuits Chapter and the only IEEE Big Data student unit worldwide.</li>
<li><strong>Best Chapter Award (IAS), IEEE TSYP Congress</strong> (2021) · <strong>Best Tasks Ambassador, IEEEXtreme 15.0</strong> (2021) · <strong>2nd place, Regional Technical Robotics Challenge</strong> (2022) · <strong>First in class</strong>, preparatory year, Faculty of Sciences of Sfax.</li>
</ul>
<p><a href="/awards/">All awards →</a></p>

## Publications

<ul class="pub-list">
{% for pub in site.publications reversed %}
  <li><a href="{{ pub.url | relative_url }}">{{ pub.title }}</a> <span class="pub-status pub-status--{{ pub.status_kind | default: 'review' }}">{{ pub.status }}</span><br><span class="pub-list__venue">{{ pub.venue }}</span></li>
{% endfor %}
</ul>

<!-- ============================================================
     ON STAGE — replaces the previous version. Paste right after the
     "Beyond the terminal" section (after "my inbox is open").
     Keep a blank line before <div class="stage"> and after </div>.
     ============================================================ -->

<!-- ============================================================
     PERSONALITY SECTION — paste at the END of _pages/about.md
     (after the Publications list), or after the "Research
     direction" section if you prefer it higher.
     ============================================================ -->

## Beyond the terminal

<div class="now">
<div class="now__item"><span class="now__label">Reading now</span><strong>The Will of the Many</strong> — James Islington. Fantasy and sci-fi are my default; recommendations welcome.</div>
<div class="now__item"><span class="now__label">Learning now</span><strong>Spanish</strong> — my sixth language after English, French, Arabic, German, and a beginner's Korean.</div>
<div class="now__item"><span class="now__label">Chess.com</span><strong>1000+ rapid</strong> — send a challenge; I will lose gracefully to anyone who studies openings.</div>
<div class="now__item"><span class="now__label">Last watched</span><strong>Spider-Man: Brand New Day</strong> — lifelong Marvel fan; movies and TV are how I switch my brain off.</div>
</div>

Off the clock I play basketball, chess, and video games — three hobbies that share one appeal: a system with clear rules and endless depth. Then there are the stories: I read fantasy and sci-fi, watch far too many films and series, and have followed the Marvel universe since before it was a cinematic one. Reading is the constant; I grew up between English, Arabic, and French, added German for my thesis year in the Black Forest, and Korean because i learned it to sing on stage, and now think about language the way I think about schemas — the structure carries more meaning than the tokens do.

I have also spent a lot of time building communities: chairing an IEEE student branch, running a campus tech podcast, moderating PyCon DE workshops, and playing music (two years at the Public Institute of Music). If you are a professor, collaborator, or fellow reader who wants to talk about databases, fantasy epics, or why I keep losing to the London System, [my inbox is open](mailto:dhiaamejdide@gmail.com).


<!-- ============================================================
     ON STAGE — paste right after the "Beyond the terminal" section
     (after the "my inbox is open" paragraph). Copy the images/stage/
     folder into your repo's images/ directory first.
     ============================================================ -->


### On stage

I am also a moderator and event host. Over the last few years I have presented and moderated three editions of the IEEE Tunisian Students & Young Professionals Congress (TSYP) — Tunisia's largest engineering gathering, with audiences from two thousand to ten thousand — and chaired the IEEE ENIS student branch from the stage. Occasionally the microphone is for singing rather than speaking. Talking to a hall of engineers taught me the same thing writing papers did: if the structure is clear, the room follows.

<div class="stage">
<div class="stage__item stage__item--wide"><img src="/images/stage/crowd-tsyp13.jpg" alt="Dhiaa Mejdi hosting the TSYP 13 congress in front of a packed hall" loading="lazy"><span class="stage__cap">Hosting IEEE TSYP 13 — the largest congress edition to date.</span></div>
<div class="stage__item stage__item--wide"><img src="/images/stage/crowd-tsyp12.jpg" alt="The TSYP 12 congress hall during the opening" loading="lazy"><span class="stage__cap">IEEE TSYP 12 — opening session, standing room only.</span></div>
<div class="stage__item"><img src="/images/stage/moderator-tsyp13-poster.jpg" alt="Dhiaa Mejdi — Moderator, TSYP 13" loading="lazy"><span class="stage__cap">Moderator, IEEE TSYP 12.</span></div>
<div class="stage__item"><img src="/images/stage/singing-tsyp13.jpg" alt="Dhiaa Mejdi singing on stage at TSYP 13" loading="lazy"><span class="stage__cap">Moderator, IEEE TSYP 13.</span></div>
<div class="stage__item"><img src="/images/stage/moderator-tsyp12.jpg" alt="Thanks to our moderator Dhiaa Mejdi — TSYP 12" loading="lazy"><span class="stage__cap">Moderator, IEEE TSYP 9.</span></div>
<div class="stage__item"><img src="/images/stage/singing-tsypx (2).jpg" alt="Dhiaa Mejdi presenting at the 9th IEEE TSYP congress, Hammamet 2021" loading="lazy"><span class="stage__cap">Performing at TSYP X.</span></div>
<div class="stage__item"><img src="/images/stage/chairman-ieee-enis.jpg" alt="Dhiaa Mejdi on stage as Chairman of the IEEE ENIS Student Branch" loading="lazy"><span class="stage__cap">Opening the year as IEEE ENIS Student Branch Chairman.</span></div>
<div class="stage__item"><img src="/images/stage/singing-tsypx.jpg" alt="Dhiaa Mejdi performing at TSYP X" loading="lazy"><span class="stage__cap">Performing at TSYP 13.</span></div>
</div>