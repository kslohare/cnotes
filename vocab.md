# Vocabulary

## docker
Is a platform for
**packaging**: Putting everything your app needs into one box
When you build an application, it needs:
- Code (Java, Python, etc.)
- Libraries (like Spring Boot, Flask)
- Runtime (Java JDK, Python)
- OS dependencies
- Config files

**distributing**: (Sharing that package with others)
Once your app is packaged as a Docker Image, you can:
- Push it to Docker Hub
- Store it in a private registry
- Share it with your team
- Deploy it in Kubernetes

and running apps inside lightweight, portable units called containers.

## What Is the Use of Docker Volume?
A Docker volume is used to store data outside the container, so that:
- Data is not lost when container stops
- Data survives container deletion
- Multiple containers can share data

### 🧠 Why Do We Need It?
By default, containers are temporary (ephemeral).
Think of a container like: 🧪 A temporary lab experiment. If you delete it → everything inside is gone.
But production apps need:
- Databases
- Logs
- Uploaded files
- Configs

So Docker volumes act like:
💾 A permanent hard disk attached to the container

## Alchemy
**Meaning of Alchemy in Plain English** - In simple words:
Alchemy means trying to change something ordinary into something more valuable or powerful.

### 🧠 Original Meaning (History)
Alchemy was an old practice (before modern chemistry) where people tried to:
- Turn iron into gold
- Create a magic life potion
- Discover secret transformation formulas

They believed materials could be transformed into something better.

### 🪄 Simple Analogy
Imagine:
- Taking mud and turning it into gold ✨
- Taking a simple idea and turning it into a powerful system

That transformation idea = alchemy

### 💻 Why It's Used in Software (Like SQLAlchemy in Airflow)
In Airflow, you saw:
`sql_alchemy_conn`

Here, "Alchemy" comes from:
**SQLAlchemy**

SQLAlchemy's job is: Convert Python code into SQL queries automatically.
So it's like: Python object ➜ magically becomes ➜ SQL command

That "transformation" is why they used the word Alchemy.

## bind mount
**What is Bind Mount in Docker?**
A bind mount in Docker is a way to share a specific folder or file from your host machine (your laptop/server) directly into a Docker container.

Think of it like this 👇
🏠 Your host machine folder = Your home kitchen
🚢 Docker container = A rented food truck

A bind mount is like opening a window between your kitchen and the food truck so both can use the same ingredients in real time.

### 📌 Simple Definition
A bind mount maps a host system path to a container path.
Whatever changes happen on one side are immediately visible on the other side.

### 🛠 Syntax Example
```bash
docker run -v /home/ksl/app:/app nginx
```
OR (recommended modern syntax):
```bash
docker run --mount type=bind,source=/home/ksl/app,target=/app nginx
```

What this means:
- `/home/ksl/app` → Folder on your host machine
- `/app` → Folder inside container
- `nginx` → Docker image

### 🔄 How It Works
If you:
- Edit a file in `/home/ksl/app` on your laptop
  👉 It updates instantly inside container `/app`.
- If container writes logs into `/app`
  👉 They appear in `/home/ksl/app`.

Remember, MLflow has given us three interfaces.
The UI interface or programmatically through client and
command based CLI, UI and
programmatic interface

### ⚖ Bind Mount vs Docker Volume
| Feature          | Bind Mount      | Docker Volume  |
| ---------------- | --------------- | -------------- |
| Storage Location | You decide path | Docker manages |
| Production Safe  | Not ideal       | Recommended    |
| Easy for Dev     | Yes             | Moderate       |
| Portability      | Less            | More           |

## instrumentation
Adding sensors to your ML system so you can measure its behavior.
In machine learning (ML), instrumentation refers to the code or processes used to collect data about an application's runtime behavior
to understand, monitor, and improve its performance.
It is an essential part of creating a feedback loop where the system logs its operations, and ML algorithms can then analyze this data
to learn, adapt, and make better decisions in the future

## instrument
**What is Instrumentation in the ML Lifecycle?**
Instrumentation means integrating tools and code that collect data about:

