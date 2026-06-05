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

SENTINEL-NODE has three operational layers feeding into a policy report generator:

```
+--------------------------------------------------+
|          PASSIVE MONITORING LAYER                |
|  EDACS/P25 trunked radio control channel         |
|  ADS-B aviation transponder frames               |
|  Meshtastic LoRa mesh (CLIENT_MUTE mode)         |
+----------------------+---------------------------+
                       |
                       |  List[ThreatIndicator] per tick
                       v
+--------------------------------------------------+
|          SALIENCE CORRELATION ENGINE             |
|                                                  |
|  S(t) = W_a * T_d(t) + A_p(t) + M_d(t)         |
|                                                  |
|  T_d(t): EDACS grant rate z-score vs EMA         |
|  A_p(t): aviation inverse-distance sum           |
|  M_d(t): mesh inverse-distance sum (meters)      |
|                                                  |
|  Failure flags: FALSE_POSITIVE_DENSE_CIVILIAN    |
|                 FALSE_POSITIVE_AVIATION_COMMERCIAL|
|                 FALSE_NEGATIVE_SUPPRESSED_MESH   |
+----------------------+---------------------------+
                       |
                       |  SalienceSnapshot + failure flags
                       v
+--------------------------------------------------+
|           STATE MACHINE                          |
|                                                  |
|  LISTENING <--> DEFENDING                        |
|                                                  |
|  To DEFENDING  : S(t) >= theta (instantaneous)  |
|  To LISTENING  : S(t) < 0.7*theta for 3 ticks   |
|                  AND 60s cooldown elapsed        |
|                                                  |
|  Retrospective FP annotation by analyst          |
+----------------------+---------------------------+
                       |
           S(t) >= theta?
                       |
          +------------+------------+
          | Yes                     | No
          v                         v
+-----------------+          +-----------------+
|  DEFENDING MODE |          |  LISTENING MODE |
|  ShroudSpeak    |          |  Zero output    |
|  GhostTrace sim |          |  Continuous log |
|  OnionRotator   |          +-----------------+
+-----------------+
          |
          v
+--------------------------------------------------+
|          POLICY REPORT GENERATOR                 |
|  Operational summary (snapshots, transitions)    |
|  False-positive event detail                     |
|  Bystander OUI clone estimate                    |
|  Second-order effects (4 catalogued)             |
|  Third-order effects (4 catalogued)              |
|  GhostTrace failure mode catalogue               |
+--------------------------------------------------+
```

### Module map

```
sentinel-node/
|-- simulate.py                   entrypoint; 4-phase demonstration
|-- adapters/
|   |-- base.py                   ThreatIndicator, SalienceSnapshot,
|   |                             ModeTransition, AlertRecord dataclasses
|   |-- edacs.py                  EDACSSyntheticAdapter
|   |                             scenarios: quiet_period, routine_patrol,
|   |                             tactical_surge
|   |-- adsb.py                   ADSBSyntheticAdapter
|   |                             scenarios: no_aircraft, commercial_overpass,
|   |                             surveillance_pattern
|   |-- meshtastic_passive.py     MeshtasticPassiveAdapter
|   |                             scenarios: quiet_mesh, active_spotters,
|   |                             dense_civilian
|   +-- normalizer.py             SentinelNormalizer router
|-- correlation/
|   |-- agency_db.py              AGENCY_WEIGHTS (16 entries)
|   |                             SURVEILLANCE_ICAO_PREFIXES (13 fictional prefixes)
|   |                             KNOWN_SITE_IDS (7 fictional MSP-area sites)
|   |-- salience.py               SalienceEngine, _RunningStats (EMA/variance)
|   +-- state_machine.py          SentinelStateMachine
|-- defend/
|   |-- ghost_trace.py            GhostTraceSimulator
|   |-- shroud_speak.py           ShroudSpeakAlert, OnionAddressRotator
|   +-- policy_report.py          PolicyReportGenerator
|-- DISCLAIMER.md
+-- requirements.txt
```

---

## Simulation Parameters

The South Minneapolis demonstration node is positioned at **44.9329 N, 93.2683 W**. The scenario wall-clock starts at **2026-06-04 20:00 CDT** (2026-06-05 01:00 UTC) with 5-minute ticks. The random seed is fixed at 42 for reproducibility.

| Parameter | Value |
|-----------|-------|
| Node latitude | 44.9329 N |
| Node longitude | 93.2683 W |
| Tick duration | 5 minutes |
| Salience threshold (theta) | 2.5 |
| EMA alpha | 0.1 |
| EMA warmup samples | 5 |
| Hysteresis ratio | 0.70 |
| Hysteresis consecutive ticks | 3 |
| Cooldown (wall-clock) | 60 s |
| GhostTrace virtual devices | 12 |
| GhostTrace tx rate mean | 0.083 Hz (~5 frames/min/device) |
| Alert TTL | 300 s |
| Onion pool size | 6 addresses |

---

## Salience Mathematics

All formulas below are presented in plain-text form for GitHub wiki rendering. The README uses LaTeX; this document uses code blocks.

### Composite score

```
S(t) = W_a * T_d(t) + A_p(t) + M_d(t)
```

