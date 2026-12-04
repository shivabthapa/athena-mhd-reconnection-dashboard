# Data and script provenance

## Original MHD timing baseline

Authoritative unique-run comparison: `vy_outflow_threshold_figure_prl/COMPLETE_FAMILY_TIMINGS.csv`. Original source measurements are `vy_outflow_threshold_report/data/OUTFLOW_THRESHOLD_TIMINGS.csv` and `2K_PREDICTIONS.csv`; the four gradient-length cases are sourced from `vy_outflow_threshold_figure_prl/gradient_length_appendix/GRADIENT_LENGTH_TIMINGS_AND_PREDICTIONS.csv`. The original figure source is `vy_outflow_threshold_figure_prl/gradient_length_appendix/plot_all_families_complete.py`. Files copied under `original_mhd_results/` are copies; source files were not modified.

Run inputs are indexed by `thinning_model_comprehensive_study/tables/run_catalog.csv`; native output paths and timestamps by `family_Vy_movies/catalog.json`. Frozen thinning and first-rate-peak definitions come from `thinning_model_comprehensive_study/local_balance_reanalysis/full_comprehensive_update/Thinning_Models_EXP_SECH_Lx4_FINAL_REVISED.csv` and `first_window_max_rate_2K_validation/FIRST_WINDOW_EVENTS.csv`.

## Native fields and coordinate mapping

Reduced histories were extracted from the ATHDF files listed by `family_Vy_movies/catalog.json`. The reader uses Athena cell-centered hydro variables `rho`, `vel2`, `Bx_left`, and `By_lower`; the magnetic variables follow the already validated family-movie reader. Saved times are read from each file's `Time` metadata. Only scalar values at one sample plus local upstream averages are cached; full snapshot binaries were not copied.

Coordinate map: VPIC outflow (x) → Athena (y); VPIC inflow (z) → Athena (x); VPIC out-of-plane (J_y) → Athena (J_z). `vel2` is the Athena outflow component.

## VPIC transfer package

Archive: `VPIC_TO_ATHENA_ANALYSIS_TRANSFER.zip`; extracted beneath `vpic_reference/`. Its `SHA256SUMS.txt` was checked against extracted contents. `original_scripts/` are retained unchanged. New code resides in `scripts/`.

## Historical curve identity audit

In the original full-family figure, black is measured original MHD full-cut (t_{V_A}); red is measured local-region (t_{0.5,eta}); gold is the original uncalibrated 2K (q=1) theoretical crossing. In the selected 3-panel and `mhd_delta_eta` figure sources, the red (t_{0.5,eta}) measured curve was labeled “Alfvénic outflow model.” That wording can imply theory incorrectly. Historical assets are preserved without editing; this dashboard labels it as a measured local-region diagnostic.
