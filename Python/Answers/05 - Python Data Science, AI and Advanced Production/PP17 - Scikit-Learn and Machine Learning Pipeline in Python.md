# PP17. Scikit-Learn and Machine Learning Pipeline in Python

**Interview Answer (Simple):**
**Scikit-Learn** (`sklearn`) is Python's standard library for classical machine learning (classification, regression, clustering, and preprocessing). Its biggest strength is a uniform **Estimator API** (`fit`, `predict`, `transform`) combined with `Pipeline` and `ColumnTransformer`. Using a `Pipeline` bundles preprocessing (imputation, scaling, encoding) and the model into a single object, which guarantees that training and inference apply the exact same transformations and prevents **data leakage** during cross-validation.

**Key Points:**
- **Uniform Estimator API:** All transformers implement `fit()` and `transform()`, while predictors implement `fit()` and `predict()`. Never call `fit()` or `fit_transform()` on test data—only call `transform()` or `predict()`.
- **Preventing Data Leakage:** Split data first with `train_test_split(..., stratify=y)` for classification, and wrap scalers/encoders inside a `Pipeline` so statistics (mean, std, categories) are learned strictly from training folds.
- **Mixed Data Types with `ColumnTransformer`:** Apply numeric steps (`SimpleImputer` + `StandardScaler`) to numeric columns and categorical steps (`SimpleImputer` + `OneHotEncoder(handle_unknown="ignore")`) to categorical columns in parallel.
- **Evaluation & Persistence:** Use `cross_val_score` or `GridSearchCV` directly on the `Pipeline`, and save/load the entire trained pipeline with `joblib.dump()` / `joblib.load()` so production inference only needs raw input features.

**Example:**
```python
import pandas as pd
from sklearn.model_selection import train_test_split, cross_val_score
from sklearn.compose import ColumnTransformer
from sklearn.pipeline import Pipeline
from sklearn.impute import SimpleImputer
from sklearn.preprocessing import StandardScaler, OneHotEncoder
from sklearn.linear_model import LogisticRegression

# 1. Sample mixed-type dataset
df = pd.DataFrame({
    "age": [25, 32, 47, None, 29, 41, 36, 52],
    "salary": [50000, 65000, 90000, 72000, 58000, 85000, 70000, 95000],
    "city": ["Delhi", "Mumbai", "Delhi", "Pune", "Mumbai", "Pune", "Delhi", "Mumbai"],
    "purchased": [0, 0, 1, 1, 0, 1, 1, 1],
})

X = df[["age", "salary", "city"]]
y = df["purchased"]

# 2. Split before any preprocessing to avoid data leakage
X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.25, random_state=42, stratify=y
)

# 3. Column-wise preprocessing
numeric_pipe = Pipeline([
    ("imputer", SimpleImputer(strategy="median")),
    ("scaler", StandardScaler()),
])

categorical_pipe = Pipeline([
    ("imputer", SimpleImputer(strategy="most_frequent")),
    ("encoder", OneHotEncoder(handle_unknown="ignore")),
])

preprocessor = ColumnTransformer([
    ("num", numeric_pipe, ["age", "salary"]),
    ("cat", categorical_pipe, ["city"]),
])

# 4. Full ML Pipeline
model_pipe = Pipeline([
    ("prep", preprocessor),
    ("clf", LogisticRegression()),
])

model_pipe.fit(X_train, y_train)
print("Test Accuracy:", model_pipe.score(X_test, y_test))
print("CV Mean Score:", cross_val_score(model_pipe, X, y, cv=3).mean())
```

**Hindi Summary:**
**Scikit-Learn** classical machine learning ke liye standard library hai jisme har model aur transformer ek hi `fit`/`predict`/`transform` pattern follow karta hai. Interview mein sabse important concept **Data Leakage** rokna hai—isliye hamesha pehle `train_test_split` karein aur `ColumnTransformer` + `Pipeline` ke andar scaling, imputation aur encoding ko model ke saath bundle karein, taaki training aur production inference dono mein exact same steps chalein.
