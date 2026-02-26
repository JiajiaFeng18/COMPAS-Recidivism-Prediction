# Two-Year Recidivism Risk Model (vs. COMPAS)

This project develops a **competing risk assessment score** that predicts the probability of recidivism within the next **two years** (`two_year_recid`) and compares it against the existing **COMPAS** risk scores. The goal is not just to maximize predictive performance, but to **communicate evidence clearly to a non-technical audience** and support a parole decision for an **assigned defendant**.

---

## Background

COMPAS (Correctional Offender Management Profiling for Alternative Sanctions) is a widely used risk assessment tool that estimates a defendant’s likelihood of future recidivism and is used in decisions such as sentencing and parole. Northpointe (the developer) has claimed fairness based on similar overall accuracy across racial groups.

In 2016, ProPublica argued that even if overall accuracy is similar, the **direction of errors** can differ by race—for example, higher false positives for Black defendants who do not recidivate and higher false negatives for White defendants who do recidivate. This project follows that context: we build a transparent alternative model and evaluate both **performance** and **error patterns**.

---

## Project Objectives

1. Build a **two-year recidivism probability model** (competing score).
2. Evaluate trustworthiness via:

   * **ROC-AUC**
   * **Calibration**
   * **Decision metrics** under varying thresholds
3. Compare the new model against **COMPAS**:

   * Overall performance
   * Group-level error patterns (**by race**)
4. Provide a **case-specific explanation** for the assigned defendant and make a final **parole recommendation**.

---

## Data

* `compas-scores-two-years.csv` (training data)
* `Compas Data Dictionary.docx` (data dictionary)
* `Compas Analysis.ipynb` (reference notebook reflecting ProPublica-like analysis)

> The modeling target is `two_year_recid`.
---

## Case Study: Assigned Defendant

For the assigned defendant, the final write-up includes:

* Predicted two-year recidivism probability
* COMPAS risk level / implied decision baseline
* Main drivers behind the model prediction (interpretable coefficient-based explanation)
* A clear parole recommendation with reasoning intended for a judge / non-technical audience



