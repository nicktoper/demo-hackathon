---
title: Populate the base repo context stub
status: active
owner: nicktoper
created: 2026-07-20 16:57
agent: claude
contexts: []
workflow:
  name: code/with-review
  steps:
  - name: implement
    contexts:
    - coga/steps/code/implement
    assignee: agent
  - name: peer-review
    assignee: other-agent
  - name: open-pr
    assignee: agent
    requires: pr
  - name: review
    assignee: owner
secrets: null
script: null
step: 1 (implement)
---

## Description

**Source:** Dream 2026-W30 knowledge-scan gap finding G2 (minor / low value in a
demo repo — safe to close).

`coga/context.md` is still the stock stub ("Describe what this repo is, who
works on it…") yet it is composed into every launched prompt. The repo's actual
identity — a coga demo whose live deliverable is the `surprise-lunch` DoorDash
CLI, agent `codex`, owner `nicktoper` — lives only scattered across tickets,
with no durable base-context carrier.

**Decision to make:** populate `coga/context.md` with the repo's real identity
and defaults, or leave the stub as-is for the demo.

## Context

<!-- coga:blackboard -->

The blackboard is a notepad to be written to often as the human and agent works through a task.
