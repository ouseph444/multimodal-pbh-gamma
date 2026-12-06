<div align="center">

# 🌌 multimodal-pbh-gamma

### Distinguishing multi-modal primordial black hole populations with future gamma-ray observations

**Code, data and figures for the e-ASTROGAM forecast of dual-mass PBH populations**

[![Python](https://img.shields.io/badge/Python-3.8%2B-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![Jupyter](https://img.shields.io/badge/Jupyter-notebooks-F37626?logo=jupyter&logoColor=white)](https://jupyter.org/)
[![NumPy](https://img.shields.io/badge/NumPy-SciPy-013243?logo=numpy&logoColor=white)](https://numpy.org/)
[![Parallel](https://img.shields.io/badge/parallel-joblib-2CA02C)](https://joblib.readthedocs.io/)
[![Paper](https://img.shields.io/badge/paper-DARK--D--26--01767-9467BD)](#-citation)

<img src="assets/hero_fig1.png" width="100%" alt="Double-peaked power spectrum, PBH abundance and induced GW spectrum"/>

<sub><b>Fig. 1</b>: a double-peaked curvature power spectrum (left) produces two PBH populations (middle) and a correlated induced gravitational-wave signal in the deci-Hertz band (right).</sub>

</div>

---

## 📖 Table of contents

- [Overview](#-overview)
- [Physics in one page](#-physics-in-one-page)
- [Repository structure](#-repository-structure)
- [Quick start](#-quick-start)
- [Figure 1: power spectrum, abundance and GWs](#-fig1--power-spectrum-pbh-abundance-and-induced-gws)
- [Figure 2: gamma-ray spectra and extragalactic emission](#-fig2--gamma-ray-spectra-and-extragalactic-emission)
- [Figures 3 to 7: sensitivities with systematics](#-fig3_to_fig7--projected-sensitivities-with-background-systematics)
- [Figure 8: statistical validation (Monte Carlo)](#-fig8--statistical-validation-with-pseudo-experiments)
- [Data formats](#-data-formats)
- [Reproducibility and run times](#-reproducibility-and-run-times)
- [Citation](#-citation)
- [Authors and acknowledgements](#-authors-and-acknowledgements)

---

## ✨ Overview

Primordial black holes (PBHs) in the asteroid-mass window, $`10^{15}`$–$`10^{17}`$ g, emit Hawking radiation that peaks in the MeV–GeV band. Inflationary models with several localised features in the curvature power spectrum can produce **two (or more) PBH populations**, whose gamma-ray spectrum then has **two peaks**.

This repository contains everything needed to reproduce the figures and the numerical results of the paper. In particular it addresses the question:

> *Can a future MeV gamma-ray telescope such as **e-ASTROGAM** tell a two-population PBH signal apart from the background **and** from the best-fitting single population?*

| | What the code does |
|---|---|
| 🔭 **Forecast** | Binned Poisson likelihood on Asimov data for the 15 e-ASTROGAM energy bins, $`T=10^8`$ s, region $`\lvert R\rvert<5^\circ`$ around the Galactic Center |
| 🧮 **Model comparison** | Detection ($`\mathrm{TS}_0`$) and identification ($`\mathrm{TS}_{\rm id}`$) of a dual-mass signal, with the single-mass hypothesis fitted over a **continuous** mass and $`f\ge 0`$ |
| 🎲 **Validation** | Monte Carlo pseudo-experiments ($`10^4`$ under $`H_1`$, $`10^5`$ under $`H_0`$) calibrating $`\mathrm{TS}_{\rm id}=9`$ |
| 📉 **Systematics** | Uncorrelated background uncertainty $`\epsilon`$ per bin, shown for $`\epsilon=10^{-3}`$ and $`10^{-2}`$ |
| 🌍 **Extragalactic emission** | Redshifted cosmological flux of the same PBH populations, computed from the Galactic spectra |
| 🧩 **Binning check** | Effect of the overlapping e-ASTROGAM Compton bins on the sensitivity |
| 🌊 **GW counterpart** | Induced GWs from the same power spectrum, compared with DECIGO, BBO, LISA, ET, CE and others |

---

## 🧠 Physics in one page

<details open>
<summary><b>Power spectrum, abundance and GWs (Fig. 1)</b></summary>

```math
\mathcal{P}_R(k) = P_0\ln^2\!\left(\frac{k}{k_f}\right) + \sum_{i=1,2}\frac{A_i}{\sqrt{2\pi}\,\sigma_0}\exp\!\left[-\frac{\ln^2(k/k_{pi})}{2\sigma_0^2}\right],\qquad\sigma^2(M)\simeq\frac{16}{81}\,\mathcal{P}_R\big(k(M)\big)
```

The PBH mass fraction $`\beta(M)`$ follows from Press–Schechter with $`\delta_c=0.414`$, and the induced GW spectrum $`\Omega_{\rm GW}h^2`$ is computed from the second-order kernel. The GW frequency is $`f_{\rm GW}=ck/2\pi \simeq 1~\mathrm{Hz}\,(M/10^{16}\,\mathrm{g})^{-1/2}`$.

</details>

<details open>
<summary><b>Gamma-ray signal and test statistics (Figs. 2–8)</b></summary>

The Galactic flux of a monochromatic population is

```math
\frac{d\Phi_\gamma}{dE_\gamma} = \bar J_D\,\frac{\Delta\Omega}{4\pi}\,\frac{f}{M}\,\frac{\partial N_{\gamma,\rm tot}}{\partial E_\gamma\,\partial t},
\qquad \bar J_D = 1.597\times10^{26}~\mathrm{MeV\,cm^{-2}\,sr^{-1}},\quad \Delta\Omega = 2.39\times10^{-2}~\mathrm{sr},
```

and the counts in bin $`i`$ are $`\mu_i = b_i + s_i`$. With Asimov data $`n_i`$ and test-model counts $`\sigma_i`$,

```math
\mathrm{TS}=2\sum_i\Big[\sigma_i-n_i+n_i\ln\frac{n_i}{\sigma_i}\Big],
\qquad
\mathrm{TS}_{\rm id}(f_1,f_2)=\min_{M,\,f\ge0}\mathrm{TS}\big[\mathrm{Dual}(M_1,M_2,f_1,f_2);\,\mathrm{Single}(M,f)\big].
```

| Comparison | True model (data) | Test model | Shown as |
|---|---|---|---|
| (i) single-mass sensitivity | background | background + single $`(M,f)`$ | Fig. 3, blue curve |
| (ii) dual-mass detection | background + dual | background | Figs. 4–7, gray |
| (iii) dual-mass identification | background + dual | background + best single | Figs. 4–7, blue |

With a background uncertainty $`\epsilon`$ the variance becomes $`n_i(1+\epsilon^2 n_i)`$:
$`\mathrm{TS}\simeq\sum_i(\sigma_i-n_i)^2/[n_i(1+\epsilon^2 n_i)]`$.

</details>

---

## 🗂 Repository structure

```text
multimodal-pbh-gamma/
├── README.md
├── requirements.txt
├── assets/                          # PNG previews used in this README
│
├── fig1/                            # Fig. 1: P_R(k), f(M), Omega_GW h^2
│   ├── fig1.ipynb                   #   main notebook
│   ├── data/                        #   PBH constraints (f vs M) and GW sensitivity curves
│   ├── Powerspectra/                #   constraints on P_R(k)
│   ├── nord.mplstyle                #   plotting style
│   ├── omega_gw_cache.npz           #   cached Omega_GW (recomputed automatically if needed)
│   └── fig1.pdf, fig_1b_mono.pdf, fig_1c.pdf
│
├── fig2/                            # Fig. 2: dual-PBH spectra + extragalactic emission
│   ├── fig2.ipynb                   #   extragalactic flux, bin ratios, TS_0, Fig. 2
│   ├── 15_17DP.csv, 17_16DP.csv, 15_16DP.csv, 15_5_16DP.csv   # Galactic E^2 dPhi/dE
│   ├── COMPTEL.csv, FermiLAT.csv, easto.csv, E1.csv           # experimental curves
│   ├── SM.csv                       #   single-mass bin counts (cross-check)
│   ├── nord.mplstyle
│   └── EG_results/                  #   outputs: fig_EG_spectra.pdf + CSV tables
│
├── fig3_to_fig7/                    # Figs. 3–7: sensitivities with systematics
│   ├── figs3to7_systematics.ipynb   #   Fig. 3 and Figs. 4–7 (statistics only and with eps)
│   ├── compton_bins_check.ipynb     #   overlapping Compton bins (Fig. 3, right panel)
│   ├── SM.csv                       #   single-mass counts: 31 masses x 30 abundances
│   ├── dual_M1-<M1>_M2-<M2>.csv     #   8 dual-mass count tables (30 x 30 abundances each)
│   ├── bins_fmin_table.csv, fig3_bins.pdf
│   └── figures_python/              #   outputs: fig3*.pdf, fig_dual_*.pdf, fig3_fmin_table.csv
│
└── fig8/                            # Fig. 8 and validation tables
    ├── validation.ipynb             #   grid convergence, Monte Carlo, systematics tables
    └── validation_out/              #   outputs: C_q_*.pdf + CSV tables
```

---

## 🚀 Quick start

```bash
git clone https://github.com/ouseph444/multimodal-pbh-gamma.git
cd multimodal-pbh-gamma
python -m pip install -r requirements.txt
jupyter lab
```

Open any notebook and choose **Run → Run All Cells**. Each folder is self-contained; the only path settings to check are listed in the sections below.

> [!TIP]
> All heavy loops run in parallel with `joblib`. The default `N_JOBS = -1` uses every core (for example 80 on a server). Set `N_JOBS = 4` on a laptop.

> [!NOTE]
> The figures use matplotlib's own math rendering, so **no LaTeX installation is needed**. In `fig1.ipynb`, set `USE_TEX = True` to use real LaTeX; this requires `cm-super` and `dvipng`.

---

## 🎨 `fig1/`: Power spectrum, PBH abundance and induced GWs

<table>
<tr>
<td width="33%"><img src="assets/fig1.png"/></td>
<td width="33%"><img src="assets/fig_1b_mono.png"/></td>
<td width="33%"><img src="assets/fig_1c.png"/></td>
</tr>
<tr>
<td align="center"><code>fig1.pdf</code><br/><sub>𝒫<sub>R</sub>(k) with CMB, Lyman-α, FIRAS, PTA and projected constraints</sub></td>
<td align="center"><code>fig_1b_mono.pdf</code><br/><sub>PBH fraction f(M) with existing bounds</sub></td>
<td align="center"><code>fig_1c.pdf</code><br/><sub>Ω<sub>GW</sub>h² vs. detector sensitivities</sub></td>
</tr>
</table>

**Notebook:** `fig1.ipynb`

| Step | Content |
|---|---|
| Model | Eqs. (1)–(5): double-lognormal $`\mathcal{P}_R`$, $`\sigma^2=\tfrac{16}{81}\mathcal{P}_R`$, Press–Schechter $`\beta(M)`$ in analytic `erfc` form, present-day $`f(M)`$ |
| Benchmark | Eq. (2): $`P_0=6.57\times10^{-13}`$, $`k_f=7.7\times10^{23}`$ Mpc⁻¹, $`A_1=0.014`$, $`A_2=0.018`$, $`\sigma_0=0.6`$, peaks at $`10^{16}`$ and $`10^{18}`$ g |
| Induced GWs | Vectorised $`(u+v,\,u-v)`$ grid integral of the second-order kernel (accurate to about 0.1%), parallel over $`k`$, cached in `omega_gw_cache.npz` |
| Labels | Overlapping text labels are pushed apart automatically and kept inside the axes |

**Inputs**

| Folder | Files | Content |
|---|---|---|
| `data/` | `CMB`, `EGg`, `EROS1`, `EROS2`, `Femto`, `GW`, `HSC`, `Radio`, `UFD`, `WD`, `XRY` (`.csv`) | Existing bounds on $`f(M)`$ |
| `data/` | `NanGrav`, `HLVK`, `Gaia` | Current GW bounds (shaded) |
| `data/` | `SKA1`, `LISA1`, `THEIA`, `Mu` (μAres), `ET`, `CE`, `DECIGO_GW`, `BBO_GW` | Projected GW sensitivities (dotted) |
| `data/` | `omega_gw_values.csv` | Earlier $`\Omega_{\rm GW}`$ table (reference only) |
| `Powerspectra/` | `L_U`, `L_L` (Lyman-α), `PL_U`, `PL_L` (Planck), `FIRAS`, `PTA`, `PBHDM` | Existing constraints on $`\mathcal{P}_R(k)`$ |
| `Powerspectra/` | `SKA`, `PIXIE`, `BBO`, `LISA`, `ET`, `STP` (steepest growth) | Projected or theoretical limits on $`\mathcal{P}_R(k)`$ |

**Settings to check:** `BASE` (set it to `"./"` when running inside `fig1/`), `N_JOBS`, `RECOMPUTE_OMEGA`.

---

## 🌈 `fig2/`: Gamma-ray spectra and extragalactic emission

<div align="center">
<img src="assets/fig_EG_spectra.png" width="70%"/>
<br/><sub><b>Fig. 2</b>: Galactic spectra of four dual populations (blue) with the redshifted extragalactic flux of the same populations (purple), compared with COMPTEL and Fermi-LAT limits and the projected e-ASTROGAM sensitivity (black).</sub>
</div>

**Notebook:** `fig2.ipynb` (run inside `fig2/`; it looks for the inputs in the folder itself or in `data/`)

**Method.** The extragalactic flux contains the same combination $`\sum_i (f_i/M_i)\,\partial N_{\gamma,i}/\partial E\partial t`$ as the Galactic flux, evaluated at the emitted energy $`(1+z)E`$:

```math
\frac{d\Phi_{\rm EG}}{dE}(E)=\frac{c\,\rho_{\rm DM,0}}{\bar J_D}\int_0^{z_{\max}}\frac{dz}{H(z)}\;\frac{d\Phi_{\rm Gal}}{dE}\Big|_{(1+z)E},
```

so it follows directly from the Fig. 2 spectra (Planck 2018 cosmology, $`z_{\max}=1100`$, no absorption).

| Inputs | Content |
|---|---|
| `15_17DP.csv` | $`(M,f)=(10^{17}\,\mathrm{g},10^{-2})+(10^{15}\,\mathrm{g},10^{-8})`$ |
| `17_16DP.csv` | $`(10^{16}\,\mathrm{g},10^{-5})+(10^{17}\,\mathrm{g},10^{-2})`$ |
| `15_16DP.csv` | $`(10^{16}\,\mathrm{g},10^{-5})+(10^{15}\,\mathrm{g},10^{-8})`$ |
| `15_5_16DP.csv` | $`(10^{16}\,\mathrm{g},10^{-5})+(5\times10^{15}\,\mathrm{g},10^{-6})`$ |
| `COMPTEL.csv`, `FermiLAT.csv` | Existing limits |
| `easto.csv`, `E1.csv` | Projected e-ASTROGAM $`3\sigma`$ sensitivity (two versions used in different panels) |
| `SM.csv` | Single-mass counts for the consistency check |

| Outputs (`EG_results/`) | Content |
|---|---|
| `fig_EG_spectra.pdf` | Fig. 2 of the paper |
| `EG_benchmarks.csv` | Extragalactic/Galactic counts and $`\mathrm{TS}_0`$ with and without the extragalactic part |
| `EG_bin_ratios.csv` | Extragalactic/Galactic ratio in each of the 15 bins |
| `EG_check_SM.csv` | Recomputed Galactic counts / `SM.csv` (≈ 1 validates units and binning) |

**Key result:** the extragalactic photons add **9.5–10.6%** to the counts and increase $`\mathrm{TS}_0`$ by 7–14%. The detection thresholds therefore change by only **3–6%**.

---

## 📊 `fig3_to_fig7/`: Projected sensitivities with background systematics

<table>
<tr>
<td width="50%"><img src="assets/fig3_sys.png"/></td>
<td width="50%"><img src="assets/fig_dual_M1-1e16_M2-1e15_sys.png"/></td>
</tr>
<tr>
<td align="center"><sub><b>Fig. 3</b>: single-mass sensitivity (blue) and with ε = 10⁻³, 10⁻² (orange, red)</sub></td>
<td align="center"><sub><b>Fig. 7 (left)</b>: (10¹⁶, 10¹⁵) g. Gray: detection; blue: identification; hatched: existing bounds</sub></td>
</tr>
</table>

### `figs3to7_systematics.ipynb`

| Paper figure | Panels (left, right) | Output files in `figures_python/` |
|---|---|---|
| Fig. 3 | single-mass $`f_{\min}(M)`$ | `fig3.pdf`, `fig3_sys.pdf`, `fig3_fmin_table.csv` |
| Fig. 4 | $`(10^{16},5\times10^{17})`$, $`(10^{16},10^{17})`$ g | `fig_dual_M1-1e16_M2-5e17[_sys].pdf`, `fig_dual_M1-1e16_M2-1e17[_sys].pdf` |
| Fig. 5 | $`(10^{16},5\times10^{16})`$, $`(10^{16},1.25\times10^{16})`$ g | `fig_dual_M1-1e16_M2-5e16[_sys].pdf`, `fig_dual_M1-1e16_M2-1.25e16[_sys].pdf` |
| Fig. 6 | $`(10^{16},8\times10^{15})`$, $`(10^{16},5\times10^{15})`$ g | `fig_dual_M1-1e16_M2-8e15[_sys].pdf`, `fig_dual_M1-1e16_M2-5e15[_sys].pdf` |
| Fig. 7 | $`(10^{16},10^{15})`$, $`(10^{17},10^{15})`$ g | `fig_dual_M1-1e16_M2-1e15[_sys].pdf`, `fig_dual_M1-1e17_M2-1e15[_sys].pdf` |

Files without `_sys` show the statistics-only regions. Files with `_sys` add the detection (dashed) and identification (solid) boundaries for each $`\epsilon`$.

**How it works**

1. Each dual-mass table is decomposed as $`n_i=b_i+f_1a_i+f_2c_i`$ by linear least squares, giving the exact single-population spectra of $`M_1`$ and $`M_2`$.
2. The test statistics are evaluated on a fine $`161\times161`$ grid in $`(\log f_2,\log f_1)`$.
3. **Continuous single-mass fit:** the `SM.csv` spectra are interpolated in $`\log M`$ (monotone cubic), scanned at 50 masses per decade, and refined by a golden-section search. $`f\ge0`$ is profiled with Newton steps, and the spectra at $`M_1`$ and $`M_2`$ are always included.
4. `FIT_MODE = "grid"` reproduces the older discrete-grid minimisation for comparison (outputs get the suffix `_gridfit`). It overestimates $`\mathrm{TS}_{\rm id}`$ for close masses.

| Setting | Default | Meaning |
|---|---|---|
| `EPS_DRAW` | `[1e-3, 1e-2]` | Background uncertainties drawn in the `_sys` figures |
| `N_PLANE` | `161` | Grid points per axis in the $`f_2`$–$`f_1`$ plane |
| `FIT_MODE` | `"continuous"` | `"continuous"` (paper) or `"grid"` (comparison) |
| `MASS_PER_DECADE` | `50` | Density of the coarse mass scan |
| `N_JOBS` | `-1` | Parallel processes (one panel per process) |

**Existing bounds used for the hatched regions**

| $`M`$ [g] | $`10^{15}`$ | $`5\times10^{15}`$ | $`8\times10^{15}`$ | $`10^{16}`$ | $`1.25\times10^{16}`$ | $`5\times10^{16}`$ | $`10^{17}`$ | $`5\times10^{17}`$ |
|---|---|---|---|---|---|---|---|---|
| $`f_{\max}`$ | $`2.02\times10^{-8}`$ | $`8.94\times10^{-6}`$ | $`3.41\times10^{-5}`$ | $`7.18\times10^{-5}`$ | $`1.51\times10^{-4}`$ | $`1.73\times10^{-2}`$ | $`0.412`$ | $`1`$ |

### `compton_bins_check.ipynb`: overlapping Compton bins

<div align="center">
<img src="assets/fig3_bins.png" width="45%"/>
<br/><sub><b>Fig. 3 (right)</b>: f<sub>min</sub> with all 15 bins and with two non-overlapping subsets of the Compton bins.</sub>
</div>

The five e-ASTROGAM Compton bins ($`[0.15,0.45]`$, $`[0.25,0.75]`$, $`[0.5,1.5]`$, $`[1,3]`$, $`[2.5,7.5]`$ MeV) overlap. The notebook repeats the Fig. 3 analysis with Compton bins $`\{1,3,5\}`$ and $`\{2,4\}`$ (each plus the ten pair-production bins). The thresholds change by **< 0.1% for $`M\le10^{16}`$ g** and by at most a **factor 1.4 (0.15 dex)** for heavier masses.

Outputs: `bins_fmin_table.csv`, `fig3_bins.pdf`.

---

## 🎲 `fig8/`: Statistical validation with pseudo-experiments

<table>
<tr>
<td width="50%"><img src="assets/C_q_M1-1e16_M2-5e15_2.png"/></td>
<td width="50%"><img src="assets/fig_dual_M1-1e16_M2-5e15_sys.png"/></td>
</tr>
<tr>
<td align="center"><sub><b>Fig. 8 (right)</b>: distribution of q under H₀ (gray) and H₁ (blue) at a benchmark on the TS<sub>id</sub> = 9 boundary</sub></td>
<td align="center"><sub><b>Fig. 6 (right)</b>: (10¹⁶, 5×10¹⁵) g; systematics shrink the identification region much faster than the detection region</sub></td>
</tr>
</table>

**Notebook:** `validation.ipynb`

| Part | What it does | Output (`validation_out/`) |
|---|---|---|
| **A** Inputs | Unit spectra from `SM.csv`; decomposition of each dual table into $`f_1a+f_2c`$ | — |
| **B** Grid convergence | $`\mathrm{TS}_{\rm id}`$ with the discrete grid vs. the continuous fit; $`\mathrm{TS}_{\rm id}`$ as $`M_2\to M_1`$ | `B_grid_vs_continuous.csv`, `B_limit_M2_to_M1.csv` |
| **C** Monte Carlo | Benchmarks with Asimov $`\mathrm{TS}_{\rm id}=9`$; $`10^4`$ toys under $`H_1`$, $`10^5`$ under $`H_0`$; statistic $`q`$ | `C_monte_carlo.csv`, `C_q_<pair>_<k>.pdf` |
| **D** Systematics | Threshold ratios for $`\epsilon=10^{-4},10^{-3},10^{-2}`$ (dual and single mass) | `D_systematics_dual.csv`, `D_systematics_single.csv` |

The Monte Carlo statistic for fixed $`(M_1,M_2)`$ is

```math
q=\min_{M,\,f}D\big[n;\mathrm{Single}(M,f)\big]-\min_{f_1,f_2\ge0}D\big[n;\mathrm{Dual}(M_1,M_2,f_1,f_2)\big],
```

which equals $`\mathrm{TS}_{\rm id}`$ on the Asimov data set.

**Key results**

- $`q\ge9`$ under $`H_0`$ corresponds to **3.0–3.2σ** (one-sided, local).
- The median of $`q`$ under $`H_1`$ is 7.5–8.9, so the Asimov boundaries reproduce the median outcome to within **0.1σ**.
- The discrete mass grid overestimates $`\mathrm{TS}_{\rm id}`$ by about 40% at $`M_1/M_2=2`$ and by more than 10× at $`M_1/M_2=1.25`$. For mass ratios of 5 or more the two methods agree to about 1%.

> [!IMPORTANT]
> `validation.ipynb` reads `SM.csv` and the `dual_*.csv` files from `DIR`. Either copy them into `fig8/`, or set
> `DIR = "../fig3_to_fig7"` and `OUT = "validation_out"` in the first code cell.

| Setting | Default | Meaning |
|---|---|---|
| `N_TOYS_H1`, `N_TOYS_H0` | `10_000`, `100_000` | Pseudo-experiments per benchmark |
| `N_POINTS_PER_PAIR` | `3` | Benchmarks on the $`\mathrm{TS}_{\rm id}=9`$ boundary |
| `MC_FILES` | three pairs | Pairs used for the Monte Carlo |
| `EPS_LIST` | `[1e-4, 1e-3, 1e-2]` | Background uncertainties in part D |
| `N_JOBS`, `TOYS_PER_TASK` | `80`, `1000` | Parallel processes and block size |
| `SEED` | `12345` | Random seed |

---

## 📄 Data formats

<details>
<summary><b>Click to expand</b></summary>

**Energy bins** (15, e-ASTROGAM): Compton domain 0.15–7.5 MeV (5 overlapping bins, $`\Delta E=E`$), pair-production domain 7.5 MeV–4 GeV (10 contiguous bins).

**Background** ($`T=10^8`$ s, $`\lvert R\rvert<5^\circ`$), hard-coded as `BKG` in every notebook:
```
3785204533 1399333755 1554657413 200292221 121018887   # Compton bins 1-5
1048827 1509075 1487671 1079650 801300 471637 393639 301132 235517 83172   # pair bins 6-15
```

| File | Header | Columns | Rows |
|---|---|---|---|
| `SM.csv` | yes | `MPBH` [g], `FPBH`, `flux_bin1` … `flux_bin15` (expected signal counts) | 31 masses ($`10^{15}`$–$`10^{18}`$ g, 0.1 dex) × 30 abundances |
| `dual_M1-<M1>_M2-<M2>.csv` | yes | `F1`, `F2`, `flux_bin1` … `flux_bin15` | 30 × 30 abundance grid |
| `fig2/*DP.csv` | no | $`E_\gamma`$ [MeV], $`E_\gamma^2\,d\Phi/dE`$ [MeV cm⁻² s⁻¹] | spectrum |
| `fig2/COMPTEL.csv` etc. | no | $`E_\gamma`$ [MeV], $`E_\gamma^2\,d\Phi/dE`$ | limit or sensitivity |
| `fig1/data/*.csv` | no | $`M`$ [g], $`f_{\max}`$ **or** $`f_{\rm GW}`$ [Hz], $`\Omega_{\rm GW}h^2`$ | curve |
| `fig1/Powerspectra/*.csv` | no | $`k`$ [Mpc⁻¹], $`\mathcal{P}_R`$ | curve |

The photon spectra behind `SM.csv`, the dual tables and the Fig. 2 files were computed with **BlackHawk v2.0** (primary photons, final-state radiation and $`\pi^0`$ decay) and integrated over the e-ASTROGAM effective area for each bin.

</details>

---

## ⏱ Reproducibility and run times

| Notebook | Laptop (4 cores) | Server (80 cores) |
|---|---|---|
| `fig1/fig1.ipynb` | ~30 s (first run), ~5 s with cache | a few seconds |
| `fig2/fig2.ipynb` | ~1 min | < 1 min |
| `fig3_to_fig7/figs3to7_systematics.ipynb` | tens of minutes | a few minutes |
| `fig3_to_fig7/compton_bins_check.ipynb` | seconds | seconds |
| `fig8/validation.ipynb` | hours (use fewer toys) | a few minutes |

For a quick look at `validation.ipynb`, set `N_TOYS_H1 = 2000` and `N_TOYS_H0 = 5000`.

**Requirements**: Python ≥ 3.8 with `numpy`, `scipy`, `pandas`, `matplotlib`, `joblib` and `jupyter` (see `requirements.txt`).

---

## 📚 Citation

If you use this code or data, please cite:

```bibtex
@article{Ouseph:2025ygv,
    author = "Ouseph, C. J. and Busoni, Giorgio and Gargalionis, John and Kang, Sin Kyu and Williams, Anthony G.",
    title = "{Probing Double-Peaked Gamma-Ray Spectra from Primordial Black Holes with Next-Generation Gamma-Ray Experiments}",
    eprint = "2507.16244",
    archivePrefix = "arXiv",
    primaryClass = "hep-ph",
    month = "7",
    year = "2025"
}
```

Please also cite the tools and data the analysis relies on: BlackHawk (Arbey & Auffinger 2019, 2021), the e-ASTROGAM performance study (De Angelis et al. 2017), Agashe et al. (2022) for the background treatment, and the sources of the constraint and sensitivity curves listed in the paper.

---

## 👥 Authors and acknowledgements

| | |
|---|---|
| **C. J. Ouseph** | Seoul National University of Science and Technology · [ouseph444.github.io](https://ouseph444.github.io) |
| **Giorgio Busoni** | University of Adelaide, ARC CoE for Dark Matter Particle Physics |
| **John Gargalionis** | University of Adelaide, ARC CoE for Dark Matter Particle Physics |
| **Sin Kyu Kang** (corresponding) | Seoul National University of Science and Technology |
| **Anthony G. Williams** | University of Adelaide, ARC CoE for Dark Matter Particle Physics |

Supported by the National Research Foundation of Korea (NRF-2023R1A2C100609111) and the ARC Centre of Excellence for Dark Matter Particle Physics (CE200100008).

<div align="center">
<sub>Questions or issues? Please open an <a href="../../issues">issue</a>.</sub>
</div>