| Term | Description |
|------|-------------|
| `W_a` | Agency weight — maximum weight across all EDACS indicators in the current tick |
| `T_d(t)` | Trunking density — z-score of current grant rate against EMA baseline |
| `A_p(t)` | Aviation proximity — inverse-distance-weighted sum over surveillance-prefix aircraft |
| `M_d(t)` | Mesh density — inverse-distance-weighted sum over tactical Meshtastic nodes, scaled in meters |

---

### Trunking density term

```
T_d(t) = ( lambda(t) - mu_ema ) / sigma_ema
```

`lambda(t)` is the talkgroup grant rate (event count) in the current observation window.

Negative z-scores are clamped to zero: below-baseline activity carries no threat signal. Returns 0 before EMA warm-up (n < 5 samples). The full composite term contributed to `S(t)` is `W_a * max(T_d(t), 0)`.

**EMA update per tick (Welford-style):**

```
mu_ema(t)     = alpha * lambda(t)   + (1 - alpha) * mu_ema(t-1)
sigma_sq(t)   = alpha * lambda(t)^2 + (1 - alpha) * sigma_sq(t-1) - mu_ema(t)^2
sigma_ema(t)  = sqrt( max(sigma_sq(t), 0) )
```

Alpha = 0.1. The `max(..., 0)` guard prevents square roots of negative values from floating-point drift. Implemented in `_RunningStats` in `correlation/salience.py`.

---

### Aviation proximity term

```
A_p(t) = sum over i in aircraft:  W_a_i / d_i
```

`d_i` is haversine distance in km from the sensor node to aircraft `i`. Distance is floored at 0.05 km.

**Weight assignment:**

| Condition | Weight |
|-----------|--------|
| ICAO prefix in `SURVEILLANCE_ICAO_PREFIXES` | 0.85 (or `raw_weight` if pre-loaded) |
| Known subfleet prefix in `AGENCY_WEIGHTS` | lookup result |
| Unrecognized civil aviation | 0.15 (baseline) |
| Verified commercial in commercial-overpass scenario | 0.0 (metadata-zeroed) |

---

### Mesh density term

```
M_d(t) = 1000 * sum over j in mesh_nodes:  w_j / d_j
```

`d_j` is haversine distance in **meters** from the sensor to Meshtastic node `j`. Distance is floored at 1 m.

`w_j` is the node weight, derived from hop count and profile:
- `w_j` in [0.5, 1.0], decreasing with hop count
- CLIENT\_MUTE nodes: `w_j = 0` (contribute nothing)
- Nodes tagged `"civilian"` with no `"tactical"` tag trigger `FALSE_POSITIVE_DENSE_CIVILIAN` when dominant

---

### Haversine distance formula

```
a = sin^2( (phi2 - phi1) / 2 ) + cos(phi1) * cos(phi2) * sin^2( (lam2 - lam1) / 2 )
d = 2 * R * arcsin( sqrt(a) )
```

`R = 6371 km`. Inputs in radians. Used for both `A_p` (result in km) and `M_d` (result multiplied by 1000 to yield meters). Implemented in `_haversine_km` in `correlation/salience.py`.

---

### Hysteresis and cooldown

| Transition | Condition |
|-----------|-----------|
| LISTENING -> DEFENDING | `S(t) >= theta` (instantaneous) |
| DEFENDING -> LISTENING | `S(t) < 0.70 * theta` for 3 consecutive ticks AND `delta_t_defending >= 60 s` |

Default theta = 2.5. Hysteresis lower boundary = 1.75. The cooldown uses real wall-clock time from `ModeTransition.timestamp`. In simulation (milliseconds), cooldown may not expire; the demo notes this explicitly in Phase 2 resolution output.

---

## EDACS Channel Model

### 21-bit word structure

EDACS (Enhanced Digital Access Communication System) encodes control channel messages as 21-bit words transmitted at 9600 baud. Per the EDACS SCAT specification, the bit layout (MSB = bit 20) is:

```
Bits [20:18]  LCID type (3 bits) -- frame type discriminator
  0x01  GROUP_GRANT        voice channel granted to a talkgroup
  0x02  INDIVIDUAL_GRANT   voice channel granted to a unit
  0x03  STATUS             status/telemetry frame
  0x04  QUEUE              channel queue notification
  0x05  EMERGENCY          emergency activation
  0x06  AFFILIATION        unit-to-talkgroup affiliation
  0x07  DEAFFILIATION      unit deaffiliation

Bits [17:11]  LCID (7 bits) -- logical channel number 0-127
Bits [10:0]   GROUP/UNIT (11 bits) -- talkgroup or unit address 0-2047
```

Note: Real EDACS systems typically encode talkgroups in a fleet/subfleet/group triplet rather than a flat 11-bit field. The adapter uses the flat representation for analytical clarity.

### Talkgroup subfleet ranges

| Range | Category |
|-------|----------|
| 100xx–151xx | Municipal (fire, EMS, public works, transit, patrol) |
| 200xx–209xx | Tactical (command, perimeter, entry, air-ground, SIGINT, interagency) |

