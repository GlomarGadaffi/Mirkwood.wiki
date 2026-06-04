# SENTINEL-NODE

SENTINEL-NODE is the defensive counterpart to Mirkwood. Where Mirkwood demonstrates that cross-channel pseudonymity fails under joint observation, SENTINEL-NODE demonstrates what community counter-surveillance systems look like when they emerge in response to that observation pressure.

It is a synthetic policy demonstration. Not a deployable field system.

---

## The Relationship to Mirkwood

Mirkwood showed that approximately $900 of commodity hardware is sufficient to reconstruct the physical locations, movement patterns, and identities of targets operating under multi-channel pseudonymity. That demonstration exists to make a specific vulnerability legible to the civil liberties and accountability community.

SENTINEL-NODE addresses the second question: given that this capability exists and is increasingly accessible, what defensive systems does it generate? And critically — what are the failure modes of those systems, and what collateral harms do they produce?

SENTINEL-NODE's policy argument is not that counter-surveillance systems are good. It is that they are **predictable**. Intensive, broad-spectrum civilian surveillance produces rational, predictable, and increasingly sophisticated defensive responses. The $95 bill of materials in the SENTINEL-NODE documentation is a cost signal, not a capability claim: the marginal cost of building this class of system has fallen below the threshold at which it can be suppressed by equipment scarcity.

---

## Architecture Overview

SENTINEL-NODE has three operational layers:

```
┌──────────────────────────────────────────┐
│         PASSIVE MONITORING LAYER         │
│  EDACS/P25 trunked radio control channel │
│  ADS-B aviation transponder frames       │
│  Meshtastic LoRa mesh (CLIENT_MUTE)      │
└──────────────────────┬───────────────────┘
                       │
                       ▼
┌──────────────────────────────────────────┐
│         SALIENCE CORRELATION ENGINE      │
│  S(t) = W_a × T_d(t) + A_p(t) + M_d(t) │
│  State machine: LISTENING ↔ DEFENDING    │
└──────────────────────┬───────────────────┘
                       │
            S(t) > threshold?
                       │
          ┌────────────┴────────────┐
          │ Yes                     │ No
          ▼                         ▼
┌──────────────────┐         ┌──────────────────┐
│  DEFENDING MODE  │         │  LISTENING MODE  │
│  ShroudSpeak     │         │  Zero RF output  │
│  GhostTrace sim  │         │  Continuous log  │
│  pocket-dial     │         └──────────────────┘
└──────────────────┘
```

---

## Salience Score

The composite salience score integrates activity from three channels:

**S(t) = W_a × T_d(t) + A_p(t) + M_d(t)**

| Term | Description |
|------|-------------|
| `W_a` | Agency weight — pre-loaded risk multiplier per talkgroup subfleet prefix |
| `T_d(t)` | Trunking density — z-score of current EDACS grant rate against rolling baseline |
| `A_p(t)` | Aviation proximity — inverse-distance-weighted sum over surveillance-prefix aircraft |
| `M_d(t)` | Mesh density — inverse-distance-weighted sum over tactical civilian mesh nodes |

When `S(t) > threshold`, the state machine transitions to Defending Mode.

---

## Failure Modes (Policy Output)

The demonstration documents six named failure modes with measurable false positive rates:

| Failure Mode | Description | Policy Implication |
|---|---|---|
| `FALSE_POSITIVE_DENSE_CIVILIAN` | Concert or protest triggers Defending Mode | GhostTrace fires; bystander OUIs are cloned |
| `FALSE_POSITIVE_AVIATION_COMMERCIAL` | Departing airliner spikes A_p(t) | Delta 737 triggers counter-surveillance |
| `FALSE_NEGATIVE_SUPPRESSED_MESH` | Mesh jamming drops M_d to zero during real operation | System fails to detect a real threat |
| `WIDS_SEQUENCE_DETECTION` | WIDS tracks FSM sequence continuity | GhostTrace detectable by adaptive surveillance |
| `SURVEILLANCE_ML_ADAPTATION` | Classifier identifies Poisson timing signature | Counter-system itself becomes a detectable pattern |
| `COLLATERAL_PRIVACY_HARM` | OUI spoofing clones real bystander identities | Uninvolved people's device fingerprints appear in wrong locations in surveillance databases |

`COLLATERAL_PRIVACY_HARM` is the most important. The counter-surveillance system, when functioning correctly, creates false evidence records for bystanders that those bystanders cannot see, challenge, or correct.

---

## GhostTrace: The Deception Engine

GhostTrace models the ESP32-C6 decoy generation engine. It demonstrates how a $4 wireless chip can degrade the cross-correlation confidence of a multi-sensor surveillance platform like ELSAG SignalTrace.

The mathematical core:

```
C(d,v) = cov(D_d, D_v) / sqrt(var(D_d) × var(D_v))
```

Where D_d and D_v are detection vectors for a device d and vehicle v across sensor checkpoints. GhostTrace generates synthetic virtual MACs whose co-occurrence histories mirror real devices, inflating the denominator and driving C below the confidence threshold.

In simulation, `GhostTraceSimulator.compute_correlation_disruption()` returns:
- Baseline confidence before injection
- Post-injection confidence
- Anonymity set size (how many synthetic devices were inserted)
- Disruption ratio

**This module does not transmit.** All outputs are synthetic frame dictionaries written to memory. The physical transmission path is withheld.

---

## ShroudSpeak: Alert Architecture

ShroudSpeak demonstrates the cryptographic boundary for SENTINEL-NODE's alert system:

- Alerts are signed with Ed25519
- Each alert carries a 300-second TTL
- Onion addresses rotate on a configurable schedule
- Key rotation payloads are formatted for LoRa broadcast (not transmitted in the demo)

The `to_markdown()` policy report renderer shows the full alert log alongside false positive annotations and collateral harm counts.

---

## Policy Report Output

The `PolicyReportGenerator` produces a structured brief covering:

- Time in LISTENING vs DEFENDING modes
- Transition count and false positive rate
- Second-order effects of the surveillance being responded to
- Third-order effects of the counter-system itself
- GhostTrace failure mode analysis
- Bystander OUI clone count estimate

This is the document SENTINEL-NODE is built to produce. The code is the argument.

---

## Repository

[github.com/GlomarGadaffi/sentinel-node](https://github.com/GlomarGadaffi/sentinel-node) *(forthcoming)*

See also: [DISCLAIMER.md](https://github.com/GlomarGadaffi/sentinel-node/blob/main/DISCLAIMER.md)
