# External Stores & Loadouts

How you arm an aircraft matters as much as the jet itself. DynamicRCS replaces static spawn-time aircraft signatures with curated clean-airframe baselines plus live radar reflections for every external missile, bomb, pod, fuel tank, rack, and empty pylon still bolted to the wings.

## Why This Exists (What Vanilla *Sea Power* Does)

In vanilla *Sea Power*, an aircraft's radar cross-section is read once when the unit spawns and frozen for the entire sortie:

- **Firing or jettisoning changes nothing.** A fighter that drops four heavy bombs and two wing tanks carries that exact same radar signature home—or, if its base profile is stealthy, stays magically invisible.
- **Stealth "Beast Mode" is free.** An F-35C carrying four external JSM cruise missiles or JDAMs keeps its clean `0.001 m²` stealth value, letting it fly right up to enemy air defenses as if nothing were hanging under the wings.
- **Clean legacy fighters stay bloated.** An F-15C tagged `RCS = 50` in vanilla stays `50 m²` even completely slick with zero external stores.
- **Missing store entries become frigate-sized.** When a drop tank, pod, or rack lacks a `[SensorData] RCS` value, vanilla falls back to `Medium = 100 m²` — accidentally turning an unannotated fuel tank into a warship-sized radar blip.

DynamicRCS fixes all four problems: clean airframes use realistic bare-skin values, external gear adds physically plausible reflections, firing weapons removes their store contribution in real time, and unannotated hardware never defaults to `100 m²`.

## How It Works in the Real World

Stealth aircraft achieve microscopic radar returns by hiding engines, sensors, and weapons behind carefully aligned edges and internal bays. The moment you bolt a pylon and store onto the outside of a wing, you undo that geometry:

- **Corner reflectors:** Where a wing underside, vertical pylon, sway braces, and cylindrical store meet at roughly 90°, incoming radar waves bounce twice or three times straight back at the transmitting radar (dihedral and trihedral reflections).
- **Even stealth missiles glint externally:** Low-observable cruise missiles like `JSM`, `AGM-158`, and `LRASM` have shaped bodies, yet hanging them under an external wing still exposes non-stealth pylon hardware, adapters, and seam gaps.
- **Broadside shadowing:** From dead ahead, most under-wing stations sit side by side and are all visible to the radar. From the side (broadside), the fuselage physically masks opposite-wing stores, so extra missiles on the far wing add much less than the first store on the near side.
- **Empty pylons never vanish:** After you fire an external missile or drop a tank, the weapon is gone — reducing your signature — but the empty aluminum pylon and ejector rack stay bolted under the wing until you land.

## The Math Behind It

All baseline and store figures below are calibrated **Gameplay Estimates** aligned to *Sea Power*'s detection scale.

### 1. Clean Airframe Baselines

When an aircraft is completely clean, SPEAR uses its curated bare-skin signature (or a scaled fallback for unindexed Workshop fighters):

| Aircraft Class / Example | Clean Nose (`m²`) | Clean Broadside (`m²`) | Empty Pylon Pair (`m²`) |
| --- | ---: | ---: | ---: |
| `B-2` | `0.0005` | `0.003` | — |
| `B-21` | `0.0003` | `0.002` | — |
| `F-22` | `0.0003` | `0.005` | — |
| `F-35` | `0.001` | `0.015` | — |
| `J-20` | `0.0014` | `0.020` | — |
| `J-35` | `0.0012` | `0.016` | — |
| `Su-57` | `0.004` | `0.050` | — |
| 4.5-Gen Fighters | `0.50–1.00` | `2.8–4.0` | `0.30–0.35` |
| 4th-Gen Fighters | `1.2–5.0` | `4.5–16.0` | `0.30–0.45` |

For any **unindexed tactical fighter** whose vanilla profile sits in the `20–80 m²` range, SPEAR converts it to a realistic clean estimate:

```math
\sigma_{\text{clean, nose}} = \text{Clamp}(\sigma_{\min} \times 0.22, 1.2, 5.5)
```

