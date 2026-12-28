# Tanzania Rainfall Regimes and Meteorological Drought Analysis Using CHIRPS v3 and Hidden Markov Models

## Project Overview

This research investigates rainfall variability, meteorological drought characteristics, and latent precipitation regimes across Tanzania using CHIRPS version 3 precipitation data, Standardized Precipitation Index (SPI), and Gaussian Hidden Markov Models (HMM).

The study examines monthly precipitation observations from 31 administrative regions of Tanzania over 45 years, from January 1981 to December 2025.

The main objective is to identify persistent precipitation regimes, examine transitions between rainfall conditions, and characterize meteorological drought patterns at regional and national scales.

## Research Objectives

1. Examine spatial and seasonal rainfall variability across Tanzania.
2. Estimate SPI-1 and SPI-3 using region-specific and calendar-month-specific Gamma distributions.
3. Identify latent precipitation regimes using Gaussian Hidden Markov Models.
4. Evaluate model performance through sequential validation and simulation-based diagnostics.
5. Compare short-term and multi-month drought characteristics using SPI-1 and SPI-3.
6. Examine regional differences in latent rainfall-regime occupancy.

## Study Area and Data

**Precipitation dataset:** CHIRPS v3  
**Data platform:** Google Earth Engine  
**Earth Engine collection:** `UCSB-CHC/CHIRPS/V3/PENTAD`  
**Study period:** 1981–2025  
**Spatial coverage:** 31 administrative regions of Tanzania  
**Temporal resolution:** Monthly  
**Total observations:** 16,740 region-month records

Regional precipitation totals were derived from gridded CHIRPS precipitation estimates using administrative boundary geometries.

## Methodology

The research workflow consists of:

1. Precipitation extraction and data-quality assessment.
2. Spatial and seasonal rainfall climatology.
3. SPI-1 and SPI-3 construction and Gamma distribution calibration.
4. Goodness-of-fit and alternative distribution sensitivity assessment.
5. National Gaussian Hidden Markov Model estimation.
6. Model comparison using Bayesian Information Criterion (BIC).
7. Sequential out-of-sample validation using a historical training reference.
8. Simulation-based model adequacy and temporal autocorrelation assessment.
9. Regional rainfall-regime occupancy analysis.
10. Cross-timescale drought comparison and episode-duration analysis.

### Model Selection

The preferred model among the evaluated six-, seven-, and eight-state candidates was an eight-state Gaussian Hidden Markov Model.

The selected specification achieved:

- Training BIC: 31,242.59
- Sequential validation log-likelihood per observation: -1.21555
- Convergence: successful after 419 iterations

The model identifies eight latent precipitation regimes, ranging from severe dry to very wet conditions.

## Training and Validation Design

The historical reference period was January 1981 to December 2016.

The held-out validation period was January 2017 to December 2025.

The Gamma calibration parameters were estimated using the historical training observations and subsequently applied to the validation period.

The validation period was also used when comparing candidate model specifications; it should therefore not be interpreted as an untouched final test dataset.

## Main Findings

- Rainfall climatology revealed substantial regional and seasonal variability across Tanzania.
- The testing-period SPI-3 distribution differed from the historical training reference.
- The eight-state HMM provided the strongest combined performance among the evaluated candidate specifications.
- The eight latent states represented severe dry, dry-leaning, near-normal, moderately wet, wet, and very wet precipitation conditions.
- State occupancy differed between training and validation periods.
- SPI-1 and SPI-3 exhibited moderate continuous association but limited drought-classification agreement.
- SPI-3 generally identified fewer but longer drought episodes than SPI-1.

## Model Limitations

The selected model does not reproduce all observed temporal dependence characteristics.

Other limitations include:

- Similar emission distributions among some latent states.
- Moderate posterior confidence for several intermediate states.
- No explicit spatial dependence between regional sequences.
- Time-homogeneous transition probabilities.
- Uncertainty in extreme SPI estimates due to limited calibration samples.
- Differences between the historical reference and validation-period distributions.

The model is retained as the preferred candidate among those evaluated, not as a globally optimal or fully adequate representation of all rainfall dynamics.

## Repository Structure

```text
Tanzania_Rainfall_SPI_HMM/
|
|-- README.md
|-- notebooks/
|   |-- Tanzania_Rainfall_SPI_HMM_Reviewed_Notebook_v2.ipynb
|
|-- data/
|-- models/
|-- results/
|-- figures/
|-- docs/
```

The notebook contains the research workflow, statistical analysis, model evaluation, visualizations, results, and interpretations.

Additional datasets, model artifacts, and research figures may be added to the corresponding directories as they are finalized.

## Reproducibility

The analysis was developed using Python and Google Colab.

The notebook requires the relevant CHIRPS regional precipitation dataset and the packages specified in the project requirements.

Key Python libraries include:

- NumPy
- Pandas
- SciPy
- Matplotlib
- hmmlearn
- scikit-learn
- Joblib

The notebook includes methodological explanations, code, and documented analysis outputs.

## Research Scope

This study focuses on meteorological drought derived from precipitation anomalies. It does not directly assess agricultural drought, hydrological drought, crop losses, or socioeconomic vulnerability.

The findings should be interpreted as statistical descriptions of regional rainfall variability and probabilistic precipitation regimes.

## Project Status

Research analysis and manuscript sections have been drafted. Further independent validation and refinement of model adequacy remain relevant for future work.

## Author

**Kelvin Tibeshagosha Milton**

Data Science Research | Statistical Modelling | Environmental Data Analysis

GitHub: https://github.com/kelvin-milton

---

**Keywords:** CHIRPS v3, Tanzania, Rainfall Variability, Meteorological Drought, Standardized Precipitation Index, SPI-1, SPI-3, Hidden Markov Models, Gaussian HMM, Statistical Modelling.
