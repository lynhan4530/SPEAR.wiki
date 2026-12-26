# Aegis Terminal Illumination Time-Sharing

Aegis warships carry a powerful S-band phased-array radar (`SPY-1`, `SPY-6`, `SPY-7`) paired with only 3 or 4 mechanical X-band continuous-wave (CW) illuminator dishes (`SPG-62`). SPEAR models real-world **terminal-only illumination time-sharing** so your Aegis ships can engage large raids while still obeying genuine illuminator saturation and battle-damage limits — with zero extra micromanagement.

---

## 1. Why This Exists (What Vanilla *Sea Power* Does)

In vanilla *Sea Power*, an Aegis cruiser or destroyer locks an `SPG-62` illuminator dish onto an SM-2 missile the instant it leaves the VLS cell and holds that dish for the entire flight:

- **Artificially capped firepower:** A *Ticonderoga*-class cruiser (4× `SPG-62`) is hard-capped at **4 targets at once**, and an *Arleigh Burke*-class destroyer (3× `SPG-62`) is capped at **3 targets**, even though `SPY-1` can track and guide far more missiles simultaneously.
- **Early RWR warning:** Enemy aircraft receive a Launch/Lock warning as soon as the missile fires from 40+ nmi away instead of only during the final seconds of terminal illumination.
- **Unnecessary radar emissions:** Firing from EMCON can wake every `SPG-62` dish immediately even when the missile only needs S-band mid-course updates.
- **No free S-band kills:** Simply switching mid-course guidance to `SPY-1` without strict seeker gating would let semi-active SM-2 missiles home on S-band radar energy or score unilluminated proximity kills.

SPEAR fixes all four automatically whenever a ship carries a supported `SPY-1` / `SPY-6` / `SPY-7` phased array paired with `SPG-62` dishes (3 vanilla ships — *Ticonderoga* Mk-26, *Bunker Hill* VLS, and *Alaska* CGN — plus 76+ Workshop Aegis ship variants such as *Arleigh Burke* Flights I–III, *Kongō*, *Atago*, *Maya*, *ASEV*, *Álvaro de Bazán*, *Bonifaz*, *Sejong the Great*, *Jeongjo the Great*, *F127*, and *Hobart*).

---

## 2. How It Works in the Real World

Modern SM-2 and ESSM surface-to-air missiles use **command/inertial mid-course guidance followed by semi-active radar homing (SARH)**:

1. **Boost & mid-course (S-band datalink):** The ship's phased-array radar (`SPY-1`, `SPY-6`, or `SPY-7`) tracks both the target and every airborne interceptor, sending periodic steering updates via S-band datalink. During this phase, the missile's X-band seeker stays **silent** and no `SPG-62` dish is pointed at the target.
2. **Terminal illumination (X-band CW):** Only during the final seconds before intercept does the combat system automatically assign a free `SPG-62` dish to slew onto the target and flood it with a continuous X-band beam. The missile's seeker wakes up, locks onto the reflected energy, and guides to impact.
3. **Salvo sharing:** Because an `SPG-62` illuminates the *target* rather than a single missile, two or more SM-2s fired at the same target inside the terminal window share **one** dish automatically.
4. **Sequential handoff & real saturation:** The instant a target is destroyed, the dish immediately slews to the next most urgent incoming threat. If more distinct targets reach the terminal window at the **exact same second** than the ship has operable dishes (e.g., 8+ simultaneous sea-skimmers vs. 4 dishes), extra missiles must wait for a free dish and genuinely miss if illumination arrives too late.

---

## 3. The Math Behind It

All timing and dish assignments run automatically on the ship's combat system:

### Terminal Illumination Window

A target enters the `SPG-62` request queue when a missile's estimated time-to-intercept (TTI) drops inside its dynamic terminal window:

$$W_{\text{base}} = \text{clamp}\!\left(5.5 + 0.002 \times v_{\text{close}},\; 5.5,\; 10.0\right)\text{ s}$$

- At short engagement ranges under 8,000 m, $W_{\text{base}}$ scales smoothly down toward a 4.5 s floor so close-in sea-skimmers request dishes immediately without wasting earlier dwell time.
- A slew margin is added based on the best eligible dish's angular distance to the target:

$$t_{\text{slew}} = \begin{cases} 0\text{ s}, & \theta \le 2^\circ \\ \text{clamp}\!\left(\dfrac{\min(\theta, 180^\circ)}{\omega_{\text{dish}}} + 0.5\text{ s},\; 0.5,\; 5.0\right), & \theta > 2^\circ \end{cases}$$

- $W_{\text{terminal}} = W_{\text{base}} + \text{clamp}(t_{\text{slew}},\, 0.25,\, 4.0)\text{ s}$.
- While a missile is waiting to finish slewing and settling, its X-band seeker stays silent.

### Per-Dish Priority & Preemption Rules

- **One dish per target:** Multiple missiles targeting the same aircraft or cruise missile inside their terminal window share a single beam. Trailing salvo missiles that are still far from intercept stay on `SPY-1` mid-course until their own window opens.
- **Shortest TTI first:** Unassigned targets are ranked by the earliest missile time-to-intercept (most urgent threat first).
- **Idle minimum-slew choice:** When multiple dishes are free and can see the target's bearing arc and radar horizon, the dish requiring the smallest rotation angle takes the job.
- **Commit lock & preemption hysteresis:**
  - Any target already illuminated inside its final **1.5 s** locks its dish and cannot be stolen.
  - A more urgent unassigned threat can preempt a soft-held target only if it will intercept at least **1.5 s sooner**.
