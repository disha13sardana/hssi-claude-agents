# HSSI Metadata Extraction Results

**HSSI Software ID:** Not applicable
**Repository:** https://github.com/DanielCollin96/hss_prediction
**Source Revision:** c73e54972726a6ae3be8fe418b5d81c713004102
**Extraction Date:** 2026-08-20
**Validation Date:** Pending
**Validation Status:** Pending

---

## Section 1: Basic Information

### 1. Submitter
- **Submitter Name:** [To be filled by actual submitter]
- **Submitter Email:** [To be filled by actual submitter]

---

### 2. Persistent Identifier (RECOMMENDED)
Not found — the code repository has no DOI of its own. The associated dataset has DOI https://doi.org/10.5880/GFZ.2.7.2024.001 and the reference paper has DOI https://doi.org/10.1029/2024SW004125, but neither is a persistent identifier for the software code itself. No Zenodo release or code-specific DOI was found.

---

### 3. Code Repository (MANDATORY)
https://github.com/DanielCollin96/hss_prediction

From the README and git remote configuration.

---

### 4. Software Functionality (MANDATORY)
- Models and Simulations
- Models and Simulations: Forecasting
- Models and Simulations: Empirical
- Models and Simulations: ML/AI
- Data Processing and Analysis
- Data Processing and Analysis: Processing
- Data Processing and Analysis: Data Reduction
- Data Processing and Analysis: Image Processing
- Data Processing and Analysis: Time Series Analysis
- Data Processing and Analysis: Analysis
- Data Visualization
- Data Visualization: Line Plots

**Evidence:**

*Models and Simulations / Forecasting:* The core purpose of the software is predicting solar wind speed at L1 four days ahead. The `run_model.py` script trains and evaluates a forecasting model; `predict_sw_speed()` in `prediction_models.py` produces daily solar wind speed predictions. This is explicitly a forecasting application: the README headline is "Forecasting High-Speed Solar Wind Streams from Solar Images."

*Models and Simulations: Empirical:* The main prediction algorithm (`fit_polynomial_regression()`) uses polynomial regression (up to degree 3) fitted to observational data. The 27-day solar wind persistence baseline model (`SW_Persistence`) is a classic empirical approach. An average-prediction baseline (`AveragePrediction`) is also included. These are statistical/empirical models derived from observational data, not physics equations.

*Models and Simulations: ML/AI:* Lasso regularization (scikit-learn `linear_model.Lasso`) is used for both feature selection and the polynomial regression step. The `feature_selection()` function fits a Lasso model to identify relevant features. scikit-learn's `MinMaxScaler`, `PolynomialFeatures`, `LinearRegression`, and `Ridge` are all used in the model pipeline.

*Data Processing and Analysis / Processing:* `preprocessing_segmentation_maps.py` curates coronal hole segmentation maps from raw pickle files — downsampling, outlier removal via Hampel filter, interpolation of missing dates. `preprocessing_dataset.py` builds the ML feature dataset from coronal hole area, solar wind speed, sunspot numbers, and Earth's heliospheric latitude.

*Data Processing and Analysis: Data Reduction:* `downsample_maps()` in `preprocessing_segmentation_maps.py` uses `skimage.measure.block_reduce()` to spatially downsample 1024×1024 segmentation maps to coarser resolutions (e.g. 4×3, 10×10 cells) by average pooling. This reduces data volume while preserving coronal hole area information, matching the HSSI definition of Data Reduction ("Averaging, binning, downsampling").

*Data Processing and Analysis: Image Processing:* The same `downsample_maps()` pipeline processes 2D solar image arrays (segmentation maps). `skimage.measure.block_reduce()` operates on 2D spatial arrays derived from EUV solar disk images.

*Data Processing and Analysis: Time Series Analysis:* The code extensively manipulates time-indexed pandas Series and DataFrames representing solar wind speed, coronal hole area, and sunspot numbers. Feature construction (`create_input_output()`) involves time-shifted solar wind observations and area measurements at multiple lag times.

*Data Processing and Analysis: Analysis:* `evaluation.py` computes a comprehensive set of evaluation metrics: RMSE, MAE, mean error, Pearson correlation, prediction efficiency metrics (relative to average, 27-day persistence, and baseline models), and event-based metrics (probability of detection, false alarm rate, threat score, bias). The `ModelResults` class stores and evaluates predictions against observations.

*Data Visualization / Line Plots:* `look_at_results.py` uses `matplotlib.pyplot` to plot predicted vs. observed solar wind speed time series as line plots, with annotations for CME intervals and HSS peak associations. The example output is `ts_zoom_4x3.png` in the results folder.

