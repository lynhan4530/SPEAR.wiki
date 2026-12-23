# Airborne EW Power, 3D Cones & Cooperative Tactics

Adds real-world flight physics to electronic attack aircraft—ram-air turbine speed scaling, fuel drag, shared fighter electrical buses, altitude cooling, 3D elevation cones of silence, bank masking, multi-beam AESA splits, Racetrack Orbits, and Shot Caller coordination.

## Why This Exists (What Vanilla *Sea Power* Does)

In vanilla *Sea Power*, airborne jamming pods behave like magical floating batteries:

- **Zero flight or power trade-offs:** Pods deliver full power at stall speed, add no aerodynamic drag or fuel burn, never compete with a fighter's nose radar for power or cooling, and ignore air temperature at altitude.
- **Flat 2D cylinders:** Jamming covers every elevation angle equally—there is no overhead or underbelly cone of silence, no wing-bank shadowing during hard turns, and no difference between a wide 2D fan beam and a tight 3D pencil beam.
- **No multi-beam splitting or orbits:** Modern AESA pods cannot divide beams across multiple threats, and standoff aircraft fly awkward circular holds with no altitude stagger or band deconfliction.

## How It Works in the Real World

Real airborne electronic attack crews constantly juggle **airspeed, fuel, heat, and geometry**:

- **Ram Air Turbine (RAT) pods:** External pods on aircraft like the `EA-6B` and `EA-18G` spin tiny front-mounted propellers to generate electricity. Flying faster spins the turbine harder for full jamming power—at the cost of extra drag and fuel burn, especially in high-power Surge. Internal-generator aircraft (`EC-130H`, `EA-37B`) don't depend on pod airflow for power and pay less drag penalty.
- **Shared electrical buses & altitude cooling:** On tactical fighters, running the nose radar alongside jamming pods shares cooling and electrical headroom—silencing the nose radar (**Quiet Jamming**) cuts heat and frees capacity. Thin cold air above **25,000 ft** cools pods much faster than warm sea-level air.
- **3D cones & bank masking:** Ship and pod antennas cannot radiate straight overhead or straight down (the **cone of silence**). Rolling hard past **35°** shadows an external pod behind the aircraft's metal fuselage until the jet levels back out on a broadside racetrack leg.
- **Multi-beam AESA & Shot Caller:** Modern **Next Generation Jammer (NGJ)** AESA pods can steer up to **3** beams at separate bearings simultaneously—splitting finite power across them. In groups, a **Shot Caller** automatically assigns uncovered threats and keeps ships' bands separated to avoid friendly backlobe interference.

## The Math Behind It

### 1. Pod Power, Fuel Drag & Cooling

All power, drag, and cooling curves are calibrated **Gameplay Estimate** tuning values:

| Airspeed (RAT Pods) | Output Multiplier | Note |
| --- | ---: | --- |
| **≤ 180 kt** | `0.75×` | Slow loiter starved of airflow |
| **180–240 kt** | `0.75×–0.85×` | Ramping turbine output |
| **240–350 kt** | `0.85×–1.00×` | Climbing toward full rated power |
| **≥ 350 kt** | `1.00×` | Full rated output *(internal gen is always `1.00×`)* |

- **Pod modes:** **Eco Loiter** scales output to **`0.65×`** to extend on-station time.
- **Fuel drag penalty:**

| Pod Power Source | Eco Loiter | Normal Jamming | Jammer Surge |
| --- | ---: | ---: | ---: |
| **External RAT Pod** | **+3%** | **+8–12%** | **+22–25%** |
| **Internal Generator** | **+2%** | **+4%** | **+12%** |

- **Shared fighter bus:** Leaving the nose radar **ON** while jamming applies **`1.25×` heat / `0.90×` cooling** and caps radar posture from **Burn-Through → Balanced**. Turning the nose radar **OFF** (**Quiet Jamming**) shifts thermal performance to **`0.85×` heat / `1.15×` cooling**.
- **Altitude cooling:** **≥ 25,000 ft** gives **`0.75×` heat / `1.25×` cooling**; **≤ 5,000 ft** gives **`1.15×` heat / `0.90×` cooling**.

### 2. 3D Elevation Cones & Bank Masking

- **Depression cone of silence:**
  - *Standard pods/ships:* `0 dB` out to **40°**, fading to **−18 dB** at **70°**, and **−20 dB** beyond.
  - *AESA pods/arrays:* `0 dB` out to **60°**, fading to **−14 dB** at **80°** and beyond.
- **Vertical beamwidth:** Classic 2D fan beams span **`10°–20°`** half-elevation; 3D pencil beams stay tight at **`0.5°–8°`**.
- **Wing-bank masking** *(activates above **35°** roll)*:
  - *Standard single/asymmetric pod:* **−6 dB** at **60°** roll → **−12 dB** at **85°+**.
  - *Dual-pod AESA:* **−3 dB** at **60°** roll → **−6 dB** at **85°+**.