- **Legacy weapon protection:** If a dish is busy guiding a non-time-shared weapon (such as a Home-All-The-Way `SM-1`), it is never preempted.
- **Unilluminated commit-miss:** If a missile closes within **275 m** of its target without a settled `SPG-62` CW beam (due to dish saturation, destroyed dishes, or loss of horizon/arc), it is guaranteed to miss cleanly and self-destruct — no free S-band proximity kills.

### Worked Example

Suppose an SM-2 closes on a Mach 2 `P-500 Bazalt` anti-ship missile at a combined closing speed of $v_{\text{close}} = 1{,}500\text{ m/s}$:
- $W_{\text{base}} = 5.5 + 0.002 \times 1{,}500 = 8.5\text{ s}$.
- If the nearest free `SPG-62` dish needs $45^\circ$ of slew at $360^\circ/\text{s}$, $t_{\text{slew}} = 45/360 + 0.5 = 0.625\text{ s}$.
- The dish wakes and begins slewing roughly **9.1 s** before intercept. For the first 35–40+ seconds of flight, the `SPG-62` stays completely silent while `SPY-1` guides the missile mid-course.

---

## 4. What to Expect In-Game

- **Zero extra micromanagement:** Order your Aegis ship to fire (or leave it on **Weapons Free**). `SPY-1`/`SPY-6`/`SPY-7` launches and guides as many targets as its missile channels allow; the `SPG-62` dishes wake, share salvos, slew, and turn back off automatically.
- **Clear status tags:** Live guidance labels show each missile's exact phase:
  - **`Mid-Course`** — Riding S-band phased-array datalink (`SPG-62` silent, seeker off, no RWR warning).
  - **`Wait CW`** — Inside the terminal window, waiting in queue because all eligible `SPG-62` dishes are busy on higher-priority threats (seeker stays off).
  - **`CW Slew`** — A dish has been assigned and is physically slewing/settling onto the target (seeker stays off until settled).
  - **`CW Illum`** — Dish is settled and radiating continuous-wave X-band illumination; seeker is live and the target receives its RWR warning.
- **EMCON advantage:** Launching an SM-2 while under EMCON wakes **only** the `SPY-1`/`SPY-6`/`SPY-7` array during mid-course and **only 1** `SPG-62` dish during the final seconds before impact; all radars shut back off automatically once the engagement finishes.
- **Real saturation defense — and real vulnerability:**
  - In a live stress test, a solo *Ticonderoga* (`USS Bunker Hill`) facing **16× supersonic `P-500 Bazalt` anti-ship missiles** intercepted **13 of 16** (cycling all 4 `SPG-62` dishes across 12 sea-skimmers in 18 seconds while queueing 5+ targets in `Wait CW`).
  - **3 leakers** still punched through the combined dish saturation, multipath clutter, and `P-500` onboard ECM — sinking *Bunker Hill* with 2 hits.
- **Consort Forward Pass backup:** If all own-ship `SPG-62` dishes are destroyed or horizon-blind, friendly CEC-capable escorts can still take over terminal illumination automatically.

---

## 5. In-Game Screenshots

<!-- Screenshot placeholder: Ticonderoga VLS mid-course salvo with SPY-1 guiding and SPG-62 dishes idle -->
*Planned screenshot: `USS Bunker Hill` launching multiple `RIM-66H` interceptors under `Mid-Course` datalink guidance while all four `SPG-62` dishes stay dark.*

<!-- Screenshot placeholder: Terminal illumination saturation wall showing Wait CW and CW Illum labels against incoming sea-skimmers -->
*Planned screenshot: All four `SPG-62` dishes saturated against a 16-missile `P-500 Bazalt` salvo while trailing interceptors queue in `Wait CW`.*

---

## 6. Further Details

- **Broadside positioning matters:** Each `SPG-62` dish obeys its physical mounting arc (two forward, two aft on *Ticonderoga* classes; one forward, two aft on *Arleigh Burke* classes). Turning broadside to an inbound raid unmasks all 3–4 dishes.
- **Battle damage matters:** Knocking out an Aegis ship's `SPG-62` dishes directly strips its terminal SM-2 capacity even while `SPY-1` remains undamaged.
- **Non-Aegis MFRs unaffected:** Foreign direct-illuminating phased-array systems (such as PLAN `Type 346` / `HHQ-9` or `Poliment`) are never routed through `SPG-62` time-sharing rules.
- **Legacy compatibility:** Automatically stays dormant if the legacy *ExtendedGuidance* bridge is active.

---

## Technical Reference

- [CEC Internal Spec — AEGIS Time-Sharing](https://github.com/lynhan4530/SPEAR/blob/main/docs/internal/CEC/README.md#aegis-time-sharing--bmd-uplink)
- [Manual & Automated QA Sheet (`SPEAR-CEC-04`)](https://github.com/lynhan4530/SPEAR/blob/main/tests/manual/SPEAR-CEC-04-Aegis-TimeSharing.md)
- [Saturation Stress Test Mission (`SPEAR-CEC-05`)](https://github.com/lynhan4530/SPEAR/blob/main/tests/manual/SPEAR-CEC-05-Aegis-Saturation.ini)
