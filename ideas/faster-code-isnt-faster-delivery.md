# Faster code isn’t faster delivery

*What Lean Six Sigma can teach us about building software with AI agents.*

The faster a coding agent works, the easier it is to miss where delivery slows down. An agent can produce a patch in minutes and leave it waiting a day for review. A testing agent can spend several attempts repairing a change that started with an ambiguous requirement. Both workflows look busy. Neither tells us how reliably a change makes it from an idea to something people can use.

Lean Six Sigma gives us two questions to ask. Where does work pile up or get repeated? And how consistently can the workflow produce an acceptable result? Those questions matter more as agents take on multiple steps of software delivery.

## Find where work piles up

In Lean terms, unmerged pull requests are inventory. Unrequested features are overproduction. Sending an entire conversation to another agent when it only needs a diff and a decision adds unnecessary work to the handoff. A slow build or a congested review queue can hold up every change behind it.

That changes where it makes sense to invest. If review is the bottleneck, a faster coding agent will feed the queue. Smaller changes, fewer open pull requests and faster feedback can help more because they address the point where work is actually waiting.

## Measure what gets through on the first try

Imagine five required stages, covering planning, architecture, implementation, review and testing. If 85% of the work reaching each stage for the first time passes it without rework, about 44% makes it through all five on the first try.

That end-to-end measure is called *rolled throughput yield*. It makes visible the retries and interventions that a final green build can hide. Measuring first-pass success at each stage also helps locate the recurring problem. If similar tasks start failing after a model update, for example, compare the results before and after the change. If the same failures recur across versions, look for a weakness in the workflow itself.

## Build quality into the handoffs

*Poka-yoke*, or mistake-proofing, uses constraints to prevent predictable errors. If one agent hands structured data to another, validate that data against a schema before passing it along. If an agent modifies code, run the type checker and the relevant tests before the change advances.

*Jidoka* is the practice of stopping when something goes wrong. A failing regression test should block the affected change from moving downstream. If the agent keeps making the same mistake, cap its retries and give a person the failing check, the diff and the error output. That makes it possible to fix the underlying problem before the next stage builds on it.

## Improve the workflow with evidence

Before adding another agent or handoff, ask what could go wrong, who would be affected and how soon you’d notice. That’s the idea behind *Failure Mode and Effects Analysis*. A malformed response may be easy to catch at a handoff. A change that compiles but quietly breaks an existing user flow needs a test that exercises that behaviour.

Lean Six Sigma offers two approaches, depending on whether you’re improving an existing workflow or designing a new one. For an existing workflow, use DMAIC to define the problem, measure what’s happening, analyse the cause, make a change and check that the improvement holds. For a new workflow, use DMADV to define what good looks like, decide how to measure it, analyse the options, design the workflow and verify it in a pilot.

A practical place to start is with one recurring task. Agree on the expected behaviour, track how often the work passes without intervention and see where it gets stuck. If a change to the workflow helps more of those tasks reach release with less rework, you have a reason to scale it.