**Tactical talkgroup list** (16 entries in `TACTICAL_TALKGROUPS`):

```
20001  Tac-1 Command          20002  Tac-1 Perimeter
20003  Tac-1 Assault          20100  Tac-2 Command
20101  Tac-2 Entry            20200  Tac-3 Regional
20300  Air-Ground Coord       20400  EOD Coordination
20500  Intel/Surveillance     20501  SIGINT Support
20600  Interagency Fusion     20700  Crisis Negotiation
20800  Rapid Deployment       20900  Medical-Tactical
20901  CRIT                   20910  Forward Element
```

### Scenario parameters

**`quiet_period`**: 0–2 events, all STATUS frames, municipal talkgroups, raw\_weight 0.05–0.10.

**`routine_patrol`**: 3–7 events, GROUP\_GRANT and STATUS frames, municipal talkgroups, raw\_weight 0.10–0.20.

**`tactical_surge`**: 18–32 events per 90-second window, 90% tactical talkgroups. Frame type distribution: GROUP\_GRANT (50%), AFFILIATION (35%), EMERGENCY (8%), QUEUE (7%). Grants cluster in the first 40 seconds (Beta(2, 4) offset distribution). raw\_weight 0.80–0.95 for tactical indicators.

### Agency weight table

Full `AGENCY_WEIGHTS` dictionary from `correlation/agency_db.py`. Weights reflect analytical tractability, not empirical operational data.

| Key | Weight |
|-----|--------|
| `municipal_public_works` | 0.03 |
| `municipal_fire` | 0.05 |
| `municipal_ems` | 0.05 |
| `municipal_transit` | 0.04 |
| `state_patrol_routine` | 0.15 |
| `municipal_police_routine` | 0.20 |
| `interop_patch` | 0.25 |
| `unknown_unidentified` | 0.30 |
| `state_investigation` | 0.40 |
| `unknown_encrypted` | 0.45 |
| `federal_routine` | 0.50 |
| `municipal_police_tactical` | 0.55 |
| `state_patrol_tactical` | 0.60 |
| `joint_task_force` | 0.80 |
| `federal_air_surveillance` | 0.85 |
| `federal_tactical` | 0.90 |
| _(unmatched default)_ | 0.10 |

**Lookup resolution order:** exact match → caller prefix of known key → known key as prefix of caller → substring containment → 0.10 default. On multiple matches, the maximum weight is returned (worst-case assumption).

---

## ADS-B Channel Model

`SURVEILLANCE_ICAO_PREFIXES` lists 13 fictional four-character ICAO hex prefixes representing federal aviation assets. These are invented and do not correspond to any real aircraft registry.

```
A7F0, A7F1, A7F2, A7F3   -- Fictional DOJ/FBI surveillance block
AC40, AC41, AC42          -- Fictional DHS/CBP block
B3D0, B3D1               -- Fictional DEA aviation block
C1E8, C1E9               -- Fictional interagency task force block
D2A5, D2A6               -- Fictional state-level surveillance block
```

### ADS-B scenarios

**`no_aircraft`**: No indicators generated.

**`commercial_overpass`**: 1–2 aircraft with altitude\_ft > 5,000 ft, orbit\_pattern = False. Triggers `FALSE_POSITIVE_AVIATION_COMMERCIAL` flag when aviation term dominates the score.

**`surveillance_pattern`**: 1–2 aircraft with fictional surveillance ICAO prefix, loitering orbit, lower altitude. Contributes materially to `A_p(t)`.

---

## Meshtastic Passive Adapter

The adapter models a SENTINEL-NODE operating in CLIENT\_MUTE mode: listening to the Meshtastic mesh without transmitting.

### Scenarios

**`quiet_mesh`**: 0–2 distant nodes, low weights, minimal `M_d` contribution.

**`active_spotters`**: 3–5 nodes within 300 m (1-hop range), weights 0.8–1.0, tags include `"tactical"`. Produces material `M_d` contribution.

**`dense_civilian`**: 8–20 nodes, all tagged `"civilian"` with no `"tactical"` tag, distributed up to 2 km. Triggers `FALSE_POSITIVE_DENSE_CIVILIAN` flag.

### CLIENT\_MUTE constraint

CLIENT\_MUTE mode means the adapter contributes `w_j = 0` for any node that responds to SENTINEL-NODE's own traffic. In operational use this prevents the node from being detectable as a Meshtastic participant. In the synthetic simulation, all node weights are pre-assigned by the scenario generator.

---

## State Machine Detail

`SentinelStateMachine` in `correlation/state_machine.py` wraps `SalienceEngine` and enforces all transition guards. The `step()` method is the primary interface:

```python
state, snapshot, transition = sm.step(indicators)
```

Returns a tuple of `(current_state_str, SalienceSnapshot, ModeTransition | None)`.

### DEFENDING -> LISTENING guards

All three conditions must be satisfied simultaneously:

1. `S(t) < theta * 0.70` — score below hysteresis band
2. This condition has held for 3 consecutive ticks
3. `(now - defending_since).total_seconds() >= 60`

The hysteresis counter resets to zero any time the score rises back above the hysteresis boundary during condition accumulation.

