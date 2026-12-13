# `on_demand` mode — rules, outputs and limits

Read this when planning or interpreting an `on_demand` run of the
spatial-crop-modeler skill (`ag-cube-cm`, `mode: on_demand`). The template is in
SKILL.md, Step 3.

## What `on_demand` does, and why

Say these in the plan when they matter:

- **Cells and area weighting.** The reference grid is CHIRPS v3 (0.05°), built from the
  store's metadata alone. `cell_rule: intersects` keeps every cell with part of its area
  inside the boundary and records `inside_fraction` = area(cell ∩ boundary) / area(cell);
  a cell sharing only an edge is left out. **District numbers** — mean yield per window
  and season, `district_coverage`, the sowing-window rank — **weight each cell by
  `inside_fraction`**; per-cell yields are never scaled. `centre` keeps only cells whose
  centre is inside (weights still recorded). The rule and the weighting are written to
  the NetCDF attributes `cell_rule` and `weighting`.
- **Soil averaging.** A 0.05° cell holds exactly 6 × 6 SoilGrids 1 km pixels. Their stored
  integers are read once per block (`mask_and_scale=False`), nodata pixels dropped, and
  the rest **averaged** — not the one pixel nearest the centre, which in towns or on
  rivers is often nodata and made the old path skip the cell. A cell with fewer than
  `soil.min_valid_pixels` (default **9**) valid pixels in its weakest layer and variable
  is **no-data (flag 2)**; the count is `soil_n_valid` in the NetCDF and CSV. `0`
  disables the check.
- **AgERA5 nearest neighbour.** Radiation (0.1°) is taken from the AgERA5 cell nearest
  each 0.05° cell centre — no bilinear smoothing, no invented values. Against the old
  bilinear cubes the district mean moved by under 0.4 %.
- **TAV / AMP.** The `.WTH` header's mean temperature and amplitude come from the
  cell's **whole extracted record** (`tav_amp: record`, the on_demand default) rather
  than from each season's slice (`season`, what `with_cubes` does). On Huila 2021–2025
  the district means moved by under 0.06 %; with a one-year request the two are identical.
- **Season fit.** A season runs only when sowing + 200 days ends by the **earliest end
  date across the climate sources** (CHIRPS v3 is the binding one — check
  `aggeodata.points.common_end_date()`); the reply lists each source's end date.
- **Batching.** With `batch: true` each cell's windows × seasons are treatments of one
  DSSAT X-file, run once (`dscsm048 A`); yields are identical to one run per job
  (verified cell by cell on Palmira, Musanze and Huila), and a treatment missing from
  the batch is rerun on its own. Huila (709 cells × 5 seasons): simulation 492 s → 168 s.
- **Stores.** CHIRPS v3, CHIRTS-ERA5 and SoilGrids are read from the `CGIAR-CDH`
  Hugging Face organisation **at pinned revisions**, so a rerun reads the same data
  after the stores are updated; `HF_TOKEN` is sent when set. The AgERA5 ARCO store has
  no revisions.

## Outputs

`yield_<suffix>.nc` — the usual `HWAM` and `flag` (`planting_window × year × y
× x`) plus `inside_fraction`, `soil_n_valid`, `cell_id`, `district_mean_weighted`,
`district_mean_unweighted`, `district_coverage` (`planting_window × year`) and
`window_rank_weighted`; `yield_<suffix>.csv` — one row per cell, window and season with
`cell_id, y, x, inside_fraction, soil_n_valid, planting_window, planting_date, year,
HWAM, flag, error`.

## Limits

Fall back to `full_pipeline` or `with_cubes` for these:

| Limit | Why / what to do |
|-------|------------------|
| Sources are CHIRPS v3, CHIRTS-ERA5 and AgERA5 only | They are the stores the point reader can slice. NASA POWER or GEE → `full_pipeline`. |
| AgERA5 needs a CDS key | The ARCO store authenticates with `~/.cdsapirc`. |
| One reference grid (0.05°) | Coarser studies → build cubes yourself and use `with_cubes`. |
| Results are not kept as cubes | Only yields are written; to reuse the weather, use `full_pipeline`. |
| Memory grows with area × years | Huila (≈20,000 km², 5 seasons): 440 MB peak. Lower `area.block_size` for a country. |
| Elevation is not read | The `.WTH` elevation is 0, as in the other modes. |
| January sowings | The 30-day spin-up starts in the previous year; give `dates.start` at least 30 days before the first sowing. |
| Partly-inside cells are simulated in full | Their yield is the cell's; only district numbers weight them. Use `centre` to drop them. |