---

### 5. Related Region (MANDATORY)
- Corona
- Solar Wind

**Evidence:** The software ingests coronal hole segmentation maps derived from SDO/AIA EUV images of the solar corona and uses them to predict solar wind speed at L1. "Coronal holes" are coronal structures (Corona), and the predicted quantity is solar wind speed measured at L1 (Solar Wind). The Chromosphere and Photosphere could be argued because the segmentation maps depict the full disk, but the scientific focus is exclusively on coronal holes as coronal structures and their influence on the solar wind; those regions are not the object of study. "Solar Environment" was considered but is a broader category — the more specific Corona and Solar Wind are appropriate.

---

### 6. Authors (MANDATORY)

**Author 1:**
- **Name:** Daniel Collin
- **Author Identifier:** https://orcid.org/0000-0001-5426-3242
- **Affiliations:**
  - Organization: GFZ German Research Centre for Geosciences
    Affiliation Identifier: https://ror.org/04z8jg394
  - Organization: Technische Universität Berlin
    Affiliation Identifier: https://ror.org/03v4gjf40

**Author 2:**
- **Name:** Yuri Shprits
- **Author Identifier:** https://orcid.org/0000-0002-9625-0834
- **Affiliations:**
  - Organization: GFZ German Research Centre for Geosciences
    Affiliation Identifier: https://ror.org/04z8jg394
  - Organization: University of Potsdam
    Affiliation Identifier: https://ror.org/03bnmw459
  - Organization: University of California, Los Angeles
    Affiliation Identifier: https://ror.org/046rm7j60

**Author 3:**
- **Name:** Stefan J. Hofmeister
- **Author Identifier:** https://orcid.org/0000-0001-7662-1960
- **Affiliations:**
  - Organization: Columbia University
    Affiliation Identifier: https://ror.org/00hj8s172

**Author 4:**
- **Name:** Stefano Bianco
- **Author Identifier:** Not found (no ORCID in DataCite record or other authoritative sources)
- **Affiliations:**
  - Organization: GFZ German Research Centre for Geosciences
    Affiliation Identifier: https://ror.org/04z8jg394

**Author 5:**
- **Name:** Guillermo Gallego
- **Author Identifier:** Not found (no ORCID in DataCite record or other authoritative sources)
- **Affiliations:**
  - Organization: Technische Universität Berlin
    Affiliation Identifier: https://ror.org/03v4gjf40
  - Organization: Einstein Center for Digital Future
    Affiliation Identifier: https://ror.org/0086bb350

Source: DataCite API record for dataset DOI 10.5880/GFZ.2.7.2024.001 (GFZ Data Services), which lists all five authors with ORCIDs for Collin (0000-0001-5426-3242), Shprits (0000-0002-9625-0834), and Hofmeister (0000-0001-7662-1960). CrossRef record for paper DOI 10.1029/2024SW004125 confirms the same five authors with the same affiliations. No ORCIDs found for Bianco or Gallego in any authoritative source queried. ROR IDs sourced from the ROR API.

---

### 7. Software Name (MANDATORY)
hss_prediction

The GitHub repository is named "hss_prediction" and the README uses "Forecasting High-Speed Solar Wind Streams from Solar Images" as the document title, which mirrors the associated paper's title. The repo name "hss_prediction" is the identifier as listed on the code repository (as Field 7 directs). The README title is more of a document heading than a software name. Either could be used — the shorter repo name is the more conventional software identifier and is what a user would use to clone or cite the package.

---

### 8. Description (MANDATORY)
Code repository for the paper "Forecasting High-Speed Solar Wind Streams from Solar Images" (Collin et al., Space Weather, 2025). The software implements a machine learning pipeline to forecast solar wind speed at L1 four days ahead, using coronal hole area features derived from EUV solar image segmentation maps, combined with prior solar wind speed measurements, sunspot numbers, and Earth's heliospheric latitude.

The prediction pipeline consists of three steps: (1) feature selection using linear regression with Lasso regularization, which identifies the most informative coronal hole grid-cell areas and solar wind history features; (2) polynomial regression (up to degree 3) with Lasso regularization as the main predictor; and (3) an optional Box-Cox distribution transformation that maps the predicted distribution to better match the observed one, particularly improving predictions of high-speed stream (HSS) peak velocities. Multiple baseline models are included for comparison: a 27-day solar wind persistence model, an average-value baseline, and a coronal hole area linear regression baseline.

