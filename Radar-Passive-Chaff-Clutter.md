# Passive Chaff Clutter & CW Illuminator Shadowing

Models passive chaff clouds (`SRBOC`, `PK-10`, `MASS`, `726-4`, aircraft dipole bundles) as physical 3D RF obstacles that affect **both friendly and enemy radars**—creating real-world self-blinding trade-offs for search radars and X-band fire-control illuminators while keeping active RF repeaters (`Nulka`) completely free of passive clutter.

## Why This Exists (What Vanilla *Sea Power* Does)

In vanilla *Sea Power*, chaff clouds only interact with incoming missiles through a spoof probability check. Friendly and enemy search radars, fire-control trackers, and CW illuminators see straight through dense walls of resonant metal dipoles with zero backscatter clutter and zero beam attenuation.

## How It Works in the Real World

Naval and airborne chaff rockets disperse millions of tuned metal-coated dipoles suspended in the air. Radar waves do not care whose ship fired the chaff:
1. **3D Elevation Geometry (Own-Ship vs. Escort):** A fresh chaff cloud blooming `~100 m` off your own beam rises `~80–120 m` above the sea. From your own mast (`~25 m` high), that nearby cloud spans **`~8.5°` up to `~43.5°` in elevation**—meaning it can even shadow high-altitude aircraft along that bearing! From an escort `2 km` away, the same cloud spans only `~0.4°–2.7°`, affecting low sea-skimmers and ships while leaving high-altitude aircraft completely clear.
2. **Frequency Band Sensitivity:** Naval self-defense chaff is cut primarily to resonate in **X and Ku bands (8–18 GHz)**—the bands used by anti-ship missile seekers and CW fire-control illuminators (`AN/SPG-62`, `STIR`, `MR-90`). Lower-frequency S-, L-, and UHF-band air-search radars penetrate X-band chaff far more easily.
3. **Doppler vs. Path Attenuation:** Modern Pulse-Doppler and AESA radars (`AN/SPY-1`, `SPY-6`) reject most backscatter from fast targets moving away from the drifting cloud's wind speed, **but** they still lose range against slow ships, hovering helicopters, or perpendicular-beaming aircraft matching the wind drift—and **Doppler cannot cancel physical path attenuation** when shooting right through a dense bloom.
4. **CW Illuminator Self-Shadowing:** Even when an Aegis cruiser's S-band `AN/SPY-1` sees cleanly past own-ship chaff, its slaved **X-band `AN/SPG-62` CW illuminator** suffers one-way beam loss when illuminating a target through a fresh own-ship bloom.
5. **Active RF Decoys Are Not Chaff Walls:** Hovering electronic repeaters (`Nulka`, `Sealem`, `C-GEM`) transmit targeted RF signals toward missile seekers—they contain no dipole cloud and create **zero** radar clutter or illuminator shadowing.

## The Math Behind It

Parameters marked **`[Gameplay Estimate]`** are calibrated to open-source naval radar and chaff dipole physics.

### 1. Resonant Band Coupling Weights `[Gameplay Estimate]`

| Radar / Illuminator Band | Dipole Coupling Weight |
| --- | ---: |
| **X, Ku, K, Ka** | `1.00` |
| **C** | `0.55` |
| **S** | `0.30` |
| **L** | `0.10` |
| **UHF / VHF** | `0.04` |

### 2. Doppler Rejection vs. Live Cloud Wind Drift

Backscatter clutter compares the target's radial velocity against the **live wind-drifting cloud velocity**:

```math
\Delta v_r = \left|v_{r,\text{target}} - v_{r,\text{cloud}}\right|
```

- **Non-Coherent Pulse:** `1.00×` clutter (no Doppler rejection — heavily degraded in sector).
- **MTI:** `~0.30×` outside `±30 kt` of cloud drift; full clutter inside.
- **Early Pulse-Doppler:** `~0.12×` outside `±25 kt` of cloud drift; full clutter inside.
- **Modern Digital PD / AESA:** `~0.04×` outside `±20 kt` of cloud drift; full clutter inside.

