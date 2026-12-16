# assets-dgm-data

The DGM record and each wave's read, as one pipeline publishes them.

This repository is data, not design. It holds exactly what the `dgm` pipeline publishes and
nothing else (DESIGN D-REPO-5): the normalized record of the org's GitHub history under
`record/`, and one read per wave under `wave/<YYYY-Www>/read.json`. Nothing here is authored by
hand, and the only reader of what it holds is the pipeline that writes it, which takes the last
published output as its next run's baseline.

- **Publisher:** the `dgm` pipeline, defined in this repository and started by hand
  (opencharly/opencharly#1870).
- **Producer:** `plugin-dgm`, which derives every measure (opencharly/opencharly#1868).
- **The objective it serves:** `DGM.md` in the umbrella (opencharly/opencharly#1661).

Until the pipeline exists, this repository is empty on purpose: an authored example would be
content no pipeline published, which is what D-REPO-5 forbids.