### 1️⃣ Training Metrics
- Loss value
- Accuracy
- Precision/recall/F1
- Learning rate
- GPU/CPU usage
- Memory consumption
- Training time

### 2️⃣ Model Artifacts & Logging
- Version of the model
- Dataset version
- Hyperparameters
- Git commit SHA
- Experiment ID

Tools like:
- MLflow Tracking
- Weights & Biases (W&B)
- TensorBoard

## Deployment & Serving Metrics
Instrumentation also applies to production:
- Operational metrics
- Request count
- Latency
- Throughput
- Error rate
- API failures
- Resource usage

Tools:
- Prometheus
- Grafana
- OpenTelemetry
- Sentry

## Model Performance Monitoring (Post-deployment)
Instrumentation collects:
- Data-quality metrics
  - Missing values increase
  - Schema drift
  - Outlier detection
- Model-quality metrics
  - Accuracy drop
  - Drift in predictions
  - Feature drift
  - Concept drift

Tools:
- EvidentlyAI
- WhyLabs
- Arize AI

### Why Instrumentation Is Crucial?
Instrumentation allows you to:
✔ Detect issues early
✔ Ensure reproducibility
✔ Compare experiments
✔ Prevent model decay (drift)
✔ Understand real-world model performance
✔ Meet compliance/audit requirements

## mlops
MLOps (short for Machine Learning Operations) is a set of practices that combines Machine Learning (ML) and DevOps principles
to streamline the end-to-end ML lifecycle, from development to deployment and monitoring in production.
MLOps ensures that ML models are not just developed, but deployed, monitored, and maintained reliably and efficiently.
It emphasizes automation, collaboration, reproducibility, and scalability.

### Why MLOps is Needed -
- ML development is iterative: training, tuning, and retraining models repeatedly.
- Manual deployment and monitoring are error-prone.
- Models degrade over time (concept drift) and need continuous updates.
- Teams need to collaborate across data science, engineering, and operations.

### MLOps Lifecycle / Workflow:
1) **Data Management**
   - Collection, cleaning, transformation
   - Versioning datasets using tools like DVC

2) **Model Development**
   - Feature engineering
   - Model training and evaluation
   - Experiment tracking with MLflow, Weights & Biases

3) **Continuous Integration / Continuous Delivery (CI/CD)**
   - Automate testing and deployment of models
   - Use pipelines (Kubeflow, Airflow) to manage workflows

4) **Model Deployment**
   - Deploy models as services (REST API, microservices, serverless)
   - Use containerization (Docker, Podman) and orchestration (Kubernetes)

5) **Monitoring & Feedback**
   - Track model performance, latency, and accuracy
   - Detect drift and trigger retraining

6) **Collaboration & Governance**
   - Reproducible experiments
   - Version control for code, models, and data

### 📌 Tools Commonly Used in MLOps
| Stage | Tools / Frameworks |
|-------|-------------------|
| Experiment tracking | MLflow, Weights & Biases |
| Data & model versioning | DVC, Git, Pachyderm |
| Orchestration & pipelines | Kubeflow, Airflow, Flyte |
| Deployment & serving | Docker, Kubernetes, Seldon, BentoML |
| Monitoring | Prometheus, Grafana, Evidently AI |

## MLflow
### 1. Experiment Tracking
MLflow Tracks and records ML experiments:
- parameters (learning rate, batch size…)
- metrics (accuracy, loss…)
- code version (Git commit)
- artifacts (plots, models, files)

👉 Helps compare experiments and choose the best model.
Command: `mlflow ui`

### 🔥 2. Model Registry (Model Store)
A central place to store and manage model versions:
- version control for models (v1, v2…)
- stage transition: Staging → Production → Archived
- approvals and annotations

👉 Behaves like a GitHub for models.

### 🔥 3. Model Packaging (MLflow Models)
MLflow can package models in a standard format that can be deployed easily.
Supports frameworks like:
- Scikit-Learn
- TensorFlow
- PyTorch
- XGBoost
- LightGBM
- Custom models

