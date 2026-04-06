---
layout: default
title: Workflow Patterns
description: Five reusable orchestration patterns for agentic systems -- routing, chaining, parallelization, orchestrator-workers, and evaluator-optimizer.
---

# Workflow Patterns

<p class="page-intro">Most agentic workflows are built from a small set of reusable patterns. Understanding these patterns helps you design systems that are predictable, governable, and composable.</p>

---

## Why patterns matter

Without patterns, every workflow is a one-off. Teams reinvent routing logic, retry handling, and human review gates from scratch each time. Patterns give you a shared vocabulary and a starting point that has already been tested.

The five patterns below cover the majority of real-world agentic workflows. Most production systems combine two or three of them.

---

## 1. Routing

The agent receives an input and decides which path it should follow based on classification or rules.

**When to use it:**
- Incoming requests that need to go to different handlers
- Support tickets that need triage by category or urgency
- Leads that need scoring and assignment

**How it works:**
1. Input arrives (form submission, email, webhook)
2. Agent classifies the input against defined categories
3. Input is routed to the appropriate downstream handler
4. Unclassifiable inputs go to a human review queue

**Governance note:** Always define a fallback route for inputs the agent cannot classify. Silent failures in routing are one of the most common causes of lost data in agentic systems.

---

## 2. Chaining

The output of one agent step becomes the input of the next, in a linear sequence.

**When to use it:**
- Multi-step content generation (research, draft, edit, format)
- Data pipelines (extract, enrich, validate, store)
- Sequential processing where each step depends on the last

**How it works:**
1. Step 1 processes the initial input and produces an output
2. Step 2 takes that output as input and produces the next
3. Each step can include validation gates before passing forward
4. The chain terminates when all steps complete or a gate rejects

**Governance note:** Long chains amplify errors. If step 2 produces bad output, every downstream step inherits that error. Insert validation checkpoints between critical steps and define where human review should interrupt the chain.

---

## 3. Parallelization

Multiple agent steps run simultaneously on the same input or on different sub-tasks.

**When to use it:**
- Enriching a record from multiple data sources at once
- Running the same analysis from different perspectives
- Processing a batch of independent items

**How it works:**
1. Input is duplicated or split into independent sub-tasks
2. Multiple agents process their sub-tasks concurrently
3. Results are collected and merged
4. A reconciliation step resolves conflicts or combines outputs

**Governance note:** Parallelization requires a merge strategy. What happens when two agents disagree? Define conflict resolution rules before you build. Common approaches: majority vote, confidence scoring, human tiebreaker.

---

## 4. Orchestrator-Workers

A central orchestrator agent delegates sub-tasks to specialized worker agents.

**When to use it:**
- Complex tasks that require multiple specialized skills
- Workflows where the plan needs to adapt based on intermediate results
- Systems where different sub-tasks have different tool access or permissions

**How it works:**
1. Orchestrator receives the goal and decomposes it into sub-tasks
2. Workers execute their assigned sub-tasks and return results
3. Orchestrator evaluates results and may issue follow-up tasks
4. Orchestrator synthesizes final output

**Governance note:** The orchestrator is the control point. It decides what workers do, what tools they access, and whether results are acceptable. All governance policy should be enforced at the orchestrator level, not distributed across workers.

---

## 5. Evaluator-Optimizer

An agent produces output, and a separate evaluator agent scores or critiques it. The cycle repeats until quality thresholds are met.

**When to use it:**
- Content that needs to meet specific quality standards
- Code generation that must pass tests
- Any output where "good enough" is measurable

**How it works:**
1. Generator agent produces initial output
2. Evaluator agent scores the output against defined criteria
3. If below threshold, feedback is sent back to the generator
4. Cycle repeats until the threshold is met or max iterations reached
5. If max iterations reached without passing, escalate to human

**Governance note:** Always set a maximum iteration count. Without it, the loop can run indefinitely and burn resources. Define what happens when the output never meets the threshold -- the answer is almost always "send it to a human."

---

## Combining patterns

Most production workflows use two or three patterns together.

**Example: Lead qualification**
- Routing (classify lead type) + Chaining (enrich, score, draft outreach) + Evaluator-Optimizer (refine the outreach draft)

**Example: Executive briefing**
- Parallelization (gather signals from multiple sources) + Orchestrator-Workers (synthesize into briefing) + Chaining (format and deliver)

**Example: Support triage**
- Routing (classify ticket) + Chaining (gather context, draft response) + Human review gate

See the [Lead Qualification Workflow]({{ '/workflows/lead-qualification/' | relative_url }}) for a complete worked example.

---

## Where to go next

- [What Is an Agent Operating System?]({{ '/agent-operating-system/' | relative_url }}) -- the design philosophy behind these patterns
- [Lead Qualification Workflow]({{ '/workflows/lead-qualification/' | relative_url }}) -- a real workflow example using routing and chaining
- [uncannyOS]({{ '/uncannyos/' | relative_url }}) -- how we apply these patterns in production

<div class="cta-box" markdown="1">

These patterns are the building blocks. For production-grade implementations with governance and monitoring, see [Uncanny Labs](https://uncannylabs.ai).

</div>
