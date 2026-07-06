
# Black Sea Maritime Activity & Vessel Classification

This repository contains the codebase and research materials for classifying fishing vessels in the Black Sea. The project uses a combination of Automatic Identification System (AIS) tracking, Synthetic Aperture Radar (SAR) detections, and geospatial environmental data to identify vessel types (specifically, Seiners vs. Trawlers) using Machine Learning.

A key focus of this project is identifying "dark vessels"—ships that disable their AIS transponders to hide illegal, unreported, and unregulated (IUU) fishing activities.

## Awards & Recognition
* **[1st Degree Diploma (Winner)](images/diploma.jpg)** — All-Ukrainian Competition of Student Scientific Works in the field of "Computer Science" (Specialty: Computer Science), awarded by Odesa National Maritime University.
* **Scientific Advisor:** Assoc. Prof., Cand. of Sc. Maryna Rozum.

## Table of Contents
- [Overview](#overview)
- [Data Sources](#data-sources)
- [Methodology & Experiments](#methodology--experiments)
- [Results](#results)
- [Installation & Usage](#installation--usage)

## Overview

Traditional maritime monitoring relies heavily on self-reported AIS data, which can be manipulated or turned off. This project addresses that vulnerability by fusing AIS data with active satellite radar (SAR) and geospatial context (bathymetry and distance to shore). 

By analyzing the *behavioral* and *geospatial* footprints of vessels, we can classify them with high accuracy, even if their official registry data is missing or falsified.

**Target Classes:**
*   **Trawlers:** Vessels that drag nets along the sea floor or mid-water. They typically require high engine power and operate in specific bathymetric zones.
*   **Seiners:** Vessels that use purse seines to encircle fish schools near the surface. They rely more on maneuverability than raw towing power.

## Data Sources

The raw data for this project relies on open-source datasets provided by [Global Fishing Watch (GFW)](https://globalfishingwatch.org/) and GEBCO. 

*   **AIS Data:** Daily vessel movements (MMSI, coordinates, active hours, fishing hours).
*   **SAR Data:** Sentinel-1 radar detections (estimated length, fishing probability score).
*   **Registry Data:** Declared vessel characteristics (gear type, length, tonnage, engine power).
*   **Geospatial Data (Rasters):** 
    *   GEBCO Bathymetry (sea depth).
    *   Distance to shore.

The analyzed Black Sea fleet distribution based on GFW registries is shown below:
<p align="center">
<img src="images/vessel_category_distribution.png" width="700" alt="Vessel Category Distribution">
</p>

*Note: Due to GitHub file size limits, the raw AIS and SAR CSV files, as well as the `.tif` raster files, are not included in this repository. The pipeline outputs a lightweight `processed_vessels_data.csv` for model training.*

## Methodology & Experiments

The pipeline includes spatial filtering (Black Sea bounding box: Lat 40.0°-47.5°, Lon 27.0°-42.0°), raster point sampling, and feature engineering.

We evaluated four algorithms using 5-fold Cross-Validation: **Gradient Boosting, SVM (RBF Kernel), Artificial Neural Networks (ANN), and k-NN (k=15).**

The study is divided into two main experiments:

### Experiment A: Full Feature Set
Classifies vessels using all available data, including official physical specifications (length, tonnage, engine power) combined with behavioral metrics.

### Experiment B: Behavioral & Geospatial Only ("Dark Fleet" Simulation)
Classifies vessels completely ignoring physical registry data. The model relies *only* on how the ship behaves (fishing ratio, hours at sea) and where it operates (mean depth, distance to shore). This proves the viability of classifying SAR-detected vessels that do not broadcast AIS metadata.

### Results
We conducted a comparative analysis between Experiment A (using the full feature set, including vessel registry data) and Experiment B (using only behavioral and geospatial tracking data).
1. Model Stability (5-Fold Cross-Validation)
The following charts compare the accuracy and stability of the evaluated algorithms across both experiments. While the integration of physical specifications (Exp A) yielded higher baseline accuracy, the behavioral-only model (Exp B) maintained strong predictive capabilities.
<table width="100%">
<tr>
<td width="50%" align="center"><b>Experiment A (Full Feature Set)</b></td>
<td width="50%" align="center"><b>Experiment B (Behavioral & Geospatial Only)</b></td>
</tr>
<tr>
<td><img src="images/model_stability_cv.png" alt="Model Stability Exp A" width="100%"></td>
<td><img src="images/model_stability_cv_B.png" alt="Model Stability Exp B" width="100%"></td>
</tr>
</table>
2. Feature Importance (Gradient Boosting)
Comparing the feature importances reveals how the models adapted. When physical parameters were removed (Exp B), the model successfully shifted its focus to environmental contexts, with average bottom depth (depth_mean) and distance to shore (dist_shore_mean) becoming the primary classifiers.
<table width="100%">
<tr>
<td width="50%" align="center"><b>Experiment A (Full Feature Set)</b></td>
<td width="50%" align="center"><b>Experiment B (Behavioral & Geospatial Only)</b></td>
</tr>
<tr>
<td><img src="images/feature_importance_gradient_boosting.png" alt="Feature Importance Exp A" width="100%"></td>
<td><img src="images/feature_importance_gradient_boosting_B.png" alt="Feature Importance Exp B" width="100%"></td>
</tr>
</table>
3. Confusion Matrices (Gradient Boosting)
The error matrices show that omitting registry data slightly increases the rate of false negatives (trawlers classified as seiners), but the overall classification performance remains highly viable for operations where vessel specs are missing.
<table width="100%">
<tr>
<td width="50%" align="center"><b>Experiment A (Full Feature Set)</b></td>
<td width="50%" align="center"><b>Experiment B (Behavioral & Geospatial Only)</b></td>
</tr>
<tr>
<td><img src="images/confusion_matrix_gradient_boosting.png" alt="Confusion Matrix Exp A" width="100%"></td>
<td><img src="images/confusion_matrix_gradient_boosting_B.png" alt="Confusion Matrix Exp B" width="100%"></td>
</tr>
</table>
4. Classification of Unidentified Fishing Fleet
We ran both models against 259 active vessels in the Black Sea registered under the generic "fishing" category.
Experiment A classified the majority as Trawlers due to their high engine power.
Experiment B provided a more balanced distribution, indicating that some of these ships, while structurally large/powerful, follow movement patterns and fish at depths more characteristic of Seiners.
<table width="100%">
<tr>
<td width="50%" align="center"><b>Experiment A (Full Feature Set)</b></td>
<td width="50%" align="center"><b>Experiment B (Behavioral & Geospatial Only)</b></td>
</tr>
<tr>
<td><img src="images/undefined_vessels_prediction_comparison.png" alt="Predictions Exp A" width="100%"></td>
<td><img src="images/undefined_vessels_prediction_comparison_B.png" alt="Predictions Exp B" width="100%"></td>
</tr>
</table>

**Practical Application:**
The behavioral model was applied to 259 vessels categorized by GFW as "Undefined fishing". The ensemble voting method confidently distributed these into specific Trawler/Seiner categories based on their movement footprints.

## Installation & Usage

1. Clone the repository:
```bash
git clone https://github.com/yourusername/black-sea-vessel-classification.git
cd black-sea-vessel-classification
```

2. Create a virtual environment and install dependencies:
```bash
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
```

3. **Running the code:**
   * If you have the raw data, start with `notebooks/01_data_preprocessing.ipynb` to generate the dataset.
   * If you just want to test the machine learning models, open `notebooks/02_model_evaluation.ipynb`, which uses the pre-compiled data in `data/processed/`.

## Tech Stack
* **Data Processing:** `pandas`, `numpy`, `rasterio`
* **Machine Learning:** `scikit-learn`
* **Visualization:** `matplotlib`, `seaborn`