```math
\sigma_{\text{clean, broad}} = \text{Clamp}(\sigma_{\max} \times 0.28, 4.0, 16.0)
```

For example, an unindexed fighter with vanilla `RCS = 50 m²` normalizes to a clean baseline of **`5.50 m²` nose** (`50 × 0.22 = 11.0`, clamped to `5.5`) and **`14.00 m²` broadside** (`50 × 0.28 = 14.0`).

### 2. External Store Signatures & Non-Stealth Station Floor

Each external item uses a Nose, Broadside, and Pylon/Cavity Floor estimate (**Gameplay Estimate**):

| Store Category | Nose (`m²`) | Broadside (`m²`) | Pylon / Cavity Floor (`m²`) |
| --- | ---: | ---: | ---: |
| `F-35` stealth gun pod | `0.015` | `0.06` | `0.01` |
| Drop tank | `0.35` | `1.25` | `0.20` |
| Targeting / ECM pods | `0.16–0.25` | `0.50–0.85` | `0.15–0.20` |
| `TER` / `MER` multiple racks | `0.20–0.30` | `0.60–0.90` | `0.18–0.25` |
| External LO cruise (`JSM`, `AGM-158`, `LRASM`) | `0.14–0.16` | `0.45–0.55` | `0.22–0.24` |
| IR AAM | `0.06–0.07` | `0.22–0.25` | `0.10` |
| MRAAM | `0.10–0.12` | `0.35–0.42` | `0.14–0.15` |
| `JDAM` (500–2000 lb) | `0.14–0.24` | `0.45–0.80` | `0.16–0.24` |

On non-stealth stations, each store's contribution cannot drop below its pylon/cavity hardware floor:

```math
\sigma_{\text{store, nose}} = \max(\text{Nose}, \text{Floor} \times 0.45)
```

```math
\sigma_{\text{store, broad}} = \max(\text{Broadside}, \text{Floor} \times 0.90)
```

### 3. Multi-Store Packing Weights & Empty Pylon Floor

Stores are sorted in descending order by broadside RCS so the largest reflectors set the anchor, then multiplied by packing weights that reflect frontal exposure vs. fuselage shadowing:

- **Nose weights:** `[1.0, 1.0, 0.85, 0.85, 0.72, ...]`
- **Broadside weights:** `[1.00, 0.25, 0.55, 0.20, 0.45, 0.20, ...]`

After weapons leave the rail, any remaining visible pylons still impose an **empty pylon floor** (**Gameplay Estimate**):

```math
\text{pairCount} = \max\left(1, \left\lfloor\frac{\text{visiblePylons} + 1}{2}\right\rfloor\right)
```

```math
\sigma_{\text{empty, broad}} = \left(\sum_{i=1}^{\text{pairCount}} w_i\right) \times \text{EmptyPylonPairRcs}, \qquad w = [0.70, 0.40, 0.30, \dots]
```

```math
\sigma_{\text{empty, nose}} = \sigma_{\text{empty, broad}} \times 0.35
```

The final external base takes `Max(emptyPylonFloor, loadedStores)` and blends from nose to broadside using `Max(tAz, 0.5 × tWing)`. Crucially, low-band radar scaling (`bandFactor`) applies **only** to the clean airframe — never to external stores or pylons.

### Worked Example: Clean F-35C vs. "Beast Mode" (4 External LO Cruise Missiles)

Suppose an F-35C (clean `0.001 m²` nose / `0.015 m²` broadside) flies nose-on with four external LO cruise missiles (using illustrative midpoint values `0.15 / 0.50 / 0.23 m²` from the `0.14–0.16 / 0.45–0.55 / 0.22–0.24` range):

1. **Per-store floor check:**
   - Nose: $`\max(0.15, 0.23 \times 0.45) = \max(0.15, 0.1035) = 0.150\ \text{m}^2`$
   - Broadside: $`\max(0.50, 0.23 \times 0.90) = \max(0.50, 0.207) = 0.500\ \text{m}^2`$
