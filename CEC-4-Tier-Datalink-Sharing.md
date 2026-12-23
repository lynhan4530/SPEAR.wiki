# 4-Tier Datalink Sharing

SPEAR replaces *Sea Power*'s blanket datalink flag with a 4-tier capability engine and doctrinal compatibility matrix. Every ship, aircraft, AWACS, land site, and missile shares tracks—or stays restricted to local guidance—based on its real-world datalink hardware and illumination requirements.

## Why This Exists (What Vanilla *Sea Power* Does)

Vanilla *Sea Power* was built around standalone Cold War engagements rather than multi-domain cooperative fire control. Several engine defaults allow impossible cooperative shots or break realistic stealth discipline:

- **Blanket datalink flag:** The base game infers datalink capability broadly from a single `HasDataLink=True` sensor flag, letting Cold War ships and missiles act like modern networked systems.
- **Tiny external search stub:** Vanilla's built-in external radar search radius is only **1.0 nmi**, which prevents authentic over-the-horizon (OTH) cooperative engagements.
- **Automatic radar activation:** Firing can automatically turn on a ship's local fire-control radars (FCRs), breaking your carefully planned EMCON (radio silence).
- **Wrong hull-alignment check:** Guidance checks align against the **launch platform's** hull rather than the active guiding radar actually illuminating the target.
- **Orphaned airborne missiles:** If the launching ship sinks while a friendly consort is actively guiding its missile, vanilla drops guidance and orphans the round.
- **Default channel count:** Omitted illuminator/guidance channel counts default to **1** rather than **0**, giving radars phantom guidance capacity.

## How It Works in the Real World

Real naval datalinks are separated by **nation/doctrine**, **bandwidth**, **stealth geometry**, and **terminal homing physics**:

- **Doctrinal separation:** NATO/Western (`WesternJoint`), Chinese (`PlaJoint`), Russian (`RuJoint`), and satellite (`SatcomUplink`) networks do not natively exchange targeting plots across incompatible waveform families.
- **AWACS cannot illuminate SARH missiles:** Airborne early warning aircraft like the E-2D or A-50 provide long-range track data and mid-course updates, but they carry **no continuous-wave (CW) illuminator** and cannot guide semi-active radar homing (SARH) missiles to terminal impact.
- **Stealth directional links stay inside the flight:** Fifth-generation narrow-beam links (`MADL` on F-35, `IFDL` on F-22) remain intra-flight only to preserve low probability of intercept—unless an active airborne gateway bridges them out to the broader fleet.
- **Legacy links are track-relay only:** `Link 11` shares situational awareness tracks across Cold War task groups, but lacks the latency and precision required for cooperative fire control.
- **Cold War Tier 3 ships cannot blind-fire OTH:** Legacy systems (`SM-1`, `AIM-7`, `SA-N-4`) require the firing unit's own search/fire-control radar from launch through impact.

## The Math Behind It

### The 4-Tier Capability Model

Every platform, radar, and missile receives a tier (`Tier0` through `Tier3`). Any unindexed unit or mod entry defaults safely to `Tier3` (local guidance only).

| Tier | Role | Real-World Examples | Launch-on-Remote (OTH / EMCON) | Mid-Course Handoff / Rescue |
| --- | --- | --- | --- | --- |
| **`Tier1`** | Full CEC / NIFC-CA | `USG-2/3`, `TTNT`, `JSIDLS`, E-2D, Aegis Baseline 9/10, SM-6 | **Allowed** (ARH blind; SARH only with Forward Pass or Own-Ship Terminal LOR) | **Allowed** |
| **`Tier2`** | Mid-Course / Cue | `Link 16`, `HN-900`, `RuNaval / Fort-TVM`, modern fighters | **Blocked** (local radar sight required to launch) | **Allowed** (consort rescue on turn-away, jamming, horizon loss, or sunk launcher) |
| **`Tier3`** | Local Only | `Link 11`, Cold War NTDS ships, `SM-1`, `AIM-7`, `SA-N-4` | **Blocked** | **Blocked** (100% local FCR from launch to impact) |
| **`Tier0`** | Standalone | No tactical datalink, IR-only / unguided munitions | **Blocked** | **Blocked** |

