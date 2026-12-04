# VPIC reference dashboard and plotting workflow audit

- Live reference: https://shivabthapa.github.io/vpic-dashboard/ (read-only inspection).
- The transferred `dashboard_template/index.html` and live dashboard HTML have the same SHA-256: `e30d37fd1c08b929f4784c207ae754ab1c13fb9dd075c7821f3c6da474f3410e`.
- The transferred `dashboard_template/assets/css/dashboard.css` and live dashboard CSS have the same SHA-256: `3c8206daf3da6e499ec7f7ab27e1aac10a4fdc0a72c50d9a6ca245b52f8cc3fe`.
- The transferred CSS/JS are copied verbatim into the local MHD site. The site uses the same hero, section, document-card, profile-grid, movie-grid, table, and responsive navigation styles.
- Diagnostic reference scripts: `original_scripts/right_gradient_coronal_VA_timing/extract_coronal_va_timing.py` (max positive Vix over the fixed z=0, x=[30,50] di0 interval; edge point separately used for peak confirmation) and `make_vix_spatial_evolution_latestart.py` / `render_vix_profiles_tavg.py` (four co-temporal line-profile panels with viridis time encoding and a lower 2D velocity/flux panel).
- The MHD site follows the requested section sequence while retaining the transferred page styling. Its multi-time line profiles use a shared viridis scale within each run figure; the 2D context map is below the 2x2 profile panels.
- MHD adaptation is explicitly not numerically identical to VPIC: the interval is the actual nominal Athena resistivity-gradient width, `[yc-ell_eta,yc+ell_eta]`, on the fixed initial sheet-center cut x=1. The time-dependent event rule is applied to the positive interval maximum; the VPIC source's fixed outer-edge peak trace is kept conceptually distinct.
