# Dynamical heterogeneity as quasiparticle spectroscopy

This repository contains the processed data supporting the manuscript:

**Dynamical heterogeneity as quasiparticle spectroscopy**  
M. Bieringer, G. Teza, C. Castelnovo, R. Moessner, [arXiv:2612.27172](https://arxiv.org/abs/2612.27172) (2026)

## Contents

- `data/`: CSV files containing the data plotted in the figures of the manuscript, organised in one subdirectory per figure (`fig1/`, `fig3/`, `fig5/`), with one CSV file per panel. Figures 2 and 4 have no data files (see below).

## Data

Each subdirectory `data/figN/` contains the data shown in Figure N of the manuscript. Files are named after the panel they belong to (e.g. `fig1b.csv`). Only data visible in the figures are included (points inside the plotted axis ranges); purely schematic panels and guide-to-the-eye power laws are not included.

All files are plain comma-separated text. Lines starting with `#` are comments describing the panel, the plotted quantities, units and any rescaling applied for the plot.

Files that contain several data sets (several temperatures, or the `SM` / `bSM` simulations) store them side by side, with a two-line header: the first line names the data set (repeated over its columns), the second line names the columns. Shorter data sets are padded with empty cells. These files can be loaded, for example, with

```python
import pandas as pd
df = pd.read_csv("data/fig1/fig1d1.csv", comment="#", header=[0, 1])
sm = df["SM"].dropna()   # columns T, rho, chi4_star
```

Curves at several temperatures that share a time axis (e.g. `fig3.csv`) are stored with a single time column `t`, rounded to 6 significant digits, and one column per temperature; an empty cell means that curve has no point at that time. These files, and all files with a single data set, have a one-line header and are read with

```python
df = pd.read_csv("data/fig3/fig3.csv", comment="#")
curve = df[["t", "T/J=0.25"]].dropna()
```

### Figure 1

Panel a (left column) is schematic; no data are provided.

| File | Panel | Content |
|---|---|---|
| `fig1b.csv` | b | Four-point susceptibility χ₄(t) from SM simulations at five temperatures. Data sets: `T/J=...`; columns `t`, `chi4`. |
| `fig1b_model_parameters.csv` | b | Parameters ρ̄, γ, τ of the analytical kinetic model (dashed lines) for each temperature. The model curve is χ₄(t) = ρ̄ γ² f(t) exp(−2γρ̄t) with f(t) = 2τ [t + τ(e^(−t/τ) − 1)]. Columns: `T_over_J`, `rhobar`, `gamma`, `tau`. |
| `fig1c.csv` | c | χ₄(t) of the bSM simulation, rescaled to compare with the experiment (rescaling factors in the file header). Columns: `t` (s), `chi4` (10³ k_B K/J). The experimental curve is not included (see below). |
| `fig1d1.csv` | d, sub-panel 1 | Peak height χ₄* versus monopole density ρ (monopoles per tetrahedron) for the simulations. Data sets: `SM`, `bSM`; columns `T` (units of J), `rho`, `chi4_star`. The experimental points are not included (see below). |
| `fig1d2.csv` | d, sub-panel 2 | Peak height χ₄* versus peak time t* (s) for the simulations. Data sets: `SM`, `bSM`; columns `T` (units of J), `t_star`, `chi4_star`. The experimental points are not included (see below). |

Sub-panel 3 of panel d shows only experimental data; no file is provided.

**Experimental curve in Fig. 1c and Fig. 1d, sub-panel 3.** This is the column T = 0.6007 K (header value 0.600671140939597) of the file `Data_F4A_Chi4_vs_tau_and_T.csv` of the published data set (see [Experimental data](#experimental-data)), i.e. χ₄(τ) in units of k_B K/J versus τ = t in s. Fig. 1c shows χ₄ divided by 10³. Fig. 1d, sub-panel 3 shows χ₄(t)/χ₄* versus t/t*, where χ₄* = 832122.24 k_B K/J is the maximum of the curve, reached at t* = 0.5777746 s.

**Experimental points in Fig. 1d, sub-panel 1.** For each temperature T < 1.21 K in the file `Data_F4A_inset_Chi4_vs_tau.csv` of the published data set (see [Experimental data](#experimental-data)), χ₄* is the maximum of χ₄(τ, T) over τ, multiplied by 10⁻⁴. The monopole density ρ is computed from T (in K) with Debye–Hückel theory, with Δ = 4.7 K and E_nn = 3.06 K: starting from ρ = 2e^(−Δ/T) / (1 + 2e^(−Δ/T)), iterate ten times

x = Δ/T − (E_nn / 2T) · α√ρ / (1 + α√ρ),  ρ = 2e^(−x) / (1 + e^(−x)),  with α = √(3√3 π E_nn / 2T).

**Experimental points in Fig. 1d, sub-panel 2.** These are the published values of Fig. 4 of the reference: t* = τ₄ and χ₄* = max(χ₄) from the files `Data_F4C_tauN_and_tauChi_and_tau4_vs_1_over_T.csv` (column 4) and `Data_F4B_maxChi4_vs_1_over_T.csv` (column 2). Equivalently, t* and χ₄* are the position and value of the maximum over τ of χ₄(τ, T) in `Data_F4A_inset_Chi4_vs_tau.csv`. In the figure χ₄* is multiplied by 5 × 10⁻⁵.

### Figure 2

Figure 2 is schematic; no data are provided.

### Figure 3

| File | Part of figure | Content |
|---|---|---|
| `fig3.csv` | main panel | Four-point susceptibility χ₄(t) of 2D spin ice at eight temperatures. Columns: `t` (simulation units), then one column `T/J=...` per temperature. |
| `fig3_inset.csv` | inset | Time t* and value χ₄* of the maximum of χ₄(t) for all simulated temperatures. Columns: `T_over_J`, `t_star`, `chi4_star`. |

### Figure 4

No data files are provided for Figure 4: all points are published experimental data (see [Experimental data](#experimental-data)). They are the time t* and value χ₄* of the maximum over τ of χ₄(τ, T), taken from the file `Data_F4A_inset_Chi4_vs_tau.csv` of the published data set. Panel a shows χ₄* vs 1/T, panel b χ₄* vs t*, panel c t* vs 1/T.

Dashed line in panel a: fit ln χ₄* = A/T + B to the points with 1.3 K⁻¹ < 1/T < 1.8 K⁻¹ (dotted lines), with A = 6.427 K (= 2J in the legend) and B = 2.434 (χ₄* in units of k_B K/J).

### Figure 5

| File | Panel | Content |
|---|---|---|
| `fig5a.csv` | a | Four-point susceptibility χ₄(t) of the 3D Ising model (paramagnet/ferromagnet). Columns: `t` (simulation units), then one column `T/J=...` per temperature. |
| `fig5b1.csv` | b, sub-panel 1 | χ₄(t) of the Ising lattice gauge theory below T_c. Columns: `t` (Monte Carlo sweeps), then one column `T/J=...` per temperature. |
| `fig5b2.csv` | b, sub-panel 2 | Same as `fig5b1.csv`, above T_c. |
| `fig5b3_b4.csv` | b, sub-panels 3 and 4 | Peak height χ₄* of the lattice gauge theory, shown against ρ̄ = (1 − ⟨U_p⟩)/2 (sub-panel 3) and against T (sub-panel 4). Columns: `rho_bar`, `T_over_J`, `chi4_star`. The parameters of the power-law fit in sub-panel 3 are given in the file header. |
| `fig5b5.csv` | b, sub-panel 5 | ℓ for the temperatures below T_c; the corresponding χ₄* are in `fig5b3_b4.csv`. Columns: `T_over_J`, `ell`. |

## Experimental data

Some panels show previously published experimental data on Dy₂Ti₂O₇, which are **not** a result of this work:

- Figure 1c and Figure 1d, sub-panel 3: experimental curve (not included in this repository; column T = 0.6007 K of the file `Data_F4A_Chi4_vs_tau_and_T.csv` of the published data set, see Figure 1 above)
- Figure 1d, sub-panel 1: experimental points (not included in this repository; derived from the file `Data_F4A_inset_Chi4_vs_tau.csv` of the published data set, see Figure 1 above)
- Figure 1d, sub-panel 2: experimental points (not included in this repository; published values of t* = τ₄ and χ₄*, see Figure 1 above)
- Figure 4: all data (not included in this repository; taken from the file `Data_F4A_inset_Chi4_vs_tau.csv` of the published data set)

These data are taken from

> J. Dasini, C. Carroll, J. Murphy, C. Dawson, H. Takahashi, S. Sharma, F. Jerzembeck, S. J. Blundell, G. M. Luke, J. C. Séamus Davis, *Discovery of dynamical heterogeneity in a supercooled magnetic monopole fluid*, Proc. Natl. Acad. Sci. U.S.A. **123**, e2528457123 (2026), [doi:10.1073/pnas.2528457123](https://doi.org/10.1073/pnas.2528457123).
>
> Published data set: C. Carroll, J. Dasini, *Discovery of Dynamical Heterogeneity in a Supercooled Magnetic Monopole Fluid*, Zenodo (2026), [doi:10.5281/zenodo.20218561](https://doi.org/10.5281/zenodo.20218561).

**If you use the experimental data, please cite these references.**

Raw data and intermediate files are not included here because they are redundant or large. They are available from the corresponding author upon reasonable request.

## Citation

If you use this data, please cite the associated manuscript.
