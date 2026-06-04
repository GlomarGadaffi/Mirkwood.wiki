# Disclaimer and Scope

Read this before using any part of this project. It is not boilerplate.

This page reproduces the content of `DISCLAIMER.md` from the repository.

---

## What Mirkwood Is

A research instrument demonstrating that per-channel pseudonymity across independent surveillance channels fails under joint observation. The demonstration runs entirely on synthetic data produced by a physically contained lab. The published artifacts are a conceptual architecture, a synthetic-scenario demonstration, and documentation. The reproduction path is not published and will not be.

## What Mirkwood Is Not

Mirkwood is not operational tooling. It is not a field kit. It is not a surveillance platform. It is not a guide to building one. It is not an offensive capability against any person, agency, or organization. It is not evidence admissible in any proceeding, because it has never touched real data. It is not a recipe, a how-to, a tutorial, or a starting point for construction.

## The Honest Claim

Mirkwood demonstrates **reconstruction parity**, not **operational parity**.

Reconstruction parity means the ability to turn ambient emissions that were already observable into a coherent after-the-fact picture. That is strictly weaker than operational parity, and strictly stronger than the status quo in which the joint pattern across channels was treated as deniable by default.

## Bidirectionality

The methodology is symmetric. The math that allows after-the-fact reconstruction in one direction allows it in the other. This project publishes on one side of that symmetry because the side with the resource advantage does not need the framing made legible to them, and the side without it does.

## Prohibited Uses

**Real-time identification of individuals from fused emissions.** The methodology is a tool for establishing patterns, not for identifying specific people in the moment. Any attempt to use it that way will produce false positives at a rate that guarantees harm to people who are not the intended subject.

**Offensive action on the basis of a correlation lock.** A correlation lock is a hypothesis, not an identification. Acting on one without independent verification is the failure mode the tool's apparent precision most actively disguises.

**Construction of a field-deployable version against real targets.** The synthetic envelope is load-bearing. Removing it changes the legal, ethical, and operational character of the work entirely.

**Use as a predicate for doxxing, harassment, stalking, confrontation, interference with lawful operations, or coordination of illegal acts.**

## The False-Positive Problem, Stated Plainly

Cross-modal correlation against unhardened emissions produces loose matches at a rate that is not intuitive. A BLE hash that stays within 80 metres of a radio logical ID across several transitions is a hypothesis worth investigating under lawful process. It is not proof of identity. It is not proof of affiliation. It is not proof of presence.

This is the operational risk that matters most and the one most actively disguised by the apparent precision of the output.

## Legal Exposure

Passive reception of unencrypted radio and BLE traffic is generally lawful in most jurisdictions. Acting on the fused product in ways that block, dox, harass, stalk, confront, or interfere is not. Nothing in this document constitutes legal advice.

## The Synthetic Envelope

The synthetic-data boundary is not a temporary convenience. It is the permanent operating envelope of the project, enforced by the physics of a contained lab.

Anyone wanting to use the ideas in an operational context would still have to build the full pipeline themselves — capture hardware, firmware, ingestion adapters, schema, thresholds, calibration, and deployment stack. None of that is in this repository. None of that will be in this repository.