The software also includes tools for preprocessing coronal hole segmentation maps (downsampling, outlier removal, interpolation), building the ML feature dataset, performing k-fold cross-validation, computing evaluation metrics (RMSE, MAE, Pearson correlation coefficient, prediction efficiency, probability of detection, false alarm rate, threat score), and visualizing predicted vs. observed solar wind speed time series with CME and HSS annotations. Pre-computed results from the paper — cross-validation predictions (2010–2019) and operational predictions for Solar Cycle 25 (2021–2023) — are included in the repository.

---

### 9. Concise Description (OPTIONAL)
Forecasts solar wind speed at L1 four days ahead from coronal hole segmentation maps using polynomial regression with Lasso regularization and optional Box-Cox distribution transformation.

---

### 10. Publication Date (RECOMMENDED)
2024-07-10

The GFZ dataset (DataCite record for 10.5880/GFZ.2.7.2024.001) was created on 2024-07-10, which is the earliest authoritative date for this work. The git history does not contain absolute dates in the log output, but the LICENSE file copyright says "2024 Daniel Collin." The associated paper was published online 2025-01-20, but Field 10 is for the initial release of the software/code, not the paper.

---

### 11. Publisher (RECOMMENDED)
- **Organization:** GitHub
- **Publisher Identifier:** https://github.com

No DOI was minted for the software code; the code repository is hosted directly on GitHub with no Zenodo integration.

---

### 12. Version (RECOMMENDED)
- **Version Number:** v1.1
- **Version Date:** 2025-01-22
- **Version Description:** Not found (no CHANGELOG or release notes in repository)
- **Version PID:** Not found (no Zenodo or other code-specific DOI for this version)

Two git tags exist: `v1.1` (2025-01-22, the current HEAD commit c73e549) and `v1.0` (2024-11-02). The extractor initially reported no tags, but `git tag --sort=-creatordate` confirms both. v1.1 is the current release. No CHANGELOG.md or release notes describe what changed between versions.

---

### 13. Programming Language (RECOMMENDED)
- Python 3.x

The repository uses Python 3 throughout. The `environment.yml` specifies `python=3.12.4`. All source files in `code/` are `.py` files. No other programming languages are used.

---

### 14. Reference Publication (RECOMMENDED)
https://doi.org/10.1029/2024SW004125

Collin, D., Shprits, Y., Hofmeister, S. J., Bianco, S., & Gallego, G. (2025). Forecasting High-Speed Solar Wind Streams From Solar Images. *Space Weather*, 23(1), e2024SW004125.

Cited explicitly in the README as the preferred citation ("If you use this work in your research, please cite it as follows") with BibTeX entry. Confirmed via CrossRef API.

---

### 15. License (RECOMMENDED)
- **License:** MIT License
- **License URI:** https://opensource.org/licenses/MIT

From the LICENSE file in the repository root, which is a standard MIT License with "Copyright (c) 2024 Daniel Collin." The README confirms: "This work is released under MIT License."

The value "MIT License" matches the live HSSI vocabulary row exactly (confirmed via `/api/models/License/rows/all/`).

---

## Section 2: Additional Data

### 16. Keywords (OPTIONAL)
- coronal hole
- solar wind
- high-speed stream
- machine learning
- space weather
- polynomial regression
- solar wind forecasting

Source: Keywords "coronal hole," "solar wind speed," "high-speed stream," and "machine learning" are from the DataCite record for the GFZ dataset DOI 10.5880/GFZ.2.7.2024.001. "Space weather" and "solar wind forecasting" are natural extensions of the subject matter; "polynomial regression" describes the core modeling method. Note: "solar wind speed" was considered but "solar wind" is a broader, more standard keyword. These are submitted as open-vocabulary entries.

---

### 17. Data Sources (OPTIONAL)
- OMNIWeb
- GFZ

**Evidence:**

*OMNIWeb:* The `preprocessing_dataset.py` code reads solar wind speed from `omni.csv`, sunspot numbers from `sunspots.csv`, and ICME/Richardson-Cane list from `icme.csv`. The comment "Reading OMNIweb." appears explicitly in `create_ml_dataset()`. OMNI is the merged in-situ solar wind data at 1 AU from OMNIweb.

*GFZ:* The coronal hole segmentation maps are distributed via GFZ Data Services (DOI 10.5880/GFZ.2.7.2024.001). The README links to this dataset as the input data for the model. "GFZ" is a live vocabulary row on HSSI production confirmed at `/api/models/DataInput/rows/all/`.

---

### 18. Input File Formats (RECOMMENDED)
- csv
- Other

**Evidence:**

