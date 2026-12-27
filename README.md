# Ashish Arun

Technical Principal, Data & AI Enablement at **GM Financial** · Dallas, Texas

I work on **data and AI strategy, platform architecture and feature enablement**. I help product teams decide which Databricks capabilities to adopt, what belongs in the shared platform, and how to evaluate a feature before release.

At GM Financial, I designed a [shared GenAI framework](https://ash1sh95.github.io/platform.html) that cut time to market by 40% across three product teams.

[Portfolio](https://ash1sh95.github.io/) · [Interactive results](https://ash1sh95.github.io/evaluation.html) · [Résumé](https://ash1sh95.github.io/resume.pdf) · [LinkedIn](https://www.linkedin.com/in/ashish-a/)

<p><a href="https://github.com/ash1sh95/evalmutant"><img src="images/mutant.jpg" width="32%" alt="EvalMutant"></a> <a href="https://ash1sh95.github.io/stagefit/#demo"><img src="images/stagefit.jpg" width="32%" alt="Stagefit guided demo"></a> <a href="https://github.com/ash1sh95/agent-control-plane"><img src="images/gate.jpg" width="32%" alt="Agent Control Plane"></a></p>

### [EvalMutant](https://github.com/ash1sh95/evalmutant) · Testing the tests behind AI agents

When an agent omits a tool argument, does the tool get the value Spark intended? I compared 110 defaults against Spark SQL and found one precision bug behind 27 mismatches in Unity Catalog's Python parser. A local patch brought all 110 into agreement. [Replay the experiment](https://github.com/ash1sh95/evalmutant/blob/main/docs/contracts.md).

EvalMutant also [shrinks SQL counterexamples to small regression fixtures](https://github.com/ash1sh95/evalmutant/blob/main/docs/sql.md) and [tests whether agent scorers notice incorrect tool calls](https://ash1sh95.github.io/evaluation.html#study).

### [Stagefit](https://ash1sh95.github.io/stagefit/#demo) · Pick the next Spark cluster to test

I built a browser tool to replay Spark task timings across 12 worker counts and [measured where its estimates break down](https://github.com/ash1sh95/databricks-insight-agent/tree/main/benchmarks/stagefit). [Stagefit Lab](https://github.com/ash1sh95/databricks-insight-agent/tree/main/stagefit_lab) runs SQL rewrites on Spark and rejects results that change the output, even when they run faster.

### [Agent Control Plane](https://github.com/ash1sh95/agent-control-plane) · Decide before execution

A policy gate between a model and its tools. I separate permission, duplicate detection, rate limits and human approval from the model's own judgment. [Try the simulation](https://ash1sh95.github.io/lab.html) or [read the architecture](https://github.com/ash1sh95/agent-control-plane/blob/main/ARCHITECTURE.md).

### [Unity Catalog](https://ash1sh95.github.io/open-source.html) · Five merged fixes

A negative one-hour Python duration became **−47 hours** in SQL. [The fix](https://github.com/unitycatalog/unitycatalog/pull/2092) was one of five changes I contributed to preserve values across the Python and SQL boundary.

### Databricks Center of Excellence

As a founding member of our Databricks Center of Excellence, I helped train 500+ colleagues.
