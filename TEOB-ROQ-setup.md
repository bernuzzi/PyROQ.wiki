# Intro

Page to collect setups and results for the TEOB-SPA, MLGW-BNS and TEOB-SPA-NRPMw ROQs.

# PE runs and injections setup

* No time-dependence of antenna pattern functions, hence in ET-runs fixed sky-position for consistency.
* Phi-marginalisation in PE.
* GW170817 run on real data to showcase MLGW-BNS speedup vs TEOB-SPA (the speedup is much larger when applying the ROQ).
* One GW170817-like and one GW190425-like injections for ET, using only the (l,m)=(2,2) mode.

# ROQ parameters

* `seglen` is fixed by the injections longest waveform, from [here](https://pypi.org/project/gw-frequencies/#description).		

## LVK runs

* Two bases:
  * One GW170817-targeted bases (whole posterior support), with * [`f-min`, `f-max`] = [23,2048] Hz
  * Whole MLGW-BNS training range, with [`f-min`, `f-max`] = [20,2048] Hz

## ET runs 

* Maximum frequency large enough to include merger frequency, various minimum frequencies to quantify ROQ gain and PE runtime increase.

  [`f-min`, `f-max`] = [{2,5,10}, 2048] Hz

* Targeted on injections using Fisher-matrix estimates (using both GWFish and GWBench to check systematics).

* Seba: 2 injections ET 1.4+1.4 22 nospin from low frequency 10-15Hz, recovery with spinning 22, EOB and ML.

# Accuracy 

* To ensure h_ROQ is faithful to h at a certain SNR (in the high SNR limit, and already assuming normalised waveforms), 2 M < D/(SNR^2), with M = 1 - < h_ROQ | h>. The metric used to assess ROQ convergence is <h - h_ROQ | h - h_ROQ> = 2(1 - < h| h_ROQ >) = 2M.
Hence, for SNR~2000, this implies a minimum linear tolerance=1e-6, with D=5 (which is very conservative, see [here](https://journals.aps.org/prresearch/pdf/10.1103/PhysRevResearch.2.023151) for the calibration of D using posterior sampling). With tol=1e-3 we are faithful up to SNR=70.

  Same level of accuracy required on quadratic basis (**justify**: because they enter at the same order in logL?).

* Of course, this has to be smaller than the match of the model to NR. For TEOB, M=1e-4 at best.