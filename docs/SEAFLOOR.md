# GENESIS — The Seafloor (the backdrop)

The backdrop used to be the game's cosmic leftover: a tiled space nebula, twinkling
stars and a graph-paper grid. In an ocean game that read as empty void, and nothing
changed as you travelled. Now the camera, looking straight down, sees the **seafloor
far below**, and it is a place: it has regions, it changes as you travel, and it is alive.

## How it looks
- **Parallax depth.** The floor moves *and scales* at `FLOOR_D = 0.45` of the action
  layer, so it slides past slower than the creatures.
- **Water absorbs red first.** Every floor element is tinted toward blue-green and drawn at
  reduced contrast (a depth haze folded into its alpha), so it reads as far away and never
  competes with the creatures.
- **Night.** The Deep Dark darkens the floor with everything else, but the floor's lights
  (vent glow, abyssal bioluminescence) are drawn *after* the night overlay, so they burn
  brighter in the dark.
- **A whale's shadow.** Every minute or two, a long soft silhouette with long pectoral fins
  glides across the floor, entering and leaving off-screen.
- **The arc.** Through most of the game the camera's zoom sits at its cap, so the floor is
  fully visible. As the TITAN balloons and the lens pulls far back, the floor fades out and
  the old **cosmos** (nebula and stars) shows through. The grid only returns, faintly, then.

## The regions
Laid out by two smooth value-noise fields. Each floor element picks the region at its
own position, so borders blend. The start (within about 3600 units of the origin) is
always calm water: no vents or abyss right at home.

| Region | Floor life | Water |
|--------|-----------|-------|
| **The Sand Flats** | sand ripples (lit crests, shadowed lee), shells, starfish, sea pens, rocks | grey-blue |
| **The Seagrass Meadow** | seagrass patches and kelp, all lying down-current and swaying | teal |
| **The Coral Garden** | brain coral (meandering valleys), branching coral, sea fans, tube sponges | violet-blue |
| **The Vent Fields** | basalt with glowing cracks, chimney vents with a hot lip, heat shimmer drifting down-current, tube worms | dark plum |
| **The Abyssal Plain** | furrowed trails with castings, glass-sponge lattices, sea cucumbers, brittle stars, bioluminescent patches | near black |

The first time you enter a region (other than the one you start in) it gets a title card
through the beat queue, e.g. **THE VENT FIELDS**: *Warm water rises from cracks in the basalt.*

## How it works (and why it is cheap)
- Each floor element is painted **once** into a small sprite (18 kinds × 3 variants,
  0.03–0.5 ms each, at most 3 painted per frame, lazily as regions come into view).
- Placement is deterministic: each 700-unit floor cell holds up to 5 elements, chosen by an
  integer hash of the cell, so the same place always looks the same (no per-frame
  generation, nothing to save). Cells are cached (cleared past 900).
- A frame is one solid tint fill plus a few dozen sprite draws. No full-screen pattern
  fills. When the floor is fully visible the nebula and stars are skipped, since the floor covers them.
- Zoomed far out, each cell draws only its first element.

Measured (CPU raster, DPR 2, real scene with the player swimming, medians of 4 A/B runs
against the old backdrop): start −3%, vent fields at night +4%, abyssal plain at night −10%.
All within run-to-run noise.

## Verified
- Harness, both versions: 6000 frames MOTE → Colossus, 0 runtime errors, 0 floor draw
  errors (`SEAFLOOR:` line), 54 sprites painted.
- Rendered in Chromium and reviewed:
  - every region, by day and at night
  - the title screen
  - the whale crossing
  - an iPhone 13 portrait view
  - the TITAN fade (floor visibility 0.76 / 0.36 / 0.06 at zoom 0.6 / 0.4 / 0.25)
  - the region title card firing once on first entry
