# Streamlit Community Cloud Deployment

## Repository Settings

- Repository URL: `https://github.com/ved1396/RetailPulse-AI-Powered-Customer-Analytics-Demand-`
- Branch: `main`
- Main file path: `dashboard/app.py`
- Python version: `3.11`

## Required Secrets

No secrets are required for the current dashboard deployment.

The checked-in `.env.example` documents optional settings for local development
and future services such as PostgreSQL, Redis, MLflow, JWT auth, and monitoring.
Those values are not consumed by `dashboard/app.py`.

## Deployment Notes

- The Streamlit app reads `data/cleaned_retail_data.csv` from the repository.
- If the dataset cannot be loaded, the app falls back to generated sample data.
- `requirements.txt` has been reduced to dashboard-only dependencies to avoid
  Streamlit Cloud build failures from heavy training packages that the app does
  not import.

## Streamlit Cloud Settings

- Repository: `ved1396/RetailPulse-AI-Powered-Customer-Analytics-Demand-`
- Branch: `main`
- Main file path: `dashboard/app.py`
- App URL: choose any available subdomain in Streamlit Community Cloud
- Python version: automatically picked from `runtime.txt`

## Deployment Checklist

1. Push the latest `main` branch to GitHub.
2. In Streamlit Community Cloud, click `New app`.
3. Select repository `ved1396/RetailPulse-AI-Powered-Customer-Analytics-Demand-`.
4. Set branch to `main`.
5. Set main file path to `dashboard/app.py`.
6. Leave Secrets empty.
7. Click `Deploy`.
8. After the first boot, confirm the Overview page loads and charts render.
9. If data loading fails, confirm `data/cleaned_retail_data.csv` exists in the deployed branch.

## Potential Runtime Issues

- Build fails on unsupported packages:
  This repo now uses dashboard-only dependencies in `requirements.txt`.
- App shows generated sample data instead of real data:
  Confirm `data/cleaned_retail_data.csv` is present in GitHub and not filtered by Git LFS or `.gitignore`.
- `ModuleNotFoundError` after custom edits:
  Add any new imports to `requirements.txt` before redeploying.
