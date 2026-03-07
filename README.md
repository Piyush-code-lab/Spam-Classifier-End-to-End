# 📩 Spam Classifier — End-to-End MLOps Pipeline with DVC

This repository demonstrates how to build a **production-style Machine Learning pipeline** using:

- Modular Python scripts
- Data Version Control (DVC)
- Experiment tracking with DVCLive
- Parameter management using YAML
- Cloud storage with AWS S3

The goal of this project is to move from **notebook-based experimentation** to a **reproducible and automated MLOps pipeline**.

---

# 1️⃣ Understanding the Shift: Notebook → Production Pipeline

In most beginner ML projects, everything happens inside a **single Jupyter Notebook**.

Example workflow:

```

Load Dataset
↓
Clean Data
↓
Feature Engineering
↓
Train Model
↓
Evaluate Model

```

While this is great for **exploration**, it has problems:

- Hard to reproduce
- No version control for data
- Experiments not tracked
- Difficult for teams to collaborate

To solve this, we move to **MLOps pipelines**.

---

# 2️⃣ Data Science vs MLOps

| Feature | Traditional Data Science | MLOps |
|------|------|------|
| Workflow | Jupyter Notebook | Modular Python Scripts |
| Experiments | Manual | Automated |
| Data Tracking | None | Versioned |
| Pipelines | Manual | Automated |
| Deployment | Difficult | Scalable |

---

# 3️⃣ Key Concepts Used in This Project

## Modular Coding

Instead of one large notebook, the workflow is split into **independent modules**.

Example:

```

data_ingestion.py
data_preprocessing.py
feature_engineering.py
model_building.py
model_evaluation.py

```

Each script performs **one responsibility**.

---

## Logging

Logging allows tracking what the pipeline is doing.

Example levels:

```

DEBUG → Detailed information
INFO → Normal operation
WARNING → Something unexpected
ERROR → Execution failed
CRITICAL → System crash

```

Logs are stored inside:

```

logs/

````

---

## Exception Handling

Instead of crashing the pipeline, errors are handled properly.

Example:

```python
try:
    data = pd.read_csv("data.csv")
except FileNotFoundError:
    logger.error("File not found")
````

---

# 4️⃣ Project Structure

```
Spam-Classifier-End-to-End
│
├── data
│   ├── raw
│   ├── interim
│   └── processed
│
├── src
│   ├── data_ingestion.py
│   ├── data_preprocessing.py
│   ├── feature_engineering.py
│   ├── model_building.py
│   └── model_evaluation.py
│
├── logs
│
├── models
│   └── model.pkl
│
├── reports
│   └── metrics.json
│
├── experiments
│
├── dvc.yaml
├── dvc.lock
├── params.yaml
├── .gitignore
├── .dvcignore
└── README.md
```

---

# 5️⃣ Pipeline Stages

The machine learning pipeline follows this order:

```
Raw Data
↓
Data Ingestion
↓
Data Preprocessing
↓
Feature Engineering
↓
Model Training
↓
Model Evaluation
```

---

# 6️⃣ Step-by-Step Implementation

---

# Step 1 — Create GitHub Repository

Create a new repository on GitHub.

Clone it locally:

```bash
git clone https://github.com/username/spam-classifier.git
cd spam-classifier
```

What happens:

* A local copy of the repository is created
* All future code will be stored here

---

# Step 2 — Create Project Structure

Create folders:

```
data
models
reports
src
logs
experiments
```

These folders store different artifacts of the ML pipeline.

---

# Step 3 — Add Files to .gitignore

Add large folders to `.gitignore`.

Example:

```
data/
models/
reports/
logs/
```

Why?

Git is optimized for **code**, not large datasets.

---

# Step 4 — Create Modular Python Components

Inside `src/`, create:

```
data_ingestion.py
data_preprocessing.py
feature_engineering.py
model_building.py
model_evaluation.py
```

Each file represents **one stage of the ML pipeline**.

Run each script individually to verify it works.

---

# Step 5 — Commit Code

```bash
git add .
git commit -m "Initial modular ML pipeline"
git push
```

Now your pipeline code is stored in GitHub.

---

# 7️⃣ Setting Up the DVC Pipeline

---

# Step 6 — Install DVC

```bash
pip install dvc
```

---

# Step 7 — Initialize DVC

```bash
dvc init
```

This creates:

```
.dvc/
.dvcignore
```

What happens:

* DVC initializes version control for data

---

# Step 8 — Create dvc.yaml

`dvc.yaml` defines the **pipeline stages**.

Example:

