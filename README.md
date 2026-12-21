![ZScope banner](https://raw.githubusercontent.com/Tecush/ZScope/main/images/splash.png)

<div align="center">
  <img width="76" height="76" alt="ZScope icon" src="https://github.com/user-attachments/assets/c23f0756-3dc3-46ac-a2b2-4c69e630ff50" />

  <h1>ZScope</h1>
  <p><strong>An integrated platform for electrochemical impedance analysis, from measured spectra to physical quantities</strong></p>

  <p>
    <a href="https://github.com/Tecush/ZScope/releases/latest"><img src="https://img.shields.io/github/v/release/Tecush/ZScope?label=Latest%20release&style=flat-square" alt="Latest release"></a>
    <a href="https://img.shields.io/github/downloads/Tecush/ZScope/total"><img src="https://img.shields.io/github/downloads/Tecush/ZScope/total?label=Downloads%20(all%20releases)&style=flat-square" alt="Total downloads across GitHub releases"></a>
    <a href="https://doi.org/10.5281/zenodo.20357547"><img src="https://zenodo.org/badge/DOI/10.5281/zenodo.20357547.svg" alt="DOI"></a>
    <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-green?style=flat-square" alt="MIT license"></a>
    <a href="https://github.com/Tecush/ZScope/issues"><img src="https://img.shields.io/github/issues/Tecush/ZScope?style=flat-square" alt="Open issues"></a>
    <img src="https://img.shields.io/badge/Platform-Windows-blue?style=flat-square" alt="Windows">
    <img src="https://img.shields.io/badge/Offline%20desktop%20app-Yes-informational?style=flat-square" alt="Offline desktop application">
  </p>

  <p>
    <a href="#overview">Overview</a> ·
    <a href="#what-zscope-can-do">Capabilities</a> ·
    <a href="#workflow">Workflow</a> ·
    <a href="#verification-and-limitations">Verification</a> ·
    <a href="#download-and-installation">Download</a> ·
    <a href="#citation">Citation</a>
  </p>
</div>

---

## Overview

**ZScope is a Windows desktop application for electrochemical impedance spectroscopy (EIS) modelling and analysis.** It brings circuit construction, interactive simulation, parameter fitting, data validation, uncertainty estimation, distribution-of-relaxation-times (DRT) analysis, and conversion of fitted parameters into physical quantities into one workflow. It also analyses intensity-modulated photocurrent and photovoltage spectra (IMPS/IMVS) of photoelectrodes and solar cells.

The central idea is to keep the circuit, measured spectrum, simulated response, fitted parameters, and reported quantities connected. Build or edit a circuit visually, see how it changes the spectrum, fit it to experimental data, assess the fit and parameter uncertainty, and report derived quantities with their units and assumptions.

ZScope is designed for researchers working with electrochemical systems, materials, devices, and processes. It can be used for applications including solid-state electrolytes and ceramics, batteries, fuel cells, corrosion, coatings, electrochromic materials, and porous electrodes.

> **Distribution:** ZScope is provided as a ready-to-install Windows application. Python does not need to be installed. The application is intended to run locally; this repository is the software's download and documentation page, not a public source-code distribution.

## What ZScope can do

### Interactive circuit modelling and simulation

- Construct equivalent circuits on a graphical canvas or use circuit notation.
- Simulate the circuit response and update Nyquist, Bode, and phase plots as circuit topology or parameter values change.
- Overlay simulated responses with measured spectra to explore how individual elements influence the result.
- Work with general nodal circuit networks rather than being restricted to simple nested series/parallel expressions.
- Use built-in elements including resistors, capacitors, inductors, constant-phase elements, diffusion elements, Gerischer elements, and transmission-line models.
- Define custom impedance or admittance elements through the interface.

### Fitting and model assessment

- Fit circuit parameters to measured complex-impedance data.
- Configure fitting options, parameter bounds, weighting, loss functions, and search strategies.
- Use multi-start and optional global-search approaches to reduce dependence on a single initial guess.
- Compare retained candidate circuits using information criteria such as AICc, AIC, and BIC, where available.
- Inspect residuals and parameter uncertainty rather than relying on a fit curve alone.
- Use optional Bayesian Markov chain Monte Carlo (MCMC) analysis to examine parameter distributions, correlations, and credible intervals.

### Data validation and DRT

- Perform Kramers–Kronig (KK) consistency checks to help assess whether a spectrum is compatible with the assumptions used in impedance analysis. The check fits a linear Kramers–Kronig model and reports a verdict statistic that compares the residuals with the noise level estimated from the spectrum itself, together with a plot of the signed residuals against frequency.
- Calculate a distribution of relaxation times (DRT) using non-negative regularisation, with the regularisation strength chosen from the L-curve.
- Inspect DRT features and use the result to support circuit interpretation.
- Treat validation, fitting, and DRT as complementary analyses: none by itself proves that a chosen circuit is physically unique.

### From fitted parameters to physical quantities

- Apply sample-geometry corrections and unit-aware transformations to relevant fitted quantities.
- Calculate quantities such as area-specific resistance, resistivity, and conductivity when the required inputs and assumptions are available.
- Estimate effective capacitance from a constant-phase element using documented conversion approaches.
- Carry units and relevant conventions into the reported results so derived values are easier to interpret and reproduce.
- Analyse a series of fits against temperature, pressure, time or potential: activation energy (Arrhenius, in two conventions), reaction order (power law), rate constant and half-life (exponential), and flat-band potential and dopant density (Mott–Schottky), each with its propagated uncertainty.

### IMPS and IMVS

- Analyse intensity-modulated photocurrent and photovoltage spectra in a dedicated window, as a series over light intensity or bias.
- Report characteristic frequencies and time constants for every arc, charge-transfer and recombination rate constants, collection efficiency from matched IMPS/IMVS pairs, and diffusion coefficient and diffusion length when the film thickness is given.

### Import, projects, and reporting

- Import measured spectra from supported data files and map frequency, real-impedance, and imaginary-impedance columns.
- Inspect the data and compare measured and fitted responses in the main plots.
- Save a project containing the data and analysis state, then reopen it to continue working.
- Export plots and analysis results for further examination, reporting, and publication preparation.
- Drive the same analyses from Python scripts, either through the importable scripting interface or in the script editor inside the application, so that a complete workflow can be recorded and repeated.

## Workflow

A typical analysis can follow these steps:

1. **Import** the measured impedance spectrum.
2. **Check data consistency** using KK analysis and inspect the residual pattern.
3. **Construct a circuit** using the graphical canvas, circuit notation, or a suitable starting model.
4. **Simulate interactively** to understand how the proposed circuit responds.
5. **Fit the circuit** and inspect parameter estimates, bounds, and residuals.
6. **Assess uncertainty and model alternatives** using the available uncertainty analysis and information criteria.
7. **Use DRT as a complementary view** of the relaxation behaviour where appropriate.
8. **Calculate physical quantities** using the relevant geometry, units, and stated model assumptions.
9. **Save and export** the project, plots, and results.

The steps are a guide rather than a guarantee that every dataset supports every analysis. The appropriate model and the reliability of derived quantities depend on data quality, identifiability, experimental conditions, and physical assumptions.

## Verification and limitations

ZScope's numerical methods were tested against synthetic spectra with known parameters, against closed-form calculations, and on published measured spectra. The accompanying software paper reports tests of the circuit solver, KK validation, DRT resolution, parameter recovery, uncertainty estimates, and the conversion of fitted parameters into physical quantities.

Examples of verification reported in the paper include:

- **Circuit solution:** six circuits, including an unbalanced Wheatstone bridge that admits no series or parallel reduction, were compared with closed-form impedances at 400 frequencies from 10⁻⁴ to 10⁷ Hz. The largest relative deviation was 6.1 × 10⁻¹⁵, the level of double-precision rounding.
- **KK checks:** 15,600 synthetic spectra established the false-alarm rate on compliant data and the detection rate for drifting data. Detection of the drifts tested falls substantially at 1% measurement noise, so a compliant verdict on noisy data means that no violation was detected, not that none exists.
- **DRT:** 1,080 synthetic spectra established how far apart two processes must be in relaxation time to be resolved as separate peaks at each noise level.
- **Parameter recovery:** 150 fits of five reference circuits from random starting values, without noise and at 2% and 5% noise, all converged. For the identifiable circuits the median error of every parameter was below 4.3% at 2% noise and below 6.1% at 5% noise. A deliberately non-identifiable circuit was flagged by the identifiability diagnostics in 8 of 10 fits. On 54 measured cells, the fitted parameters agreed with an independent implementation (impedance.py) to better than 0.05%.
- **Uncertainty estimates:** 2,160 fits compared the ordinary least-squares and the robust (sandwich) covariance estimators. When the noise differed from the assumed model, the sandwich estimator kept the coverage of nominal 95% intervals at 93.0% to 93.9%, against 88.7% to 89.2% for the ordinary estimator. Bayesian credible intervals covered the true values at 91.7% to 95.0%.
- **Physical quantities:** all 50 checks of the geometric transformations reproduced their closed-form values exactly. In series of simulated spectra, activation energy, reaction order, rate constant, dopant density and flat-band potential were recovered with biases below 0.7%, and with reported uncertainties consistent with the scatter between series.

These tests support the implementation of the methods under the tested conditions; they do **not** establish that every fitted circuit is unique or that fitted elements automatically correspond to distinct physical mechanisms. Correlated parameters, overlapping relaxation processes, noise, model choice, and experimental non-stationarity can limit interpretation. See the paper and Supporting Information for the test designs, quantitative results, and limitations.

## Download and installation

**[Download the latest Windows release](https://github.com/Tecush/ZScope/releases/latest)**

1. Open the latest release page.
2. Download the installer or packaged application provided under **Assets**.
3. Run it and follow the installation instructions.
4. Start ZScope from the installed application.

A separate Python installation is not required. For release history and older versions, visit the [all releases page](https://github.com/Tecush/ZScope/releases).

### About the download counter

The badge at the top reports the **combined download count of assets attached to GitHub Releases across all versions** of ZScope. It is provided by GitHub's release-download statistics through Shields.io. It does not count repository clones, page views, downloads from mirrors, or files distributed outside those release assets.

## Paper and citation

If ZScope is useful in your research, please cite the software and its accompanying paper. The DOI below is the software archive DOI and is intended to remain stable across releases.

**Software DOI:** [10.5281/zenodo.20357547](https://doi.org/10.5281/zenodo.20357547)

```bibtex
@software{zscope2026,
  author  = {Mohammadi, Tecush and Sharifi, Tayebeh},
  title   = {ZScope},
  year    = {2026},
  version = {3.4.0},
  doi     = {10.5281/zenodo.20357547},
  url     = {https://github.com/Tecush/ZScope}
}
```

For the exact bibliographic details of the software paper, please use the published article record.

The synthetic spectra, numerical results and benchmark scripts behind the verification reported in the paper are available at [10.5281/zenodo.24739411](https://doi.org/10.5281/zenodo.24739411).

## Support and contact

- **Issues and feature requests:** [GitHub Issues](https://github.com/Tecush/ZScope/issues)
- **Developer:** Tecush Mohammadi
- **Email:** [tecush@gmail.com](mailto:tecush@gmail.com)
- **GitHub:** [@Tecush](https://github.com/Tecush)

Please include the ZScope version, a short description of the problem, and (where possible) a minimal example or project file when reporting a software issue. Remove confidential or sensitive experimental information before sharing files.

---

<div align="center">
  <p><em>Built for researchers who want to connect impedance models with interpretable results.</em></p>
  <a href="https://github.com/Tecush/ZScope/releases/latest"><img src="https://img.shields.io/badge/Download-ZScope-blue?style=for-the-badge" alt="Download ZScope"></a>
</div>
