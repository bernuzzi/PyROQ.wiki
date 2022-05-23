# Intro

Page to collect setups and results for the TEOB-SPA, MLGW-BNS and TEOB-SPA-NRPMw ROQs.

# Injections parameters

How many injections?

* [M, q, chi1z, chi2z] = [?, ?, ?, ?]
* [iota, D, phi] = [?, ?, 0.0]
* 22-only or HMs?

# ROQ parameters

[`f-min`, `f-max`] = [?, ?]

`seglen` is fixed by the injections longest waveform, from [here](https://pypi.org/project/gw-frequencies/#description).		

* Whole MLGW-BNS training range?
* Targeted on injections? Which parameters?

# Accuracy 

* To ensure h_ROQ is faithful to h at a certain SNR (in the high SNR limit, and already assuming normalised waveforms), 2 M < D/(SNR^2), with M = 1 - < h_ROQ | h>. The metric used to assess ROQ convergence is <h - h_ROQ | h - h_ROQ> = 2(1 - < h| h_ROQ >) = 2M.
Hence, for SNR~2000, this implies a minimum linear tolerance=1e-6, with D=5 (which is very conservative, see [here](https://journals.aps.org/prresearch/pdf/10.1103/PhysRevResearch.2.023151) for the calibration of D using posterior sampling). 

Same level of accuracy required on quadratic basis (**justify**: because they enter at the same order in logL?).

* Of course, this has to be smaller than the match of the model to NR. Not a concern here, since we are considering simulations and for TEOB M=1e-4 at best.