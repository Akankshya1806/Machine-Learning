# Isolation Forest – Anomaly Detection Using Gemini LLM

## 1. Project Overview

This project demonstrates the integration of the Isolation Forest algorithm with Google's Gemini Large Language Model (LLM) for intelligent anomaly detection and explanation.

Isolation Forest is an unsupervised machine learning algorithm used to identify unusual patterns and outliers in datasets.

Gemini LLM is used to interpret anomaly detection results, generate human-readable explanations, summarize unusual patterns, and provide insights into detected anomalies.

The combination of machine learning and generative AI makes anomaly detection results easier to understand and interpret.

## 2. Objectives

- Detect anomalies using the Isolation Forest algorithm.
- Integrate Google Gemini LLM for anomaly interpretation.
- Generate natural-language explanations of detected anomalies.
- Summarize unusual patterns in datasets.
- Provide actionable insights based on anomaly detection results.
- Build an intelligent anomaly analysis system.

## 3. Technologies Used

- Python
- Google Gemini LLM
- Google Gemini API
- Scikit-learn
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

## 4. System Architecture

```text
        Input Dataset
              |
              v
      Data Preprocessing
              |
              v
      Feature Engineering
              |
              v
       Isolation Forest
              |
              v
      Anomaly Detection
              |
              v
      Anomaly Information
              |
              v
        Gemini LLM API
              |
              v
     Natural Language Analysis
              |
              v
       Anomaly Explanation
              |
              v
        Final Insights
