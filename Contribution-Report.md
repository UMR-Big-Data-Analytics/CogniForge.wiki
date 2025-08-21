# CogniForge

This report provides a comprehensive summary of the development and implementation of
CogniForge, an analytical toolset for enhancing quality assessment in the Twin Wire Arc Spray
(TWAS) process. The contributions span multiple modules focused on signal analysis, anomaly
detection, machine learning prediction, and integration with the Furthermind platform. The
work was completed over two academic semesters by a dedicated student team.

## Modules:

## 1. Wire Quality

This module provides interactive tools to evaluate wire spray behavior, particularly useful in
diagnosing disruptions or irregularities in material feed. After uploading and selecting the
appropriate data columns, users can interactively visualize signal trends by choosing the x- and
y-axes for plotting. The visualization supports zooming, inspection, and full dataset preview (with
an option to toggle between the first 10 rows or the entire dataset). Within this module, a
specialized diagnostic method called Spucker Analysis has been implemented. Spuckers refer to
sharp, isolated signal spikes indicative of sudden arc instabilities or wire feed interruptions. The
tool allows users to select a signal column (such as voltage or current), define a spike detection
threshold, and set a contextual range for analysis using an intuitive slider-based interface. The
analysis counts the number of spuckers detected within the specified range, and the results are
shown directly in the interface. This functionality enables quick diagnosis of feed irregularities
and helps optimize wire arc parameters.

To improve reliability and avoid counting minor fluctuations as spuckers, the tool includes a
configurable context window. This ensures that only sufficiently isolated or sustained spikes are
recognized as valid events. Spikes that are too brief or too close together can be merged or
ignored based on how the window is configured. The algorithm is designed to be robust against
false positives while still capturing meaningful deviations that could affect the coating quality.
Once the parameters are set, the user initiates the analysis with a button click. The tool then
processes the signal and outputs the total number of spucker events detected. The count()
method returns a single integer value: the number of valid spucker events detected within the
specified constraints. This value is presented in the Streamlit interface and used as an indicator
of the stability or volatility of the wire spray process. A high spucker count typically suggests
erratic behavior or uncontrolled fluctuations in the process, while a low count indicates a
smooth and stable spray pattern.


### 2. Outlier Detection

This module in CogniForge enables the detection of anomalies in TWAS sensor data using a
combination of statistical and machine learning techniques. Users can upload single files or
entire folders, selecting from different anomaly detection algorithms such as Z-Score
Thresholding, Isolation Forest, K-Means Clustering, and Rolling Median Absolute Deviation
(MAD). These methods analyze the time-series signals—such as voltage, current, and wire
feed—to flag segments that exhibit abnormal behavior based on frequency, distribution, or
structural deviation.

In Single File Mode, users can process individual experimental runs, view highlighted anomalies
in time-series plots, and interactively adjust parameters like threshold levels or cluster numbers.
In Batch Mode, the tool processes multiple files automatically, annotating each with detected
anomalies and saving the results in a structured format. This batch capability is particularly
useful for large-scale evaluations and retrospective analysis.
For each detection run, the system appends new columns to the data indicating anomaly scores
and binary anomaly flags. Users can download the annotated data or upload it directly to the
Furthermind system, ensuring that the insights generated through CogniForge are shared and
stored in the centralized monitoring system.

### 3. Layer Thickness

The Layer Thickness module of CogniForge addresses a significant challenge in thermal spraying
processes: the prediction of the elevation profile, which reflects the final coating thickness
applied during a Twin Wire Arc Spray (TWAS) process. Since real-world LDS process data typically
includes only sensor readings—such as current, voltage, and wire feed speed—while lacking
direct measurements of the resulting surface profile, a key innovation in this module is the
generation of artificial training data and prediction targets based on principles outlined in the
thesis by Helen Brüggmann.

The elevation profile was not part of the original experimental data. To overcome this, the data
was augmented synthetically, following the logic proposed in the thesis: the influence of nozzle
sensor readings at a given moment propagates in a cone-shaped Gaussian distribution over a
spatial segment of the coating surface. This transformation was used to construct a derived
elevation profile, simulating how each moment of material output affects a region of the coating
due to the spread of the spray cone. By applying this Gaussian relationship repeatedly over
real-world sensor logs, we produced enriched datasets that aligned with the theoretical model
and were suitable for training.

