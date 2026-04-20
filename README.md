# mortgage-model-risk-analytics

Model risk management and AI governance toolkit for mortgage lending — bias testing, model validation, explainability (SHAP), and monitoring (PSI/KS) using Python.

## About

This repository contains end-to-end model risk management analyses for mortgage lending models. It covers fair lending compliance, model validation, explainability, and performance monitoring — built from the perspective of someone who has underwritten thousands of mortgage files across Indian and Australian markets.

The goal is to bridge two worlds: **domain expertise in mortgage underwriting** and **technical fluency in AI/ML auditing** — the exact combination regulators and banks need as lending decisions increasingly move to automated systems.

## Projects

### 1. HMDA fair lending analysis
Disparate impact testing and demographic bias analysis on real Home Mortgage Disclosure Act data. Includes approval rate comparisons by race, gender, and income bracket, with statistical significance testing.

`Status: In progress`

### 2. Credit scoring model validation
Independent validation of a credit risk model following SR 11-7 / OCC 2011-12 guidelines. Covers conceptual soundness review, out-of-time testing, performance benchmarking (Gini, KS, AUC), and a formal findings report with severity ratings.

`Status: Coming soon`

### 3. Bias and explainability audit
SHAP-based explainability analysis and Fairlearn bias testing on a mortgage default prediction model. Demonstrates how to identify proxy discrimination, compute disparate impact ratios, and generate auditor-ready visualizations.

`Status: Coming soon`

### 4. Model monitoring and drift detection
Production monitoring simulation using PSI, KS statistics, and Evidently AI. Demonstrates how to detect data drift, concept drift, and score distribution shifts that signal model degradation over time.

`Status: Coming soon`

### 5. AI vendor risk assessment
Risk evaluation framework for assessing AI/ML vendors in mortgage processing — covering model transparency, data handling practices, bias risks, and regulatory compliance (RBI guidelines, EU AI Act).

`Status: Coming soon`

## Tools and libraries

- **Data:** pandas, numpy, SQL
- **ML:** scikit-learn, XGBoost
- **Explainability:** SHAP, LIME
- **Fairness:** Fairlearn, AIF360
- **Monitoring:** Evidently AI, custom PSI/KS implementations
- **Visualization:** matplotlib, seaborn

## Background

7 years in mortgage underwriting (Indian and Australian markets) including credit risk assessment, income verification, compliance review, and portfolio quality analysis. Currently focused on AI governance and model risk management in lending, with the aim of ensuring automated lending decisions are accurate, fair, and explainable.

## Contact

[LinkedIn](https://www.linkedin.com/in/prachibagulr/)· [Email](prachibagulr@gmail.com)
