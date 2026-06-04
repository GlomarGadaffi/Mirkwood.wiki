# Correlation Methodology

## The Central Claim

Per-channel pseudonymity is deniable. The joint distribution is not.

Each of the wireless protocols Mirkwood observes was designed with its own anonymity model:

- **P25/EDACS** uses logical unit IDs, not physical device identifiers. The same radio can appear under different IDs depending on system configuration.
- **Meshtastic** uses rotating node IDs and encourages pseudonymous operation.
- **BLE** implements MAC address randomization by default on modern devices.
- **LTE** uses Temporary Mobile Subscriber Identity (TMSI) precisely to avoid transmitting permanent identifiers.
- **SIP** uses extension numbers and aliases, not real names.

Each channel's designers were correct that their individual protocol resists identification. What Mirkwood demonstrates is that treating these channels as independent is the wrong model. They are not independent — they are correlated by the physical co-presence of the device emitting them.

---

## The Joint Distribution Attack

A device present at location L at time T emits signals on multiple channels simultaneously. Those signals share:

- **Spatial correlation** — they originate from the same point in space
- **Temporal correlation** — they are emitted within the same time window
- **Behavioral correlation** — movement patterns are consistent across channels

Individually, each channel reveals a pseudonym. Jointly, the intersection of pseudonyms across channels at the same location and time uniquely identifies the physical device — and often the person carrying it.

This is not a novel cryptographic attack. It requires no protocol compromise, no key extraction, no traffic decryption. It exploits only what is already publicly broadcast.

---

## Fingerprinting Architecture

### MAC-Based Channels (BLE, WiFi, BT)

The stable identifier is the hardware MAC address. BLE randomization and WiFi probe MAC rotation are defeated by:

1. **OUI persistence** — manufacturers often randomize the lower 3 bytes but maintain a consistent OUI prefix, narrowing the anonymity set dramatically
2. **Information Element (IE) fingerprinting** — the combination of supported rates, HT capabilities, extended capabilities, and vendor-specific IEs is often unique per device model and firmware version
3. **Probe sequence continuity** — randomized MACs still maintain sequential probe request numbering within a session, creating a de-facto stable session identifier

Mirkwood's fingerprinting normalizes the MAC to lowercase with separators removed before hashing, ensuring `AA:BB:CC:DD:EE:FF` and `aa:bb:cc:dd:ee:ff` produce identical fingerprints across tools.

### Radio-Based Channels (P25, LTE)

Radio fingerprinting uses a combination of:

1. **Logical ID tracking** — unit IDs and talkgroup affiliations are logged continuously; affiliation sequences reveal organizational hierarchies
2. **Timing patterns** — check-in cadence, channel grant timing, and idle-period patterns are distinct per device
3. **System metadata** — site ID, system type, and agency-specific subfleet prefixes identify the operator class even without decoding voice content

### Cross-Channel Join

Once stable per-channel fingerprints exist, cross-channel correlation is a spatiotemporal join:

```
SELECT *
FROM channel_A JOIN channel_B ON (
    device_fingerprint = device_fingerprint  -- same physical device
    OR (
        spatial_distance(A.lat, A.lon, B.lat, B.lon) < threshold_meters
        AND ABS(A.timestamp - B.timestamp) < threshold_seconds
    )
)
```

A device that appears in the BLE stream, the P25 stream, and the WiFi stream at the same location within a 5-minute window is almost certainly a single physical entity carrying multiple radios. The intersection of their pseudonyms — none of which uniquely identifies them individually — collectively identifies them uniquely.

---

## The False Positive Problem

Cross-channel correlation against unhardened emissions produces loose matches at a rate that is not intuitive.

A BLE hash that co-locates with a P25 unit ID across several transitions is a **hypothesis**, not an identification. It is not proof of identity, affiliation, or presence. It is a candidate for investigation under lawful process.

The false positive problem is most acute in:

- **High-density environments** — hotels, transit hubs, commercial corridors. Hundreds of devices co-locate by coincidence, producing spurious correlation locks
- **Rotating pseudonyms** — devices that randomize identifiers mid-session produce partial match sequences that partially overlap with other devices
- **Shared infrastructure** — multiple users sharing a radio, a hotspot, or a SIP extension appear as a single entity

Mirkwood's interface is designed to surface candidates. It is not designed to adjudicate them. Any workflow that treats a correlation output as a conclusion rather than a starting point for further investigation is misusing the tool.

---

## Academic Grounding

The methodology is grounded in published research on:

**Spatiotemporal deanonymization:**
- Cross-modal correlation studies showing that even high-pseudonymity multi-channel networks can be deanonymized by joint observation
- Work on de Bruijn sequence intersection attacks against rotating identifier schemes

**WiFi probe request analysis:**
- MAC randomization effectiveness studies showing persistent IE fingerprints survive rotation
- Sequence number continuity studies across randomized MAC sessions
- Behavioral fingerprinting of probe timing patterns

**BLE advertising:**
- OUI prefix persistence under partial randomization
- Advertisement interval fingerprinting

**LTE control plane:**
- TMSI paging correlation attacks
- RNTI tracking across handover events
- IMSI catcher detection methodology (grounding the Rayhunter integration)

**RF traffic analysis:**
- Trunked radio affiliation mapping
- Control channel timing analysis for organizational hierarchy inference

The full reference list appears in the main repository README.

---

## Scope Boundary

Mirkwood demonstrates **reconstruction parity** — the ability to build an after-the-fact picture of co-presence from ambient emissions that were already observable.

It does not demonstrate:
- Real-time individual identification
- Identity confirmation (only co-presence correlation)
- Any capability that requires breaking encryption

The distinction matters for policy. Reconstruction parity is strictly weaker than real-time operational surveillance capability. It is strictly stronger than the status quo in which the joint pattern across channels was treated as deniable by default. Mirkwood's contribution is making that specific gap legible.
