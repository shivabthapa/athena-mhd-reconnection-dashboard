# VPIC-to-Athena++ method adaptation

## VPIC source method inspected

The transferred `extract_coronal_va_timing.py` uses ordinary ion velocity on the VPIC z=0 midplane. It takes the maximum positive Vix on x=[30,50] di0 and separately interpolates Vix at x=50 for the sampled peak test. First q crossings are linearly interpolated between saved frames. Peak support uses a three-sample median; confirmation requires two successive raw declines, with the search restricted to the frozen thinning-transition time plus the first later output.

## Athena coordinate and field mapping

Native Athena coordinates use x for inflow, y for outflow, and z out of plane. For display, VPIC notation is used: displayed x=Athena y (outflow), displayed z=Athena x (inflow), and displayed y=Athena z (out of plane). Thus native `vel2` (Vy) is displayed Vx; reconnecting `Bcc2` (By) is displayed Bx; generated/transverse `Bcc1` (Bx) is displayed Bz; and reconnection current Jz is displayed Jy. These are presentation labels only; derivatives and field values retain native definitions. Native CT face fields (`Bx_left`, `By_lower`) provide the validated flux-function reconstruction.

## Right-gradient interval adaptation

For each run, the input-backed transition interval is [yc−ell_eta,yc+ell_eta], with yc=1 in code units. The VPIC z=0 midplane is represented by linearly interpolating each y profile to the initial force-free sheet center x=1. The new primary series is max(max(Vy,0)) over y cells in the complete transition interval; the high-coordinate edge is included. The maximal y coordinate is saved at every time. This is a window maximum and must not be conflated with the previous single point at y=yc+ell_eta. The separate high-edge value remains available in the history CSV. The max window uses cell centers inside the nominal interval; bracketing cells are read only for interpolation of the separately stored high-edge point.

## Normalization and event handling

All primary profiles/timings use one fixed input VA0=B0/sqrt(mu0 rho0), with Athena code-unit mu0=1 (the verified standard runs have B0=rho0=1, hence VA0=1). No time-dependent local-VA curve is used in the new primary presentation. The former point-sample histories, including the optional local-upstream normalization, remain archived in `MHD_VPIC_CONSISTENT_TIMINGS.csv` and `OUTFLOW_EDGE_HISTORIES.csv`.

The first upward q=0.5 and q=1 crossings use actual ATHDF times and linear interpolation; adjacent output bounds are retained, and no crossing is right-censored. First rise is the first saved sample above the initial max-outflow baseline. The transferred VPIC peak method tests a fixed outer-edge point; for this requested MHD analysis, the same three-point median support and two-successive-raw-decline test is applied to the requested Umax(t) window-maximum series. The VPIC-window search uses the frozen thinning slowdown plus the first subsequent output; full-history peak/drop is tested separately. Peak times remain saved-sample quantities, with a bracket for decline confirmation. A separate full-history diagnostic is reported only when the same peak and two-step decline rule is confirmed over all saved outputs. Cadence-stride 1/2/5 sensitivity is stored.

## Interpretation limits

The Athena interval [yc−ell,yc+ell] is the available physical analogue of the VPIC [30,50] right-gradient sampling interval, not a dimensional identity. The new primary window-max statistic differs from the older MHD tracked-cut full-domain maximum and from the archived fixed-edge point sample. Peak/drop, q crossings, historical thinning transitions, rate events, and q=1 2K crossings are distinct observables. Gη native ATHDF fields are absent from this workspace; only original historical Gη results are shown.
