
**Grid Outage & Transformer Risk Pipeline (Databricks & PySpark)**

An end-to-end data engineering and predictive maintenance pipeline built in Databricks using PySpark, Delta Lake, and MLflow. This project simulates utility asset monitoring by combining electrical transformer telemetry with extreme weather conditions to identify equipment at high risk of failure within 30 days.

**Business Problem & Domain Context**

Electric utilities manage tens of thousands of aging transformers exposed to heatwaves, high winds, and peak electrical loads. Missing an imminent equipment failure (a false negative) can trigger prolonged power outages, costly emergency repairs, or wildfire hazards.
Rather than focusing purely on raw model accuracy, this pipeline prioritizes:
1. Reliable Data Ingestion & Quality Checks: Ensuring sensor anomalies, duplicate logs, and missing weather readings do not corrupt downstream risk scores.
2. Recall-First Risk Modeling: Tuning classification weights (class_weight="balanced") to maximize the percentage of real transformer failures caught before they happen.

**Grid Outage & Transformer Risk Pipeline (Databricks & PySpark)**

An end-to-end data engineering and predictive maintenance pipeline built in Databricks using PySpark, Delta Lake, and MLflow. This project simulates utility asset monitoring by combining electrical transformer telemetry with extreme weather conditions to identify equipment at high risk of failure within 30 days.

**Business Problem & Domain Context**

Electric utilities manage tens of thousands of aging transformers exposed to heatwaves, high winds, and peak electrical loads. Missing an imminent equipment failure (a false negative) can trigger prolonged power outages, costly emergency repairs, or wildfire hazards.
Rather than focusing purely on raw model accuracy, this pipeline prioritizes:
1. Reliable Data Ingestion & Quality Checks: Ensuring sensor anomalies, duplicate logs, and missing weather readings do not corrupt downstream risk scores.
2. Recall-First Risk Modeling: Tuning classification weights (class_weight="balanced") to maximize the percentage of real transformer failures caught before they happen.

**Project Structure**

• 01_Bronze_Ingest.py — Generates 10,000+ simulated transformer and weather records with realistic data quality issues (missing wind gust readings, duplicate asset IDs, and out-of-range load percentages) and persists them to a raw Bronze Delta table.

• 02_Silver_Clean_Join.py — Cleans raw logs in PySpark by deduplicating asset IDs, imputing missing wind values with the median, capping sensor anomalies (load_pct > 100%), and enforcing an automated assertion check before writing to the Silver Delta table.

• 03_Gold_Features_ML.py — Engineers domain-specific interaction features (heat_wind_stress and is_aging_overloaded), writes the analytics-ready Gold Delta table, trains a Random Forest risk classifier, and logs parameters, metrics, and model artifacts to MLflow.


**Key Features & Engineering Highlights**

• Domain Feature Engineering:
	• heat_wind_stress: Captures the compounding physical strain of extreme ambient heat combined with high wind gusts on overhead distribution hardware.
	
	• is_aging_overloaded: Flags transformers older than 25 years operating above 85% load capacity,a primary indicator of accelerated insulation degradation.
	
• Automated Data Quality Gate: Uses PySpark validation checks to halt pipeline execution if critical null values remain prior to model training.

• Experiment Tracking with MLflow: Logs hyperparameters (max_depth, class_weight), evaluation metrics (Recall, Precision), and serialized scikit-learn artifacts for reproducible model governance.

• Operational BI Readiness: The Gold Delta table connects directly to Databricks SQL to power regional risk dashboards for field maintenance prioritization.

**Tech Stack**

• Platform: Databricks (Lakehouse / Serverless Compute)
• Data Processing: PySpark, Spark SQL, Delta Lake
• Machine Learning & MLOps: scikit-learn, MLflow, pandas, NumPy

**How to Run This Project**

1. Import Notebooks: Clone this repository or import the three .py notebooks into a Databricks Workspace folder.
2. Attach Compute: Connect the notebooks to a Databricks Runtime ML cluster (or Serverless compute).
3. Execute Sequentially:
	• Run 01_Bronze_Ingest to create bronze_transformer_logs.
	• Run 02_Silver_Clean_Join to clean, validate, and create silver_transformer_clean.
	• Run 03_Gold_Features_ML to build gold_transformer_features and log the baseline model in MLflow Experiments.
4. Explore Results: Open the Experiments tab in Databricks to inspect Recall/Precision trade-offs, or query gold_transformer_features in the Databricks SQL Editor.

**Future Improvements**

• Replace synthetic sensor data with historical NOAA weather feeds and public EAGLE-I county outage datasets.
• Schedule the three notebooks as an automated multi-task Databricks Workflow with email alerts on data quality failures.
• Add SHAP feature importance logging to MLflow so field engineers can see why a specific transformer was flagged as high risk.


