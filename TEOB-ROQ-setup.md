# Intro

Page to collect setups and results for the TEOB-SPA, MLGW-BNS and TEOB-SPA-NRPMw ROQs.

# Injections parameters

How many injections?

* [M, q, chi1z, chi2z] = [?, ?, ?, ?]
* [iota, D, phi] = [?, ?, 0.0]
* 22-only or HMs?

# ROQ parameters

[`f-min`, `f-max`] = [?, ?]

`seglen` is fixed by the injections longest waveform.		

* Whole MLGW-BNS training range?
* Targeted on injections? Which parameters?

# Accuracy 

* To ensure h_ROQ is faithful to h at a certain SNR (in the high SNR limit), M < D/(2SNR^2), with M = 1 - <h_ROQ|h>/\sqrt(<h_ROQ|h_ROQ> <h|h>). For SNR~2000, this implies  M <= 1e-6, with D=20 (see [here](https://journals.aps.org/prresearch/pdf/10.1103/PhysRevResearch.2.023151) for the calibration of D using posterior sampling). 
* Of course, this has to be smaller than the match of the model to NR. Not a concern here, since we are considering simulations and for TEOB M=e-4 at best.