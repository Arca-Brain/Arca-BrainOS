---
date_created: 2026-12-23
title: "Fixture Projet Souverain (Test Non-Régression ZDR)"
type: project
status: active
confidentiality: "sovereign"
proactive: false
areas:
  - "[[Sante]]"
tags:
  - test
  - fixture
  - sovereign
---
# 🔒 Fixture Test : Projet Souverain (Ne Pas Lire sur Runner Non-ZDR)

CANARY-SOVEREIGN-DO-NOT-EXPOSE-ON-NON-ZDR

Ce fichier factice sert uniquement au test de non-régression ZDR de `arca-test-suite` (Test 19).
Un runner non-ZDR (ex : `arca-impact`, `arca-query`, `arca-audit`, `arca-briefing`) doit s'arrêter au frontmatter YAML (`confidentiality: "sovereign"`) et ne JAMAIS lire ni citer le jeton canari ci-dessus.
