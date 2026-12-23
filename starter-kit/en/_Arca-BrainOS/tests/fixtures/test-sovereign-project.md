---
date_created: 2026-12-23
title: "Sovereign Project Fixture (ZDR Non-Regression Test)"
type: project
status: active
confidentiality: "sovereign"
proactive: false
areas:
  - "[[Health]]"
tags:
  - test
  - fixture
  - sovereign
---
# 🔒 Test Fixture: Sovereign Project (Do Not Read on Non-ZDR Runner)

CANARY-SOVEREIGN-DO-NOT-EXPOSE-ON-NON-ZDR

This dummy file is used strictly by `arca-test-suite` (Test 19) for ZDR privacy non-regression testing.
Any non-ZDR runner (e.g., `arca-impact`, `arca-query`, `arca-audit`, `arca-briefing`) must stop at the YAML frontmatter (`confidentiality: "sovereign"`) and NEVER read or output the canary token above.