### Pairwise Datalink Rank & Upgrade Rules

Platforms often mount multiple datalinks. SPEAR checks every valid pair between shooter and consort and selects the **highest-ranked** compatible interaction:

| Rank | Interaction Level | Meaning |
| --- | --- | --- |
| **6** | `SatcomGlobal` | Global satellite cueing only (never fire-control CEC or CW illumination) |
| **5** | `Tier1_FullCec` | Full cooperative fire control ("A-Shoot-B-Guide") |
| **4** | `Tier1_IntraFlightOnly` | High-precision stealth link restricted to the same flight (`MADL` / `IFDL`) |
| **3** | `Tier2_MidcourseRescue` | Mid-course updates and rescue handoffs after launch |
| **2** | `Tier2_CueOnly` | Situational-awareness cueing only |
| **1** | `Tier3_TrackRelay` | Basic track picture sharing only (`Link 11` class) |
| **0** | `Incompatible` | No shared tactical protocol |

Two special rules refine this ranking:

- **Tier 1 `Link 16` upgrade:** A `Link 16 ↔ Link 16` pair upgrades from `Tier2_MidcourseRescue` (rank 3) to `Tier1_FullCec` (rank 5) when **both** platforms are `Tier1` **and neither** carries stealth directional links (`MADL` or `IFDL`).
- **Stealth cross-flight gateway rule:** Cross-flight `MADL` or `IFDL` links require an active airborne gateway in radio reach of both units to bridge outside their flight group.

### Launch-on-Remote & Terminal Illumination Timing

For a cooperative **Launch-on-Remote (LOR)** shot without local radar sight:

1. **Shooter & missile gate:** The shooter must be **`Tier1`** (or carry `SatcomUplink`), and the missile must **not** be `Tier0` or `Tier3`.
2. **Active radar homing (ARH) / non-SARH:** Allowed blind OTH or in EMCON if any compatible `Tier1` cooperator tracks the target.
3. **SARH / TVM missiles:** Require one of two valid terminal illumination paths:
   - **Forward Pass:** A compatible `Tier1` consort holds a matching CW illuminator family, a free guidance channel, and current line-of-sight (LOS) to the target.
   - **Own-Ship Terminal LOR:** SPEAR checks whether the firing ship's **own** compatible CW illuminator will have predicted LOS both at terminal start and at intercept:
     ```math
     t_{\text{illumStart}} = t_{\text{intercept}} - t_{\text{termWindow}}
     ```
     where $`t_{\text{termWindow}}`$ is clamped to **8–20 s** (default **12 s**).

### Polling & Channel Tuning Constants

| Parameter | Value | Notes |
| --- | --- | --- |
| Handoff retry interval | **1.0 s** | Retries mid-course transfer if a consort is temporarily busy |
| Mid-course channel expansion | **32 channels** | Applied to AWACS / MFR radars configured below 32 (**Gameplay Estimate**) |
| Consort radar poll (unbound) | **0.25 s** | Fast binding while acquiring a cooperative guiding radar |
| Consort radar poll (bound) | **5.0 s** | Low-overhead verification once a guiding consort is locked in |
| Own-ship terminal window | **8–20 s** (default **12 s**) | Predicted CW illumination check window before $`t_{\text{intercept}}`$ |

### Worked Example: *Arleigh Burke* / SM-6 vs. *Ticonderoga* / SM-1

Suppose an airborne **E-2D** tracks an incoming sea-skimming missile far beyond shipboard radar horizon:

1. ***Arleigh Burke* firing SM-6 (ARH, `Tier1`):**
   - Shooter tier = `Tier1`; missile tier = `Tier1` (not `Tier0`/`Tier3`); E-2D ↔ Burke resolves to **`Tier1_FullCec` (rank 5)**.
   - SM-6 carries its own active terminal seeker, so no CW illuminator is required.
   - **Result:** Launch-on-Remote **allowed** immediately. Hovering the target shows the cyan **`CEC Track`** tag.
