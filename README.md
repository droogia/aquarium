# Aquarium

A virtual planted aquarium that runs in the browser: a nature-aquarium style tank with stones, spiderwood, live plants and schooling fish, all in a single HTML file.

**Version:** v0.7

**Live:** https://droogia.github.io/aquarium/

## Running it

- Open the live page at https://droogia.github.io/aquarium/, or open `index.html` in a modern browser (Chrome, Edge or Firefox).
- It needs an internet connection the first time, because Three.js is loaded from the jsDelivr CDN.
- Everything else (stones, wood, plants, fish, textures) is generated in code when the page loads.

## Controls

| Key / action | Effect |
|---|---|
| H | Show / hide the panel |
| F | Fullscreen |
| Click the glass | Taps the glass and startles nearby fish |
| Mouse movement | Slight parallax (can be turned off) |

The panel fades out after a few seconds without mouse movement, and the cursor hides.

## Quality presets

Pick a preset from the panel; the page reloads with the new setting. You can also add it to the address, e.g. `index.html?q=low`. The last choice is remembered.

| Preset | Resolution | Antialiasing | Shadows | Bloom | Light rays | Plants |
|---|---|---|---|---|---|---|
| Low | 75 % | off | off | off | off | sparse |
| Medium | 100 % (max 1×) | MSAA 2× | 1024 | on | on | normal |
| High | up to 1.5× | MSAA 4× | 2048 | on | on | dense |
| Ultra | up to 2× | MSAA 4× | 4096 | on | on | very dense |

**Automatic resolution** (on by default, checkbox in the panel) lowers the render resolution, down to 50 %, when the frame rate drops below about 45 fps, and raises it again when there is headroom. Turn it off to always render at the preset's full resolution; `?autores=0` in the address does the same.

The FPS counter in the bottom-right corner shows the frame rate, the preset, the actual render size and, when automatic resolution has lowered it, the current scale.

## Water controls

| Slider | Range | Effect |
|---|---|---|
| Bubbles | 0–150 % (default 100 %) | Amount of bubbles from the air stone and the CO2 diffuser |
| Water clarity | 0–100 % (default 75 %) | Lower: shorter visibility, greener tint, more floating particles, stronger light shafts, weaker caustics |
| Glass cleanliness | 0–100 % (default 100 %) | Lower: haze, smudges and water spots on the front glass; below about 65 % green spot algae appear |

All three are remembered between visits.

## Fish

| Species | Latin name | Behaviour |
|---|---|---|
| Neon tetra | *Paracheirodon innesi* | Loose shoal, mid-water |
| Cardinal tetra | *Paracheirodon axelrodi* | Loose shoal, mid-water (0 by default) |
| Rummy-nose tetra | *Hemigrammus bleheri* | Tight school |
| Harlequin rasbora | *Trigonostigma heteromorpha* | Loose shoal |
| Panda cory | *Corydoras panda* | Forages on the bottom, stops to sift, sometimes dashes up for air |

The number of each species is set with the sliders and remembered.

## Plants and hardscape

- Dwarf hairgrass carpet, Vallisneria background, red and green Rotala stem groups
- Anubias, Java fern and Cryptocoryne
- Seiryu-style stones and branchy spiderwood
- Air pump: an air stone with its airline and a stream of bubbles; a CO2 diffuser gives a finer mist
- Aquasoil with the carpet running up to the front glass

## How it is made

- Three.js (WebGL), one HTML file, no build step.
- Fish are low-poly bodies plus a flat "card" for the fins, with side-view textures painted in code; the swimming motion is done in the vertex shader.
- Schooling uses boids rules (separation, alignment, cohesion) per species.
- Caustics, plant sway and fish swimming are shader patches on the standard Three.js materials.

## Changelog

### v0.7
- New panel section "Water" with three sliders: Bubbles (0–150 %), Water clarity, Glass cleanliness.

### v0.6
- Driftwood: branches bend gradually with occasional kinks instead of running straight; bushier branching; bark texture along each branch (also used as relief), weathered lighter tops, darker undersides and base, algae patches.
- Stem plants rebuilt: curved stems leaning outwards in a domed bush, side shoots, irregular leaf pairs (angle, size, colour), sparse and yellowing old leaves low down, rounder leaf shape.
- Stones: two layers of surface detail at about twice the strength, plus small pits in the shape.
- New: air pump with air stone, airline tube and a stream of larger bubbles that widen and grow as they rise.

### v0.5
- New look, modelled on display-tank photography: deep-blue water and background, strong light from above, little fill light, light fading towards the bottom and into the distance, stronger caustics and bloom.
- Camera frames the inside of the tank: the water surface, side glass and the substrate cross-section are out of view.
- No sand foreground: the hairgrass carpet runs up to the glass (carpet densities raised to match).

### v0.4.1
- Fix: Corydoras going up for air could point straight up or down; the pitch angle is now really limited, and they take a diagonal path to the surface.
- Fix: fish in tight schools overlapped each other; spacing now matches body size.

### v0.4
- Stones: fine-grain surface detail (triplanar, no UVs needed), dark grooves and light ridges instead of blotches, thin calcite veins.
- Wood: the same grain detail.
- Vallisneria planted in clumps with gaps and widely varying heights instead of a uniform wall.
- Rotala: larger, more open leaves with pink (red group) or lime (green group) tips.
- Leaves, Vallisneria and hairgrass let some light through (brighter, less flat against the backlit background).
- Lighting: stronger sun, less flat fill light; substrate darkens softly around stones and wood.

### v0.3
- Fish look: physical material with thin-film iridescence (strongest on the neon/cardinal stripe and silver flanks), light clearcoat, lighting that follows the swimming bend, double-resolution textures with fin rays, scales, pigment dots, lateral line and a lighter belly.
- Harlequin patch reshaped into a slim wedge; rummy-nose red now covers the head and fades behind the gills; cardinal red slightly deeper.
- Fix: Corydoras no longer stand on their nose while foraging (they kept turning towards their own small jitter).
- Fix: fish no longer swim through stones and wood (look-ahead avoidance plus a hard push-out).
- Schooling fish swim level: climbing and diving angles are limited.

### v0.2.1
- Fix: black or white flickering areas with bloom on, worst at reduced resolution. The bubble shader could output an opacity above 1, which produced negative colours that the bloom spread over the screen and turned black (NaN).

### v0.2
- Performance: caustics are drawn once per frame into a small tiling texture instead of being computed for every pixel (about 30 % less GPU work in tests).
- Antialiasing now actually works with bloom on (MSAA in the bloom buffer: 2× Medium, 4× High/Ultra); before it was applied to the canvas, where it had no effect but still cost time.
- Automatic resolution to keep the frame rate up.
- FPS counter fixed: it could not show values below 20 fps; it now also shows the render size.

### v0.1
- First prototype: tank, hardscape, plants, 5 fish species, quality presets, panel.