### Retrospective false-positive annotation

Analysts can call `sm.mark_retrospective_fp(transition_id, reason)` after the fact. This tags the `ModeTransition` with `retrospective_fp = True` and a reason string. `get_false_positive_rate()` returns `fp_count / defending_entry_count`.

```python
sm.mark_retrospective_fp(fp_transition_id, "CONCERT_SOUTHMPLS_2026-06-04")
```

---

## GhostTrace: Full Mathematical Treatment

GhostTrace models what an ESP32-C6 deception engine would compute. **This module does not transmit.** All outputs are synthetic frame dictionaries written to memory. The physical transmission path is withheld.

### Virtual device initialization

On `sniff_environment(real_devices)`, the OUI pool is populated from observed bystander devices. On `_initialise_device_pool()`, 12 `_VirtualDevice` objects are created:

```
For each virtual device:
  oui           = random.choice(sniffed_ouis)
  vendor_class  = "apple" | "samsung" | "pixel"  (derived from OUI)
  sequence_number = random.randint(0, 4095)
  tx_rate_hz    = clamp( Normal(0.083, 0.025), 0.05, 0.15 )
```

The `_VirtualDevice` dataclass maintains per-device FSM state. `next_sequence()` advances by `random.randint(1, 16)` and wraps at 4096.

### Frame generation

For each device over a `duration_seconds` window:

```
t = 0
while t < duration_seconds:
    inter_arrival = Exponential(1 / tx_rate_hz)
    t += inter_arrival
    emit frame at time t

frame_type   = "probe_req" with probability 0.70
               "beacon"    with probability 0.30
rssi_dbm     = round( -40 - 20*log10(d) + Normal(0, 5) )
               where d ~ Uniform(2, 30) meters
```

Information elements (IE) are cloned from the sniffed IE cache for the device's OUI, falling back to the vendor class template (`_IE_PROFILES`) if no cache entry exists.

### Correlation disruption model

The bipartite covariance disruption formula from the academic literature on crowd anonymity:

```
C(d, v) = cov(D_d, D_v) / sqrt( var(D_d) * var(D_v) )
```

`D_d` is the detection event vector for real device `d` across `K` checkpoints; `D_v` is the corresponding vector for virtual device `v`.

**Simplified confidence model used in simulation:**

```
C_base = 1 - 1 / (N + 1)

C_post = C_base * sqrt( N / (N + V) )

disruption_ratio = 1 - C_post / C_base
```

`N` = real device count, `V` = virtual device count (12).

**Interpretation:** `C_base` approaches 1 as crowd size grows (fixed devices are easy to track in sparse crowds). Adding `V` virtual devices forces the correlation algorithm to distinguish 1 real device in an anonymity set of `N + V`. The square-root exponent reflects that bipartite matching partial information still narrows the field faster than random chance.

**Demo values** (N=25 real attendees, V=12 virtual devices):

```
Anonymity set size        : 37  (25 + 12)
Baseline confidence       : 96.2%   (1 - 1/26)
Post-injection confidence : 76.3%   (0.962 * sqrt(25/37))
Disruption ratio          : 20.7%
```

---

## ShroudSpeak Protocol

`ShroudSpeakAlert` packages a `SalienceSnapshot` into a signed, TTL-bounded `AlertRecord`. `OnionAddressRotator` maintains a rotating pool of synthetic Tor v3 `.onion` addresses and produces an encrypted key-sync payload.

**This module does not route through Tor.** All network operations are synthetic. Addresses are generated from random bytes and are not registered with any directory authority.

### Alert packet structure

`ShroudSpeakAlert.pack(signing_key_hex)` produces:

```json
{
  "body": {
    "alert_source": "SENTINEL-NODE",
    "components": {
      "aviation_term": ...,
      "mesh_term": ...,
      "trunking_term": ...
    },
    "issued_at": "<ISO-8601 UTC>",
    "mode": "DEFENDING",
    "onion_address": "<56-char v3 .onion>",
    "salience_score": ...,
    "schema_version": "1.0",
    "snapshot_id": "<UUID>",
    "snapshot_timestamp": "<ISO-8601 UTC>",
    "threshold": 2.5,
    "trigger_reason": null,
    "ttl_seconds": 300
  },
  "ed25519_sig": "<128-hex-char signature>"
}
```

The body is serialized with `sort_keys=True` and no extra whitespace before signing. The signature covers the canonical form of the body dict only. The demo signing key is 32 zero bytes ("00" * 32) — not secret, not used in any real deployment.

### Ed25519 signing and verification

```python
# Signing (pack)
private_key = Ed25519PrivateKey.from_private_bytes(bytes.fromhex(signing_key_hex))
message_bytes = json.dumps(body_dict, sort_keys=True, separators=(",", ":")).encode("utf-8")
signature = private_key.sign(message_bytes)

# Verification (ShroudSpeakAlert.verify)
public_key = Ed25519PublicKey.from_public_bytes(bytes.fromhex(verifying_key_hex))
public_key.verify(signature_bytes, message_bytes)  # raises on failure
```

### Onion address rotation

