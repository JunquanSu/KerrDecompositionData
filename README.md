# Data and plot notebooks for the paper figures

This directory contains plot-only data and notebooks for Figures 1–14 of the final manuscript.
Figures 1–8 and 10–14 use Julia 1.12 with CairoMakie; Figure 9 uses Python 3 with NumPy, pandas, Matplotlib, and IPython, matching their original plotting languages.
Figure 2 was originally a PDFKit schematic with no Python/Julia plotting source; its Julia notebook displays the published diagram asset.
The Julia dependencies are declared in `Project.toml` and pinned in `Manifest.toml`.
Python figure 9 was validated with Python 3.11.8, NumPy 1.26.4, pandas 2.1.4, Matplotlib 3.8.0, and IPython 8.20.0.
Run each `plot.ipynb` from its own figure directory; the figure appears inline.
Figure 3 tables are coordinates extracted from the final vector PDF; they reproduce the displayed curves, not an independent numerical calculation.
All tables are already computed plotting coordinates. No numerical solver is included.

| Paper figure | Directory | Source figure | Data files |
|---|---|---|---:|
| 1 | `Fig01_angular_cuts` | `angular_overlap_cut_detection_first_panel.pdf` | 1 |
| 2 | `Fig02_contour_schematic` | `KerrContour.pdf` | 1 |
| 3 | `Fig03_schwarzschild_waveform` | `Schwarzschild_Direct_Part_TEU_Finite_r.pdf` | 3 |
| 4 | `Fig04_kerr_fixed_source_waveform` | `waveform_components.pdf` | 3 |
| 5 | `Fig05_positive_source_kernels` | `kernel_real_axis_vs_contour_with_direct.pdf` | 6 |
| 6 | `Fig06_negative_source_kernels` | `kernel_real_axis_vs_contour_no_direct.pdf` | 6 |
| 7 | `Fig07_isco_plunge_trajectories` | `isco_plunge_equatorial.pdf` | 4 |
| 8 | `Fig08_multispin_plunge_waveforms` | `Kerr_ISCO_Plunge_multispin_l2m2_components_with_OMCY_DW.pdf` | 6 |
| 9 | `Fig09_late_time_qnm` | `Kerr_ISCO_Plunge_multispin_l2m2_late_time_qnm.pdf` | 1 |
| 10 | `Fig10_angular_scaling_maps` | `01b_ell2_m_scaling_maps.pdf` | 1 |
| 11 | `Fig11_qnm_spin_trajectories` | `qnm_spin_trajectories_n0_n41_N41_v2.pdf` | 2 |
| 12 | `Fig12_angular_sheet_tracks` | `angular_sheet_tracks_n0_n41_cut_N41_v3.pdf` | 3 |
| 13 | `Fig13_positive_source_convergence` | `qnm_overtone_positive_wide_N41_deltaU.pdf` | 9 |
| 14 | `Fig14_negative_source_convergence` | `qnm_overtone_negative_wide_N41_deltaU.pdf` | 9 |
