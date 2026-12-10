# Madagascar Lemur SDM

![Madagascar Lemur SDM](../../assets/images/madagascar-lemur-study-area-map.png)

## Overview

**Species Distribution Modeling (SDM)** for five lemur species in Madagascar, combining cutting-edge **AlphaEarth satellite embeddings** with traditional bioclimatic predictors. The project evaluates habitat suitability across Madagascar-wide extents and within two protected areas: the Mandena Conservation Zone and Sahamalaza-Iles Radama National Park.

**Study Area:** Madagascar (island-wide) · Mandena Conservation Zone (~2×2 km) · Sahamalaza-Iles Radama NP  
**Species:** *Hapalemur meridionalis*, *Cheirogaleus medius*, *Lepilemur sahamalaza*, *Microcebus sambiranensis*, *Mirza zaza*  
**Role:** Solo project  
**Status:** Analysis complete  
**Repository:** [github.com/ulfboge/movement-ecology-sdm-madagascar](https://github.com/ulfboge/movement-ecology-sdm-madagascar)

---

## Methods & Tools

**Data Sources**

- AlphaEarth Embeddings (A00–A63, 2017–2024, 10–100 m) — satellite-derived feature embeddings
- SRTM — elevation, slope, aspect
- WorldClim BIO (bio01–bio19) — bioclimatic variables
- GBIF / field occurrence records — species presence points

**Processing Steps**

1. Compile species occurrence records with spatial filtering
2. Extract predictor values at occurrence and background points
3. Fit and compare GLM, LASSO (glmnet), Random Forest and GBM models
4. Compare performance: traditional bioclimatic vs. AlphaEarth embeddings
5. Project habitat suitability maps for both study areas

**Tools Used**

| Tool | Purpose |
|------|---------|
| R — glmnet, randomForest, gbm | SDM model fitting and comparison |
| R — sf, terra | Spatial data handling |
| Python | AlphaEarth data preprocessing |
| QGIS | Map production and validation |

---

## Key Findings

- Evaluated the contribution of all 64 AlphaEarth embedding dimensions as predictors
- Best Madagascar-wide model for *Hapalemur meridionalis* was LASSO-regularized GLM (mean cross-validated AUC ≈ 0.89), closely followed by Random Forest and GBM
- 10 m habitat suitability maps for four species in western Madagascar from AlphaEarth embeddings (kNN classifier in Google Earth Engine); performance evaluation of the embedding models is still pending
- Produced habitat suitability maps for both species and study areas
- Comparative analysis across Mandena and Sahamalaza datasets

---

## Links

[View Code on GitHub](https://github.com/ulfboge/movement-ecology-sdm-madagascar){ .md-button }