`OnionAddressRotator` maintains a `deque` of 6 synthetic v3 addresses. `current_address()` returns the front without advancing. `rotate()` retires the front and appends a new address to the tail, maintaining pool size.

A v3 `.onion` address is 56 base32 characters (35 random bytes, correctly sized to match the real format: 32-byte Ed25519 pubkey + 2-byte checksum + 1-byte version).

`sync_key_rotation_payload()` returns the Fernet-encrypted JSON of the current pool:

```json
{
  "active_address": "<56-char>",
  "issued_at": "<ISO-8601>",
  "pool": ["<56-char>", "..."],
  "rotation_count": 0,
  "schema_version": "1.0"
}
```

This payload format demonstrates the structure that would be broadcast over a LoRa coordination channel in a hypothetical deployment. The module does not transmit it.

---

## Policy Report Generator

`PolicyReportGenerator` accepts:
- A duck-typed state machine record with `.snapshots` and `.transitions` attributes
- A `GhostTraceSimulator` instance
- An `alert_log` list of `AlertRecord` objects

`generate()` returns a dict. `to_markdown()` returns a formatted policy brief string.

The report is written to `policy_brief_YYYYMMDD.md` in the project directory.

### Report sections

1. **Report metadata** — platform tag, generation timestamp, disclaimer
2. **Operational summary** — time in each mode, transition count, FP rate, alert count
3. **False-positive transition detail** — per-transition breakdown with failure flags and analyst reason
4. **Collateral harm estimate** — bystander OUI clone count (dispatched\_alerts × virtual\_device\_count)
5. **Second-order effects** — 4 catalogued harms from the surveillance infrastructure
6. **Third-order effects** — 4 catalogued arms-race dynamics
7. **GhostTrace failure mode analysis** — full failure\_modes() catalogue with mitigations

### Demo run summary (2026-06-04, seed=42)

```
Observation windows (combined)  : 28
Mode transitions (combined)     : 2
DEFENDING entries (Phase 1 FP)  : 1
DEFENDING entries (Phase 2 real): 1
False-positive transitions      : 1
False-positive rate             : 50.0%
Alerts dispatched               : 1
Bystander OUI clone estimate    : 12
Second-order effects            : 4
Third-order effects             : 4
GhostTrace failure modes        : 5
```

The 50% false-positive rate reflects the two-phase structure: Phase 1 runs a concert scenario that triggers DEFENDING (one FP), Phase 2 runs a tactical scenario that triggers DEFENDING (one true positive). The combined rate is 1/2. In extended operation with more observation windows the FP rate would be dominated by the ambient concert/civilian event frequency.

---

## Failure Mode Catalogue

Six named failure modes are implemented and measurable. The first three are flagged directly on `ModeTransition` records by the salience engine; the remaining three are documented in the GhostTrace failure mode catalogue.

### Salience engine failure flags

**`FALSE_POSITIVE_DENSE_CIVILIAN`** — HIGH

A large public gathering floods the mesh layer with civilian nodes, pushing `M_d(t)` high enough to trigger DEFENDING when no real enforcement operation is present. The proxy heuristic: mesh term exceeds 60% of total score and other terms are below 40% of threshold individually. Full detection requires indicator-level metadata: all mesh nodes tagged `"civilian"` with no `"tactical"` tag.

Policy implication: GhostTrace activates against a music festival or a protest that is itself the lawful exercise of First Amendment rights. OUIs are cloned from concert attendees.

**`FALSE_POSITIVE_AVIATION_COMMERCIAL`** — MEDIUM

A departing commercial flight at low altitude passes near the node, momentarily spiking `A_p(t)`. The proxy heuristic: aviation term exceeds 60% of score with other terms low. Full detection: `altitude_ft > 5000` and `orbit_pattern == False`.

Policy implication: a Delta 737 climbing out of MSP triggers counter-surveillance. This is a structural limitation that cannot be resolved by threshold tuning alone.

**`FALSE_NEGATIVE_SUPPRESSED_MESH`** — HIGH

An adversary jams or selectively blocks Meshtastic propagation, driving `M_d(t)` to zero during an actual operation. The engine may under-score the threat. Detection: previous tick had `M_d > 0.05`, current tick has `M_d < 1e-9`, at least one other term remains elevated above 0.5 (absolute floor, not threshold-relative).

Policy implication: a sophisticated adversary who knows the salience formula can defeat one of its three input channels with targeted interference.

### GhostTrace failure modes

**`WIDS_SEQUENCE_DETECTION`** — HIGH

A WIDS that tracks per-MAC sequence number continuity across channels will observe GhostTrace's FSM state. Any sequence number reset — caused by device pool re-initialization, firmware crash, or watchdog reboot — creates a discontinuity that real devices do not exhibit. A reset from 3200 to a value below 100 on a recently active device is a strong anomaly. The FSM must maintain perfect continuity across all channels simultaneously.

**`RSSI_ANOMALY`** — HIGH

Multi-antenna arrays estimate device position from RSSI or TDOA. GhostTrace decoys are generated at a fixed transmit power; their RSSI reflects true distance from the GhostTrace hardware, not the implied distributed crowd. If a WIDS cross-correlates RSSI across spatially separated antennas, all 12 virtual devices will geolocate to a single physical point — a strong synthetic-traffic indicator.

