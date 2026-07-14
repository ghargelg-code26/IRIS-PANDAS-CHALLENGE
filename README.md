# CoRiskAnalyzer

CoRiskAnalyzer analyzes the `Patient_Comorbidity_Risk_Assessment_Dataset.csv` to test several clinical risk hypotheses. It includes two notebooks: one reproduces the model workflow using pandas and numpy, and another performs ETL and hypothesis visualizations using pandas, numpy, matplotlib, and seaborn.

## Hypotheses
- Higher BMI is associated with higher `Heart_Attack_Risk_Percentage`.
- Positive `Family_History_CVD` is associated with higher `Heart_Attack_Risk_Percentage`.
- High BMI and `Family_History_CVD` together are associated with higher heart attack risk than either factor alone (captured by `Obese_x_FH`).
- Current `Smoking_Status` (encoded as `Smoking_Current`) is associated with higher `Heart_Attack_Risk_Percentage`.
- High `Systolic_BP` (>= 140) (`SBP_high`) is associated with higher `Mortality_Risk_Percentage`.
- Low `Physical_Activity_Level` is associated with higher `Heart_Attack_Risk_Percentage` and `Mortality_Risk_Percentage`.
- Presence of `Diabetes` is associated with higher `Mortality_Risk_Percentage`.
- Low `Medication_Adherence_Percentage` (flagged as `Low_Adherence`) is associated with higher `Mortality_Risk_Percentage`.
- Greater `comorbidity_count` (sum of recorded comorbidities) is associated with increased risk percentages.

## Business Requirements
- Provide a reproducible, hypothesis-driven analysis of cardiovascular risk using the provided dataset.
- Deliver two runnable Jupyter notebooks: one reproducing the modeling workflow with `pandas`/`numpy` and one performing ETL, feature engineering, and visualizations using `pandas`, `numpy`, `matplotlib`, and `seaborn`.
- Keep the environment lightweight and easy to install (primary dependencies: `pandas`, `numpy`, `matplotlib`, `seaborn`).
- Produce clear visual artifacts and aggregated summary outputs (figures, `model_results.csv`) that support the hypotheses.
- Ensure the notebooks are documented and runnable locally with minimal setup so reviewers can reproduce results.

## Files
- `data/Patient_Comorbidity_Risk_Assessment_Dataset.csv` — dataset.
- `analysis_predict_hypotheses.ipynb` — notebook that reproduces the modeling workflow using only pandas and numpy for analysis and metrics.
- `etl_bmi_family_analysis.ipynb` — notebook that performs ETL, feature engineering, and hypothesis visualizations using only pandas, numpy, matplotlib, and seaborn.
- `model_results.csv` — saved evaluation metrics produced by the notebook workflow.

## How to run
1. Create and activate a virtual environment (Windows PowerShell):

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
```

Or (Windows Command Prompt):

```cmd
python -m venv .venv
.venv\Scripts\activate.bat
```

Or (macOS / Linux):

```bash
python3 -m venv .venv
source .venv/bin/activate
```

2. Install dependencies (recommended via `requirements.txt` if present):

```bash
python -m pip install -r requirements.txt
```

or directly:

```bash
python -m pip install pandas numpy matplotlib seaborn
```

3. Open and run `analysis_predict_hypotheses.ipynb` or `etl_bmi_family_analysis.ipynb` in VS Code/Jupyter to view analysis and visualizations.

## Notes & next steps
- The notebooks now focus on data analysis with pandas and numpy, while still capturing modeling insights.
- For deeper validation, consider cross-validation, additional feature engineering, and clearer metric comparison across hypotheses.
- For explainability, add SHAP or permutation importance analysis if you want deeper feature interpretation.

## Conclusion
This project demonstrates how clinical risk hypotheses can be evaluated with a notebook-first workflow using pandas and numpy. The analysis highlights relationships between BMI, family history, smoking, blood pressure, activity level, diabetes, medication adherence, and risk percentages. The notebooks are designed to be easy to run and extend without requiring heavy modeling dependencies.
