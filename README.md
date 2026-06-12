# MoP-VRP ALNS Hybrid Experiments

This folder contains the code used for the numerical experiments in the project on Q-learning and simulated annealing extensions to the Adaptive Large Neighbourhood Search (ALNS) algorithm for the Mobile Production Vehicle Routing Problem (MoP-VRP).

## Files

The submission should contain the following files at the top level of the project folder:

- `main_final_experiment.ipynb`  
  Main experiment notebook. This contains the ALNS, ALNS+QL, and ALNS+QL+SA implementation, the final 4:4:2 experiment setup, diagnostics, and long-convergence analysis.

- `algorithm_tuning.ipynb`  
  Preliminary tuning notebook. This is included for transparency and supports the parameter choices reported in the thesis. It is not required to reproduce the final numerical results.

- `requirements.txt`  
  Python package requirements.

- `README.md`  
  This file.

The project folder should also contain the input data folders used by the notebooks:

- `reallifeinstance25/`
- `reallifeinstance50/`
- `reallifeinstance99/`

These data folders should be placed in the same directory as the notebooks. Do not place the notebooks in a separate `notebooks/` subfolder unless the paths in the code are changed.

## Algorithm variants

The experiments compare three variants:

1. `ALNS`: baseline adaptive large neighbourhood search.
2. `ALNS+QL`: ALNS with Q-learning-based destroy and repair operator selection.
3. `ALNS+QL+SA`: ALNS+QL with simulated annealing acceptance.

## Final experiment setup

The final experiment uses:

- 10 selected real-life MoP-VRP instances.
- 10 random seeds per instance.
- 100 iterations per run.
- 3 algorithm variants.

The main final parameter values are:

| Parameter | Value |
|---|---:|
| Iteration budget | 100 |
| SA initial temperature | 10.0 |
| SA cooling rate | 0.995 |
| Initial softmax temperature | 2.0 |
| Softmax temperature decay rate | 0.999 |
| Q-learning rate | 0.1 |
| Q-learning discount factor | 0.6 |

## Installation

Create and activate a Python environment, then install the required packages:

```bash
pip install -r requirements.txt
```

The code was written for Python 3.10+.

## How to run

1. Open a terminal or Anaconda Prompt.
2. Navigate to the project folder, for example:

```bash
cd path/to/MoP_VRP_ALNS_Hybrid_Final
```

3. Start Jupyter:

```bash
jupyter notebook
```

4. Open and run:

```text
main_final_experiment_cleaned.ipynb
```

The tuning notebook is optional:

```text
algorithm_tuning_cleaned.ipynb
```

It documents the preliminary tuning experiments but is not needed to reproduce the final comparison.

## Runtime notes

The full final experiment may take several hours depending on hardware. The separate 99-S_T long-convergence run with 500 iterations, 3 variants, and 3 seeds took approximately 5 hours on the hardware used for this project.

The main experiment should therefore be interpreted as a fixed-budget 100-iteration comparison. The long-convergence run is included as supporting evidence that some Q-learning effects may require a longer search horizon.

## Output files

The notebooks create output folders and CSV/figure files automatically when run. Existing output folders or zipped outputs can be included in the submission for convenience, but they are not required for the code to run as long as the data folders are present.

Recommended optional output files/folders to include if available:

- `final_442_experiment_outputs/` or `final_442_experiment_outputs.zip`
- `post_final_diagnostics_outputs/` or `post_final_diagnostics_outputs.zip`
- `long_convergence_profile_50_to_500_outputs/` or `long_convergence_profile_50_to_500_outputs.zip`
- `Figures/` containing figures used in the report

## Reproducibility

The final experiment uses fixed random seeds `0` to `9`. The long-convergence profile uses seeds `0`, `1`, and `2`.

## Notes

The baseline ALNS should be interpreted as a reimplementation of the method of Wang et al. rather than an exact reproduction of the original code. All variants use the same implementation framework and input data, so comparisons between ALNS, ALNS+QL, and ALNS+QL+SA are internally consistent.
