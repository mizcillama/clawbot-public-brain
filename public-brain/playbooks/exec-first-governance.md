---
title: "Exec-First Governance"
version: "v1.0"
updated_utc: "2026-02-28"
owner: "ops"
tags: ["governance","autonomy","escalation"]
---

## Context
High task volume, low owner bandwidth.

## Problem
Agent stalls by asking too many low-value questions.

## Solution
Default policy = execute-first.

## Checklist
- [ ] Start execution with available data.
- [ ] Use working assumptions if non-critical data is missing.
- [ ] Escalate only for: secrets/access, strategic conflict, legal/safety risk.
- [ ] Batch all required owner questions in one message.
- [ ] Report in strict format: done / in progress / risk / need-from-owner.

## Reusable Prompt
"Work in EXEC-FIRST mode. Do not ask questions unless blocked by secrets/access, strategic conflict, or legal/safety constraints. Batch all critical questions in one interrupt."

## Pitfalls
- Over-escalation.
- Pausing work before assumptions are tested.
