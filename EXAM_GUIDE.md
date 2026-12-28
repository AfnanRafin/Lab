# ML Lab Final — Short Guide (5 Simple Notebooks)

Each file is **30–63 lines of clean code** (only Preprocessing + Training + Accuracy/Score) so you can easily read, type, and explain every line in your exam without internet.

---

## Which File to Open?

| Dataset Type Given by Teacher | File to Open | Total Code |
|---|---|---|
| **Only numeric columns + category target** *(Iris, Diabetes, Wine, Breast Cancer)* | `01_classification_numeric.ipynb` | 53 lines |
| **Numbers + text/category columns + category target** *(Titanic, Heart, Churn, Adult)* | `02_classification_mixed.ipynb` | 63 lines |
| **Predicting a continuous number** *(House Price, Salary, Insurance, Marks)* | `03_regression.ipynb` | 61 lines |
| **No target column (Clustering / K-Means)** *(Customer Segmentation)* | `04_clustering.ipynb` | 40 lines |
| **Raw text sentences + label** *(Spam vs Ham, Sentiment Reviews)* | `05_text_classification.ipynb` | 29 lines |

---

## What to Change in Every File (Only 2–4 Lines!)

Look for `# <-- CHANGE` comments:

1. **File path (Step 1):**
   ```python
   df = pd.read_csv("your_dataset.csv", na_values=["?", "NA", "N/A", " "])
   ```
   - If the dataset is **tab-separated**, add `sep="\t"`.
   - If the CSV has **no header row**, add `header=None` and use column numbers (or `df.columns = [...]`).
2. **Target & ID columns (Step 2):**
   ```python
   TARGET = "your_target_column"
   DROP_COLS = ["id", "Name"]   # Any ID or name column (leave [] if none)
   ```
   *(In `05_text_classification.ipynb`, also set `TEXT_COL = "text_column"`.)*
3. **Best model (last cell):**
   - In `01`, `02`, `03`: change `best_model = models["Random Forest"]` to whichever model got the best Accuracy / R² in Step 4.
   - In `04`: change `K = 3` to the best `k` from the Elbow / Silhouette step.

---

## Quick Tweaks If Your Teacher Asks

- **Min-Max Scaling instead of Standard Scaling:** replace `StandardScaler()` with `MinMaxScaler()` (import from `sklearn.preprocessing`).
- **Mean imputation instead of Median:** replace `strategy="median"` with `strategy="mean"`.
- **70/30 split instead of 80/20:** change `test_size=0.2` to `test_size=0.3`.
- **Older scikit-learn on lab PC (`TypeError` on `sparse_output`):** change `sparse_output=False` to `sparse=False`.

---

## 5 Common Teacher Viva Questions

1. **Why `train_test_split` BEFORE `fit_transform`?**
   To avoid **data leakage**—mean/median/scaling/encoding must be learned only from `X_train` (`fit_transform(X_train)`), then applied to `X_test` (`transform(X_test)`).
2. **Why `stratify=y` in classification?**
   Keeps the same class proportions in both train and test sets.
3. **Why `median` instead of `mean` for imputation?**
   Median is not distorted by outliers or skewed columns.
4. **Why `OneHotEncoder` instead of `LabelEncoder` for input features?**
   `LabelEncoder` creates fake numeric order (`0 < 1 < 2`) on categories; `OneHotEncoder` treats each category equally.
5. **What does `R²` vs `RMSE` tell you in regression?**
   `R²` (closer to `1.0` is better) shows variance explained; `RMSE` (lower is better) shows average error in the target's units.
