# Observable Threat Perception & Surface Orient Lane

Eliminates "psychic" missile and torpedo peeking from *Sea Power*'s threat logic, sorts CIC orient queues by real closest-point-of-approach (CPA) geometry so passing missiles cannot hijack your orders, and gives surface ships, submarines, and torpedoes their own dedicated orient lane so spotting an enemy surface group never clogs air defense.

## Why This Exists (What Vanilla *Sea Power* Does)

Vanilla *Sea Power*'s CIC perception and queueing had three frustrating flaws:
- **Psychic threat alerts:** Vanilla checked a missile's or torpedo's private internal target pointer (`CurrentTarget`) and seeker echo to decide whether it was "dangerous"—letting ships magically know when a distant off-axis missile was aimed at them, or ignoring a hostile missile flying straight at a consort.
- **Passing missiles hijacking orders:** Any hostile weapon could cut straight to the front of the orient queue even if it was flying harmlessly off to the side or receding—delaying the target you explicitly ordered your ship to engage.
- **Shared air/surface bottleneck (or instant surface skips):** Surface ships, submarines, and torpedoes either competed with urgent air-defense orient slots or bypassed CIC evaluation altogether.

## How It Works in the Real World

A ship's Combat Information Center splits tactical picture compilation by **domain and real closing geometry**:
1. **Observable Geometry Only:** CIC watchstanders cannot read a hostile missile's computer memory. A missile is judged dangerous strictly from observable facts: compatible domain (air vs. surface), closing speed, nose bearing within an inbound flight cone (`≤ 30°` for hostile missiles; `≤ 20°` and actively emitting for friendly active seekers), and range envelope. Submerged submarines are not threatened by airborne missiles.
2. **CPA-Based Priority Triage:** Incoming weapons heading directly at your ship (`CPA ≤ 3 km`) get top priority. Your **player-ordered targets** come next—passing or receding missiles flying toward another ship cannot bump your manual engagement order.
3. **Separate Surface / Subsurface Plot (`Surface Lane`):** Surface Warfare and ASW teams track ships, submarines, and torpedoes on a separate plot (`2` concurrent slots on warships, `1` on aircraft) so detecting three hostile cruisers **never** steals air-defense slots from incoming anti-ship missiles. Hostile torpedoes get an urgent fast-reaction cap so even Cold War escorts react promptly once a torpedo is detected.

## The Math Behind It

### 1. Observable Missile Threat Criteria
A missile is marked dangerous strictly from observable kinematics:
- **Hostile missile cone:** Target within **`30°`** half-angle of the missile's flight axis (`cos ≥ 0.866`) **and** positive closing velocity (`closing > 0`) **and** within range/geometric intercept cone (`1,500 m` default inner envelope).
- **Friendly missile safety:** Only flagged if its own seeker is **actively emitting** (`Pitbull`) within a tighter **`20°`** half-angle (`cos ≥ 0.940`) and closing—never for passive friendly SAMs flying outward past a consort.

### 2. Four-Band Orient Queue Priority (Lower Key = Evaluated First)

| Priority Band | What Qualifies | Ordering Inside Band |
| --- | --- | --- |
| **1. Direct Inbound Threat** | Closing hostile weapon with **`CPA ≤ 3,000 m`** (or current distance `≤ 3,000 m`) | Shortest time-to-CPA (`t_CPA`) first |
| **2. Player-Ordered Target** | Any contact explicitly ordered for engagement | Closest distance first |
| **3. Closing Area Weapon** | Closing hostile weapon passing outside `3,000 m` CPA | Shortest `t_CPA` first |
| **4. Routine / Receding** | General contacts and receding weapons | Closest distance first |

### 3. Separate Surface / Subsurface Orient Lane Timing
- **Concurrent slots:** **`2`** simultaneous surface/sub/torpedo evaluations on ships, **`1`** on aircraft (completely separate from air-defense orient slots).
- **Base orient duration:**
  - **Surface ships / subs / land:** `50%` (`0.50×`) of the host's base orient time.
  - **Torpedoes (urgent cap):** `15%` (`0.15×`) of the host's base orient time, clamped tightly to **`0.5 s – 3.0 s`**!
- **Memory & datalink discounts:** Own previously oriented contacts (within a `300 s` memory window) re-orient at **`0.30×`**; contacts already oriented on a shared datalink receive the effective datalink tier discount (`0.10×` Tier 5 down to `1.00×` Tier 0).

### Worked Example: `Knox` Spotting a Torpedo vs. a Cruiser
Suppose a Cold War `Knox`-class frigate (`Tier 0`, `30 s` base air orient time) spots an enemy `Slava` cruiser and an incoming torpedo simultaneously:
- **Cruiser (`Surface`):** `30 s × 0.50 = 15.0 s` in Surface Slot 1.
- **Torpedo (`Urgent Cap`):** `30 s × 0.15 = 4.5 s`, clamped to **`3.0 s`** in Surface Slot 2—allowing immediate evasive/ASW response.
- **Incoming `SS-N-12` anti-ship missile (`Air`):** Enters Air Orient Slot 1 **immediately** with zero waiting on the cruiser or torpedo!

## What to Expect In-Game

- **No psychic dodging of off-axis salvos:** Ships will not panic over missiles flying `> 30°` off-axis toward another target—and friendly SAMs flying past consorts won't trigger false alerts.
- **Your orders stick:** Ordering a cruiser to engage an enemy bomber will not be endlessly interrupted by receding or off-axis missiles flying past your formation.
- **Air defense never starves:** Spotting an entire enemy surface task force shows `| Surface: 2 eval, 1 queued` in the Engagement Board while keeping every single air-defense slot free for incoming jets and missiles.

## In-Game Screenshots

> **[Screenshot Placeholder]** *Engagement Board on `Ticonderoga` showing `| Surface: 2 eval, 1 queued` alongside active `SURFACE` cards while incoming air contacts evaluate independently in the air lane.*
<!-- Future screenshot: cic-surface-lane-and-air-defense.png -->

---

[← Back to CIC Overview](CIC) · [Save/Load & Live OODA Board](CIC-Save-Load-and-OODA-Board) · [Wiki Home](Home) · [Technical Reference](https://github.com/lynhan4530/SPEAR/blob/main/docs/internal/CIC/README.md)