Once the elevation profile was derived, the dataset was used to train various neural
architectures—namely, a Feed Forward Neural Network, a Long Short-Term Memory (LSTM)
model, and a Transformer. After comparative evaluation and optimization (as described in the
thesis), the Transformer model emerged as the most accurate and robust predictor, especially
under scenarios with sensor anomalies and varied input conditions. This model was further
refined by optimizing its hyperparameters—such as window size, learning rate, and architecture
depth—until it showed reliable generalization across diverse synthetic scenarios.
With the final model trained and validated, it was saved and made accessible through the
CogniForge interface. In the deployed system, users can now select a preprocessed CSV file
corresponding to a particular experiment, and then load the trained Transformer model from
local storage. Once the model is selected, it is applied to the experimental data to predict the
elevation profile of the coating. The prediction process is fully automated, and results are
appended as a new column to the input CSV, generating a complete profile of the spray
deposition along the sample.

To complete the feedback loop in real-world operations, CogniForge allows users to upload the
resulting annotated CSV file back to the central database, hosted by the FURTHRmind platform.
Users select the appropriate group and experiment context into which the new data should be
stored, making it immediately available for further inspection or archiving. This integration
ensures that predictions are not only locally visible but also fed back into the broader knowledge
ecosystem for continuous process learning and auditing.


## Contribution

This project was developed over two academic semesters by our team of three students under
the mentorship of Prof. Dr. Thorsten Papenbrock, with integration alignment and infrastructure
support from the Furthermind team. The outcome is CogniForge, a modular and interactive
software platform for analyzing key quality indicators in the Twin Wire Arc Spray (TWAS) process.
CogniForge integrates machine learning models, synthetic data simulation, anomaly detection,
signal processing, and rich visual interfaces.

Beyond our core development team, we also collaborated through joint planning meetings with
other student groups involved in the overall project. These sessions helped coordinate module
ownership, manage shared data formats, and divide responsibilities effectively.


### Project Timeline

**Semester 1**

*  Development of the Wire Quality Analysis module and Spucker Analysis.
*  Implementation of the Outlier Detection (Single File Mode).
*  Complete frontend restructuring to support modular workflows and visualization
*  Integration of AutoTSAD, a sophisticated ensemble-based anomaly detection system
*  Mid-semester stakeholder presentation to Furthermind and faculty


**Semester 2**

*  Expansion of Outlier Detection with Batch Mode
*  Development of the FFT-Based Frequency Analysis module
*  Implementation of Layer Thickness Prediction using synthetically generated targets
*  Optimization of model performance and visualization responsiveness
*  Setup of export mechanisms where applicable, aligned with Furthermind integration

**1. Wire Quality Analysis (Semester 1)**

**Objective**
To visualize and assess wire spray behavior during TWAS using signal data and detect short-term
disruptions through Spucker analysis.

**Workflow**

* Data Selection & Preview : -
Users upload .csv files or select from Furthermind's experiment folders. A preview of the first 10
rows is shown in tabular format, with a checkbox to toggle the full dataset view.
* Signal Plotting : -
Users select x- and y-axis variables (e.g., time vs. current), zoom, and overlay multiple signals
using interactive Plotly plots.
* Spucker Analysis : -
The module identifies sharp signal spikes indicative of wire feed interruptions or arc instabilities.
Users can:
 Choose a signal column (voltage, current, or wire feed)
 Define spike threshold and context window

The result is the Spucker Count, which is shown directly in the interface.

**Tools Used**

* NumPy: Signal manipulation and indexing
* Plotly: Real-time graph rendering
* Pandas: CSV reading and table previews
* Streamlit: User interface and layout
* timeval: Time-based slicing for spike detection windows

**2. Outlier Detection (Semesters 1 & 2)**

**Objective**

To identify abnormal patterns in TWAS sensor signals using unsupervised anomaly detection
models and ensemble techniques.