👉 Each model is saved with environment (conda.yaml), making it fully reproducible.

### 🔥 4. Model Deployment
MLflow can deploy models to:
- REST API using mlflow serve
- Docker containers
- Kubernetes
- AWS SageMaker
- Azure ML
- Google Cloud
- Local machines

Example local serving:
```bash
mlflow models serve -m model_folder
```

### 🔥 5. Reproducible ML Pipelines (MLflow Projects)
MLflow Projects standardize code into reusable ML pipelines.
Features:
- MLproject file
- Environment reproducibility (Conda or Docker)
- Re-run experiments anywhere

👉 Ensures same code → same result, across systems.

### 🔥 6. Artifact Storage
MLflow stores:
- datasets
- plots
- model files
- logs

Storage backends include:
- local filesystem
- S3 bucket
- Azure Blob
- GCS
- SQL databases (for tracking)

### 🔥 7. Collaboration Across Teams
- DS team → trains model
- MLOps team → deploys
- DevOps team → monitors

👉 Everyone views the same experiment history, same models, same metadata.

## experiment
Is a logical grouping of runs. Allows to organize and compare group of runs.
Allows to organize and compare groups of runs. Think of an experiment as a folder that contains multiple runs.

### What an experiment contains
- Name (unique)
- ID
- Description (optional)
- Tags
- All runs inside it
- Default artifact location (where run outputs are stored)

## run
is a single execution of a piece of code. Each run can record code version, Hyperparameters, Metrics, tags etc.

### What gets logged in a run
- Parameters (mlflow.log_param)
- Metrics (mlflow.log_metric)
- Artifacts (models, plots, data files)
- Tags (metadata)
- Run status (FINISHED, FAILED, KILLED)
- Run start/end time
- Source code and git commit
- Model artifacts

Each run captures:
- Code version
- Data version
- Environment (conda, pip)
- Notebook location

### 🔑 Key Difference: Experiments vs Runs
| Item | Experiment | Run |
|------|------------|-----|
| What is it? | Folder | Single execution |
| Contains | Many runs | Params, metrics, artifacts |
| Goal | Organize | Track results |
| Useful for | Comparing multiple runs | Logging training details |

## meta.yaml
is an internal MLflow file that stores metadata about a specific run, such as run ID, timestamps, user, and artifact location.
It helps MLflow track and organize experiment runs without storing the actual model or metrics inside it.

## MLflow Logging Functions
### 1. Log Parameters (hyperparameters)
Used to record configuration values such as learning rate, alpha, batch size.
```python
mlflow.log_param("alpha", 0.5)
mlflow.log_param("l1_ratio", 0.7)
```

### 2. Log Metrics (numerical model performance)
Metrics are numbers that typically change per run.
```python
mlflow.log_metric("rmse", rmse)
mlflow.log_metric("r2", r2)
mlflow.log_metric("mae", mae)
```
Metrics can be logged repeatedly during training (epochs).

### 3. Log Artifacts (files)
Artifacts are any files generated during an experiment: plots, datasets, models, images, logs.
```python
mlflow.log_artifact("model_plot.png")
mlflow.log_artifact("predictions.csv")
```
You can also log entire folders:
```python
mlflow.log_artifacts("artifacts/")
```

### 4. Log Models
MLflow provides specialized functions to log models in different flavors:
Example (Scikit-learn):
```python
mlflow.sklearn.log_model(model, "model")
```
General format:
```python
mlflow.log_model(model, artifact_path="model_name")
```

## MLflow Tracking Server
A Tracking Server is an MLflow service that provides a centralized place to store:
- experiment metadata
- run metrics & parameters
- artifacts (plots, models, files)
- user & run history

It makes ML experiment tracking shared, persistent, and searchable.

The MLflow Tracking Server is a centralized system to store and manage experiment run data, enabling collaboration and reproducibility.
It separates UI, metadata store, and artifact storage, making it scalable and production-ready.

## Tracking Server Architecture
Network (REST API, Proxy Access, RPC)

