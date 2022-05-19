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

* To ensure h_ROQ is faithful to h at a certain SNR (in the high SNR limit), M < 1/(2SNR^2), with M = <h_ROQ|h>/\sqrt(<h_ROQ|h_ROQ> <h|h>). For SNR~2000, this implies accuracies on M higher than 2.5*e-7.
* Of course, this has to be smaller than the match of the model to NR. Not a concern here, since we are considering simulations and for TEOB M=e-4 at best.