### 3. Multi-Beam AESA Split

In **`Auto Split`** mode, a **`MultiBeamAESA`** pod can divide its transmitter across up to **3** simultaneous beams (`M`). Power per beam scales by:

```math
\text{powerPerBeam} = M^{-1.4}
```

| Active Beams (`M`) | Power per Beam | Fraction of Single-Beam Peak |
| ---: | ---: | ---: |
| **1** | `1.000×` | **100.0%** |
| **2** | `0.379×` | **37.9%** |
| **3** | `0.215×` | **21.5%** |

### 4. Racetrack Orbits & Shot Caller Rules

- **Racetrack orbit sizes:** **`Tight` `12 × 4 nmi`**, **`Standard` `20 × 5 nmi`**, **`Wide` `35 × 8 nmi`**.
- **Orbit modes:** **`Trail`** or **`CounterRotate`** (with **±2,000 ft** altitude stagger for safety), anchored via **`FollowCarrier`**, **`Standoff`**, or **`FixedMapPoint`**. Standard cruise maintains **≥ 355 kt** so RAT pods stay at full power.
- **Shot Caller deconfliction:** Splits uncovered threats separated by **≥ 15°**, and keeps shipboard backlobe EMI (**≤ 3.5 nmi**) separated by band (**S-Band** outer screen / **X-Band** inner defense).

### Worked Examples

**A. `MultiBeamAESA` power splitting (`1` vs `2` vs `3` beams):**

- Pointing all energy down **1** corridor delivers **`100%`** peak jamming power per target.
- Splitting across **2** threats drops each beam to $`2^{-1.4} \approx \mathbf{37.9\%}`$ (still strong, while leaving 1 beam free).
- Splitting across **3** threats drops each beam to $`3^{-1.4} \approx \mathbf{21.5\%}`$—useful for wide suppression against legacy radars, but much weaker against modern AESAs.

**B. `EA-18G` Growler at `200 kt` vs. `360 kt`:**

- Loitering slowly at **200 kt** (1/3 of the way between `180` and `240 kt`) drops RAT output to $0.75 + \frac{20}{60}(0.85 - 0.75) \approx \mathbf{0.783\times}$ (**78.3%** power).
- Accelerating onto a **`360 kt`** racetrack cruise leg (above `350 kt`) restores full **`1.00×`** (**100%**) rated power—and flying at **28,000 ft** adds **`0.75×` heat / `1.25×` cooling** so Surge stays cooler far longer.

## What to Expect In-Game

- **Fly fast, high, and broadside:** Keeping your `EA-18G` or `EA-6B` on a **≥ 355 kt** Racetrack Orbit above **25,000 ft** keeps full RAT power, avoids fuselage bank masking on long straight legs, and stretches thermal endurance.
- **Use Quiet Jamming on fighters:** Leaving a fighter's nose radar ON burns extra heat and locks out Burn-Through. Silencing it frees cooling headroom for the pods.
- **Player Priority always wins:** Manual adjustments override **Shot Caller** immediately until you click **Return to Shot Caller**.
- **Exact controls:**
  - Select a friendly EW aircraft → **Radio Routine → Electronic Warfare** for **Pod Strategy** (**`Auto Split`**, **`Full Corridor`**, **`Eco Loiter`**), **Quiet Jamming**, **Shot Caller**, and **`3D Profile`**.
  - **Right-click** an EW aircraft → **`Racetrack Orbit ▸`** to set orbit size, spacing, and anchor (`FollowCarrier` / `Standoff` / `FixedMapPoint`).
  - Toggle **`Alt+E`** (or bottom-right **`EW`**) to view corridors on the map; click **`3D Profile`** to inspect elevation cones and cones of silence.
- **Edge case:** Internal-generator aircraft (`EC-130H`, `EA-37B`) maintain `1.00×` output regardless of airspeed, so you can throttle back for endurance without losing jamming power.

## In-Game Screenshots

> **[Screenshot Placeholder]** *The `3D Profile` window alongside an airborne `EA-18G`, showing its elevation jamming fan, overhead/underbelly cone of silence, and current altitude cooling modifier.*
<!-- Future screenshot: ew-3d-profile-elevation-cone.png -->

> **[Screenshot Placeholder]** *Tactical map showing two Growlers flying a `Standard 20 × 5 nmi` `CounterRotate` Racetrack Orbit with `±2,000 ft` altitude stagger and `Shot Caller` splitting two separate threat bearings.*
<!-- Future screenshot: ew-racetrack-orbit-shot-caller.png -->

---

[← Back to DynamicEW Overview](DynamicEW) · [Wiki Home](Home) · [Technical Reference](https://github.com/lynhan4530/SPEAR/blob/main/docs/internal/EW/Standalone/Task/PHASE_5_Airborne_EW_Power_And_3D_Jamming.md)
