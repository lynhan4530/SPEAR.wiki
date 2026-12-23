# Equipment Diagnostics

The **CEC Equipment Diagnostics** window lets you inspect any unit's datalink profile, live onboard sensor health, SPEAR's progressive simulation state, and weapon-gating decisions—all in one place, with clear labels separating known facts from modeled estimates.

## Why This Exists (What Vanilla *Sea Power* Does)

Vanilla *Sea Power*'s `F10` menu includes no datalink diagnostic window, and authored game configuration fields never report whether a ship's real-time link is healthy or degraded. Without a transparent breakdown, it is easy to confuse *what a ship is equipped with on paper* with *what hardware is actually intact right now*.

## How It Works in the Real World

Real naval engineering separates **configuration** (what was installed at the shipyard), **observed hardware state** (what is powered on, off, damaged, or destroyed on the mast), and **estimated link performance** (derived from geometry, damage, or fallback assumptions).

SPEAR enforces that same honesty rule in the UI: it **never** claims native per-link health is known, and it explicitly tags every modeled or defaulted value as **`Fallback`**.

## The Math Behind It

### Per-Slot Status Precedence

Inside **Observed** sensor details, each readable sensor slot resolves to exactly one state using strict precedence:

```math
\text{Destroyed} > \text{Inoperable} > \text{On} > \text{Off}
```

| State | Meaning |
| --- | --- |
| **`Destroyed`** | Highest precedence; sensor destroyed |
| **`Inoperable`** | Damaged / unavailable for operation |
| **`On`** | Operable and currently radiating/active |
| **`Off`** | Operable but powered down (cause not inferred—may be EMCON or post-repair!) |

### Side-by-Side Layout Mockup (Example: *Arleigh Burke* Destroyer)

| **Configured** *(Authored Profile)* | **Observed** *(Live Sensor Slots)* |
| --- | --- |
| **Profile Source:** Built-in table (or external mod INI) | **Slot Counts:** `On` \| `Off` \| `Inoperable` \| `Destroyed` |
| **`CecTier`:** `Tier1` | **Activity:** `Air Search`: `x/y Active` · `Surface`: `x/y Active` · `FCR`: `x/y Active` |
| **Datalinks:** `USG-2/3`, `Link 16`, `Link 11` | **Link Status:** *`Native link health unknown`* |

### Worked Reading Example: Spotting a Silent Post-Repair Radar

Suppose you open diagnostics on a destroyer after a missile hit and subsequent repair:

- **Configured** still reads **`CecTier`: `Tier1`** with **`USG-2/3 | Link 16`**—because the ship's installed profile did not change.
- **Observed** lists `On: 2 | Off: 1 | Inoperable: 0 | Destroyed: 0`, and **`Air Search`: `2/3 Active`**.
- **Expand `Show sensor details`:** The third air-search slot reads **`Off`** (not **`Inoperable`**), confirming it is repaired hardware waiting for power—while **`Native link health unknown`** reminds you that no hidden native health flag is being fabricated.
- **`SPEAR simulation`** shows **`3/3` intact** (`+0 s` delay) because `Off` does not penalize the intact count.

## What to Expect In-Game

### Opening the Window

- **Hotkeys:** Select a unit and press **`Alt+F10`** or **`Ctrl+F10`**.
- **Menus:** **`F10 → CEC Datalink`**, toolbar **`CEC`**, or **`F10 → SPEAR → Diagnostics`** (beside CEC).

### Every Panel Section Explained

| Section / Control | What It Shows |
| --- | --- |
| **Configured** | Profile source, `CecTier`, and configured datalink standards. |
| **Observed** | Live per-slot counts (`On \| Off \| Inoperable \| Destroyed`) and the permanent **`Native link health unknown`** notice. |
| **`Show sensor details`** | Expandable slot-by-slot list distinguishing repeated sensor names inside the current snapshot. |
| **Game configuration** | Authored **`Records`**, **`Game tier`** (separate scale from SPEAR), and **`"Not specified"`** / **`"Default (not specified)"`** markers when fields are omitted. |
| **Activity labels** | **`Air Search`**, **`Surface`**, **`FCR`** — displayed as **`Unknown`**, **`N/A`**, or **`x/y Active`**. |
| **`Fallback` labels** | Explicitly flags estimates: **`Fallback (Default Tier 3)`**, **`Fallback (no configured tier)`**, **`Fallback: Nearest Air Contact`**, and **`Fallback estimate`** horizon/reach. |
| **`SPEAR simulation`** | Current `Intact/Total` air-search fraction, effective sharing role, and active track delay (`+0 s`, `+4 s`, `+12 s`, or `Offline`). |
| **`TARGET EVALUATION`** | Cooperative track and LOS evaluation for the selected target. |
| **`COOPERATIVE CONSORT`** | Partner unit, compatible datalink protocol, and guiding radar status. |
| **`WEAPON GATING & HOVER TELEMETRY`** | Why a cooperative Launch-on-Remote or Forward Pass shot is allowed or denied. |
| **`AUTONOMOUS AI`** | Readout of AI cooperative engagement state where active. |
| **`ACTIONS`** | **`Log Snapshot`** (save current readout to log), **`Toggle Ship EMCON`**, and **`Reload External Profiles`**. |

### Config & Scope Notes

- External modder profile changes can be reloaded live using **`Reload External Profiles`** inside **`ACTIONS`**.
- Settings live in `BepInEx/config/com.spear.seapower.cfg`.
- **Epistemic limit:** Diagnostics show **current snapshot values only**—no inferred repair history or hidden shutdown cause is guessed.

## In-Game Screenshots

> **[Screenshot Placeholder]** *Full CEC Equipment Diagnostics window showing Configured vs. Observed side by side, `Native link health unknown`, and expanded `Show sensor details`.*
<!-- Future screenshot: cec-diagnostics-configured-vs-observed.png -->

> **[Screenshot Placeholder]** *Lower half of Diagnostics displaying `SPEAR simulation`, `TARGET EVALUATION`, `COOPERATIVE CONSORT`, `WEAPON GATING & HOVER TELEMETRY`, and the `ACTIONS` buttons.*
<!-- Future screenshot: cec-diagnostics-gating-actions.png -->

---

[← Back to CEC Overview](CEC) · [Wiki Home](Home) · [Technical Reference](https://github.com/lynhan4530/SPEAR/blob/main/docs/internal/CEC/MODULE_DAMAGE_DISCOVERY.md)
