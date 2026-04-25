# Plant Pollinator Network Resilience

Our objective was to predict which plant–pollinator interactions are most vulnerable under climate change.

## Approach

We started with collecting data from:

* Web of Life for interaction networks
* GBIF for species occurrence data
* WorldClim for climate data (current + future projections)


Pipeline:

1. Extract plant–pollinator interaction network
2. Clean species names
3. Fetch species locations using GBIF
4. Map climate variables i.e temperature
5. Compute species tolerance i.e min–max temperature
6. Simulate future climate stress
7. Label interaction survival
8. Train ML models to predict vulnerability


Some of the Key Challenges we faced:

* Noisy species names (e.g., "sp.", "unidentified")
* Climate data scaling issues
* Missing geospatial data
* Data leakage in ML features
* Severe class imbalance


Some of the Key Findings are:

* Climate stress is the primary driver of interaction collapse
* Network structure alone has limited predictive power
* Interactions can fail even if individual species survive
* Feature leakage can falsely inflate model performance


### Model Results

* Structure-only model: F1 ≈ 0.31
* This shows weak predictive power without climate features


So what we Learnt?

* Data preprocessing is more critical than modeling
* Small unit mistakes (e.g., scaling) can break entire pipelines
* Avoid feature leakage in ML
* Ecological systems are highly sensitive to climate shifts
