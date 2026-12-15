# PP16. Matplotlib, Seaborn and Data Visualization Essentials in Python

**Interview Answer (Simple):**
**Matplotlib** is Python's foundational 2D plotting library that gives you fine-grained control over every element of a figure (axes, ticks, labels, legends, and layouts). **Seaborn** is built on top of Matplotlib and provides a high-level, statistically aware API that works natively with Pandas DataFrames and produces clean, publication-ready charts with minimal code. In interviews, the key distinction is using Matplotlib's **Object-Oriented API** (`fig, ax = plt.subplots()`) for custom/production layouts and Seaborn for fast exploratory data analysis (EDA) like distributions, relationships, and correlation heatmaps.

**Key Points:**
- **Pyplot vs Object-Oriented API:** `plt.plot()` (stateful) is quick for one-off scripts, while `fig, ax = plt.subplots()` (OO API) is preferred in production and multi-subplot layouts because each `Axes` object is explicit.
- **Seaborn for Statistical EDA:** Functions like `sns.histplot()`, `sns.boxplot()`, `sns.scatterplot()`, `sns.pairplot()`, and `sns.heatmap()` automatically handle grouping (`hue`), confidence intervals, and DataFrame column names.
- **Choosing the Right Chart:** Use **line plots** for time-series/trends, **bar plots** for categorical comparisons, **histograms/KDE** for distributions, **box/violin plots** for outliers and spread, **scatter plots** for correlation, and **heatmaps** for correlation matrices.
- **Production & Memory Hygiene:** Always call `plt.tight_layout()` (or `constrained_layout=True`), export with `fig.savefig("out.png", dpi=300, bbox_inches="tight")`, and call `plt.close(fig)` in loops/APIs to prevent memory leaks.

**Example:**
```python
import matplotlib.pyplot as plt
import seaborn as sns
import pandas as pd

# Sample dataset
df = pd.DataFrame({
    "month": ["Jan", "Feb", "Mar", "Apr", "May", "Jun"],
    "revenue": [120, 150, 140, 180, 210, 245],
    "ad_spend": [20, 25, 22, 30, 35, 40],
    "region": ["North", "North", "South", "South", "North", "South"],
})

# Set Seaborn theme globally
sns.set_theme(style="whitegrid")

# Use Matplotlib Object-Oriented API for a 1x2 dashboard
fig, axes = plt.subplots(1, 2, figsize=(11, 4), constrained_layout=True)

# Left: Line plot for trend
axes[0].plot(df["month"], df["revenue"], marker="o", linewidth=2, color="#2563eb")
axes[0].set_title("Monthly Revenue Trend")
axes[0].set_xlabel("Month")
axes[0].set_ylabel("Revenue ($k)")

# Right: Seaborn scatter plot grouped by category
sns.scatterplot(
    data=df,
    x="ad_spend",
    y="revenue",
    hue="region",
    s=100,
    ax=axes[1],
)
axes[1].set_title("Ad Spend vs Revenue by Region")

# Save high-resolution figure and free memory
# fig.savefig("sales_report.png", dpi=300, bbox_inches="tight")
plt.close(fig)
print("Generated 2-panel visualization cleanly.")
```

**Hindi Summary:**
**Matplotlib** Python ki core plotting library hai jo har chart element par full control deti hai, jabki **Seaborn** uske upar bana ek high-level wrapper hai jo Pandas DataFrames ke saath statistical charts (jaise boxplot, heatmap, distribution) bahut kam code mein bana deta hai. Production ya multi-chart dashboards mein hamesha Matplotlib ka Object-Oriented style (`fig, ax = plt.subplots()`) use karein aur memory leak se bachne ke liye `plt.close(fig)` zaroor call karein.
