# StreetNetwork

Definitions covering the street-network families of the Massing Generator. Each family is
selected from the component's right-click menu, or driven by name through the
`StreetNetwork` input — the latter is what makes a batch sweep possible.

Suggested coverage (not yet authored), one file per family:

- `irregular.ghx` — `Recursive Orthogonal`, `Deformed Grid`, `Staggered Grid`
- `orthogonal.ghx` — `Regular Grid`, `Rectangular Grid`, `Cerdà Grid`, `Hierarchical Superblock`
- `diagonal.ghx` — `Single Axis`, `Cross Axes`, `Orthogonal Overlay`
- `radial_concentric.ghx` — `Civic Core`, `Polygonal Radial`, `Fan Plan`
- `network_sweep.ghx` — every sub-option name fed to the `StreetNetwork` input from a list,
  producing one alternative per family in a single solve.

Keep the file names stable once added: they appear verbatim in the component menu.
