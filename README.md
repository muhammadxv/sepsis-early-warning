# Sepsis Early Warning
Machine learning pipeline to predict sepsis onset using ICU patient data.

Goal: build a reproducible pipeline to predict sepsis onset 6–12 hours ahead using ICU time-series data.  
This repository contains data-processing notebooks, baseline ML models (logistic, tree-based), a sequence model (LSTM), evaluation scripts, and a simple Streamlit demo.

Notes:
- This repo uses the PhysioNet Sepsis Challenge 2019 training dataset (see data/README.md).
- Do NOT upload patient-level data to GitHub. Use the provided data-download script or keep data locally.
