# Repair Recovery

When your damage-control teams repair a knocked-out air-search radar, SPEAR immediately steps your ship back up the CEC capability ladder—restoring sharing tier, range, and jamming resistance while leaving radar emission (`On`/`Off`) strictly under your command.

## Why This Exists (What Vanilla *Sea Power* Does)

In vanilla *Sea Power*, compartment repair clears a system's `Inoperable` flag without automatically turning the radar back on (`IsOn` stays `false`), and it emits **no dedicated repair-complete alert**. Without dedicated tracking, a player checking a ship after damage control can see a silent dark radar and have no clear indication that cooperative capacity has already returned.

## How It Works in the Real World

Repairing damaged masthead hardware and switching a transmitter live are two separate decisions in naval CICs:

- **Hardware recovery** puts the antenna, waveguide, and power chain back into an operable condition—restoring readiness and network capacity immediately.
- **Emission control (EMCON)** stays a tactical command decision. You never want a freshly patched radar to automatically radiate and give away your ship's bearing to enemy ELINT or anti-radiation missiles.

## The Math Behind It

SPEAR tracks each air-search radar slot's **damage state** independently of its **power state (`IsOn`)**:

1. **Immediate count recovery:** As soon as a radar clears damage or destruction, `Intact` increments—even if `IsOn` remains `false` (quiet/EMCON).
2. **Instant route & relay refresh:** Any change to `Factor = Intact / Total` immediately clears the datalink route cache and notifies the 1-hop relay manager.
3. **Leaving `Offline`:** When a ship steps up from `0/Total` (`Offline`) to a positive intact count, its stale track history resets so incoming tracks reacquire cleanly under the new band's delay (`+12 s`, `+4 s`, or `+0 s`).
4. **Pending timer speedup:** If a newly spotted track is already waiting inside a longer delay timer and a repair moves the ship to a faster band, the new threshold applies **immediately**:
   ```math
   \text{elapsed} \ge \text{delay}_{\text{new}} \implies \text{track displays immediately}
   ```
5. **Full restoration:** Reaching `Intact == Total` removes all added delay (**`+0 s`**), restores full configured tier, returns range scaling to **`1.0×`** (including infinite healthy SATCOM where applicable), and restores full **`1.0×`** EW jam load and C2 resilience.

### Worked Example: `0/3 → 1/3 → 2/3 → 3/3` Recovery Ladder

Follow a `Tier1` cruiser with **3** air-search radars as damage control repairs one system at a time (while keeping repaired radars switched **`Off`** for stealth):

| Step | Intact / Total | Power State (`IsOn`) | Effective Role | Delay | Range & EW State | What Happens to Tracks |
| --- | --- | --- | --- | --- | --- | --- |
| Start | **0 / 3** | All `Off` (damaged) | **`Offline`** | — | Disconnected | No shared tracks |
| Repair #1 | **1 / 3** | `Off` (operable!) | **`Receive-Only`** | **+12 s** | `0.33×` range, `3.0×` jam load | Track history resets; new tracks wait `12 s` |
| Repair #2 | **2 / 3** | `Off` (operable!) | **`Tier2`** | **+4 s** | `0.67×` range, `1.5×` jam load | Pending track already waiting **`6 s`** ($\ge 4\text{ s}$) **appears immediately**! |
| Repair #3 | **3 / 3** | `Off` (operable!) | **`Tier1`** | **+0 s** | `1.00×` full reach & resistance | All delay removed; full relay & CEC restored |

Notice the key EMCON check: **`Off` ≠ `Inoperable`**. Every repaired radar stays silent until *you* turn it back on, yet your ship's intact hardware count rises cleanly through `1/3 → 2/3 → 3/3`.

## What to Expect In-Game

- **No surprise emissions:** Repaired radars stay **`Off`**—check your sensor controls or toggle EMCON manually when you want to radiate again.
- **Fast re-entry to the network:** Route caches and relay eligibility refresh automatically the moment a radar is repaired, so your fleet regains outgoing relays as soon as a ship climbs above `50%` intact (`Receive-Only` clears).
- **Check recovery live:** Select the ship and press **`Alt+F10`** or **`Ctrl+F10`** (or **`F10 → CEC Datalink`** / **`F10 → SPEAR → Diagnostics`**). Look for slots moving from `Inoperable` to `Off` inside **Observed** sensor details, and confirm **`SPEAR simulation`** reflects the higher `Intact/Total` fraction.
- **Config note:** Controlled by `[CEC.Simulation] RadarDamageDisablesLink = true` in `BepInEx/config/com.spear.seapower.cfg`.

## In-Game Screenshots

> **[Screenshot Placeholder]** *Equipment Diagnostics panel showing a repaired air-search radar listed as `Off` (not `Inoperable`) while `SPEAR simulation` has already stepped back up to `2/3` intact.*
<!-- Future screenshot: cec-repair-off-vs-inoperable.png -->

> **[Screenshot Placeholder]** *Full `3/3` recovery showing `+0 s` delay and restored `Tier1` cooperative role with no manual reload required.*
<!-- Future screenshot: cec-repair-full-recovery.png -->

---

[← Back to CEC Overview](CEC) · [Wiki Home](Home) · [Technical Reference](https://github.com/lynhan4530/SPEAR/blob/main/docs/internal/CEC/MODULE_DAMAGE_DISCOVERY.md)
