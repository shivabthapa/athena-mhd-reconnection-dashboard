# Corrected VPIC-style Athena++ analysis provenance

## Original comparison (preserved)

`original_mhd_results/figures/All_Family_Outflow_Threshold_PRL_COMPLETE.pdf` is a byte-identical copy of the original two-page six-family comparison. `original_mhd_results/data/COMPLETE_FAMILY_TIMINGS.csv` and the original source timing/2K tables are unchanged copies. Historical figure identity: black original full-cut measured threshold, red measured local-region timing, golden uncalibrated original q=1 2K prediction.

## Corrected outflow-window histories

Native ATHDF paths and timestamps come from the project `family_Vy_movies/catalog.json`; input-deck provenance is recorded per run in `results/MHD_VPIC_RIGHT_EDGE_WINDOW_TIMINGS.csv` and hashed in `RIGHT_EDGE_SOURCE_MANIFEST.csv`. The measured region is x=sheet center 1, y=[yc−ell_eta,yc+ell_eta]; velocity is signed Athena `vel2`, positive outward maximum; fixed VA0=B0/sqrt(mu0 rho0), code mu0=1. Full-field arrays are read transiently and not copied. Only reduced `Umax(t)` values, output time, maximum y, high-edge comparison, and source paths are cached.

## Presentation

The site uses the transferred VPIC dashboard HTML/CSS/JS verbatim as structural/style source and adapts its four multi-time line panels plus lower 2D velocity/flux map. Profile field components use native Athena `Bcc1` and `Bcc2`; flux contours use the validated CT face fields. Existing H.264 movies are reused; they were not regenerated in this revision. Source hashes are listed in `RIGHT_EDGE_SOURCE_MANIFEST.csv`.

## Reproduction and preservation

Run `python scripts/extract_right_edge_window.py --all` followed by `python scripts/build_vpic_style_dashboard.py --stage all` after loading the Perlmutter Python module listed in `README.md`. The preceding fixed-point/local-VA analysis remains in `MHD_VPIC_CONSISTENT_TIMINGS.csv`, `OUTFLOW_EDGE_HISTORIES.csv`, and `config/mhd_vpic_fixed_point_archive.yaml`; its documentation is archived in `VPIC_TO_ATHENA_METHODS_FIXED_POINT_ARCHIVE.md`. No simulations were launched and no native output files were modified.
