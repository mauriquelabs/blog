---
title: "How to run a lean subagent team"
status: draft
date: 2026-12-21
tags: [software, ai, agents, delivery]
---

# How to run a lean subagent team

Coding agents can turn a ticket into a patch in minutes. The trouble starts when one long session keeps collecting files, errors, and half-finished decisions, or when a team tries to fix that by launching dozens of agents at once.

Agents follow whatever sits in the context window, and they only stay coherent while that memory stays useful. Extra agents without roles, workspaces, and checks raise the token bill and the merge conflicts together.

A more reliable setup is smaller. A person owns the plan. A few specialised agents do bounded work. The environment enforces what a prompt can only request.

## Keep working memory small

An agent's context window is finite working memory. File reads, terminal output, and conversation history all land there. As the window fills, each new step costs more, and the model starts to treat stale task details as current.

A specialised subagent starts with a clean window. It receives the assignment, the rules that apply, and the files that matter. When it finishes, it returns a short summary and stops. The parent session can drop the search paths and failed compiles.

Anthropic has written about this in public. In [Effective context engineering for AI agents](https://www.anthropic.com/research/effective-context-engineering-for-ai-agents), they describe context rot: as the token count rises, models get worse at recalling what they were given. They also describe subagents as a way around that limit, each with a clean window, returning a condensed summary of the exploration.

Focused context is the operational point. Loading a whole repository into one long chat is convenient. Careful work needs the files that belong to the task, and room left to reason about them.

## Put constraints in the harness

Rules in `AGENTS.md` or `CLAUDE.md` are useful. They are still natural language. Under a long reasoning chain, a model can ignore a written restriction and edit a file it was asked to leave alone.

Two kinds of hard constraint help more than another paragraph of instruction.

The first is the compiler and the type system. Strict typing and a build that fails on the wrong shape catch a class of agent mistakes before a reviewer has to.

The second is a hook that runs before a tool call. A `PreToolUse`-style hook can inspect the path an edit is about to touch and refuse the call. A testing agent that tries to rewrite application code outside `tests/` never gets the write. The hook stops the action and returns a reason the agent can read.

Hooks cover the tool calls they intercept. An agent that can run a shell can still try other paths unless those commands are constrained too. The practical gain is that the obvious forbidden action fails immediately, with a reason, so it shows up as a blocked step.

## Plan before anyone writes a file

Most wasted agent runs start with a vague prompt and an immediate edit. The model then has to invent the architecture, the edge cases, and the definition of done. The code can compile and still solve the wrong problem.

A two-phase loop avoids that.

In the first phase, the agent stays in research. It searches the codebase, maps the current behaviour, and writes a plan a person can edit: what will change, what stays out of scope, and how the result will be checked. A short diagram of the data flow helps when the change crosses modules.

In the second phase, a person cuts the plan. Extra abstractions go. Side quests go. Only then does an execution agent touch the tree.

The engineer owns the plan. The agent executes the details. That split keeps design decisions with the person who will live with the architecture.

## Review in a separate session

If the same session writes the patch and then reviews it, the review inherits the same assumptions that produced the bug. The model is checking its own story.

A reviewer subagent should be structurally different:

- Read-only tools: search and read files, with edit and write withheld.
- A fresh context: the diff and the acceptance criteria, without the implementer's scratchpad.
- A narrower job: look for missed cases, security issues, and architecture drift.

Automated review tools and pre-commit hooks can sit in the same pipeline. They catch a different slice of problems. The isolated reviewer gives the first quality check a session that did not write the change.

A cheaper, faster model can handle routine reviews. Harder architectural questions still deserve a stronger model, or a person.

## Four roles, separate workspaces

Fifty parallel agents look busy. On a shared repository they also burn tokens and collide on files. Most coding work has fewer independent pieces than a research search. Anthropic noted that in their write-up of a [multi-agent research system](https://www.anthropic.com/research/multi-agent-research-system): coding tasks tend to have fewer truly parallel parts, and agents still struggle to coordinate in real time. The same write-up records early agents spawning 50 subagents for simple queries.

A small team is enough:

- **Orchestrator.** Breaks the work down, assigns it, and checks the result.
- **Implementer.** Changes a tight slice of code.
- **Tester.** Writes and runs tests, and stays inside the test tree.
- **Reviewer.** Reads the diff against the acceptance criteria.

Git worktrees let those roles run in parallel in separate working directories. The orchestrator keeps the primary checkout. The implementer works on a feature branch in one worktree. The tester works on another. The reviewer reads the diff from a separate checkout.

That is parallelism with boundaries: each active agent has a directory, a branch, and a job.

## Start with one bounded task

The useful loop is short: intent, context, constraints, validation, then repeat. State the intent. Pass only the context that task needs. Enforce the constraints in tools, types, and hooks. Validate the output with a separate review. Then start the next task the same way.

If a current chat session is overloaded, the next step is a smaller assignment, a cleaner window, and a check that the agent cannot skip. Add another agent when the work actually splits.

This sits next to [Faster code isn't faster delivery](faster-code-isnt-faster-delivery.md): once the agents can produce a patch, the remaining question is whether the handoff, the review, and the checks let that patch become accepted work.
