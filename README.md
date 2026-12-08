# ⚡ Smart Grid Stability Prediction

A machine learning project that predicts whether a smart grid is stable or unstable, using logistic regression.

## 🎯 Problem

In a smart grid (1 producer + 3 consumers), predict in advance whether the system will be **stable** or **unstable** based on its settings (reaction time, power, price elasticity). In real power systems, this helps prevent blackouts.

## 📊 Dataset

[Smart Grid Stability](https://www.kaggle.com/datasets/pcbreviglieri/smart-grid-stability): 60,000 simulations, 12 numeric features (`tau1-4`, `p1-4`, `g1-4`).
- Target: `stabf` (stable = 0, unstable = 1)
- Class balance: 63.8% unstable, 36.2% stable

## 🔧 Methods

- Logistic Regression (scikit-learn)
- Normalization with StandardScaler
- Stratified train/test split (80/20)
- Evaluation: Accuracy, Precision, Recall, F1-score, Confusion Matrix
- Threshold tuning (0.1–0.9)

## 📈 Results

| Model | Accuracy | Precision | Recall | F1 |
|---|---|---|---|---|
| Baseline (always "unstable") | 0.638 | — | 1.00 | — |
| Logistic regression, threshold 0.5 | 0.8195 | 0.8415 | 0.8835 | 0.8620 |
| Logistic regression, threshold 0.3 | — | 0.7797 | 0.9611 | 0.8609 |
| Logistic regression, best F1 (threshold 0.44) | — | — | — | **0.8653** |

## 💡 Key findings

1. **The model clearly beats the baseline:** 82% accuracy vs 63.8%, about 18 percentage points higher.
2. **Most important features:** reaction time (**tau**) and price elasticity (**g**). Power (**p**) has almost no effect, so grid stability depends more on how fast the system reacts and how sensitive it is to price than on the amount of power.
3. **Choosing the threshold is a business decision.** In energy systems, missing a real risk (a false negative) is very costly. A lower threshold (0.3) raises recall from 88% to 96%, at a small cost in precision.

**Author:** Dostonbek Ashirov
