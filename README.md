# Parsec Chronicles 3D · Build 134

A single-file, fully offline 3D space-combat game. Fly 42 procedural starfighters across 500 missions and 10 sectors — command tactical fleet battles, unlimited Free Hunts, recon sorties, escort convoys, and boss duels across four playable perspectives.

**▶ Play in your browser:** https://monav26.github.io/parsec-3d/

No install, no network needed at runtime — everything (three.js, fonts, procedural textures, shaders, Web Audio music & SFX) is bundled into one self-contained `index.html`. Works on desktop and mobile.

![Parsec Chronicles 3D Orbital Showcase](screenshots/splash.png)

## What's New & Highlights
- **Four Perspectives, One Game.** Switch seamlessly between **Diorama** (default tilt-shift tabletop), **Cockpit** (press **B** — true 3D flight volume with full vertical pitch loops, rotating holographic pitch ladder & artificial horizon, bank-angle arc, top-center heading compass with target bearing caret, integrated Throttle/Target MFDs, dynamic speed/afterburner FOV kick, and peripheral speed streaks), **Tail / Chase** camera (floating or fixed chase cam with pitch-coupled elevation, lateral bank sweep, projected 3D forward boresight reticle, true 3D tactical target brackets with range readouts, and telemetry card), and **Classic 2D** fallback.
- **Reciprocal HRC Radiance GI.** Constant-time WebGL2 **Reciprocal Holographic Radiance Cascades** (`128×128` 4-quadrant ping-pong solver, toggleable in **Systems → Optics**) turn every laser beam, plasma bolt, explosion, thruster, station core, and black-hole accretion disc into a real-time shadow-casting area light with calibrated High 3D bloom, atmospheric scattering (Diorama Clear/Storm/Fog), and capped hull/asteroid bounce lighting across all 3D views.
- **42 Playable Starfighters & 4 Airframe Families.** Three classes (**Scout**, **Fighter**, **Defender**) across five tiers (Mk I–V) and four procedural 3D/2D airframe families: classic deltas, forward-swept/cranked-delta/canards, gull-wing/twin-boom/gunships, and stealth flying-wing/X-foil/hammerhead hulls with 1–5 engine nozzles.
- **Mode-Unlocked Cosmetics & Custom Color Studio.** Customize **12 Hull Materials** (Alloy, Matte Stealth, Brushed Steel, Carbon Weave, Hex Armor, Hazard Stripes, Tiger Camo, Digital Camo, Chrome Mirror, Nebula Pearl, Solar Circuit, Void Crystal), **11 Per-Engine Styled Trails** (Ion, Twin Ribbon, Pulse Rings, Spark Shower, Plasma Smoke, Warp Chevron, Ghost Stealth, Solar Flare, Lightning Arc, Starlight, Prism rainbow), and **10 Trim Materials** (Painted, Gunmetal, Chrome, Carbon, Riveted Armor, Caution Stripe, Neon Edge, Pulse Circuit, Gilded Foil, Holo Foil) — paired with custom `<input type="color">` pickers, quick palettes, and Trim `Auto`.
- **9 Game Modes & Dynamic Space Hazards.** Battle, Escort, Hunted, Defend, Total War, Boss (sector captains with charging volley phases), **Unlimited Free Hunt** (endless waves, 3s Home Station respawns while your station stands, Last Stand once the station falls, and Pause → End hunt & bank), **Recon** (daily contracts with up to 6 relay nodes, detection meter, and minimap radar blips), and **Practice Range + Flight School**. Survive **Clear**, **Dust Fog** (radar sweep), and **Ion Storm** (EMP lightning strikes) weather alongside **Black Holes** (accretion discs + gravity capture), radiation zones, drifting asteroids, and derelict ambushes.
- **Squadron Deployment & Per-Difficulty Careers.** Cadet, Pilot, and Ace maintain separate progress, ship/upgrade unlocks, and credit wallets across 10 upgrade tracks (Weapons, Hull, Engines, Capacitor, Targeting, Fire Arc, Squadron, Home Station, Wing Size, Singularity Charges), 4 per-hull Ship Mods, 6 Weapon Mods, and Daily Contracts. Choose how many healthy wingmates to deploy from the Hangar (`None` / Solo up to `6`), keeping un-deployed ships in `HOLD` and carrying over damage/memorials.
- **Full Arsenal & Station Sub-Targeting.** Six progressive weapons (**Laser** pulse + charged heavy beam, **Vulcan** auto-fire, **Ion** slow, **Plasma** burn, **Homing Missiles**, and **Singularity Launcher** with carry-over magazine + `+1` overcharge), **Flak** countermeasures, **Flares (7)**, **Overcharge (8)**, **Brace**, **Barrel Roll**, and **Station Sub-Targeting (T)** for turrets and shield generators.
- **Streamlined 4-Tab Command UI, 3 UI Themes & Lighting Studio.** Single unified top command bar (**Hangar · Missions · Workshop · Deeds**, plus compact Pilot switch, Credits, one-click **Cyan / Green / Red** UI theme toggle, `⚙` Systems, `?` Manual, and Fullscreen icons), combined **Missions** (Sector Map, Daily Contracts, `∞ Free Hunt`, `◎ Practice`) and **Workshop** (Upgrades, Ships, Paint & Trails, Ship Mods, Weapon Mods) hubs, centered frameless true-scale 3D/2D Hangar Command Bay with live **Bay / Solar / Nebula / Void / Storm** preview lighting & atmosphere toggle, customizable Keyboard bindings, Xbox Gamepad, drag-and-drop Touch Layout Editor, per-difficulty Pilot Assist toggles (off by default on Ace), Color-Blind palettes (Deuteranopia, Protanopia, Tritanopia), High Contrast UI, English/Urdu language toggle, Deeds achievements, New Game+, and Photo Mode (**F9** clean view / **F10** PNG capture).

