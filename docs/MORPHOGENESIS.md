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
| **beads** | bloom | a branching aggregate (blob / bent bar / Y) of 80–140 softly shaded beads in mixed tones (green, olive, pearl, a rare deep violet) with iridescent soap-film bubbles |
| **puff** | polyp | 1–3 fused lobes, each bristling with 45–90 knobbed filaments spread over a sphere and projected top-down; pale stems, coloured tips (some individuals teal / violet), some coiled; swaying |

Echo keeps its classic art.

### The bead colonies and puffballs: after Florian Baumann
Inspired by Florian Baumann's procedural organisms (dense fields of small, softly
shaded repeated elements: tipped filaments, beads, bubbles). The density is the look,
so it is **painted once into sprites** per individual (beads with radial-gradient
shading and contact shadows; puffballs as three sway-phase frames that cross-fade),
and each frame only rotates / blends them. Measured: drawing the puffball filaments live
cost +53% frame time in a stress test (40 at 3–5× real size); sprite frames brought that
to +20% there, and the **real opening scene** (the polyp/bloom-heavy start, true sizes)
measures classic 110.9 ms vs procedural 112.8 ms per frame (+2%, within noise; CPU raster, DPR 2). Lures, photophores and rim lights
burn brighter at night (`nightGlow()`), and a lurker's lure flares while it ambushes.

## Turing skins — markings grown by reaction–diffusion (from the papers)
The hunter, lurker, grazer and behemoth no longer have drawn markings: each
individual's skin is **simulated** with the Gray–Scott reaction–diffusion model and
develops live over about 2 s when it is first seen.

| Source | Used for |
|--------|----------|
| A. M. Turing (1952), *The Chemical Basis of Morphogenesis*, Phil. Trans. R. Soc. B 237 | the principle: two diffusing, reacting chemicals self-organise into spots and stripes |
| J. E. Pearson (1993), *Complex Patterns in a Simple System*, Science 261 | the (F, k) map of pattern regimes; each species sits in a different regime |
| S. Kondo & R. Asai (1995), *A reaction–diffusion wave on the skin of the marine angelfish Pomacanthus*, Nature 376 | growth: as the fish grows, new marks insert between the old ones |
| G. Turk (1991) and A. Witkin & M. Kass (1991), SIGGRAPH | reaction–diffusion as a texture laid onto a body |

| Species | Regime (F, k, diffusion) | Look |
|---------|--------------------------|------|
| hunter | .034, .0618, .3 | transverse bars |
| grazer | .0367, .0649, .15 (finer grid) | many small pale spots (whale shark) |
| lurker | .030, .062, .15 | dark spots and dashes |
| behemoth | .022, .051, .15 | a restless maze |

Built by experiment, not from memory (scripts in the session's scratchpad):
- Pearson's patch seeding (A≈.5, B≈.25), one patch per ~30 cells. Single-cell seeds
  diffuse away; denser seeding annihilates (3/12 blank skins at 1 per 18 cells, 0/48 at 1 per 30).
- Diffusion scaled down (0.15–0.3) so several marks fit on a 26×10 skin; at full
  diffusion only ~2 bands fit.
- **Kondo insertion needs gradual growth.** One 1.5× stretch smears marks together
  (2–9/24 insert). Growing ~4–8% at a time with re-settling: lurker 23/24, grazer
  21/24 in the prototype; in game code (4% steps, 450 settle) 4/6 each, none losing
  marks. The hunter's bars sit near their regime's edge and **stretch rather than split**.
- Rendering: the field is softened (3×3), upsampled 4×, soft-thresholded and tinted, then
  laid on the bending spine slice by slice, clipped to the outline (Turk / Witkin–Kass).
- Cost: ≤10 chunks of 40 steps and ≤1.4 ms per frame, round-robin over the skins on
  screen; texture rebuilt every ~120 steps. Deterministic from the creature's seed.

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