2. **Apply packing weights for 4 stores:**
   - Nose sum: $`0.150 \times (1.0 + 1.0 + 0.85 + 0.85) = 0.555\ \text{m}^2`$
   - Broadside sum: $`0.500 \times (1.00 + 0.25 + 0.55 + 0.20) = 1.000\ \text{m}^2`$
3. **Add clean F-35C baseline:**
   - Nose total: $`0.001 + 0.555 = 0.556\ \text{m}^2`$
   - Broadside total: $`0.015 + 1.000 = 1.015\ \text{m}^2`$
4. **Detection range jump (fourth-root law):**
   - Nose-on: $(0.556 / 0.001)^{0.25} = 556^{0.25} \approx \mathbf{4.86\times}$ **longer detection range**
   - Broadside: $(1.015 / 0.015)^{0.25} = 67.67^{0.25} \approx \mathbf{2.87\times}$ **longer detection range**

Even though each missile itself is low-observable, hanging four of them under the wings costs the F-35C nearly all of its frontal stealth advantage until they are launched.

By contrast, on a **4th-gen fighter** with 4 visible empty pylons (`0.35 m²` pair RCS from the `0.30–0.45` range), even after firing everything off the rails, the empty pylon floor leaves `pairCount = 2`, broadside `(0.70 + 0.40) × 0.35 = 0.385 m²`, and nose `0.385 × 0.35 = 0.135 m²`.

## What to Expect In-Game

- **Loadout choice is now a real stealth decision:** Fly internal-only F-35s and F-22s when sneaking past dense SAM rings, or accept a `~4.9×` frontal detection-range penalty for "Beast Mode" missile volume when air superiority is already won.
- **Dropping tanks actually pays off:** Jettisoning empty wing drop tanks before entering contested airspace immediately shrinks a fighter's radar footprint — leaving only the smaller residual pylon return.
- **Opt-in stealth exception for wingtip Sidewinders:** By default, `F35WingtipSidewinderStealthException = true` exempts F-35B/C aircraft carrying **only** wingtip `AIM-9` missiles, reflecting a deliberate gameplay compromise for standard self-defense CAP loadouts.
- **Live diagnostics:** Select any aircraft and press **`Ctrl+Shift+F9`** (or open **`F10 → SPEAR → Diagnostics`**) to watch clean baseline, store contribution, and pylon floor drop in real time as weapons release.
- **Config toggles** (`BepInEx/config/com.spear.seapower.cfg`):
  - `[RCS.Airframe] EnableCuratedCleanBaselines`
  - `[RCS.Stores] EnableExternalStoresRcs`
  - `[RCS.Stores] EnablePylonFloorRcs`
  - `[RCS.Stores] F35WingtipSidewinderStealthException`

## In-Game Screenshots

> **[Screenshot Placeholder]** *Side-by-side RCS Diagnostics overlay (`Ctrl+Shift+F9`) comparing a clean internal-only F-35C against a "Beast Mode" F-35C carrying four external JSM/JDAM stores, highlighting the jump in live nose/broadside RCS and empty pylon floor readout.*
<!-- Future screenshot: rcs-external-stores-f35-beast-mode.png -->

## Further Details

- **Scope note on non-stealth racks:** Small stores like IR AAMs still carry a `Floor × 0.45 / 0.90` hardware floor when hung on non-stealth wing pylons, preventing unrealistically tiny values from masking the mounting hardware.
- **Missing Workshop metadata:** Unannotated drop tanks, pods, and racks fall back to their classified store estimate rather than vanilla's `100 m²` default.

---

[← Back to DynamicRCS Overview](DynamicRCS) · [Wiki Home](Home) · [Technical Reference](https://github.com/lynhan4530/SPEAR/blob/main/docs/internal/RCS/Standalone/docs/kb/01_VISION_AND_PHYSICS_DOCTRINE.md)