*csv:* The software reads `alpha.csv`, `cme_list.csv`, `hss_list.csv`, `enhancement_list.csv`, and the ML dataset files (`4x3.csv`, `10x10.csv`, etc.) using `pd.read_csv()`. Solar wind data (`omni.csv`), sunspot data (`sunspots.csv`), and ICME data (`icme.csv`) are also read as CSV.

*Other:* The segmentation map data is stored and read as Python pickle files (`.pickle` extension; `pickle.load()`). The hyperparameter file `hyperparameters.ods` is an OpenDocument Spreadsheet read via `pd.read_excel()`. Neither pickle nor ODS format has a dedicated row in the HSSI FileFormat vocabulary; both map to "Other."

---

### 19. Output File Formats (RECOMMENDED)
- csv
- Other

**Evidence:**

*csv:* Predictions stored as `predictions_4x3_model_cross_validation.csv` and similar files (created by `data.to_csv()`). CME/HSS/enhancement lists are also saved as CSV.

*Other:* Evaluation metrics are saved as Excel spreadsheets (`.xlsx` via `xlsxwriter` / `pd.ExcelWriter`). Model results are serialized as Python pickle files (`.pickle`). Visualization outputs are PNG image files. None of these (XLSX, pickle, PNG) have dedicated rows in the vocabulary.

---

### 20. Operating System (RECOMMENDED)
- Linux
- Mac
- Operating System Independent

The software is pure Python with a conda environment specification (`environment.yml`). The environment prefix `/home/collin/miniforge-pypy3/...` indicates development on Linux. No OS-specific code or system calls were found; conda environments are cross-platform. CI/CD configuration files are absent from the repository. "Windows" was considered but cannot be confirmed without a CI matrix. "Operating System Independent" reflects that Python with conda runs cross-platform; "Linux" reflects the tested and documented environment.

---

### 21. CPU Architecture (RECOMMENDED)
- CPU Independent

The software uses Python with numpy, scipy, and scikit-learn — all standard CPU packages. No GPU, MPI, HPC, or architecture-specific code was found. conda-forge builds are available for x86-64, arm64, and other architectures.

---

### 22. Related Phenomena (OPTIONAL)
- Solar Wind
- Solar Corona
- Coronal Mass Ejections

**Evidence:**

*Solar Wind:* The central scientific output is a forecast of solar wind speed at L1. The software models and predicts solar wind.

*Solar Corona:* The software's primary inputs are coronal hole segmentation maps derived from SDO/AIA EUV images of the solar corona. Coronal holes are coronal structures; their areas and positions on the solar disk are the main predictive features. "Solar Corona" is in the controlled vocabulary (confirmed via `/api/models/Phenomena/rows/all/`). Included because the software's key input phenomenon (coronal holes) is a coronal feature, placing it on equal footing with Coronal Mass Ejections — which are also an input to the pipeline rather than the predicted output.

*Coronal Mass Ejections:* CME events are explicitly handled throughout the codebase. `read_cme_hss_list()` reads CME lists; `delete_cmes_from_data_split()` removes CME intervals from training data; `assign_cme_hss()` classifies solar wind enhancements as CME or HSS events; and the evaluation framework explicitly distinguishes CME from non-CME periods. The ICME list (Richardson and Cane) is a core input.

*Coronal Holes:* Not a vocabulary row (confirmed absent from live list). Belongs in Keywords (Field 16) instead.

---

### 23. Development Status (RECOMMENDED)
Active

The repository has received commits as recently as the README clarification in the most recent commit. The paper was published in January 2025. The author's contact address (collin@gfz.de) is listed in the README for bugs and questions, suggesting active maintainership. The software has reached a stable, usable state with published results, and minor updates continue to be made.

---

### 24. Documentation (RECOMMENDED)
https://github.com/DanielCollin96/hss_prediction

The README.md (at the repository root) serves as the primary documentation, covering installation, data setup, configuration, and usage for all scripts. No separate documentation site (ReadTheDocs, GitHub Pages, etc.) exists.

---

### 25. Funder (OPTIONAL)
Not found.

The DataCite record for the GFZ dataset (10.5880/GFZ.2.7.2024.001) lists no funding references. The CrossRef record for the paper (10.1029/2024SW004125) lists no funder metadata in its structured fields. Europe PMC did not index this paper (Space Weather is a Wiley/AGU journal not in PubMed Central), so the acknowledgements section was not accessible. The ADS full-text search also returned no results for this DOI. The paper's acknowledgements and any associated awards remain unknown without access to the full paper text.

---