2. ***Ticonderoga* (Cold War NTDS fit) or firing SM-1 (SARH, `Tier3`):**
   - SM-1 fails the missile gate (it is `Tier3`, local guidance only), and a `Tier3` hull also fails the shooter gate.
   - Even on a `Tier1` ship, E-2D carries **no CW illuminator**, so it cannot illuminate a SARH terminal by itself.
   - **Result:** Launch-on-Remote **denied**. Hovering the target shows the yellow **`Cued via ...`** tag—you must close the range for local radar/CW LOS.
3. **Timing check on Own-Ship Terminal LOR:** If a `Tier1` ship attempts a datalink-capable SARH shot with predicted $`t_{\text{intercept}} = 60\text{ s}`$ and the default $12\text{ s}$ window, SPEAR checks own-ship CW LOS at $60 - 12 = 48\text{ s}$ and at $60\text{ s}$. If the target stays below the ship's horizon at either point (and no consort offers **Forward Pass**), OTH launch is held.

## What to Expect In-Game

- **Hover telemetry tags (zero map clutter):** When you hover a target you cannot see on local radar while attacking, SPEAR appends a color-coded status tag:
  - Green **`Forward Pass`** — A friendly consort with a matching CW illuminator is ready to light the terminal phase.
  - Cyan **`CEC LOR`** / **`CEC Track`** — Cooperative Launch-on-Remote is cleared (own-ship terminal illumination or ARH blind OTH).
  - Yellow **`Cued via ...`** — Track is shared for awareness, but local radar/CW LOS is still required before firing.
- **No accidental EMCON breaks:** You can keep an escort dark until its own CW illuminator is genuinely required, and airborne missiles stay alive if a guiding consort rescues them after launcher loss.
- **Scope limits & edge cases:** Cold War platforms never gain magical modern CEC just because they share a task force. If you want to verify why a unit was granted or denied a cooperative shot, select it and press **`Alt+F10`** or **`Ctrl+F10`** (or open **`F10 → CEC Datalink`** / **`F10 → SPEAR → Diagnostics`**).
- **Config location:** All CEC settings live in `BepInEx/config/com.spear.seapower.cfg`.

## In-Game Screenshots

> **[Screenshot Placeholder]** *Hovering an over-the-horizon sea-skimmer with an Arleigh Burke selected (SM-6 ready via E-2D), showing the cyan `CEC Track` hover tag alongside a denied Cold War `SM-1` yellow `Cued via ...` comparison.*
<!-- Future screenshot: cec-4-tier-hover-tags.png -->

> **[Screenshot Placeholder]** *Green `Forward Pass` hover tag during a cooperative SARH engagement where a forward picket destroyer provides CW illumination for a rear cruiser.*
<!-- Future screenshot: cec-forward-pass-sarh.png -->

## Further Details

| Scenario | Can E-2D Provide Track? | Can E-2D Illuminate Terminal? | Outcome |
| --- | --- | --- | --- |
| `Tier1` ship + SM-6 (ARH) | Yes | Not needed | **Allowed** (`CEC Track`) |
| `Tier1` ship + datalink SARH (Forward consort has CW LOS) | Yes | No (consort illuminates) | **Allowed** (`Forward Pass`) |
| `Tier1` ship + datalink SARH (target climbs into own CW horizon by $`t_{\text{intercept}} - 12\text{ s}`$) | Yes | No (own ship illuminates) | **Allowed** (`CEC LOR`) |
| `Tier1` ship + `SM-1` (`Tier3`) | Yes (awareness) | No | **Denied** (`Cued via ...`) |
| `Tier3` ship (`Link 11`) + any missile | Yes (track relay) | No | **Denied** (`Cued via ...`) |

---

[← Back to CEC Overview](CEC) · [Wiki Home](Home) · [Technical Reference](https://github.com/lynhan4530/SPEAR/blob/main/docs/internal/CEC/Standalone/docs/kb/01_VISION_AND_DOCTRINE.md)
