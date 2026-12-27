# Ashish Arun

Technical Principal, Data & AI Enablement · Dallas, Texas

I work on **data and AI strategy, platform architecture and feature enablement**. I help product teams decide which Databricks capabilities to adopt, what belongs in the shared platform, and how to evaluate a feature before release.

The [projects I share here](https://ash1sh95.github.io/projects.html) are independent of my employer. All views are my own.

[Portfolio](https://ash1sh95.github.io/) · [Interactive results](https://ash1sh95.github.io/evaluation.html) · [Résumé](https://ash1sh95.github.io/resume.pdf) · [LinkedIn](https://www.linkedin.com/in/ashish-a/)

<p><a href="https://github.com/ash1sh95/evalmutant"><img src="images/mutant.jpg" width="32%" alt="EvalMutant"></a> <a href="https://ash1sh95.github.io/stagefit/#demo"><img src="images/stagefit.jpg" width="32%" alt="Stagefit guided demo"></a> <a href="https://github.com/ash1sh95/agent-control-plane"><img src="images/gate.jpg" width="32%" alt="Agent Control Plane"></a></p>

### [EvalMutant](https://github.com/ash1sh95/evalmutant) · Test your AI tests

When I changed a large ticket ID by one, Python rejected it and Promptfoo object equality accepted it. Both rejected the change when the IDs were strings. [Inspect all 74 synthetic checks](https://ash1sh95.github.io/evalmutant/parity/), [test a one-cent refund error](https://ash1sh95.github.io/evalmutant/), or [run the offline skill and CLI](https://github.com/ash1sh95/evalmutant/releases/tag/v1.1.0).

When an agent omits a tool argument, does the tool get the value Spark intended? I compared 110 defaults against Spark SQL and found one precision bug behind 27 mismatches in Unity Catalog's Python parser. A local patch brought all 110 into agreement. [Replay the experiment](https://github.com/ash1sh95/evalmutant/blob/main/docs/contracts.md).

EvalMutant also [shrinks SQL counterexamples to small regression fixtures](https://github.com/ash1sh95/evalmutant/blob/main/docs/sql.md) and [tests whether agent scorers notice incorrect tool calls](https://ash1sh95.github.io/evaluation.html#study).

### [Stagefit](https://ash1sh95.github.io/stagefit/#demo) · Pick the next Spark cluster to test

I built a browser tool to replay Spark task timings across 12 worker counts and [measured where its estimates break down](https://github.com/ash1sh95/databricks-insight-agent/tree/main/benchmarks/stagefit). [Stagefit Lab](https://github.com/ash1sh95/databricks-insight-agent/tree/main/stagefit_lab) runs SQL rewrites on Spark and rejects results that change the output, even when they run faster.

### [Agent Control Plane](https://github.com/ash1sh95/agent-control-plane) · Decide before execution

A policy gate between a model and its tools. I separate permission, duplicate detection, rate limits and human approval from the model's own judgment. [Try the simulation](https://ash1sh95.github.io/lab.html) or [read the architecture](https://github.com/ash1sh95/agent-control-plane/blob/main/ARCHITECTURE.md).

**Open source:** Five merged Python fixes in Unity Catalog, including [negative interval conversion](https://github.com/unitycatalog/unitycatalog/pull/2092).