### 26. Award Title (OPTIONAL)
Not found — see Field 25 note above.

---

## Section 3: Additional Metadata

### 27. Related Publications (OPTIONAL)
Not found beyond the reference publication (Field 14).

The DataCite record for the GFZ dataset (10.5880/GFZ.2.7.2024.001) cites:
- 10.7910/dvn/c2mhth (a Harvard Dataverse dataset by Inceoglu et al., the source of the segmentation algorithm training data)
- 10.3847/1538-4357/ac5f43 (Inceoglu et al. 2022, ApJ — the coronal hole segmentation algorithm paper)

These are publications that the dataset cites as prior work for the segmentation algorithm, not publications that describe, cite, or use this software code. They belong in Field 28 (Related Datasets) or as background context rather than Field 27. No additional publications that use or describe this specific software were found.

---

### 28. Related Datasets (OPTIONAL)
https://doi.org/10.5880/GFZ.2.7.2024.001

Collin, D., Shprits, Y., Hofmeister, S. J., Bianco, S., & Gallego, G. (2024). Solar Wind Speed Prediction from Coronal Holes [Data set]. GFZ Data Services, Version 2.0.

This dataset is the primary input data used by the software: it contains the coronal hole segmentation maps, ML feature datasets, HSS and CME lists, and pre-computed predictions referenced in the paper. The README instructs users to download it from this DOI to reproduce the paper's results. Confirmed as a DataCite-registered DOI.

---

### 29. Related Software (OPTIONAL)
Not found.

The software's primary distinction is its polynomial regression + Lasso approach for solar wind forecasting from coronal hole observations. The README does not reference any similar or predecessor packages. The coronal hole segmentation algorithm (Inceoglu et al. 2022) is a separate software tool that generates the input segmentation maps, but its code was not published as a reusable package in the DataCite metadata — it is a methodology described in a paper, not a standalone software repository that can be linked here. MHD simulation tools (mentioned in the paper as comparison baselines) were considered but are separate categories of software. No heliophysics-domain software with a distinguishing relationship to hss_prediction was found.

---

### 30. Interoperable Software (OPTIONAL)
Not found.

The software reads locally stored CSV and pickle files and has no documented interoperability with other heliophysics tools. It uses scikit-learn, numpy, scipy, pandas, and matplotlib — all generic scientific Python stack (Tier A, excluded). No adapter functions, shared data models, or documented exchanges with domain-specific heliophysics packages (SunPy, SpacePy, PySPEDAS, etc.) were found in the code or documentation.

---

### 31. Related Instruments (OPTIONAL)
- **Instrument Name:** Atmospheric Imaging Assembly
- **Instrument Identifier:** https://spase-metadata.org/SMWG/Instrument/SDO/AIA

**Evidence and resolution:**

The software's primary input — coronal hole segmentation maps — is derived from SDO/AIA EUV solar images using the Inceoglu et al. (2022) segmentation algorithm (explicitly cited in the README: "Coronal hole segmentation maps (generated from solar images using the segmentation algorithm presented in Inceoglu et al. (2022))"). The GFZ dataset used by this software was produced from SDO/AIA data. A researcher working with SDO/AIA EUV data seeking coronal hole-based solar wind prediction tools would expect this software to appear.

SPASE resolution: The HSSI vocabulary at `/api/models/InstrumentObservatory/rows/all/` contains two rows for AIA: `Atmospheric Imaging Assembly` (type=1, `https://spase-metadata.org/SMWG/Instrument/SDO/AIA`) and `Atmospheric Imaging Assembly (AIA)` (type=1, `https://spase-metadata.org/SMWG/Instrument/SDO/AIA.html`). Per the `.html` normalization rule, these are treated as one resource; the non-.html row is preferred. Ladder rule 1 (exactly one non-.html match) applies. Name copied verbatim from the matched row.

---

### 32. Related Observatories (OPTIONAL)
- **Observatory Name:** Solar Dynamics Observatory
- **Observatory Identifier:** https://spase-metadata.org/SMWG/Observatory/SDO

**Evidence and resolution:**

AIA (Field 31) is an instrument aboard SDO. Since the software's input segmentation maps are derived from SDO/AIA, the SDO observatory is also directly related.

SPASE resolution: The HSSI vocabulary contains exactly one row matching SDO as an observatory: `Solar Dynamics Observatory` (type=2, `https://spase-metadata.org/SMWG/Observatory/SDO`). Ladder rule 1 applies. Name copied verbatim.

---

### 33. Logo (OPTIONAL)
Not found — no logo found in the repository or referenced in the README.