```yaml
stages:
  data_ingestion:
    cmd: python src/data_ingestion.py
    deps:
    - src/data_ingestion.py
    params:
    - data_ingestion.test_size
    outs:
    - data/raw
  data_preprocessing:
    cmd: python src/data_preprocessing.py
    deps:
    - data/raw
    - src/data_preprocessing.py
    outs:
    - data/interim
  feature_engineering:
    cmd: python src/feature_engineering.py
    deps:
    - data/interim
    - src/feature_engineering.py
    params:
    - feature_engineering.max_features
    outs:
    - data/processed
  model_building:
    cmd: python src/model_building.py
    deps:
    - data/processed
    - src/model_building.py
    params:
    - model_building.n_estimators
    - model_building.random_state
    outs:
    - models/model.pkl
  model_evaluation:
    cmd: python src/model_evaluation.py
    deps:
    - models/model.pkl
    - src/model_evaluation.py
    metrics:
    - reports/metrics.json
params:
- dvclive/params.yaml
metrics:
- dvclive/metrics.json
plots:
- dvclive/plots/metrics:
    x: step

```

Explanation:

| Field | Meaning        |
| ----- | -------------- |
| cmd   | Command to run |
| deps  | Dependencies   |
| outs  | Outputs        |

---

# Step 9 — Create params.yaml

Store parameters separately. And remember to make the code in the .py files such that they take the parameters from param.yaml

Example:

```yaml
data_ingestion:
  test_size: 0.2

feature_engineering:
  max_features: 5000

model_building:
  n_estimators: 200
```
After making params.yaml make changes in src/..py files 
For e.g., 
        ```python
        params = load_params(params_path='params.yaml')
        max_features = params['feature_engineering']['max_features']
        ```
This allows changing pipeline behavior **without modifying code**.

---

# Step 10 — Run the Pipeline

```bash
dvc repro
```

What happens:

* DVC executes the pipeline
* Dependencies are checked
* Only changed stages run

---

# Step 11 — Visualize Pipeline

```bash
dvc dag
```

Example output:

```
data_ingestion
↓
data_preprocessing
↓
feature_engineering
↓
model_building
↓
model_evaluation
```

---

# 8️⃣ Experiment Tracking with DVCLive

---

# Step 12 — Install DVCLive

```bash
pip install dvclive
```

---

# Step 13 — Add Experiment Logging

Inside `model_evaluation.py`:

```python
from dvclive import Live

with Live(save_dvc_exp=True) as live:

    live.log_metric("accuracy", accuracy)
    live.log_metric("precision", precision)
    live.log_metric("recall", recall)

    live.log_params(params)
```

---

# Step 14 — Run Experiment

```bash
dvc exp run
```

Each run becomes a **new experiment**.

---

# Step 15 — View Experiments

```bash
dvc exp show
```

---

# Step 16 — Apply Previous Experiment

```bash
dvc exp apply exp_name
```

---

# 9️⃣ AWS S3 Remote Storage

Git cannot store large datasets efficiently.

DVC allows storing them in **cloud storage**.

---

# Step 17 — Install AWS CLI

```bash
pip install awscli
```

---

# Step 18 — Configure AWS

```bash
aws configure
```

Enter:

```
Access Key
Secret Key
Region
```

---

# Step 19 — Add Remote Storage

```bash
dvc remote add -d storage s3://bucket-name
```

---

# Step 20 — Push Data

```bash
dvc push
```

Artifacts uploaded:

```
datasets
models
metrics
```

---

# 10️⃣ Git + DVC Workflow

| Tool | Tracks        |
| ---- | ------------- |
| Git  | Code          |
| DVC  | Data + Models |

---

# 11️⃣ Converting Notebook to Modular Code

Suppose your notebook has:

```
Load Dataset
↓
Clean Data
↓
Feature Engineering
↓
Model Training
↓
Evaluation
```

Convert it into modules:

```
src/
│
├── data_ingestion.py
├── data_preprocessing.py
├── feature_engineering.py
├── model_building.py
└── model_evaluation.py
```

---

# Basic Structure of Each File

Example:

```
data_preprocessing.py
```

```python
import pandas as pd
import logging

logger = logging.getLogger(__name__)

def preprocess_data(df):

    # cleaning steps
    df["text"] = df["text"].str.lower()

    return df


def main():

    data = pd.read_csv("data/raw/train.csv")

    processed = preprocess_data(data)

    processed.to_csv("data/interim/train_processed.csv")


if __name__ == "__main__":
    main()
```

---

# 12️⃣ Final Pipeline Flowchart

```
Notebook Workflow
↓

Convert Notebook → Modular Scripts

↓

data_ingestion.py
↓
data_preprocessing.py
↓
feature_engineering.py
↓
model_building.py
↓
model_evaluation.py

↓

Automate using DVC

↓

Experiment Tracking (DVCLive)

↓

Cloud Storage (AWS S3)

↓

Fully Reproducible MLOps Pipeline
```

---

# 🎯 Key Learnings

* Modular machine learning pipelines
* Logging and exception handling
* YAML based parameter management
* Data versioning with DVC
* Experiment tracking
* Cloud artifact storage

---

# 🚀 Future Improvements

* Docker containerization
* CI/CD pipelines
* Model deployment
* Monitoring system

```


