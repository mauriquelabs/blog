---
title: "Applying DMAIC to an agent factory"
status: draft
date: 2026-11-30
tags: [software, delivery, ai, lean]
---

# Applying DMAIC to an agent factory

How to find where AI-assisted software delivery slows down, test a fix and make the improvement stick.

A coding agent opens a pull request in twelve minutes. By the time the change passes its checks and a reviewer accepts it, eight hours have gone by. The team can see how long the model ran. It takes more work to see where the rest of the day went.

In [Faster code isn't faster delivery](faster-code-isnt-faster-delivery.md), we looked at the queues and retries that faster code generation can hide. Here we'll work through one way to reduce them using DMAIC, short for Define, Measure, Analyse, Improve and Control.

```mermaid
flowchart LR
  D[Define] --> M[Measure]
  M --> A[Analyse]
  A --> I[Improve]
  I --> C[Control]
```

Imagine a team running an agent factory, a workflow in which agents turn approved maintenance tickets into tested pull requests that engineers review. The case and figures below are illustrative. We'll follow the same workflow through all five phases.

## 1. Define the outcome

Reviewers report that small changes arrive in bursts and often need clarification after implementation. The team starts by agreeing what a good handoff looks like. The engineer receiving the pull request should be able to see what the change is meant to do, inspect a focused diff and verify the relevant checks.

The project charter sets a 12-week goal to reduce mean time from an approved ticket entering the queue to human acceptance of its pull request by 30%. The project covers routine maintenance changes in one repository. New features and production deployment sit outside the boundary. An engineering lead owns the project, a platform engineer maintains the workflow and a reviewer represents the team receiving the changes.

```mermaid
flowchart TB
  subgraph in_scope [In scope]
    Q[Approved maintenance ticket] --> AF[Agent factory]
    AF --> PR[Accepted pull request]
  end
  subgraph out_scope [Out of scope]
    NF[New features]
    PD[Production deployment]
  end
  PR -.->|not this project| PD
  NF -.->|not this project| AF
```

The team also sets guardrails before the pilot. Required checks and human acceptance stay in place. The team tracks the share of tickets accepted, reviewer effort and regressions attributable to accepted changes. That way, a shorter average can't quietly hide more abandoned tickets or another team picking up the work.

## 2. Measure the whole workflow

Start with SIPOC, a high-level map that shows who supplies the work, what the process needs and who receives its output.

| SIPOC element | Agent factory example |
| --- | --- |
| Suppliers | Ticket owners, repository maintainers and the CI team |
| Inputs | Approved ticket, acceptance criteria, repository context and required checks |
| Process | Queue the ticket, prepare a plan, implement, verify and review |
| Outputs | Accepted pull request or a documented handback with its failure evidence |
| Customers | Maintainers and product teams waiting for the change |

Then build a value stream map from actual ticket traces. Capture queue entry, each stage's start and finish, failed checks, retries, reviewer requests and final disposition. Give every attempt the same ticket ID so a fresh agent run cannot reset the delivery clock. Audit a sample against CI and pull request history before trusting the dashboard.

```mermaid
flowchart LR
  T[Approved ticket] --> Q[Queue]
  Q --> P[Plan]
  P --> Imp[Implement]
  Imp --> V[Verify]
  V --> R[Review]
  R --> Acc[Accepted]
  V -->|failed check| Imp
  R -->|clarification| P
  R -->|handback| HB[Documented handback]
```

Across six weeks, imagine 120 eligible tickets enter the workflow. Of those, 114 are accepted within a fixed five-business-day observation window. Their mean lead time is 8.0 working hours, their 90th percentile is 15 hours, and 48 of the 120 tickets pass every required stage on the first attempt. Report the six outstanding or handed-back tickets alongside those figures. They still represent demand on the system.

Time spent correcting failures also makes the cost of poor quality tangible. Suppose reviewers spend 30 minutes on each of 24 avoidable clarification loops. That's 12 hours of reviewer time in six weeks, before retry compute or engineering rework. Treat it as time the team could recover and check how much of it a pilot actually saves.

## 3. Analyse why work gets stuck

Build a Pareto chart from delay events and record both frequency and working hours lost. In this example, missing acceptance criteria explain 20 of 50 recorded delay events, CI contention accounts for 13, and skipped repository setup accounts for eight. Together they explain 82% of recorded events. A separate ranking by time lost shows whether the most common problem is also the most expensive.

```mermaid
xychart-beta
  title "Delay events by cause (n = 50)"
  x-axis ["Missing criteria", "CI contention", "Skipped setup", "Other"]
  y-axis "Events" 0 --> 25
  bar [20, 13, 8, 9]
```

Next, do a digital *gemba* walk. Follow a few tickets through the live queue, CI and review with the people who operate them. Compare what the dashboard calls "in review" with what the reviewer is actually doing. A ticket may be waiting for an answer from its author while the dashboard makes it look like the reviewer is busy.

Use the 5 Whys to turn that observation into a testable explanation.

```mermaid
flowchart TB
  W1["Why was the change sent back?<br/>The patch assumed unspecified behaviour"]
  W2["Why did implementation start?<br/>Approval was treated as leave to infer detail"]
  W3["Why could it?<br/>Intake never required an observable criterion"]
  W1 --> W2 --> W3
```

Check this explanation against the traces, including tickets that passed. If incomplete briefs also pass routinely, find what was different before redesigning intake.

If maintainers specify an eight-working-hour maximum, measure the share of tickets that meet it. This is a one-sided requirement, and delivery times can be skewed by queues. A two-sided capability index such as Cₚ would be a poor fit here. Use the observed compliance rate and tail latency, and establish process stability before making a capability claim.

## 4. Improve the workflow and run a pilot

Address the cause closest to the delay. Add a *poka-yoke*, or mistake-proofing check, at intake. A ticket needs an observable expected behaviour and a way to verify it before the coding agent starts. A schema can enforce that the fields are present. An intake reviewer checks whether the criteria are specific enough to test. Keep measuring from the original queue entry so earlier clarification remains visible.

Use *jidoka*, or stop-the-line, at the next handoff. If a required check fails repeatedly, stop that change and send the reviewer the diff, the failed check and its output. A CI outage goes to the platform owner. A disputed acceptance criterion goes to the ticket owner. Give the person receiving the escalation enough evidence to act.

```mermaid
flowchart TD
  T[Approved ticket] --> I{Observable<br/>acceptance criteria?}
  I -->|no| Back[Hand back to ticket owner]
  I -->|yes| Q[Queue]
  Q --> P[Plan]
  P --> Imp[Implement]
  Imp --> V{Required checks}
  V -->|pass| R[Review]
  V -->|repeat fail| Stop[Stop the line]
  Stop --> Own{Who acts?}
  Own -->|CI outage| Plat[Platform owner]
  Own -->|disputed criteria| Tick[Ticket owner]
  Own -->|code defect| Rev[Reviewer with diff and logs]
  R --> Acc[Accepted]
```

Before rolling out, run a lightweight *Failure Mode and Effects Analysis*. Ask how severe each failure would be, how often it could occur and how easily you could detect it. For example, an intake check might accept vague criteria that happen to fill every field. Test that failure mode with deliberately ambiguous tickets and confirm that the intake reviewer routes them back for clarification. Train ticket authors and reviewers on that handback before the pilot begins.

Pilot the workflow on comparable tickets. Where practical, assign eligible tickets to the existing or revised workflow concurrently, balancing task size and keeping model and CI settings fixed. Decide in advance how you'll compare mean lead time, estimate uncertainty and check guardrails. If both groups share a queue, account for that dependency when interpreting the result.

Suppose the revised workflow averages 5.5 working hours against 8.0 in the comparison group. That's a 31.25% observed reduction, enough to clear the numerical target. Before expanding, look at the confidence interval for the improvement, acceptance rates and reviewer effort. Follow up on regressions over the same period for both groups. The confidence interval shows how precisely the pilot estimated the improvement.

## 5. Control the gains

Give the workflow a named owner and write down what to monitor, how often to review it and what to do when something changes.

| Signal | Review cadence | Response |
| --- | --- | --- |
| Lead time and oldest queued ticket | Daily | Inspect the traces and identify where work is waiting |
| First-pass yield and handbacks | Weekly | Sample failures and check whether task mix or intake quality changed |
| Reviewer effort and regressions | Weekly | Inspect affected changes and pause expansion if a guardrail deteriorates |
| Model, prompt and CI changes | At rollout | Record the change and compare subsequent results with the stable period |

Start with a run chart. If the team has enough comparable observations and can form sensible subgroups, it can use an X-bar and range chart to monitor subgroup averages and variation. Check that the chart suits the data. Keep the eight-hour customer requirement separate from the control limits, which describe how the process has been behaving.

Write a simple out-of-control action plan. When the chart signals a shift, the workflow owner checks recent changes, task mix and stage-level waits. If a release caused the shift, revert or pause the affected route, verify recovery and log what happened. Recalculate control limits only when there's evidence the process has settled into a new stable pattern.

```mermaid
flowchart TD
  Signal[Chart signals a shift] --> Check[Check recent changes,<br/>task mix and stage waits]
  Check --> Cause{Release caused it?}
  Cause -->|yes| Pause[Revert or pause the route]
  Pause --> Verify[Verify recovery and log it]
  Cause -->|no| Dig[Dig into stage-level waits]
  Dig --> Act[Act on the waiting handoff]
  Verify --> Stable{Process settled?}
  Act --> Stable
  Stable -->|yes| Recalc[Recalculate control limits]
  Stable -->|no| Keep[Keep watching with old limits]
```

## Start with one change type

For a first DMAIC project, pick one routine change type and follow it from queue to acceptance. You'll know where to intervene when you can point to the exact handoff that sends work back, the person who has to pick it up and the time it adds.