**Implemented Algorithms**
* Isolation Forest – Detects anomalies through recursive isolation in random tree models. It
can be applied as a multivariate anomaly detection algorithm, utilizing multiple sensor
features simultaneously, or as a univariate detector, processing each signal independently as
a single time series.
*  K-Means Clustering – Identifies outliers based on distance from nearest cluster centroid. Just
like Isolation Forest, it can be applied as a multivariate anomaly detection algorithm and as a
univariate detector.
*  AutoTSAD – An ensemble anomaly detection framework that auto-selects and combines
statistical and deep learning models for time-series data. It can only be used as univariate
detector.
AutoTSAD Integration
● Integrated via its official GitHub repository
● Required resolving dependencies related to Python version, Java, and XML parsing
● Integrated through subprocesses; input time-series are passed to AutoTSAD, which returns
anomaly scores and labels that are embedded into the user interface

**Workflow**
* Data Selection & Preview
Users choose .csv files (single or folder). The first 10 rows are shown by default, with an option
to expand to full view.
*  Visualization
Selected signal columns are plotted. The user is allowed to select which anomaly detection
method and the columns that are to be used for the detection. Detected anomalies are marked
and color-coded.
*  Detection Modes.
Single File Mode (Semester 1): One file analyzed at a time
Batch Mode (Semester 2): Multiple files processed sequentially, each annotated with
anomaly_score and is_anomaly
*  Result Handling
Processed files can be downloaded or uploaded to Furthermind, depending on the selected
workflow.

**Tools Used**
*  scikit-learn: Isolation Forest and K-Means
*  AutoTSAD: Unsupervised ensemble framework
*  Pandas: Data transformation
*  timeval: Signal windowing and alignment
*  subprocess: Interfacing with external anomaly engines
*  Streamlit, Plotly: UI interaction and plotting

**3. FFT-Based Frequency Analysis (Semester 2)**

**Objective**
To analyze the frequency domain of TWAS sensor signals and identify hidden periodic
instabilities or noise signatures.

**Workflow**
*  Data Selection
Users select a .csv file and a signal column (voltage, current, or wire feed).
*  Analysis Execution
Upon clicking “Perform Analysis”, FFT is applied to the selected signal. A power spectrum is
computed and plotted.
*  Frequency Anomaly Detection

**Spikes in the frequency spectrum are detected and highlighted to identify:**
*  Resonance
*  Electrical noise
*  Oscillatory behavior
*  Upload Option
After analysis, an Upload to Furthermind button appears, allowing users to push the frequency
signature to the shared experiment log.

**Tools Used**
*  SciPy: FFT and spectral analysis
*  NumPy: Array generation and filtering
*  Plotly: Frequency visualization
*  Streamlit: UI trigger flow
*  timeval: Frequency-to-time segment mapping

**4. Layer Thickness Prediction (Semester 2)**

**Objective**
To estimate the final coating thickness profile from TWAS sensor data using machine learning,
based on synthetically derived elevation targets.
Synthetic Data Generation
*  Based on the methodology described in Helen Brüggmann’s thesis
*  Derived elevation profiles were simulated using Gaussian cone convolution:
*  The "inner state" from each sensor sample spreads across a spatial profile
*  The resulting synthetic elevation target approximates material accumulation

**Modeling Pipeline**
● Models Trained:
*  Feedforward Neural Network (FCNN)
*  Long Short-Term Memory (LSTM)
*  Transformer Encoder (chosen as final model due to highest accuracy)
*  Training was conducted on the synthetic dataset; performance was evaluated with MSE,
RMSE, and R² metrics.

**Workflow**
*  Users upload or select a sensor dataset and apply the trained model to predict the elevation
profile.
*  The prediction is visualized alongside the synthetic target.
*  Output is appended to the local dataset as a new column. This module does not support
uploads to Furthermind, and predictions remain local.


**Current Implementation**
1. Repos, environment, and scope
    *  Data generator (creates elevation profile): DataGen –
       https://github.com/HelenBrgg/DataGen
    *  Neural models (FCNN/LSTM/Transformer): Neural_Network –
       https://github.com/HelenBrgg/Neural_Network
       The thesis defines these as the canonical codebases and lists the core libraries
