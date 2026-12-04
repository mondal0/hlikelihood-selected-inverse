# Fast Direct H-likelihood Estimation Using Selected Inverse for Irregular Spatial Data

This repository accompanies Zou and Mondal (2026), *Fast Direct H-likelihood Estimation Using Selected Inverse for Irregular Spatial Data*. It provides R Markdown scripts, instructions for obtaining the source data, and precomputed outputs for the simulation study and the applications to crop micronutrient mapping in Ethiopia and Malawi.

## Applications

### Source data

Download the source files from the [GeoNutrition repository](https://github.com/rmlark/GeoNutrition) by following the [data download instructions](Application/Data/README.md). Place the files in the following subdirectories:

| Subdirectory                 | Files to download                                                        |
|------------------------------|--------------------------------------------------------------------------|
| `Application/Data/Ethiopia/` | `Ethiopia_data.xlsx`, `GeoN_Ethiopia_pH_OCdata.xlsx`, `Ethiopia_map.csv` |
| `Application/Data/Malawi/`   | `Malawi_grain_soil.xlsx`, `Malawi_targets.csv`                           |

The downloaded files remain subject to the original license terms.

### Code

| File                                     | Purpose                                                                                                      |
|------------------------------------------|--------------------------------------------------------------------------------------------------------------|
| `Application/Code/Ethiopia.Rmd`          | Fits the proposed model to the Ethiopia data and computes spatial predictions and prediction standard errors |
| `Application/Code/Malawi.Rmd`            | Fits the proposed model to the Malawi data and computes spatial predictions and prediction standard errors   |
| `Application/Code/geoR.Rmd`              | Fits conventional point-referenced covariance models to the Ethiopia and Malawi data using `geoR`            |
| `Application/Code/ApplicationFigure.Rmd` | Generates the figures for the application section                                                            |

### Outputs

The `Application/Output/` directory contains processed data, fitted spatial effects, prediction standard errors, and figures.

- `ethiopia8_psi_hat.txt`, `ethiopia12_psi_hat.txt`, `malawi0.01_psi_hat.txt`, and `malawi0.016_psi_hat.txt` contain the estimated spatial random effects for the four neighborhood specifications.
- `ethiopia8_se_predict.txt`, `ethiopia12_se_predict.txt`, `malawi0.01_se_predict.txt`, and `malawi0.016_se_predict.txt` contain the corresponding prediction standard errors.
- `teff_e.txt` and `maize_m.txt` contain the processed teff and maize datasets, respectively. `location_e.txt` and `location_m.txt` contain the coordinates used in the two analyses.
- `Application/Output/ApplicationFigure/` contains the application figures.

## Simulations

### Code

| File                                   | Purpose                                                                                                                                                                          |
|----------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `Simulation/Code/SimulationStudy.Rmd`  | Runs the Section 6 experiments comparing selected inversion, dense REML, REML with Hutchinson's stochastic trace approximation, and the minorization–maximization (MM) algorithm |
| `Simulation/Code/SimulationFigure.Rmd` | Generates the simulation figures from the saved outputs                                                                                                                          |

The experiments compare parameter estimates, REML scores, standard errors, runtime, peak memory, and sparse Cholesky fill.

### Outputs

| File or directory                                                                                                        | Contents                                                                                                                                      |
|--------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------|
| `Simulation/Output/selected_lam_mc.txt`, `Simulation/Output/dense_lam_mc.txt`, `Simulation/Output/hutchinson_lam_mc.txt` | Monte Carlo estimates of the precision parameters from selected inversion, dense REML, and REML with Hutchinson's approximation, respectively |
| `Simulation/Output/lam0_score.txt`, `Simulation/Output/lam1_score.txt`                                                   | REML score evaluations for the error and spatial precision parameters, respectively                                                           |
| `Simulation/Output/SimulationFigure/`                                                                                    | Figures from the simulation study                                                                                                             |

## Requirements

- R 4.0 or later
- The R packages listed in the corresponding R Markdown files

## Reproducing the results

### Ethiopia and Malawi applications

1.  Follow the [data download instructions](Application/Data/README.md) and place the source files in the corresponding country subdirectories.
2.  Run `Application/Code/Ethiopia.Rmd` and `Application/Code/Malawi.Rmd` to reproduce the estimates, predictions, and prediction standard errors.
3.  To reproduce the comparisons with conventional covariance models, run `Application/Code/geoR.Rmd`.
4. With the source data in place, run `Application/Code/ApplicationFigure.Rmd` using the precomputed results in `Application/Output/`. You can run this step without rerunning `Ethiopia.Rmd` or `Malawi.Rmd`. The figure script reads output files for specific neighborhood settings, such as `ethiopia8_psi_hat.txt` and `ethiopia8_se_predict.txt`.

### Section 6 simulations

1.  Run `Simulation/Code/SimulationStudy.Rmd` and save the results in `Simulation/Output/`.
2.  Run `Simulation/Code/SimulationFigure.Rmd` to generate the figures from those results.

The precomputed outputs can be used to regenerate the figures without rerunning the analyses. Dense REML can require substantial memory at larger problem sizes. Use smaller sample sizes if you need to test that the code runs. Runtime and peak memory depend on the computing environment, and Monte Carlo results depend on the random seed.

## Citation

Zou, H. and Mondal, D. (2026). *Fast Direct H-likelihood Estimation Using Selected Inverse for Irregular Spatial Data.*