A tracking server has three components:

### 1️⃣ Tracking UI
A web dashboard (mlflow ui)
Shows experiments, runs, metrics, models, artifacts

### 2️⃣ Backend Store
Stores metadata:
- experiment names
- run history
- params/metrics
- tags

Supported storage: SQLite, MySQL, PostgreSQL

### 3️⃣ Artifact Store
Stores files produced by experiments:
- models
- plots
- datasets

Supported locations:
- Local filesystem
- AWS S3
- Google Cloud Storage
- Azure Blob Storage

## Why use a Tracking Server?
| Local MLflow (mlflow ui) | MLflow Tracking Server |
|-------------------------|------------------------|
| Runs stored locally | Runs stored in backend server |
| Only for one user | Supports multiple users |
| Not production-ready | Enterprise-level tracking |
| No remote logging | Supports remote logging |

### 📌 How to start a Tracking Server?
```bash
mlflow server \
  --backend-store-uri sqlite:///mlflow.db \
  --default-artifact-root ./artifacts \
  --host 0.0.0.0 \
  --port 5000
```

## ElasticNet
is a linear regression model that combines both L1 (Lasso) and L2 (Ridge) regularization. It is especially useful when your dataset has:
- Many features (high dimensionality)
- Correlated (multicollinear) features
- You want both feature selection and stability

## What is Auto Logging in MLflow?
Auto Logging in MLflow is a feature that automatically captures:
- Parameters
- Metrics
- Artifacts
- Models

…without you manually writing mlflow.log_param(), mlflow.log_metric(), etc.
It reduces coding effort and ensures standardized logging across your ML experiments.

### 🧠 How Auto Logging Works
You simply enable it: `mlflow.autolog()`

## pkl file
A .pkl file is a Pickle file in Python. It is used to serialize and save Python objects so they can be loaded later.

### ✅ What is Pickle?
Pickle is a Python module that converts Python objects into a byte stream (serialization) and restores them back (deserialization).

### 📌 Commonly stored in .pkl files:
- Trained machine learning models
- Dictionaries or lists
- Pandas DataFrames
- Any Python object

## sktime
library for timeseries analysis

## Model Evaluation
is the process of measuring how well a machine-learning model performs on a given dataset using specific metrics and validation techniques.
It helps to understand whether the model is accurate, reliable, generalizes well, and is ready for deployment.
Evaluation is the decision-making step between training and deployment.

### 🎯 Why Model Evaluation is Important
- Compare multiple model candidates
- Check performance on validation/test data
- Detect overfitting or underfitting
- Decide which version to promote to Production
- Maintain governance/compliance
- Ensure the model continues to perform over time

### 🚀 What "Model Evaluation" Means in MLflow
In MLflow (especially MLflow 2.x), Model Evaluation is a built-in feature that:
✔ Automatically evaluates a model
✔ Computes metrics (accuracy, RMSE, AUC, etc.)
✔ Generates evaluation artifacts (plots, confusion matrix, etc.)
✔ Logs evaluation results as part of a run

It is typically done using:
```python
mlflow.evaluate(...)
```

### 🧪 Key Components of Model Evaluation
#### 1️⃣ Evaluation Data
- Test dataset
- Validation dataset
- Synthetic or benchmark datasets

#### 2️⃣ Evaluation Metrics
MLflow logs metrics automatically depending on task type:

**Classification**
- Accuracy
- Precision, Recall, F1
- AUC
- Log Loss

**Regression**
- RMSE
- MAE
- R²

**Forecasting / Time Series**
- MAPE
- SMAPE
- MAE/RMSE

#### 3️⃣ Evaluation Artifacts
MLflow autogenerates:
- Confusion matrix
- ROC curve
- Precision-Recall curve
- Residual plots
- Feature importance
- SHAP explainability plots (optional)

These are stored under:
`artifacts/evaluate/`

### 🔁 How Model Evaluation Fits MLflow Workflow
```
Experiment (multiple runs)
     ↓
Train Models
     ↓
Evaluate Models (metrics + plots)
     ↓
Register Best Model
     ↓
Promote Staging → Production
```