(NumPy/Pandas/SciPy for generation; PyTorch/Sklearn for ML).
2. Input data ingestion (our processed CSVs from Furthrmind)
    *  We gathered the processed CSVs from the _furthrmind_ database and fed them
       into the Seeddata Reading stage of the generator.
    *  This stage loads multiple CSVs, cleans all‑NaN columns, concatenates them into
       a single long time series, and smooths the join boundaries (to avoid spurious
       jumps at file seams).
3. Configuring the generator for our richer CSV schema
    Because our CSVs had more attributes/columns than the seed layout in the
thesis, we updated the generator’s config file to reflect:


*  Which columns were inputs for base editing and projections
*  Standardization/means
*  Stretch/subsample factors
*  Noise/smoothing
*  Concatenation parameters
*  Anomaly specs
*  Distribution settings (for the cone/profile)
All of these are first‑class knobs in the generator’s configuration table (see
“Configurations of Datagenerator” / Table of “Component → Subcomponent → Types
→ Configurations”).
Concretely, we:
Mapped new columns into Base Editing (standardize → mean/scale) and Pattern
Generation (projection/anomaly targets).Subsampled to reduce window length and
compute/memory footprint (the thesis does this to make cone windows
tractable).Smoothed / added Gaussian noise post‑stretching/subsampling to counteract
artifacts.

4. Injecting anomalies & patterns for robustness
    We inserted controlled anomalies (square or bell/normal‑shaped pulses) at specified
    positions/widths/heights on selected sensor features (e.g., current, voltage, wire feed),
    matching the thesis’ anomaly mechanism.
    We also experimented with patterns (e.g., sine) where helpful. The thesis notes that
    patterns are supported (sine/random walk), but it later finds that training on patterns
    that _don’t_ appear at inference can degrade generalization—so we focused mainly on
    anomalies aligned to expected production behavior.

5. Weighting columns to control substance & cone shape
    We aligned with the thesis’ two‑coefficient idea (per‑timestep “substance coefficients”
    and “distribution coefficients”):
*  Substance coefficients: weighted combination of the input channels (e.g., higher weight
    on wire feed, plus contributions from voltage/current) to represent the amount of
    material hitting the surface at time _t_. The thesis uses a concrete vector (e.g., heavy
    weight on wire feed) and also explores an exponential variant; we followed this
    approach and tuned the weights to our CSV schema.


*  Distribution coefficients: weighted combination (voltage/current/wire feed) controls the
width of the Gaussian cone at time _t_ (i.e., cone spreads wider/narrower depending on
the instantaneous process state).

These are the exact levers that tie our richer sensor set to how much material is distributed and
how widely it spreads at each time step. The generator then convolves each time step’s
substance amount with a per‑step Gaussian (width = distribution coefficient) and accumulates
across time to form the elevation profile (see pseudocode “Output Feature Generation”).

6. Generating the elevation profile CSVs
With the config in place, we ran DataGen to produce long time‑series that now include:
*  our input features (preprocessed/standardized, with anomalies where specified), and
*  the output feature: the elevation profile (layer thickness) computed via the
cone/Gaussian spreading model described above.
Implementation details we mirrored from the thesis:
*  Window (cone) size chosen to match the physical cone width after subsampling (e.g.,
202 samples for a narrow cone; larger for wider cones).
*  Output alignment: shift the target column right by half the cone width so that an input
window ending at _t_ predicts the (spatial) profile at _t+ 1_ ; this converts the spatial
accumulation into a standard “next step” regression target.
7. Preparing ML inputs from the generated CSVs
From the generated CSVs we built model datasets:
*  Z‑score scaling (Sklearn StandardScaler) for all inputs/target (the thesis uses
z‑score because series are near‑normal).
*  Sliding windows with window size = cone size; prediction horizon = 1 (single
elevation value), per thesis.
*  Splits: train with an internal validation tail (last 20%) and a held‑out test set,
exactly as described.
8. Model selection & thesis optimizations
We loaded the Neural_Network repo and implemented the thesis’ training loop
and optimizations. We evaluated FCNN, LSTM, and Transformer but adopted the Transformer as
the production model because it consistently performed best across datasets and metrics in the
thesis evaluation.


