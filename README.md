# SpintrapFIT

**Simulation and fitting of isotropic, multi-species EPR spectra of spin adducts — in a single HTML file that runs locally.**

SpintrapFIT simulates the superposition of several radical species (DMPO, DEPMPO, PBN, POBN adducts and others) and adjusts couplings, linewidths, lineshape, g shift and relative concentrations to fit an experimental spectrum. It is an independent reimplementation of the method published by D. R. Duling (1994) for the NIEHS WinSim program. It runs on any recent Windows, macOS or Linux machine, with no installation.

## Getting started

1. Download `SpintrapFIT.html` (from this repository or from the Releases page).
2. Double-click it: it opens in your web browser (Edge, Chrome, Firefox or Safari).
3. Click **Open spectrum…**, or **Example** to try a synthetic DMPO/•OH + DMPO/•OOH mixture.

Nothing is installed and nothing is sent anywhere: the file makes no network requests and works fully offline. The last session is kept in the browser's local storage on that machine.

## Features

* Up to 10 species, each with up to 16 sets of equivalent nuclei (¹H, ¹³C, ³¹P, ¹⁵N, ¹⁹F, ²H, ¹⁴N, I = 3/2, 5/2, 7/2).
* Trap nitrogen as ¹⁴N or ¹⁵N, with an optional separate linewidth for each nitrogen line (low field / centre / high field).
* Mixed Lorentzian/Gaussian lineshape, g shift, relative concentrations shown in %.
* Exact modelling of field modulation (Bessel functions) and of the detector time constant (RC filter); 0th, 1st or 2nd harmonic.
* Fitting with **LMB1** (the rule-based perturbation algorithm of the paper) or **Simplex** (Nelder–Mead with random restarts); a “fit” box for every parameter; adjustable fit range; optional offset or offset + slope baseline; stop and undo.
* Correlation R and sum of squared residuals; residual plot; per-species components; drag-to-zoom.
* Templates with indicative literature couplings for common adducts (aqueous solution): DMPO/•OH, •OOH, •CH₃, CO₂•⁻, •CH(OH)CH₃, •SO₃⁻, •H; DEPMPO/•OH; PBN/•CH₃; POBN/•CH(OH)CH₃; nitroxide. Check them against the literature for your own conditions.

### File formats read

|Format|Files|
|-|-|
|Text, 2 columns (field in G, intensity) or 1 column|`.txt`, `.dat`, `.csv`, `.asc` (tab, space or `;` separators; decimal comma accepted)|
|Bruker BES3T (Xepr: EMX*plus*, E500, E580…)|`.DSC` + `.DTA`|
|Bruker ESP / WinEPR (ESP300, EMX)|`.spc` + `.par`|
|NIEHS binary (PEST / WinSim)|`.exp`, `.bin`|

Select both files of a Bruker pair together (Ctrl-click), or one after the other. Acquisition parameters (centre field, sweep width, frequency, modulation amplitude, time constant, sweep time) are read from the parameter file when present.

### Exports

* **Parameters** (`<name>\_sim\_parameters.json`), to reload later.
* **Spectra** (`<name>\_sim.txt`, tab-separated): `B (Gauss)`, `Exp`, `Sim`, `Residual`, then one column per species, headed with the name shown on its card.
* **Report** (`<name>\_sim\_report.txt`): acquisition settings, fit statistics and all parameters per species.

## Conventions and model

* **Linewidth** is the peak-to-peak width of the first-derivative line, in gauss.
* **g shift** is given in gauss relative to the centre field; when the microwave frequency is entered, the corresponding g value is displayed.
* **Concentrations** are relative double integrals.
* Each species is computed in the Fourier domain from first-order isotropic hyperfine patterns, with the modulation and time-constant factors applied before the inverse transform (padded to avoid wrap-around). The scale and baseline are solved by linear least squares at every evaluation.

### Limitations

* First-order, isotropic spectra only: no second-order shifts, no anisotropy, no slow-motion or exchange effects.
* The time constant assumes an upward field sweep.
* Fitting is done on the field-domain spectrum only.

## How to cite

If you use SpintrapFIT in published work, please cite the paper describing the method:

> D. R. Duling, “Simulation of Multiple Isotropic Spin-Trap EPR Spectra”, \*J. Magn. Reson. B\* \*\*104\*\*, 105–110 (1994). https://doi.org/10.1006/jmrb.1994.1062

and this software (see `CITATION.cff`, or GitHub's “Cite this repository” button).

## Relationship to WinSim / NIEHS

SpintrapFIT is not affiliated with or endorsed by the National Institute of Environmental Health Sciences (NIEHS). It contains no NIEHS code: it was written from the method described in the paper above. The original programs (WinSim, SimEPR, part of the NIEHS Public EPR Software Tools) are distributed by NIEHS, which asks users to acknowledge its contribution.

## Development

SpintrapFIT was written with the assistance of Claude (Anthropic), an AI model, from the method described by Duling (1994). The code was specified, tested and validated against experimental spectra by the author(s), who take responsibility for it.

## License

[MIT](LICENSE).

