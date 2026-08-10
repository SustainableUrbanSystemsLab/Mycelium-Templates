# Terrain

Definitions for the **Terrain Generator** — procedural ground from OpenSimplex noise.

Suggested coverage (not yet authored):

- `terrain_basic.ghx` — boundary in, terrain surface out, with the resolution/height/noise
  scale inputs exposed on sliders.
- `terrain_damping.ghx` — the same site at several `Damping` values side by side, showing
  rounded peaks (below 1), raw noise (1), and sharpened peaks with flat valleys (above 1).
- `terrain_with_massing.ghx` — massing generated over generated terrain rather than a flat
  plane.

Keep the file names stable once added: they appear verbatim in the component menu.