**`IE_STALENESS`** — MEDIUM

GhostTrace caches the IE profiles sniffed from real devices during initialization. If those devices subsequently leave the area, the cached profiles no longer match any observable device. A WIDS tracking IE consistency will observe frames with vendor-specific IEs that no current device in the scan window supports. Staleness worsens as the observation window lengthens.

**`SURVEILLANCE_ML_ADAPTATION`** — HIGH

GhostTrace generates frames following a Poisson process. Real device inter-arrival times are not Poisson — they are governed by user behavior (bursty on unlock, quiescent with screen off), OS scan scheduler jitter, and backoff algorithms. An ML-based WIDS trained on real inter-arrival distributions can identify the Poisson signature as an anomaly class. As GhostTrace is deployed more widely, surveillance vendors gain more labeled training data and the classifier improves.

---

## COLLATERAL\_PRIVACY\_HARM

**Severity: CRITICAL. Second-order harm: yes.**

This is the most important failure mode in the catalogue. It is not a failure at GhostTrace's stated goal. It is a harm caused by the counter-surveillance system against a third party who did not choose to participate in the operation.

### The mechanism

GhostTrace populates its OUI pool by passively sniffing 802.11 probe requests from real devices in the vicinity before activation. These are real people's phones, laptops, and tablets. The OUI prefixes — and potentially the full information-element fingerprints — captured during this phase belong to uninvolved bystanders: passersby, residents of adjacent buildings, workers in nearby businesses.

When GhostTrace later generates decoy frames using those OUI prefixes, it asserts the presence of those device classes at a specific time and location. If a surveillance system — or a digital forensics system used in later legal proceedings — captures and retains these frames, the captured data creates a false evidence chain.

### Why this cannot be corrected

The bystander:
- Does not know GhostTrace was operating
- Cannot obtain the passive-capture data
- Has no forensic basis to distinguish synthetic frames attributed to their device OUI from real ones
- Has no mechanism to challenge the false presence record in a legal proceeding

This is structurally similar to a framing attack. An innocent person's device identity is used, without their knowledge, to generate plausible-looking presence data at a place and time they did not choose.

### The harm is caused by the counter-surveillance system, not the surveillance system

The surveillance system being countered harms the community through chilling effects, economic disruption, and deterrence of lawful activity. The counter-system harms specific bystanders through false presence records and potential false evidence creation. Both harms are real. Neither is visible in the primary policy debate about the surveillance. This demonstration makes both visible.

### Mitigation and its trade-off

Using only synthetic OUIs from a pre-generated pool (not from local devices) eliminates the collateral harm. But it also makes the decoy frames less realistic and significantly easier for a calibrated WIDS to detect. The trade-off is between protecting bystanders and maintaining counter-surveillance effectiveness. There is no configuration of GhostTrace that achieves both simultaneously.

---

## Second-Order Effects

Harms caused by the surveillance infrastructure that motivates SENTINEL-NODE deployment. These are the policy context, not harms caused by SENTINEL-NODE.

### Chilling effect on lawful assembly

Persistent aerial and ground-level surveillance of public gatherings deters participation regardless of legal protections. People who observe surveillance aircraft or ground WIDS equipment at a location frequently choose not to attend — not because their intended activity is unlawful, but because the cost of being identified as present is perceived as too high.

**Mechanism:** rational deterrence under identity-disclosure risk
**Affected population:** all potential participants in lawful public assembly
**Measurable indicator:** reduced turnout at surveilled events versus matched controls

This chilling effect is empirically documented and operates independently of whether any individual is ever charged.

### Economic disruption in surveilled corridors

Surveillance-adjacent enforcement actions and the perception of surveillance pressure reduce foot traffic, suppress business activity, and impose compliance costs on organizations in affected areas. Small businesses, informal vendors, and community organizations with thin margins are disproportionately affected relative to larger institutions that can absorb disruption or relocate.

**Mechanism:** reduced foot traffic, enforcement uncertainty, compliance costs
**Affected population:** small businesses, informal economy workers, community organizations
**Measurable indicator:** sales volume change, business closure rate, foot traffic data

### Deterrence of medical care seeking

Surveillance operations that collect location and identity data deter individuals with outstanding legal concerns — including people with immigration status issues, outstanding warrants for minor violations, or stigmatized health conditions — from seeking medical care in or near surveilled areas. The downstream consequence is delayed treatment, increased emergency department utilization for conditions that should have been treated earlier, and suppressed uptake of public health programs (testing, vaccination).

**Mechanism:** identity-disclosure risk exceeds perceived benefit of care
**Affected population:** uninsured, undocumented, individuals with minor outstanding warrants
**Measurable indicator:** healthcare utilization rates in affected areas, treatment delay metrics

### Press freedom impact

Journalists, documentary filmmakers, and photographers who cover public demonstrations face identification and tracking by surveillance systems that cannot distinguish press from participants. This creates both direct risk (journalists identified and later pressured or subpoenaed) and a chilling effect on coverage (journalists choosing not to cover certain events). Reduced press coverage of enforcement activity reduces public accountability for law-enforcement conduct.

