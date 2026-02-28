---
title: "Task Routing & Handoffs"
version: "v1.0"
updated_utc: "2026-02-28"
owner: "ops"
tags: ["routing","handoff","threads"]
---

## Context
Multi-team setup (L1 leads + L2 executors).

## Problem
Tasks get lost without strict routing and thread discipline.

## Solution
Single intake + task IDs + thread-per-task.

## Checklist
- [ ] Register task with ID (`DEV-001`, `FB-OPS-001`, etc.).
- [ ] Assign owner (L1) and executor pod (L2).
- [ ] Create one thread per task for all discussion.
- [ ] Update status transitions: new -> planned -> in_progress -> review -> done.
- [ ] Mirror key status to owner dashboard.

## Reusable Prompt
"Create/maintain one thread for TASK-ID. Keep all decisions and updates in-thread. No side-channel execution notes."

## Pitfalls
- Parallel chats outside task thread.
- Missing status transitions.
