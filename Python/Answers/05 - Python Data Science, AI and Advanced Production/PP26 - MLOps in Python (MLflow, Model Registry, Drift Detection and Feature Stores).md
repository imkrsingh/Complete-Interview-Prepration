# PP26. MLOps in Python (MLflow, Model Registry, Drift Detection and Feature Stores)

**Interview Answer (Simple):**
**MLOps** applies DevOps practices (versioning, CI/CD, testing, monitoring) to Machine Learning systems so models stay reproducible and reliable in production. In Python, **MLflow** (or **Weights & Biases**) tracks experiments—logging hyperparameters, metrics, datasets, and model artifacts—and provides a **Model Registry** (`Staging` → `Production`) for versioned rollouts. Once deployed, models degrade over time due to **Data Drift** (input distribution shifts, e.g., user behavior changes) and **Concept Drift** (the relationship between inputs and target changes), which you monitor using statistical tests (KS-test, PSI) and tools like **Evidently AI**.

**Key Points:**
- **Experiment Tracking (MLflow/W&B):** Never lose track of which hyperparameters, code commit, and dataset produced your best model.
- **Data Drift vs Concept Drift:** Data drift = $P(X)$ changes (e.g., inflation shifts prices); Concept drift = $P(Y|X)$ changes (e.g., fraud patterns evolve)—requires scheduled or triggered retraining.
- **Feature Store (Feast/Tecton):** Ensures the exact same feature transformations run in both offline training and online low-latency inference (preventing **training-serving skew**).
- **CI/CD for ML:** Automate data validation (Great Expectations / Pandera), model evaluation gates (only promote if F1 > baseline), and canary/shadow deployments.

**Example:**
```python
# MLflow experiment tracking pattern (pip install mlflow)
# import mlflow
# from sklearn.ensemble import RandomForestClassifier
#
# mlflow.set_experiment("fraud-detection")
# with mlflow.start_run():
#     params = {"n_estimators": 100, "max_depth": 6}
#     mlflow.log_params(params)
#     # model.fit(X_train, y_train)
#     mlflow.log_metric("roc_auc", 0.94)
#     # mlflow.sklearn.log_model(model, "model", registered_model_name="FraudModel")

# Runnable Population Stability Index (PSI) / simple distribution shift check
train_mean, train_std = 50.0, 10.0
prod_sample = [72.0, 68.0, 75.0, 80.0]
prod_mean = sum(prod_sample) / len(prod_sample)
z_shift = abs(prod_mean - train_mean) / train_std
print(f"Prod mean={prod_mean}, z-shift={z_shift:.2f} -> Drift alert: {z_shift > 1.5}")
# Prod mean=73.75, z-shift=2.38 -> Drift alert: True
```

**Hindi Summary:**
**MLOps** ML models ko reproducible aur production-safe banata hai. **MLflow/W&B** se experiments, metrics, aur model versions track hote hain. Production mein **Data Drift** (input distribution badalna) aur **Concept Drift** (target relation badalna) monitor karke retrain trigger karte hain, aur **Feature Store** training-serving skew rokta hai.