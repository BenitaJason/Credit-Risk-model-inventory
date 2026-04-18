# Model Inventory – Credit Risk

## 1. Overview
- Model Name: Credit Risk Classifier
- Version: v1.0
- Owner: Risk Analytics Team
- Business Purpose: Loan approval prediction

## 2. Data
- Dataset: Synthetic credit dataset
- Features: Age, Income, Loan Amount, Gender
- Sensitive Attributes: Gender
- Source: Simulated

## 3. Model
- Algorithm: Random Forest
- Training Date: 2026-04-18
- Accuracy: 0.95

## 4. Fairness
- Male Approval Rate: 0.57
- Female Approval Rate: 0.21
- AIR: 0.36
- Status: ❌ Potential Bias

## 5. Explainability
- Method: SHAP
- Key Driver: Income
- Secondary: Age

## 6. Risk
- Level: HIGH
- Notes:
  - Potential gender bias
  - Dependency on income quality

## 7. Governance
- Approved: ❌ No
- Actions:
  - Bias mitigation required
  - Revalidation needed

## 8. Change Log
| Version | Date       | Change |
|--------|------------|--------|
| v1.0   | 2026-04-18 | Initial |
