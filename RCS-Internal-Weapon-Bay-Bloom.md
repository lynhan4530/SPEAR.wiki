# Internal Weapon Bay Bloom

Stealth aircraft stay stealthy only while their weapon bay doors are latched shut. DynamicRCS adds realistic, temporary radar spikes whenever an internal bay opens to launch — creating a tense window where enemy radars can catch a brief glimpse of a fifth-generation fighter or bomber.

## Why This Exists (What Vanilla *Sea Power* Does)

In vanilla *Sea Power*, stealth weapon bays animate purely for show:

- **Open doors are completely invisible to radar:** When an F-22, F-35, J-20, or B-2 opens its belly doors roughly `10 seconds` before missile launch, its RCS remains locked at its sealed value (such as `0.001 m²`) throughout the entire sequence.
- **Unrealistic 30-second close delay:** Vanilla's default door rest timer (`MoveToRestPositionTime = 30.0 s`) leaves stealth bay doors hanging open half a minute *after* firing — far longer than real pneumatic/hydraulic quick-cycle stealth doors operate.

If left untouched, adding radar bloom to a 30-second vanilla timer would wildly over-punish stealth jets. DynamicRCS fixes both halves together: it speeds up stealth door closing to a realistic quick cycle **and** applies the physical cavity radar spike while doors are open.

## How It Works in the Real World

Behind a stealth jet's sawtooth bay doors sits a bare, rectangular metal box packed with ejector racks, wiring harnesses, hinges, and missiles. The moment those doors swing open, incoming radar waves enter an unshielded resonant cavity and bounce directly back toward the emitter — typically jumping signature by **`+15 to +25 dBsm`** (roughly `0.1–1.0 m²`).

Viewing angle matters too: because fighters and bombers carry weapon bays on the **underside** of the fuselage, a high-altitude radar looking steeply down from above is partially shielded by the aircraft's own wing and body.

Real stealth aircraft minimize this vulnerability by snapping bay doors open right before release and slamming them shut seconds afterward.

## The Math Behind It

All bloom and timing constants below are calibrated **Gameplay Estimates**.

1. **Quick-cycle door timing:** On stealth airframes, the post-launch close delay is clamped to `StealthBayDoorCloseDelaySeconds = 3.0 s` (configurable from `0.5` to `30 s`). This brings the total open cycle down from vanilla's `~30+ seconds` to roughly **`6–7 seconds`**.
2. **Minimum bloom hold:** A non-stacking hold window of `BayDoorMinBloomSeconds = 5.0 s` ensures a fast door animation cannot slip invisibly between slow radar sweeps.
3. **Dorsal shielding check:** When an observing radar looks steeply downward onto the upper fuselage (`upDot < -0.5`, more than `30°` from above), the aircraft body shields much of the belly cavity:

```math
\text{dorsalShielding} = \begin{cases} 0.35 & \text{if } \text{upDot} < -0.5\ (> 30^\circ\text{ from above}) \\ 1.00 & \text{otherwise} \end{cases}
```

4. **Additive bloom:** The bay cavity spike is added directly onto the aircraft's live RCS without multiplying by low-band airframe scaling (`bandFactor`):

```math
\sigma_{\text{total}} = \sigma_{\text{aircraft}} + 0.50 \times \text{dorsalShielding}
```

### Worked Example: F-35C Launching from Its Internal Bay

Take a clean F-35C (`0.001 m²` nose / `0.015 m²` broadside) opening its belly bay (`0.50 m²` default bloom):

| Radar Perspective | Calculation (`m²`) | Total RCS (`m²`) | Detection Range Jump |
| --- | --- | ---: | ---: |
| Nose-on, level (surface SAM / fighter) | `0.001 + 0.50 × 1.00` | `0.501` | `(0.501 / 0.001)^0.25` = **`4.73×`** |
| Nose-on, steeply above (`>30°` look-down) | `0.001 + 0.50 × 0.35` | `0.176` | `(0.176 / 0.001)^0.25` = **`3.64×`** |
| Broadside, level | `0.015 + 0.50 × 1.00` | `0.515` | `(0.515 / 0.015)^0.25` = **`2.42×`** |

For those `6–7 seconds` during launch, a clean F-35C temporarily shows up to a level SAM radar as brightly as a small conventional aircraft — giving sharp defenders a brief chance to catch a return and fire back.

## What to Expect In-Game

- **Shoot-and-scoot stealth tactics:** Fire your shot outside enemy engagement zones or turn away as soon as the doors shut — once sealed, your aircraft immediately drops back down to its clean stealth baseline.
- **High-altitude cover still helps slightly:** High-flying radars looking steeply down from above (`>30°` dorsal angle) see a muted `0.175 m²` bloom instead of the full `0.50 m²` belly cavity flash.
- **Diagnostics panel states:** Open **`Ctrl+Shift+F9`** to watch your selected aircraft cycle through:
  - **`OPEN / BLOOMING`** — Bay doors are physically open and adding live cavity RCS.
  - **Hold countdown** — Non-stacking `5.0 s` minimum bloom timer finishing after a brief door cycle.
  - **`CLOSED`** — Doors latched; zero bay bloom added.
- **Config toggles** (`BepInEx/config/com.spear.seapower.cfg`, section `[RCS.StealthBays]`):
  - `EnableBayDoorBloom`
  - `BayDoorMinBloomSeconds` (default `5.0`)
  - `BayDoorBloomRcsM2` (default `0.50`)
  - `StealthBayDoorCloseDelaySeconds` (default `3.0`)

## In-Game Screenshots

> **[Screenshot Placeholder]** *An F-35C or F-22 mid-launch with belly bay doors visibly open and the RCS Diagnostics overlay (`Ctrl+Shift+F9`) showing `OPEN / BLOOMING` alongside the `0.501 m²` radar spike.*
<!-- Future screenshot: rcs-bay-door-bloom-f35.png -->

---

[← Back to DynamicRCS Overview](DynamicRCS) · [Wiki Home](Home) · [Technical Reference](https://github.com/lynhan4530/SPEAR/blob/main/docs/internal/RCS/Standalone/docs/kb/02_GAME_ENGINE_RCS_REFERENCE.md)
