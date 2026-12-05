# GENESIS — Morphogenesis (procedurally grown creatures)

> Play it: **`genesis-procedural.html`** (or `index.html?creatures=procedural`).
> The main game (`index.html` with no flag) keeps the classic hand-drawn creatures.

## The idea
Every creature is *grown* from its own **seed + species body plan + genome** instead
of being drawn from one fixed picture. No two individuals are alike, and each species
still reads as itself. The genes the ecosystem already evolves (see the selection
pressure in `REBUILD_SPINE.md`) now shape **anatomy**:

| Gene | Effect on the body |
|------|--------------------|
| `spd` (fast) | slimmer, longer body, bigger tail fin, stronger swim wave |
| `wary` | bigger eyes (about 2× from the most relaxed to the most wary) |

So as your hunting pushes a population faster or warier, you can *see* it in their bodies.

## Body plans
| Plan | Species | What is generated |
|------|---------|-------------------|
| **swim** | hunter, lurker, grazer, behemoth, abyssal | a spine of 12–18 points with a width profile, bent by a travelling wave (eels bend harder); tail (fork / lunate / round / eel fringe), pectoral + pelvic fins, dorsal ridge, countershading, pattern (bands / spots / saddles / lateral stripe / photophores), eyes, jaws + teeth (fangs on the abyssal), lure (lurker, abyssal), armor plates + flank spikes (behemoth), wide filter mouth (grazer) |
| **medusa** | tendril | scalloped bell (8–16 lappets) that contracts on the swim pulse, radial + ring canals, a gonad figure (clover / cross / ring), rim lights, 10–22 trailing tentacles, frilled oral arms |
| **squid** | phantom | mantle-first jet with rhomb fins, big eyes, 8 arms + 2 clubbed tentacles, flickering chromatophores |
| **ciliate** | ciliate | pellicle shape (elongation, pear, oral groove), cilia beating in a travelling wave, nucleus, food vacuoles, a pulsing contractile vacuole |
| **flag** | mote | teardrop cell, 1–2 whipping flagella, red eyespot, chloroplasts |
| **diatom** | diatom | centric (radial pore rings, annulus, optional spines) or pennate (boat-shaped valve, raphe slit, striae); slow spin |
| **ray** | levia | the manta, with span, sweep, head fins, tail length and back spots varying per individual |

Bloom, polyp and echo keep their classic art. Lures, photophores and rim lights
burn brighter at night (`nightGlow()`), and a lurker's lure flares while it ambushes.

## How it works
- `getMorph(o)` builds a creature's morph **once** (cached on `o.morph`) from a
  per-creature seed (`o.mseed`, mulberry32 RNG). Same seed + genes → identical body,
  so it stays deterministic for replays / multiplayer.
- Each frame only animates: the spine wave, fin flaps, pulses. Geometry lives in
  preallocated typed arrays; drawing is in unit space (`cx.scale(r)`).
- Detail tier: below ~13 px on screen, patterns, fin rays, teeth and iris detail are
  skipped. Below 6 px, every creature is the usual single dot.
- Per-individual palettes: hue, saturation and lightness jitter around the species
  colour, plus derived back / belly / fin / accent / glow tones.
- A creature whose drawing throws falls back silently in play; `morphErr` counts it
  and the harness fails on it.

## Verified
- Harness, both versions: 6000 frames, MOTE → Colossus, 0 runtime errors, 0 creature
  draw errors (`GENESIS_PROC=1 node tools/playtest-harness.js`).
- Targeted: all 11 species through every draw path (genes low / high, damage flash,
  near / far detail, animation phases); determinism; the gene → anatomy effects.
- Rendered and reviewed in Chromium: bestiary (day and night) and in play at NAGA.
- Render cost: equal to the classic creatures within noise (about 123 ms vs 123 ms
  per frame with 40 large creatures on screen, CPU raster at DPR 2).

## Ideas for next
- Grow the **player** forms the same way (their own genome from the adaptations picked).
- A bestiary screen: a catalogue of individuals met this run, with their genes.
- Hybrid traits that leave marks on the body (venom → warning colours, carapace → plates).
- Make it the default once it has been played on a phone.