## Model Registry (Model Store)
A central place to store and manage model versions:
- version control for models (v1, v2…)
- stage transition: Staging → Production → Archived
- approvals and annotations

👉 Behaves like a GitHub for models.

## Model versioning
in MLflow is the process of automatically creating and managing multiple versions of a machine-learning model inside the MLflow Model Registry.
Whenever you register a model to MLflow, MLflow assigns it a version number:

```
ModelName
 ├── Version 1
 ├── Version 2
 ├── Version 3
 ...
```

This allows you to track, compare, deploy, and roll back models reliably.

## CLI
It allows you to interact with MLflow without writing Python code
— you can manage experiments, runs, models, tracking servers, deployments, and more directly from the terminal.

### 🧠 Why use MLflow CLI?
- Automate tasks in scripts / DevOps pipelines
- Work without Python code
- Integrate MLflow into CI/CD
- Quick local testing of models
- Start UI/servers easily

### 🧱 MLflow CLI Command Groups (Overview)
| Group | Purpose |
|-------|---------|
| `mlflow experiments` | Manage experiments |
| `mlflow runs` | Manage runs |
| `mlflow ui` | Start UI |
| `mlflow server` | Start MLflow tracking server |
| `mlflow models` | Work with model registry + serving |
| `mlflow models serve` | Serve models |
| `mlflow models predict` | Make predictions |
| `mlflow run` | Execute MLflow projects |
| `mlflow artifacts` | Log/download artifacts |
| `mlflow deployments` | Deploy models to external services |

## registry
owns and maintains a domain extension (like .com, .org, .in)

## registrar
is the shop or service provider where you go to register (buy) a domain name

| Registry | Registrar |
|----------|-----------|
| Manages domain extensions | Sells domains to users |
| Example: Verisign (.com) | Example: GoDaddy |
| Maintains database | Provides user interface & support |

## domain_name
is a string of text that maps to an alphanumeric IP address, used to access a website from client software.
In plain English, a domain name is the text that a user types into a browser window to reach a particular website.
For instance, the domain name for Google is 'google.com'.
The actual address of a website is a complex numerical IP address (e.g. 192.0.2.2), but thanks to DNS, users are able to enter human-friendly domain names
and be routed to the websites they are looking for. This process is known as a DNS lookup.

### Who manages domain names?
Domain names are all managed by domain registries, which delegate the reservation of domain names to registrars.
Anyone who wants to create a website can choose a registrar to register a domain name, and there are currently over 300 million registered domain names.

### What is the difference between a domain name and a URL?
A uniform resource locator (URL), sometimes called a web address, contains the domain name of a site as well as other information,
including the protocol and the path.
For example, in the URL 'https://cloudflare.com/learning/', 'cloudflare.com' is the domain name, while 'https' is the protocol and '/learning/'
is the path to a specific page on the website.

### What are the parts of a domain name?
Domain names are typically broken up into two or three parts, each separated by a dot. When read right-to-left, the identifiers in domain names go
from most general to most specific. The section to the right of the last dot in a domain name is the top-level domain (TLD).
These include the 'generic' TLDs such as '.com', '.net', and '.org', as well as country-specific TLDs like '.uk' and '.jp'.
To the left of the TLD is the second-level domain (2LD) and if there is anything to the left of the 2LD, it is called the third-level domain (3LD).

Let's look at a couple of examples:
For Google's US domain name, 'google.com':
- '.com' is the TLD (most general)
- 'google' is the 2LD (most specific)

But for Google UK's domain name, 'google.co.uk':
- '.uk' is the TLD (most general)
- '.co'* is the 2LD
- 'google' is the 3LD (most specific)

## DNS (Domain Name System)
DNS is the system that translates user-friendly domain names into alphanumerical IP addresses, enabling browsers to load the correct website
when a domain name is entered.

## Key Words in the thesis or project report
Keywords are important words or short phrases that represent the core topics, methods, and focus areas of your research.
