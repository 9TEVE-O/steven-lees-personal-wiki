---
slug: personal-ai-os
title: personal ai os
heading: Who may act, and what proves it.
section: projects
order: 4
summary: A personal operating layer for agents: bounded authority, approvals, checkpoints and receipts.
tags: [projects, agents, authority]
created: 2026-12-18
modified: 2026-12-18
status: public
sources: [personal wiki deep audit 2026-12-18]
---
The point is not a bigger agent. The point is knowing who may act, what was approved, what state survived, and what proof exists.

Personal AI OS is the long-running attempt to give agents bounded authority instead of vibes and chat history: approvals before consequential steps, checkpoints that can be resumed, receipts for what happened, and recovery when something stops halfway.

The status is kept exact. Pieces are implemented and tested locally. It is not deployed, and production use is held. A merge is not a deployment, and adopting a policy does not prove a host ever ran it. That checking has caught real faults: code was merged, then a later test found an expired approval could still cause a write, so that piece stays switched off.

It is [[evidence-before-authority|evidence before authority]] as a system rather than a rule. [[claim-ledger|claim ledger]] registers the claims, [[safe-intake|safe intake]] guards the door, and [[ecosystem-one|ecosystem one]] is the team working inside those bounds.