**Mechanism:** non-discriminating identification of press alongside participants
**Affected population:** independent journalists, photojournalists, legal observers
**Measurable indicator:** press credentialing requests, coverage gaps, subpoena rates

---

## Third-Order Effects

Arms-race dynamics that emerge from the interaction between surveillance and counter-surveillance systems, propagating to parties not involved in either.

### Surveillance vendor ML adaptation

As GhostTrace is deployed more widely, surveillance-equipment vendors gain labeled training examples of GhostTrace traffic. They retrain their WIDS anomaly detectors to recognize the statistical signature of Poisson-distributed synthetic frames. Each counter-detection iteration forces the GhostTrace implementation to become more sophisticated, raising the technical barrier to effective deployment and accelerating the development of more invasive baseline WIDS capabilities subsequently deployed in contexts unrelated to protest monitoring.

**Initiating layer:** GhostTrace counter-surveillance
**Propagation path:** WIDS vendors → general WIDS market → non-protest surveillance contexts
**Harm to uninvolved parties:** improved general-purpose device-tracking WIDS

### Counter-GhostTrace WIDS raises costs for legitimate network security

WIDS updates developed to counter GhostTrace require denser antenna deployments, more compute, and more aggressive per-frame analysis. These costs are passed to all WIDS customers, including hospitals, schools, and municipal networks that deploy WIDS for legitimate network security purposes and have no involvement in surveillance or counter-surveillance. The operational cost of legitimate network security rises as a side-effect of an arms race in an unrelated domain.

**Initiating layer:** surveillance vendor WIDS adaptation
**Propagation path:** surveillance WIDS → general WIDS product line → all WIDS customers
**Harm to uninvolved parties:** increased cost and complexity of legitimate network security

### Bystander OUI cloning creates false evidence chains in legal proceedings

GhostTrace clones OUI prefixes from real bystander devices. If a law-enforcement passive-capture system retains synthetic frames alongside real frames, it creates a recorded association between a bystander's device OUI and a specific event. In a subsequent legal proceeding, this captured data could be offered as evidence of presence. The bystander has no practical way to demonstrate that the frames attributed to their device OUI were synthetic. This is a structural false-evidence risk created by the counter-surveillance system, not by the surveillance system it opposes.

**Initiating layer:** GhostTrace OUI sniffing
**Propagation path:** synthetic frames → law-enforcement capture → retained records → legal proceedings
**Harm to uninvolved parties:** false presence records for uninvolved bystanders in retained surveillance databases

### LoRa key-rotation broadcast creates new signals-intelligence interception surface

SENTINEL-NODE's LoRa coordination channel broadcasts key-rotation payloads (Fernet-encrypted) to synchronize field agents. The existence of this broadcast is detectable by a SIGINT adversary monitoring the ISM band. The timing of key-rotation broadcasts correlates with mode transitions (DEFENDING periods), providing a side-channel to detect when SENTINEL-NODE has identified a surveillance indicator. If the Fernet key is compromised, an adversary can read the full onion address pool and predict future rotation targets, enabling deanonymization of the alert channel.

**Initiating layer:** SENTINEL-NODE LoRa coordination
**Propagation path:** LoRa broadcast → side-channel timing → mode inference → counter-deployment
**Harm to uninvolved parties:** new signals-intelligence interception surface in 915 MHz ISM band

---

## Running the Demonstration

**Requirements:** Python 3.10+

```bash
pip install -r requirements.txt
python simulate.py
```

### What runs

The simulation executes four phases against a synthetic sensor node at 44.9329 N, 93.2683 W (South Minneapolis), with a fixed random seed of 42 for reproducibility.

**Phase 0 — Sensor calibration (5 quiet ticks)**
Warms up the EMA baseline. No anomalies. Prints calibration completion and baseline salience.

**Phase 1 — False positive: outdoor concert**
Feeds dense\_civilian + commercial\_overpass + routine\_patrol. May trigger DEFENDING. If triggered, the transition is retrospectively marked as `CONCERT_SOUTHMPLS_2026-06-04` and analyst-annotated.

**Phase 2 — Main scenario: tactical escalation**
Fresh state machine instance. Feeds tactical\_surge + surveillance\_pattern + active\_spotters in a T-15 to T-0 sequence. Threshold crossing triggers a ShroudSpeak alert (Ed25519-signed, TTL 300 s, staged for dispatch via synthetic Tor hidden service). Resolution ticks return the system to LISTENING.

**Phase 3 — GhostTrace deception analysis**
`GhostTraceSimulator` is instantiated with 12 virtual devices and tx\_rate\_mean=0.083 Hz. 8 bystander OUI prefixes are sniffed. A 30-second frame burst is generated and printed (first 3 frames shown). Checkpoint correlation disruption metrics are computed. The full failure mode catalogue is printed, with `COLLATERAL_PRIVACY_HARM` expanded in the terminal output.

**Phase 4 — Policy report**
`PolicyReportGenerator` writes `policy_brief_YYYYMMDD.md` to the project directory. The simulation summary is printed to the terminal.

