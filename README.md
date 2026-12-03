# Aquarium

A virtual planted aquarium that runs in the browser: a nature-aquarium style tank with stones, spiderwood, live plants and schooling fish, all in a single HTML file.

**Version:** v0.1 (first prototype)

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

| Preset | Resolution | Shadows | Bloom | Light rays | Plants |
|---|---|---|---|---|---|
| Low | 75 % | off | off | off | sparse |
| Medium | 100 % (max 1×) | 1024 | on | on | normal |
| High | up to 1.5× | 2048 | on | on | dense |
| Ultra | up to 2× | 4096 | on | on | very dense |

The FPS counter in the bottom-right corner shows the current frame rate and preset.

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
- Sand foreground over darker aquasoil

## How it is made

- Three.js (WebGL), one HTML file, no build step.
- Fish are low-poly bodies plus a flat "card" for the fins, with side-view textures painted in code; the swimming motion is done in the vertex shader.
- Schooling uses boids rules (separation, alignment, cohesion) per species.
- Caustics, plant sway and fish swimming are shader patches on the standard Three.js materials.

## Changelog

### v0.1
- First prototype: tank, hardscape, plants, 5 fish species, quality presets, panel.
