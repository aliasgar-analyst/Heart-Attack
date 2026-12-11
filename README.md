# Heart Attack Risk Prediction (EDA, Preprocessing & Random Forest)

An end-to-end data cleaning, encoding, and classification pipeline in Python (`pandas`, `numpy`, `scikit-learn`) predicting `heart_attack_risk` across **7,000 patient records** and **20 modeling features**.

---

## Dataset & Target Summary

* **Records:** 7,000 rows (`5,600` training / `1,400` stratified test split, `random_state=42`)
* **Target (`heart_attack_risk`):** Binary indicator (`0` and `1`; test set contains 812 negative and 588 positive cases)
* **Dropped Identifier:** `patient_id` removed prior to export

---

## Preprocessing & Feature Encoding

1. **Missing Value Imputation:**
   * **Median:** `resting_bp` (`116.0`), `cholesterol` (`184.0`), `oldpeak` (`1.0`), `stress_level` (`5.0`)
   * **Mean:** `max_heart_rate` (`173.94`), `bmi` (`27.11`)
   * **Mode:** `fasting_blood_sugar` (`0.0`), `resting_ecg` (`Normal`), `smoking_status` (`Never`), `alcohol_consumption` (`Non-drinker`), `physical_activity` (`Moderate`)
2. **Outlier Capping (IQR Method):**
   * Clipped values outside $[\text{Q1} - 1.5 \times \text{IQR},\ \text{Q3} + 1.5 \times \text{IQR}]$ for `resting_bp` (69 rows), `cholesterol` (68 rows), and `oldpeak` (269 rows).
3. **Type Conversion & Categorical Mapping:**
   * Converted `fasting_blood_sugar`, `exercise_angina`, `family_history`, and `diabetes` to `int`.
   * Mapped categorical features (`gender`, `chest_pain_type`, `resting_ecg`, `st_slope`, `thalassemia`, `smoking_status`, `alcohol_consumption`, `physical_activity`) to numeric codes and saved `Heart_Attack_Updated.csv`.

---

## Model Performance (`RandomForestClassifier`)

* **Accuracy:** `78.43%`
* **ROC-AUC (discrete predictions):** `76.67%`

| Class | Precision | Recall | F1-Score | Support |
| :--- | :---: | :---: | :---: | :---: |
| `0` | 0.78 | 0.88 | 0.83 | 812 |
| `1` | 0.79 | 0.66 | 0.72 | 588 |

---

## Tech Stack

* **Python** (`pandas`, `numpy`, `scikit-learn`)
* **Jupyter Notebook**