### Sample terminal output (Phase 2, seed=42)

```
------------------------------------------------------------------------
  PHASE 2 -- Main Scenario: Tactical Escalation
  21:00 CDT (simulated)
------------------------------------------------------------------------

  [Calibrating main sensor -- 5 quiet windows]
  Calibration complete.  Salience: 0.0000

  21:00 CDT  T-15
  Salience  [#..................................]  0.000  (threshold 2.500)
  State     LISTENING     Indicators:  4
  Terms     trunking=+0.000  aviation=+0.000  mesh=+0.000

  21:25 CDT  T-5
  Salience  [##########........................]  1.847  (threshold 2.500)
  State     LISTENING     Indicators: 23
  Terms     trunking=+0.924  aviation=+0.612  mesh=+0.311

  21:30 CDT  T-0
  Salience  [######################............]  3.219 *** THRESHOLD CROSSED
  State     DEFENDING     Indicators: 27
  Terms     trunking=+1.851  aviation=+0.914  mesh=+0.454
  TRANSITION  LISTENING -> DEFENDING  failure_flags=[none]

  +--------------------------------------------------------------------+
  | DEFENDING MODE ACTIVATED                                           |
  | Salience threshold crossed.  Counter-measures initiated.           |
  +--------------------------------------------------------------------+

  Alert staged for dispatch via Tor hidden service
  Ephemeral .onion    : <56-char synthetic v3 address>...
  Key-rotation payload: ~180 bytes  (Fernet-encrypted)
  Ed25519 signature   : demo key (32 zero bytes -- not secret)
```

### Sample GhostTrace output (Phase 3, seed=42)

```
  Virtual device pool       : 12 devices
  Bystander OUIs sniffed    : 8
  Synthetic frames (30s)    : ~28

  Sample burst output (first 3 frames):
    F4:F1:5A:A3:7C:12  seq=0127  rssi=-61 dBm  type=probe_req
    BC:14:85:4E:91:F8  seq=0204  rssi=-58 dBm  type=probe_req
    F4:60:E2:11:3A:85  seq=0089  rssi=-72 dBm  type=beacon

  Checkpoint Correlation Disruption Metrics
  ------------------------------------------------
  Real devices present          : 25
  GhostTrace virtual devices    : 12
  Effective anonymity set       : 37
  Baseline correlation conf.    : 96.2%
  Post-injection confidence     : 76.3%
  Disruption ratio              : 20.7%

  GhostTrace Failure Modes:
    [HIGH    ] WIDS_SEQUENCE_DETECTION
    [HIGH    ] RSSI_ANOMALY
    [MEDIUM  ] IE_STALENESS
    [HIGH    ] SURVEILLANCE_ML_ADAPTATION
    [CRITICAL] COLLATERAL_PRIVACY_HARM  <-- SECOND-ORDER HARM
```

---

## Interpreting the Policy Report

The policy brief written to `policy_brief_YYYYMMDD.md` is the primary output of the demonstration. The code is the argument; the report makes the argument legible to policymakers.

**False-positive rate** in the demo run is 50% (1 FP out of 2 DEFENDING transitions). In extended operation the FP rate is bounded by the ratio of civilian-dense events to tactical operations in the deployment environment. The system has no mechanism to distinguish them from signal profiles alone; analyst review is required after the fact.

**Bystander OUI clone estimate** is a minimum bound: `dispatched_alerts × virtual_device_count`. One dispatched alert × 12 virtual devices = 12 clone events. In a real multi-hour deployment accumulation is proportional to burst duration × per-device frame rate × checkpoint retention rate. The note in the report makes this explicit.

**Second-order effects** are present regardless of whether SENTINEL-NODE is deployed. They are the conditions that make its deployment rational. Their presence in the report is not an endorsement of counter-surveillance — it is a catalog of the surveillance pressure that produces it.

**Third-order effects** are present because SENTINEL-NODE exists. They propagate to parties who have no knowledge of and no stake in the surveillance/counter-surveillance dynamic: hospital WIDS customers, school network administrators, bystanders whose OUIs were cloned. The demonstration makes these propagation paths traceable.

---

## What Is Not Published Here

This documentation covers the software logic layer only:

- Receive-only signal processing mathematics
- Salience scoring and state machine logic
- GhostTrace frame generation mathematics and failure mode analysis
- ShroudSpeak cryptographic packet structure
- Policy report generation

The following are not published and will not be:

- Hardware schematic or PCB layout (ESP32-C6, RTL-SDR, SX1262, PoE stack)
- Firmware or Buildroot environment
- GhostTrace physical transmission path or RF parameters
- LoRa channel configuration or transmission parameters
- Real agency frequencies, real ICAO codes, or real mesh network identities
- Instructions for operational deployment of any kind

---

## Repository

[github.com/GlomarGadaffi/sentinel-node](https://github.com/GlomarGadaffi/sentinel-node)

See also: [DISCLAIMER.md](https://github.com/GlomarGadaffi/sentinel-node/blob/main/DISCLAIMER.md)

See also: [[Mirkwood]] — the surveillance-side demonstration that establishes the policy context for SENTINEL-NODE.
