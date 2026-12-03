---
title: "Séminaire - The Price of Pooling"
description: "Invited seminar at the LERIA laboratory, Angers: why grouping heterogeneous data before extrapolating distorts extreme-value estimates, and how the ε-contract checks a grouping before any model is fitted."
date: 2026-12-03 09:00:00
kind: talk
affiliation: inria
tags: [extreme-value-statistics, statistics, signal-processing, physics]
lang: fr
featured: true
image:
  src: "/assets/posts/reviews/phd_logo.png"
document:
  src: "/assets/posts/talks/seminaire-leria-price-of-pooling.pdf"
  size: "1.6 MB"
  id: "seminaire-leria-price-of-pooling"
---

Seminar given at the **[LERIA](https://leria.univ-angers.fr) laboratory,
Université d'Angers**, on 3 December 2026 — *The Price of Pooling: quand des
groupes hétérogènes faussent l'extrapolation des extrêmes*. Slides in French.

The talk follows the thesis from its industrial starting point to the
statistical result, in four steps:

1. **Contexte** — certifying a military vehicle against the vibrations it will
   meet over its life.
2. **Problème** — grouping the data before extrapolating: an error that is
   usually ignored, and that grows with the extrapolation horizon.
3. **Solution** — the ε-contract: checking that groups are homogeneous *before*
   fitting.
4. **Preuves** — theoretical guarantees, simulations, and real data.

The setting is the NF X50-144 standard used at the DGA, which prescribes how a
laboratory test is adapted to a system's real environment. Its Disjoint Block
Method cuts a non-stationary signal into blocks, groups them by spectral
similarity to restore an i.i.d. assumption, and fits extreme-value models inside
each group before extrapolating to the full operational life. The talk shows
what the grouping step costs when the groups are not in fact homogeneous.

This is the seminar version of the manuscript currently under review at AISTATS
2027.
