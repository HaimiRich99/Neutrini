# Neutrini: neutrino flux and interaction estimates for SND@LHC

Analysis of simulated neutrino spectra at the SND@LHC experiment, ending in an estimate of how many neutrinos of each flavour should interact in the detector's tungsten target.

![Pseudorapidity vs impact position for tau neutrinos](Trajectories/tau%20purgatorio.png)

This is the code from my university degree dissertation. The notebooks, comments and plot labels are in Italian.

## Question

SND@LHC sits in the far-forward region of the LHC and detects neutrinos produced in proton-proton collisions. For each flavour (ν_e, ν_μ, ν_τ and their antineutrinos), the analysis answers three questions:

- What energy spectrum reaches the target?
- Which parent particles produce those neutrinos?
- How many charged-current (CC) and neutral-current (NC) deep-inelastic interactions should we expect?

## Data

The inputs are ROOT files that are **not included** and not publicly available:

- **FLUKA-simulated neutrino samples** from 13 TeV pp collisions. Each entry has the kinetic energy, the transverse position, the direction cosines, a weight and the FLUKA particle ID.
- **Per-flavour DIS cross-section tables** on tungsten-184, for CC and NC interactions on protons and on neutrons

## Approach

`AnalisiSegnaleNeutrini.ipynb` contains the main analysis:

1. Read the ROOT trees with `uproot` and `awkward`, and split ν_e, ν̄_e, ν_μ and ν̄_μ by FLUKA ID. Tau neutrinos come from separate files.
2. **Geometric acceptance:** keep only neutrinos that cross the target face (−47.6 < x < −8.0 cm, 15.5 < y < 55.1 cm).
3. Normalise to an integrated luminosity of **150 fb⁻¹**. Separate the flux into heavy-flavour (charm) decays and π/K decays.
4. Plot weighted energy spectra (log bins from 1 GeV to 10 TeV) and compute mean energies for each component.
5. Interpolate the CC and NC cross-sections onto the energy bins and **convolve them with the flux** over an 800 kg tungsten target (A = 184) to get expected interaction counts and the energy spectrum of interacting neutrinos.

`Trajectories/` has one notebook per flavour that looks at geometry:

- Impact maps on the target face
- Distributions of direction angle and pseudorapidity (η)
- 2D histograms of energy vs η
- Direction-vector (quiver) plots and 3D surfaces of η against impact position. The PNGs in the folder are exports of these.

## Results

All numbers come from the summary cell of `AnalisiSegnaleNeutrini.ipynb` (150 fb⁻¹, 800 kg W target):

| Flavour | ν crossing target | ⟨E⟩ incident (GeV) | CC DIS events | ⟨E⟩ CC (GeV) | NC DIS events |
|---|---|---|---|---|---|
| ν_μ | 2.16 × 10¹² | 143 | 630 | 446 | 207 |
| ν̄_μ | 1.89 × 10¹² | 144 | 243 | 489 | 101 |
| ν_e | 2.67 × 10¹¹ | 398 | 209 | 806 | 70 |
| ν̄_e | 2.84 × 10¹¹ | 404 | 104 | 795 | 43 |
| ν_τ | 1.56 × 10¹⁰ | 412 | 11.7 | 754 | 4.2 |
| ν̄_τ | 1.75 × 10¹⁰ | 379 | 5.4 | 749 | 2.5 |

In total that is about **1,200 CC** and **430 NC** DIS interactions:

- Muon neutrinos dominate the count, and most of them come from π/K decays.
- Electron and tau neutrinos are mostly from charm decays and have much harder spectra. All ν_τ come from heavy-flavour decays.
- Interacting neutrinos have 2–3× the mean energy of the incident flux, because the DIS cross-section grows with energy.

## Run it

The ROOT input files are not public, so the notebooks can't be re-run from this repo. The saved outputs and plots show the full analysis. With the files available locally:

```bash
pip install uproot awkward numpy matplotlib tabulate jupyter
jupyter notebook AnalisiSegnaleNeutrini.ipynb
```

## Stack

Python, uproot, awkward-array, NumPy, matplotlib, Jupyter

## What I'd do next

- Move the per-flavour code, which is currently copy-pasted six times, into one parameterised function and run it top to bottom from a clean kernel
- Propagate uncertainties from the flux simulation and the cross-section tables into the event counts
- Compare the predicted CC counts and spectra with SND@LHC's published Run 3 observations
