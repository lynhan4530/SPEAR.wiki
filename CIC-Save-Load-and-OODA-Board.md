# Save/Load Persistence & Live OODA Board

Ensures your ships' Combat Information Centers never suffer "save-reload amnesia", surfaces live surface/subsurface/torpedo evaluations and cross-pillar status badges right inside *Sea Power*'s native **Engagement Board**, and cleanly honors your chosen **OODA Loop** realism difficulty setting.

## Why This Exists (What Vanilla *Sea Power* Does)

In vanilla *Sea Power* with OODA enabled:
- **Save/load amnesia:** Saving mid-battle and reloading wipes evaluated contact memory and resets every in-progress orient countdown back to `0 s`—causing your entire air defense network to stall right as missiles arrive.
- **Invisible surface workload & link degradation:** Vanilla's Engagement Board only shows air-lane tracks and static authored datalink labels, giving players no feedback on surface/subsurface orient progress, CEC radar-damage step-downs, or Compass Call EW C2 jamming.

## How It Works in the Real World

A ship's tactical plot and workup state are continuous—saving your game should freeze time, not erase every track off the CIC plotting table. At the same time, CIC officers need immediate at-a-glance status on whether their datalink is healthy, damaged, or jammed, and which surface or torpedo contacts are currently being worked up.

## The Math Behind It

### 1. Locale-Invariant Elapsed-Age Save Persistence
When you save a mission, SPEAR encodes each unit's live CIC state directly inside its standard unit section in the save `.ini` using **locale-invariant elapsed ages** (seconds since evaluation or elapsed progress):
- **Air lane:** Already-processed contacts, automatic-only flags, own contact memory, and active air orient queue progress.
- **Surface / subsurface lane:** Oriented surface/sub/torpedo contacts, `300 s` own-history memory, and active surface queue progress.
- **Deferred post-load resolution:** After loading a save, contacts resolve cleanly once all units finish spawning—and all state resets automatically on scene unload or mission switch so stale contacts never bleed between missions.
- **Uninstall-safe saves:** Because vanilla *Sea Power* ignores unknown INI keys inside unit sections, saves created with SPEAR remain safe even if you later disable `[CIC]`.

### 2. Native Engagement Board Live Readout
SPEAR extends the native **Engagement Board** header and orient lane directly (no extra popup window required):
- **Header link status:** Displays live CEC-driven tier plus `[CEC Reduced]`, `[CEC Heavy Damage]`, or `[CEC Offline]` when damaged, `[EW C2 Light/Heavy/Isolated/Relieved X.XX]` when jammed, and `| Surface: X eval, Y queued` whenever surface/sub/torpedo tracks are being worked up.
- **Visible non-air cards:** Active and queued surface/subsurface/torpedo contacts appear directly inside the **Orient** lane with live countdown progress bars tagged **`SURFACE`**, **`SUB`**, or **`TORPEDO`**, without altering the air track count.

### Worked Example: Mid-Raid Save & Reload
1. Your `Ticonderoga` has already evaluated 4 incoming bombers and is `2.5 s` into a `4.3 s` orient on an inbound missile while `| Surface: 2 eval, 1 queued` is evaluating 3 enemy destroyers.
2. You **Save** and **Reload** the mission.
3. All 4 bombers stay immediately **Evaluated** (zero sky wipe), the inbound missile resumes at `~2.5 s` instead of restarting from `0 s`, and your surface cards pick up right where they left off.

## What to Expect In-Game

- **Honors your Realism setting:** Go to **Settings → Realism → OODA Loop** (`Full` / `Half` / `Quarter` / `Off`). SPEAR CIC scales cleanly with your setting and steps aside completely when set to `Off` (no orient delays, no `| Surface:` badge).
- **Note on vanilla "Restart Mission":** In vanilla *Sea Power*, clicking *Restart Mission* after loading a save reloads that save file rather than the original scenario start. To restart from `00:00`, load the mission fresh from the mission menu.
- **Enable/disable:** Toggle `[CIC] Enabled` in **F10 → SPEAR** (**Ctrl+Shift+F8**) or `BepInEx/config/com.spear.seapower.cfg` (changes apply on restart).

## In-Game Screenshots

> **[Screenshot Placeholder]** *Native Engagement Board showing live `SURFACE` orient cards with progress bars, `| Surface: 2 eval, 1 queued`, and `[EW C2 Heavy 0.82]` status badge.*
<!-- Future screenshot: cic-engagement-board-surface-cards.png -->

---

[← Back to CIC Overview](CIC) · [Datalink Tiers & Battle Damage](CIC-Datalink-Tiers-and-Battle-Damage) · [Wiki Home](Home) · [Technical Reference](https://github.com/lynhan4530/SPEAR/blob/main/docs/internal/CIC/README.md)