## Gallery

| Hangar Command Bay (3D) | Workshop · Paint & Trails Studio |
|---|---|
| ![Hangar Command Bay](screenshots/hangar.png) | ![Cosmetics Studio](screenshots/cosmetics.png) |

| Tail / Chase View (Recon + Black Hole) | Diorama Command View |
|---|---|
| ![Tail Chase View](screenshots/tail.png) | ![Diorama](screenshots/diorama.png) |

| Cockpit View |
|---|
| ![Cockpit flight](screenshots/cockpit.png) |

## Controls

### Diorama / Classic 2D (default)
| Key | Action |
|---|---|
| `W` / `S` | Thrust / reverse |
| `A` / `D` / Mouse | Steer toward cursor or turn left / right (toggle Mouse flight in Systems → Flight) |
| `R` / `F` | Climb / brace (halves incoming damage) |
| `Space` / Left-click | Fire (hold for charged Laser beam; clicking an enemy also locks it) |
| `1`–`6` / `C` / Wheel | Select or cycle weapon |
| `7` / `8` | Flares (spoil missiles) / Overcharge |
| `V` / `G` | Toggle Vulcan auto-fire / fire Flak |
| `Q` / Right-click / `Shift` | Afterburner / brake |
| `Z` / `X` | Barrel roll left / right |
| `E` / Click / `T` | Lock target / cycle station sub-target (turrets & shield generator) |
| `M` / `H` / `P` | Big tactical map / Flight Manual / Pause |
| `F9` / `F10` | Photo mode (clean HUD) / save PNG screenshot |
| `B` | Cycle view: Diorama → Cockpit → Tail (3D only) |

### Cockpit & Tail Views (3D only, press `B`)
| Key | Action |
|---|---|
| Mouse / `W`·`S`·`A`·`D` | Virtual flight-stick mouse pitch & yaw (Invert Y in Systems → Flight) or keyboard pitch/yaw (Cockpit allows full 360° vertical loops; keyboard-only works seamlessly anytime) |
| `R` / `F` / `Shift+Wheel` | Throttle up / down |
| `Q` / Right-click / `Shift` | Afterburner / brake |
| `Space` / Left-click / `Z` / `X` | Fire / Barrel roll (rolls upright if inverted in Cockpit) |
| `B` | Cycle view: Cockpit → Tail → Diorama |

On touch devices: a customizable floating/fixed stick steers or pitches/yaws, a **throttle lever** appears in Cockpit/Tail views, and buttons can be dragged, mirrored, scaled, or auto-hidden when Pilot Assist is active.