### 3. Radar Range & Illuminator Attenuation

Passive chaff combines additively into the radar noise/clutter/jamming power sum alongside two-way physical path loss (`atten_2way,dB`):

```math
R_{\text{with chaff}} = R_{\text{ncj}} \cdot \left(1 + \frac{C_{\text{chaff}}}{N}\right)^{-1/4} \cdot 10^{-\text{atten}_{\text{2way,dB}} / 40}
```

- **STC Near-Range Taper:** Applies a realistic cubic Sensitivity Time Control standoff rolloff so nearby low-band escorts (e.g., UHF radar at `~1.2 km`) lose `< 4%` instead of suffering infinite `1/R^4` self-blinding.
- **One-Way CW Illuminator Path Loss:** Evaluates exact 3D chord intersection along the `illuminator → target` beam (`0.3–1.0 dB` one-way through a single sparse bloom; `2–5+ dB` through fresh dense salvos `[Gameplay Estimate]`), paired with a `3.0 s` soft-drop hysteresis so marginal beams do not snap-drop on a single frame.

### Worked Example: Own-Ship Mast vs. Escort Elevation Cone
Suppose a ship with a `25 m` radar mast fires SRBOC chaff blooming at `h_c = 80 m` altitude (`r_v = 40 m`, cloud top `120 m`):
- **Own-ship (`100 m` away):** Top angle is $`\arctan\!\left(\frac{120 - 25}{100}\right) = \mathbf{43.5^\circ}`$. An aircraft at `10,000 m` altitude and `15 km` range sits at $\mathbf{33.6^\circ}$ elevation—squarely **inside** the bloom's vertical cone, causing X-band illuminator shadowing (`Illum -X.XdB`).
- **Escort (`2,000 m` away):** Top angle collapses to $`\arctan\!\left(\frac{120 - 25}{2000}\right) = \mathbf{2.7^\circ}`$. The high-altitude aircraft at `33.6°` clears completely overhead, while a sea-skimming missile along the same bearing still crosses the cloud!

## What to Expect In-Game

- **Think before spamming chaff while guiding SAMs:** Firing heavy SRBOC salvos straight up the bearing of an active SARH engagement can degrade your own X-band FCR and CW illuminator (`[CHAFF x0.XX -X.XdB]` in `Ctrl+Shift+F6` and `Illum -X.XdB` in `Ctrl+Shift+F7`).
- **Legacy pulse ships suffer much more than Aegis/AESA:** Older X-band pulse radars (like `SPS-10` or `SPQ-9`) lose substantial range looking through fresh chaff, while S-band PD radars (`SPY-1`) stay much cleaner against fast closing threats unless the target beams into the cloud's drift speed.
- **`Nulka` keeps your radars clean:** Launching active RF repeaters increments `Active Clouds` in `Ctrl+Shift+F7` while keeping `passive=0`—zero search-radar blinding and zero illuminator attenuation.
- **Toggle:** Controlled under `[Radar.Propagation] EnableChaffClutter = true` in `BepInEx/config/com.spear.seapower.cfg`.

## In-Game Screenshots

> **[Screenshot Placeholder]** *`Ctrl+Shift+F6` (Radar Diagnostics) showing `clouds=4` and `[CHAFF x0.44 -0.5dB]` degradation on an X-band radar looking through fresh SRBOC chaff.*
<!-- Future screenshot: radar-passive-chaff-overlay.png -->

> **[Screenshot Placeholder]** *`Ctrl+Shift+F7` (Seeker Diagnostics) showing `passive=4` and `Illum -0.4dB` on an in-flight `SM-2` guided by an `AN/SPG-62` through own-ship chaff.*
<!-- Future screenshot: seeker-cw-illuminator-chaff-loss.png -->

---

[← Back to Radar Overview](Radar) · [Physical Chaff vs. Seekers](Seeker-Physical-Chaff) · [Wiki Home](Home) · [Technical Reference](https://github.com/lynhan4530/SPEAR/blob/main/docs/internal/Radar/PHASE_4_CHAFF_CLUTTER.md)
