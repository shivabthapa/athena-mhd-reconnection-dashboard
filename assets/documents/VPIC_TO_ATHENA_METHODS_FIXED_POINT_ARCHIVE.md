# VPIC-to-Athena++ timing adaptation

## Reference VPIC method (source inspected, scripts unchanged)

The source implementation is `vpic_reference/VPIC_TO_ATHENA_ANALYSIS_TRANSFER/original_scripts/right_gradient_coronal_VA_timing/extract_coronal_va_timing.py`: `first_crossing` implements q thresholds, `first_clear_peak` implements a peak limited by the frozen thinning time, and `airy_crossing` computes the separate original 2K prediction. The neighboring `analyze_multidiagnostic_timing.py` contains `first_rate25_episode`, a thinning-rate transition diagnostic; that function is not treated as an outflow peak or reconnection-rate peak.

The transferred `extract_coronal_va_timing.py` reads ordinary ion hydro fields, samples the fixed midplane `z=0`, and forms the ion velocity from proper momentum density using the mass ratio 25. Its primary outflow series is the maximum **positive** (V_{ix}) over (30\le x_{paper}\le50\,d_{i0}), divided by fixed coronal (V_A=0.2c). It reports the first saved upward crossings of 0.5 and 1.0; the crossing is linearly interpolated inside the adjacent saved-time bracket. Above threshold at the first sample is left-censored; an un-reached threshold stays missing/right-censored.

The VPIC peak diagnostic is separate: it evaluates the fixed `xpaper=50` velocity and searches only through the frozen thinning event plus the first later sample. A three-sample median is used to support a local maximum; the raw values must then decline strictly over the next two saved samples. Endpoint maxima are unresolved and other maxima without that turnover are provisional. This is neither a threshold crossing nor a thinning event. The transferred multi-diagnostic script has distinct thinning/current-growth methods; its own notes caution that these are not reconnection-rate onset measurements.

## Athena++ coordinate and field mapping

The verified coordinate rotation maps VPIC outflow x to Athena y, VPIC inflow z to Athena x, and VPIC out-of-plane y to Athena z. Thus VPIC `Vix` maps to Athena `vel2`, while VPIC `Jy` maps to Athena `Jz`. Athena x is inflow, y outflow, z out of plane. This timing extraction uses the native cell-centered velocity `vel2`, density `rho`, and reconnecting field `By` (`By_lower` in the field reader), with physical coordinates and time from each ATHDF timestamp. It does not infer time from a frame number.

For the requested high-outflow edge, the sample is ((x_c,y_c+\ell_\eta)). In the base family decks (x_c=y_c=1), so (x=1), (y=1.05) for ℓₑₜₐ=0.05. This is a nominal tanh-gradient scale location, not a sharp TR. For general gradient lengths the sample follows each run's verified (\ell_\eta). The VPIC fixed-midplane concept is preserved as a fixed initial sheet-center x cut; the moving tracker is recorded as a branch diagnostic but does not shift the primary sample. This intentionally differs from the old MHD (t_{V_A}), whose statistic is a full outflow cut at tracked (x_X(t)).

## Normalizations and events

Primary (U_{out}=V_y/V_{A0}), where the run input gives (V_{A0}=B_0/\sqrt{\rho_0}=1) in code units. First upward 0.5 and 1.0 crossings are linearly interpolated between adjacent valid ATHDF timestamps; first-sample-above is left-censored and non-crossings are retained as missing with the last valid time as coverage. Bracket columns store the saved outputs that bound the event.

## Historical MHD 2K prediction

The unchanged historical prediction is the raw Airy crossing for `d2V/dt2 + (V/Lprime) dV/dt = 2K`, with `2K = Delta_eta * VA^2 /(ell_eta * delta0^2)`, zero initial outflow and acceleration, `Lprime=ell_eta`, and target `V=VA` (q=1). Its inputs are the verified run `delta0`, `Delta_eta`, `ell_eta`, and input `VA`; the original `T_A^(2K)` values are read from `vy_outflow_threshold_figure_prl/COMPLETE_FAMILY_TIMINGS.csv` (also sourced from the original 2K prediction table). No new theory values or calibration are applied here. These q=1 predictions are not reinterpreted as q=0.5 or peak/drop predictions.

