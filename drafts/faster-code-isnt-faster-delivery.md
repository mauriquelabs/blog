---
title: "Faster code isn't faster delivery"
status: draft
date: 2026-11-30
tags: [software, delivery, ai]
---

# Faster code isn't faster delivery

The faster a coding agent works, the easier it is to miss where delivery slows down. An agent can produce a patch in minutes and leave it waiting a day for review. A testing agent can spend several attempts repairing a change that started with an ambiguous requirement. Both workflows look busy. Neither tells us how reliably a change moves from an idea to something people can use.

Lean Six Sigma gives us two questions for that gap. Where does work pile up or get repeated? And how consistently can the workflow produce an acceptable result? Those questions matter more as agents take on multiple steps of software delivery, not only the writing of the code.

## Find where work piles up

In Lean terms, unmerged pull requests are inventory. They look finished enough to count as progress, and they are not in anyone's hands yet. Unrequested features are overproduction: the agent solved a problem nobody asked it to solve, and now someone has to decide whether to keep the extra surface. Sending an entire conversation to the next agent, when it only needs a diff and a decision, adds handling the handoff did not need. A slow build or a crowded review queue holds up every change behind it.

That changes where it makes sense to invest. If review is the constraint, a faster coding agent feeds the queue. The team generates more patches and ships at the same rate, with a longer list of open pull requests. Smaller changes, fewer open pull requests, and faster feedback usually help more, because they act on the point where work is actually waiting.

A plain way to see this is to follow one change for a day and note where it sits. Minutes inside the agent and hours waiting on a person means the next improvement is not a quicker model.

## Measure what gets through on the first try

Speed at one step can hide retries at the next. Picture five stages a change has to clear: planning, architecture, implementation, review, and testing. Suppose 85% of the work that reaches each stage for the first time passes it without rework. That sounds healthy at every checkpoint. Across all five, about 44% makes it through on the first try. The rest comes back.

That end-to-end figure is called *rolled throughput yield*. Multiply the first-pass rate at each stage and the retries become visible in a way a final green build can hide. A change can fail review, get rewritten, fail a test, get rewritten again, and still merge. The board shows one completed item. The workflow did the work more than once.

Measuring first-pass success at each stage also shows where the recurring problem lives. If similar tasks start failing after a model update, compare results before and after the change. If the same failures show up across model versions, look for a weakness in the workflow itself: a vague acceptance check, a missing fixture, a handoff that drops the context the next step needed.

You do not need a dashboard to start. For one kind of task, keep a short record of whether each stage passed the first time, and what sent the work back.

## Build quality into the handoffs

*Poka-yoke*, or mistake-proofing, uses a constraint so a predictable error cannot travel. If one agent hands structured data to another, validate that data against a schema before the next step starts. If an agent changes code, run the type checker and the tests that cover that area before the change is allowed to move on. The check is ordinary. That is the point. It catches a class of mistake you already know how to name, before a later stage builds on it.

*Jidoka* is the practice of stopping when something goes wrong, instead of passing a defective change downstream and hoping someone notices later. A failing regression test should block the affected change. If the agent keeps making the same mistake, cap its retries. Then give a person three things: the failing check, the diff, and the error output. They can fix the underlying problem before the next stage treats the bad patch as a starting point.

Without a stop, retries look like diligence. The agent is working. The cost shows up when a reviewer is reading the third version of a change that was never specified clearly enough to pass the first time.

## Improve the workflow with evidence

Before adding another agent or another handoff, ask what could go wrong, who would be affected, and how soon you would notice. That is the idea behind *Failure Mode and Effects Analysis*, kept small enough for a team that is already shipping. A malformed response is often easy to catch at a handoff, because the schema rejects it. A change that compiles and quietly breaks an existing user flow needs a test that exercises that behaviour. If nobody would notice until a person hits the broken path, the failure mode is still open.

Lean Six Sigma offers two approaches, depending on whether you are improving a workflow you already run or designing a new one.

For an existing workflow, use DMAIC: define the problem, measure what is happening, analyse the cause, make a change, and check that the improvement holds. The last step is the one that is easy to skip. A faster afternoon is not an improvement if the same rework is back by the end of the week.

For a new workflow, use DMADV: define what good looks like, decide how you will measure it, analyse the options, design the flow, and verify it in a pilot before you trust it with real delivery.

## Start with one recurring task

Pick a task agents already touch more than once a week. Agree on the behaviour you expect. Name the stages the work passes through. For the next few runs, write down where it waited and whether each stage passed on the first attempt. Then change one thing at the slowest or leakiest point: a tighter handoff, a smaller diff, or a check that stops the line.

If that change helps more of those tasks reach release with less rework, you have a reason to use the same pattern on the next task. If it does not, you learned something cheaper than adding another agent.

Faster code is a local improvement. Delivery is how reliably an acceptable change reaches the people it is for.
