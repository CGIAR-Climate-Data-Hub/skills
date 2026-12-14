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
- **Season fit.** A season (named by the year of the first window) runs only when the
  first window's spin-up (sowing − 30 days) starts on or after `dates.start` and the
  **last** window's sowing + 200 days ends by the **earliest end date across the climate
  sources** (CHIRPS v3 is the binding one; `aggeodata.points.common_end_date()`, cached
  for a day). Fitting on the last window gives every window the same seasons. Each job's
  weather is the calendar years from sowing − 30 days to sowing + 250 days, so a January
  sowing gets the December before it; a window past 31 December stays in the next year.
- **N rates.** `management.n_rates: [0, 60, 120]` runs the rates as treatments of the same
  batched X-file as the windows and seasons — one data pass, one DSSAT run per cell.
  `fertilizer_schedule` gives the timing and split; each rate is shared out in its
  proportions (rate 0 = no fertilizer, exactly an unfertilised run). Outputs gain an
  `n_rate` dimension and `n_rate_rank_weighted`.
- **Ranking.** Windows (and rates) are scored by the mean over seasons of the weighted
  district mean. One without an ok cell in some season is not ranked (`-1`, listed in
  `district.unranked`); a season with no ok cell in any window is left out.
- **Batching.** With `batch: true` each cell's windows × seasons are treatments of one
  DSSAT X-file, run once (`dscsm048 A`); yields are identical to one run per job
  (verified cell by cell on Palmira, Musanze and Huila), and a treatment missing from
  the batch is rerun on its own. Huila (709 cells × 5 seasons): simulation 492 s → 168 s.
- **Stores.** CHIRPS v3, CHIRTS-ERA5 and SoilGrids are read from the `CGIAR-CDH`
  Hugging Face organisation **at pinned revisions**, so a rerun reads the same data
  after the stores are updated; `HF_TOKEN` is sent when set. The AgERA5 ARCO store has
  no revisions.
- **Boundaries.** Admin units come from a pinned geoBoundaries release (snapshot
  `1c423398df24…`, gbOpen build of 6 Nov 2026): the "current" release changes without
  notice — Huila had 698 cells with an older cached file and has 709 with this one. The
  cache file name carries the release, so a cached file never stands in for another one.
  The release is in the NetCDF attributes (`geoboundaries_release`, `geoboundaries_url`,
  `boundary_unit`), the records JSON and the summary (`area.boundary`). To change it:
  `area.boundary_release` in the config (a snapshot id, or `current` for the live API) or
  the `GEOBOUNDARIES_RELEASE` environment variable; the package pin moves only with a
  release of aggeodata / ag-cube-cm.

## Outputs

Written to `output_dir`:

- `yield_<suffix>_records.csv` + `.json` — the raw per-job results, **written before
  ranking and gridding**; `ag-cube-cm assemble CONFIG` rebuilds the other files from them.
- `yield_<suffix>_summary.json` — with `run --summary-json`: versions, paths, flag counts
  over the area's cells, the quality gate, district means per window / season / rate with
  coverage and ranks, the best window (and rate) and the zero-yield diagnosis.

`yield_<suffix>.nc` — the usual `HWAM` and `flag` (`planting_window × year × y
× x`) plus `inside_fraction`, `soil_n_valid`, `cell_id`, `district_mean_weighted`,
`district_mean_unweighted`, `district_coverage` (`planting_window × year`) and
`window_rank_weighted` (`-1` = not ranked); `yield_<suffix>.csv` — one row per cell,
window and season with `cell_id, y, x, inside_fraction, soil_n_valid, planting_window,
planting_date, year, HWAM, flag, error`. With `n_rates`, `HWAM`, `flag` and the district
variables gain a leading `n_rate` dimension (kg N/ha), `n_rate_rank_weighted` is added and
the CSV has an `n_rate_kg_ha` column. Fill cells around the boundary have no
`inside_fraction` (NaN) and flag 2: they are not part of the area.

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
| January sowings | They get the December before them; give `dates.start` at least 30 days before the earliest sowing, or that first season is left out (`validate` says so). |
| Cost grows with cells × windows × rates × seasons | `validate` prints the jobs, the DSSAT runs and an estimate, warning above 10 min. Use monthly windows (12) for a year-round scan, a coarse pass then refine, or `simulation.max_pixels` for a quick check (climate and soil are still read for all cells). |
| Partly-inside cells are simulated in full | Their yield is the cell's; only district numbers weight them. Use `centre` to drop them. |
