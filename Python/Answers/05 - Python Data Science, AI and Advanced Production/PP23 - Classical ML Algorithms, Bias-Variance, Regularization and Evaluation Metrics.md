# PP23. Classical ML Algorithms, Bias-Variance, Regularization and Evaluation Metrics

**Interview Answer (Simple):**
In classical Machine Learning interviews, you are expected to explain the **Bias-Variance Tradeoff**: high **bias** (underfitting) means a model is too simple to capture patterns, while high **variance** (overfitting) means it memorizes training noise and fails on unseen data. **Regularization** (**L1/Lasso** which drives weights to 0 for feature selection, and **L2/Ridge** which shrinks large weights) controls overfitting. For tabular data, tree ensembles like **Random Forest** (bagging, reduces variance) and **XGBoost / LightGBM** (gradient boosting, reduces bias) dominate, evaluated using **Precision/Recall/F1** and **ROC-AUC** (for imbalanced classification) or **RMSE/MAE/$R^2$** (for regression).

**Key Points:**
- **Gradient Descent:** Iteratively updates weights in the opposite direction of the loss gradient ($\theta = \theta - \eta \nabla L$); Adam/SGD are standard optimizers.
- **L1 vs L2 Regularization:** L1 adds $\lambda \sum |w_i|$ (sparse models, feature selection); L2 adds $\lambda \sum w_i^2$ (smoothly shrinks weights).
- **Bagging vs Boosting:** Random Forest trains independent trees in parallel (low variance); XGBoost/LightGBM train trees sequentially to fix previous errors (high accuracy on tabular data).
- **Imbalanced Data Metrics:** Never rely on Accuracy alone (99% accuracy on 1% fraud is useless)—use **Precision**, **Recall**, **F1-Score**, and **PR-AUC / ROC-AUC**.

**Example:**
```python
# Runnable pure-Python example: Precision, Recall, F1 & L2 Penalty concept
y_true = [1, 0, 1, 1, 0, 0, 1, 0]
y_pred = [1, 0, 1, 0, 0, 1, 1, 0]

tp = sum(t == 1 and p == 1 for t, p in zip(y_true, y_pred))
fp = sum(t == 0 and p == 1 for t, p in zip(y_true, y_pred))
fn = sum(t == 1 and p == 0 for t, p in zip(y_true, y_pred))

precision = tp / (tp + fp)
recall = tp / (tp + fn)
f1 = 2 * precision * recall / (precision + recall)
print(f"Precision={precision:.2f}, Recall={recall:.2f}, F1={f1:.2f}")
# Precision=0.75, Recall=0.75, F1=0.75
```

**Hindi Summary:**
Underfitting (high bias) matlab model simple hai, aur overfitting (high variance) matlab training data rat liya. L1/L2 regularization overfitting rokta hai. Tabular data mein Random Forest aur XGBoost/LightGBM best hote hain, aur imbalanced data mein Accuracy ki jagah Precision, Recall, F1 aur ROC-AUC dekhte hain.