Key optimization choices (carried over as code/config changes):
*  Loss / optimizer: MSE + Adam (punishes outliers—important for QA on anomalies).
*  Batch size / early stopping / dropout / batch norm per thesis guidelines to control
overfitting on relatively simple patterns.
*  Transformer architecture: adopt the encoder‑only Transformer for regression (the
decoder is unnecessary since targets don’t depend on prior outputs), reduce model
width/heads/FFN dims and lower the learning rate substantially to stabilize training on
our series length and window size.
*  Metric focus: MSE (and R²/MAE/RMSE for reporting) with the thesis’ rationale that MSE
better captures costly anomaly errors.

9. Training runs on our CSVs
    We trained the Transformer on our generated files (with our anomalies/weights) and
    validated on held‑out segments.
    We iterated hyperparameters (learning rate, epochs/patience, window size tied to cone)
    following the thesis’ manual tuning approach to reach stable, high‑accuracy fits on our
    distributions/anomalies.
    Consistent with the thesis, Transformer outperformed LSTM/FCNN on our data when
    anomalies were present and cone windows were respected.
10. Model export and registration in Furthrmind
    We saved the trained Transformer weights (per the repo’s save routine) and stored the
    artifact back in the furthrmind database for production use (predicting layer thickness
    from future process CSVs).
    This mirrors the thesis’ workflow of persisting the best model and using it to infer the
    elevation profile (layer thickness) from nozzle/process sensor CSVs.
11. Inference workflow (production)
    *  Pull new process CSV(s) from _furthrmind_.
    *  Apply the same preprocessing: column selection, scaling, windowing with
       window size = cone width, and (if present) the same distribution/substance
       weighting if we want to generate synthetic labels for offline checks.


*  Load the saved Transformer and run forward passes to get predicted elevation
profile / layer thickness.
*  Use MSE/R² dashboards for monitoring drift; if distribution shifts or anomaly
ranges change, regenerate training sets with updated config and anomaly specs,
retrain, and re‑save. The thesis shows model quality depends on seeing
representative anomalies and ranges.

**Tools Used**
*  PyTorch: Model training and inference
*  scikit-learn: Metrics and scaling
*  Pandas: Input/output management
*  Streamlit: Interactive flow
*  timeval: Spatial profile alignment and windowing

**5. Frontend Engineering (Semesters 1 & 2)**
**Scope and Design**
*  In Semester 1, we overhauled the Streamlit interface to support modular expansion across
    all CogniForge tools.
*  Side navigation was implemented to switch between modules.
**Interactive Features**
*  Tabular Preview: First 10 rows shown by default for every dataset; checkbox enables
    full-view rendering.
*  Live Plotting: Plotly graphs with zoom, overlays, and anomaly markers.
*  Dynamic Controls: Sliders, dropdowns, and buttons tied directly to backend processes.
*  Module Integration:
*  Wire Quality
*  Outlier Detection
*  FFT Analysis
*  Layer Thickness
*  Photo/Image Tools

**Tools Used**
*  Streamlit: Modular web framework
*  SessionState: Persistent component storage
*  Plotly: Advanced graphing
*  timeval: Used globally to align signal windows and profile segments


**6. Collaboration and Review**
**Academic Review**
*  Regular sessions with Prof. Dr. Thorsten Papenbrock provided consistent validation of
    methods, milestones, and system evolution.

**Team Collaboration**
*  We engaged in joint planning meetings with other student developers working on related
    modules.
*  Tasks were divided logically: backend logic, ML modeling, interface integration, and testing.

**Mid-Term Presentation**
*  Demonstrated working prototypes of:
*  Wire Quality + Spucker Analysis
*  Outlier Detection with AutoTSAD
*  Frontend framework and visual tools
*  Feedback from stakeholders led to key focus areas in Semester 2.

**Furthermind Integration**
*  Output formats and folder structure were adapted to meet Furthermind ingestion
    requirements.
*  Upload features were selectively added to modules like Outlier Detection and FFT.

## Contributions
1. Avin Joseph
2. Nevin Sunny
3. Sarath Pullanoor Karumampurath
