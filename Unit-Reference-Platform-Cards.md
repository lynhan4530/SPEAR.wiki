# Platform Stat Cards & Loadout-Reactive Signatures

## Why This Exists (What Vanilla *Sea Power* Does)

Vanilla *Sea Power*'s Unit Reference lists basic displacement, length, beam, speed, range, and mounted sensors/weapons, but gives players **no visibility** into how modern realism mechanics treat a ship, submarine, or aircraft:

- You cannot tell a stealth airframe's radar cross-section (`m²`) from a conventional fighter, or see how hanging external fuel tanks and weapons under the wings changes it.
- You cannot see a ship's bow-vs-beam stealth reduction, infrared exhaust suppression, or mounted laser DIRCM suite.
- You cannot see a platform's cooperative datalink tier, network standards, airborne EW power bus, or CIC command-link capability.

SPEAR fills those gaps right inside the native Unit Reference card — dynamically updating whenever you switch an aircraft loadout.

## How It Works in the Real World

Real-world naval reference books (such as *Jane's Fighting Ships* and *All the World's Aircraft*) summarize a platform's survivability and networking posture alongside physical dimensions:

- **Radar signature (RCS)** is shaped by airframe/hull geometry and drastically increased by external pylons, fuel tanks, and non-stealth weapons.
- **Infrared signature** depends on engine shielding, afterburners, turboprop vs. jet propulsion, helicopter exhaust suppressors, and naval hull/plant design (plus active DIRCM turrets).
- **Datalinks and EW suites** determine whether a ship or aircraft can shoot on third-party tracks, relay contacts, power standoff jamming pods, or automatically cue missile launch warnings.

## The Math Behind It

SPEAR reads the same live catalogs used during combat rather than inventing separate reference numbers:

- **Aircraft RCS (`m²`):** Starts from the airframe's clean nose and broadside baseline (`m²`) and adds external store deltas (`Nose` and `Beam`) for every resolved external store in the selected loadout:

  ```math
  \text{RCS}_{\text{loaded}} = \text{RCS}_{\text{clean}} + \sum_{i} \text{StoreRCS}_i \times \text{Qty}_i
  ```

  For stealth airframes carrying internal-bay ordnance, only external tanks and pods are added to the clean baseline.
- **Surface vessel & submarine RCS (`m²`):** Shows broadside beam RCS and bow RCS (applying SPEAR's curated bow-to-beam ratio when hull areas are missing or unrealistically equal in vanilla data).
- **Capability tiers:**
  - *Very Low-Observable:* `≤ 0.005 m²`
  - *Low-Observable:* `≤ 0.02 m²` (or stealth airframe)
  - *Reduced RCS:* `≤ 0.5 m²`
  - *Standard Fighter:* `≤ 3.0 m²`
  - *Medium Airframe:* `≤ 12.0 m²`
  - *Large Airframe:* `> 12.0 m²`

**Worked Example:** A standard fighter with a `1.5 m²` clean nose and `4.0 m²` clean beam switches to a strike loadout carrying 6 external stores adding `+1.0 m²` nose and `+2.0 m²` beam. The card immediately updates to `Standard Fighter · Nose ~2.5 m² / Beam ~6.0 m² (clean 1.5 m², +6 stores)`.

## What to Expect In-Game

When you open the **Unit Reference** for a ship, submarine, aircraft, or helicopter, SPEAR adds seamless native-style rows:

- **RCS Class:** Stealth tier plus nose/bow and beam `m²` values (updates live when you switch the aircraft loadout dropdown).
- **IR Signature:** Thermal suppression class (e.g., *Low (5th-Gen Suppressed)*, *Ultra-Low (Dorsal Shielded)*, *Suppressed (HIRSS Exhaust)*, *Low Exhaust (Nuclear/Electric)*) plus any fitted DIRCM suite name.
- **Datalink:** Cooperative tier, network standards (`CEC`, `Link 16`, `Link 11`, `MADL`, `IFDL`, `JSIDLS`, `Fort-TVM`, etc.), and `Gateway` tag when applicable.
- **EW Suite:** Heavy/tactical EA power bus, C2/comms attack capability, or MAWS/DIRCM cueing when fitted.
- **CIC Link:** Effective command-link role (`Cooperative`, `Automated C2`, `Track Relay`, `Receive-Only`, or `Local CIC Only`).

Inactive or standalone-yielded modules omit their rows cleanly. You can toggle all Unit Reference enrichment on or off via **F10 → SPEAR** (**Ctrl+Shift+F8**).

## In-Game Screenshots

<!-- Screenshot placeholder: Unit Reference card for F-35 / F/A-18E showing clean vs loaded RCS Class delta, IR Signature, Datalink, EW Suite, and CIC Link -->
*Planned screenshot: Unit Reference card for a carrier fighter comparing clean vs. loaded external-store RCS, alongside a modern Aegis warship card.*

---

**Technical Reference:** [UNIT_REFERENCE.md](https://github.com/lynhan4530/SPEAR/blob/main/docs/internal/Shared/UNIT_REFERENCE.md)

[← Unit Reference Overview](Unit-Reference) · [Next: Weapon & Missile Guidance Templates →](Unit-Reference-Weapon-Templates)