A separate sensitivity normalization uses a local upstream estimate `VA_up(t) = mean(|By|)/sqrt(mean(rho))` from two inflow-side samples at `x_c ± 3 delta0`, at the high-gradient-edge y. The offset `3 delta0` is an explicit MHD sampling choice because resistive single-fluid Athena++ has no intrinsic ion inertial length. It is not equated to the VPIC local-`di` diagnostic. No local-speed time is silently substituted for fixed-`VA0` times.

For the early peak, the port applies the VPIC first-clear-peak window: through the existing frozen MHD thinning slowdown plus the first saved output afterward. It uses a three-sample median only to support a peak and requires two subsequent strictly decreasing raw samples. A separate full-history peak/drop diagnostic is reported to reveal later behavior and is not conflated with the early-window result. Cadence sensitivity is checked by repeating threshold extraction on strides 1, 2, and 5 from the cached reduced histories. Each peak/drop remains distinct from first outflow threshold, original (t_{0.5,\eta}), reconnection-rate growth/peak, thinning slowdown, and X-line formation.

## Resistivity and edge positions

The verified Athena profile is (\eta(y)=\eta_t+\Delta\eta[1-\tanh((y-y_c)/\ell_\eta)]/2), with (y_c=1). The output records the actual analytical profile values at (y_c\pm\ell_\eta). For the standard ℓₑₜₐ=0.05, these are not exactly the asymptotic ηb/ηt values. No analyzed D/B/L/F run is a uniform-resistivity control; a gradient-free sample position is therefore not invented.

The historical MHD `t_VA` is not the new fixed-edge point statistic: it takes the maximum positive `Vy/VA` over the outflow cut at the tracked X-line inflow coordinate, selects q=1 when the valid history reaches it and otherwise uses the established q=0.9 fallback, then detects the first upward crossing with adjacent-sample interpolation. The historical `t_0p5_eta` takes the maximum positive `Vy/VA` over the same tracked cut restricted to `[y_c-ell_eta,y_c+ell_eta]` and detects the first q=0.5 upward crossing. Both use saved field cadence, frozen tracker-validity rules and the existing X-line tracker. These are two measured diagnostics, not predictions. The adapted diagnostic instead samples a fixed coordinate at the high-gradient edge and retains signed `Vy`; this deliberate VPIC-style point sample is reported separately.

## Coverage and limitations

All 32 base runs have archived native ATHDFs (D1–D5 through t=10, D6–D9 and B/L/F through t=25, D10 through t=50). The four additional Gη cases have verified transferred input/history summaries but no native ATHDFs in this Perlmutter workspace; their historical times and 2K predictions are preserved, while the new edge-based quantities are `not extracted`. The shared D5 row is an alias only and is counted once in pooled summaries.

Representative spatial profiles and movies reuse the diagnostic choices and serif presentation of the transferred `right_gradient_ne_Bz_Vix_early_movies/generate_ne_Bz_Vix_early_movies.py`, but are rendered with Athena native grids and code coordinates. Movie panels show density, reconnecting `By` with a CT-reconstructed flux function, generated `Bx`, and signed `Vy/VA0`. Thirty-six timestamp-spaced frames are used per available representative run; robust limits are computed once over those selected frames and held fixed for the entire movie. These are illustrative representatives (D5, L9, B1, F1), not all-run movies.

The exact VPIC spatial statistic is a maximum over an outflow interval, whereas this requested MHD adaptation samples one specified gradient edge. Therefore differences from old MHD cut maxima mix spatial-statistic and normalization choices with physical timing; they are not by themselves evidence for changed dynamics. No new simulations or external source files were accessed.
