# 3D Aspect & Banking

DynamicRCS replaces *Sea Power*'s flat 1D angle curve with true three-dimensional radar geometry. Nose-on returns stay sharp and minimal, rear-aspect views pick up hot engine nozzles and exhaust cavities, and steep banks or climbs flash the aircraft's broad wing planform directly back at enemy radars.

## Why This Exists (What Vanilla *Sea Power* Does)

Vanilla *Sea Power* handles radar viewing angles with three major shortcuts:

- **Nose and tail are identical:** The game uses a flat symmetric formula (`1 - |angle - 90| / 90`), so staring straight up an aircraft's unshielded jet tailpipe returns the exact same value as its stealthy nosecone.
- **Banking is invisible:** A stealth fighter rolling `75°` into a hard turn exposes the entire flat underside or top surface of its wings — yet vanilla adds zero specular glint and treats it as if it were still flying perfectly level.
- **Fire-control radars cheat:** Vanilla's fire-control and detection queries frequently skip aspect checks altogether and assume the target's maximum broadside RCS from every direction, punishing players who carefully fly nose-on to stay hidden.

DynamicRCS computes full 3D nose/tail/elevation geometry and feeds realistic angle-aware signatures into fire-control checks as well.

## How It Works in the Real World

A fighter's radar signature varies dramatically across three dimensions:

- **Front (nose-on):** Radomes, S-duct engine inlets, and sharp chin edges deflect radar waves away from the source, producing the aircraft's smallest return.
- **Rear (tail-on):** Even well-shaped stealth jets must vent hot exhaust. Looking from behind exposes turbine cavities, nozzle edges, and less-shielded trailing structure — raising RCS above the nose baseline.
- **Steep bank, pitch, or overhead look-down:** When an aircraft banks past roughly `25°` (or a radar looks steeply down from above), the large flat upper or lower wing surface tilts perpendicular to the incoming radar beam. That produces a brief, bright **specular flash** — much like tilting a handheld mirror toward sunlight.

## The Math Behind It

All multiplier values below are calibrated **Gameplay Estimates**.

### 1. Azimuth & Rear-Aspect Tail Cavity

Using the unit vector pointing toward the observing radar (`dir`), SPEAR projects onto the aircraft's forward axis (`fwdDot = Dot(dir, forward)`):

```math
t_{\text{Az}} = 1 - |\text{fwdDot}|
```

When the radar is behind the aircraft (`fwdDot > 0`), the nose-end baseline blends smoothly upward toward the rear-aspect exhaust signature:

```math
\sigma_{\text{end}} = \text{Lerp}\!\left(\sigma_{\text{clean, nose}}, \sigma_{\text{clean, nose}} \times M_{\text{tail}}, \text{fwdDot}^2\right)
```

| Aircraft Class / Model | Tail Aspect Multiplier ($`M_{\text{tail}}`$) |
| --- | ---: |
| `B-21` | `1.10×` |
| `B-2` | `1.15×` |
| Large / support aircraft | `1.20×` |
| Helicopters | `1.25×` |
| `J-50` / `J-36` | `1.30×` |
| `F-22` | `1.45×` |
| `F-35` / `J-20` / `J-35` | `1.75×` |
| 4th / 4.5-Gen fighters *(default)* | `1.80×` |
| `Su-57` | `2.20×` |

### 2. Bank & Pitch Specular Glint

Next, SPEAR measures how steeply the radar sees the aircraft's upper or lower wing surface using `elevDeg = asin(|Dot(dir, up)|)`:

```math
u = \text{clamp}_{0,1}\!\left(\frac{\text{elevDeg} - 25}{75 - 25}\right)
```

```math
t_{\text{wing}} = u^2 \times (3 - 2u) \quad \text{(cubic smoothstep)}
```

```math
\text{cleanAspectT} = \max(t_{\text{Az}}, t_{\text{wing}})
```

```math
\sigma_{\text{clean, 3D}} = \text{Lerp}(\sigma_{\text{end}}, \sigma_{\text{clean, broad}}, \text{cleanAspectT}) \times \begin{cases} 1 + 0.25\,t_{\text{wing}} & \text{if } t_{\text{wing}} > 0 \\ 1 & \text{otherwise} \end{cases}
```

- Below **`25°`** elevation/bank, `tWing = 0` and only nose/beam/tail azimuth applies.
- Between **`25°`** and **`75°`**, the signature smoothly climbs toward broadside RCS while adding a specular planform boost.
- At **`75°`** or steeper, `tWing = 1.0`, giving the full broadside return **plus a `+25%` specular flash boost**.

### Worked Example: F-22 Across Nose, Tail, and Hard Turns

An F-22 has a clean nose RCS of **`0.0003 m²`**, a clean broadside RCS of **`0.005 m²`**, and a tail multiplier of **`1.45×`**:

| Viewing Geometry | Formula Result (`m²`) | Range vs. Nose-On |
| --- | ---: | ---: |
| Dead nose-on (`fwdDot = -1`, level) | `0.000300` | `1.00×` |
| Dead tail-on (`fwdDot = +1`, level) | `0.0003 × 1.45 = 0.000435` | `1.10×` |
| `50°` bank (`u = 0.5`, `tWing = 0.5`) | `(0.0003 + 0.0047 × 0.5) × 1.125 = 0.002981` | `1.78×` |
| Level broadside (`fwdDot = 0`, `elev = 0°`) | `0.005000` | `2.02×` |
| `75°` bank (`elev = 75°`, `tWing = 1.0`) | `0.005 × 1.25 = 0.006250` | **`2.14×`** |

When a clean F-22 rolls into a `75°` defensive break turn, its radar return jumps **20.8×** (`0.00625 / 0.0003`), more than **doubling (`2.14×`)** the enemy radar's detection range for the duration of the flash.

## What to Expect In-Game

- **Energy turns carry a detection cost:** Cranking a stealth jet hard across an AWACS or SAM radar's line of sight can briefly pop it onto the enemy air picture — fly smooth, shallow turns near threat rings.
- **Rear-aspect chases are slightly easier:** Pursuing aircraft looking into an enemy's exhaust see a higher signature than those meeting it head-on, especially on less-shrouded tailpipes like the `Su-57` (`2.20×`).
- **Nose-on approaches work against FCRs:** With fire-control aspect realism enabled, enemy fire-control radars no longer automatically assume broadside RCS when you approach cleanly bow-on or nose-on.
- **Live diagnostics:** Open **`Ctrl+Shift+F9`** to monitor live azimuth, elevation glint, and clean 3D RCS as a jet banks through turns.
- **Config toggles** (`BepInEx/config/com.spear.seapower.cfg`):
  - `[RCS.Aspect] Enable3DAspectAndBankGlint`
  - `[RCS.Aspect] BankGlintStartDegrees` (default `25.0`)
  - `[RCS.Aspect] TailAspectMultiplier` (default `1.8` fallback)
  - `[RCS.FireControl] EnableFcrAspectRealism`

## In-Game Screenshots

> **[Screenshot Placeholder]** *An F-22 rolling into a steep 75° bank with the RCS Diagnostics overlay (`Ctrl+Shift+F9`) open, contrasting its level nose-on signature (`0.0003 m²`) against the live banking specular spike (`0.00625 m²`).*
<!-- Future screenshot: rcs-3d-aspect-f22-bank-glint.png -->

---

[← Back to DynamicRCS Overview](DynamicRCS) · [Wiki Home](Home) · [Technical Reference](https://github.com/lynhan4530/SPEAR/blob/main/docs/internal/RCS/Standalone/docs/kb/02_GAME_ENGINE_RCS_REFERENCE.md)
