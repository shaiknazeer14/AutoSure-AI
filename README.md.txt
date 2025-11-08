🚗 AutoSure AI
AI-Powered Car Damage Detection and Insurance Claim Estimation System

By Shaik Nazeer

🧠 Project Overview

AutoSure AI is a deep learning–based system that automatically detects car damages from images, classifies the severity, estimates repair costs, and predicts insurance claim payouts.

This project integrates computer vision and rule-based insurance logic to assist in quick and accurate damage assessment for car owners, service centers, and insurance providers — reducing manual work and improving claim accuracy.

⚙️ Key Features

🔍 Damage Detection: Identifies whether a car is damaged and detects the type (Front/Rear, Crushed/Breakage).

💥 Severity Prediction: Classifies the extent of damage as Minor, Moderate, or Severe.

💰 Repair Cost Estimation: Calculates repair cost based on car model, part severity, and predefined multipliers.

🏦 Insurance Claim Prediction: Estimates insurance payout using coverage %, deductible, and severity multiplier.

📄 Clean JSON Output: Displays all values in a structured, easy-to-interpret format.

🧩 Example Output
{
  "damage_type": "Front_Crushed",
  "severity": "Severe",
  "car_price": 850000.0,
  "repair_cost": 255000.0,
  "repair_percentage": 0.3,
  "insurance_company": "HDFC Ergo",
  "coverage_type": "Comprehensive",
  "coverage_percentage": 0.85,
  "deductible": 5000.0,
  "severity_multiplier": 2.8,
  "insurance_payout": 602500.0
}

🧱 Project Structure
AutoSure-AI/
│
├── data/
│   ├── car_model_data.csv
│   ├── insurance_policy.csv
│   └── phase3_repair_cost_results.csv
│
├── models/
│   ├── damage_detector.pth
│   └── severity_classifier.pth
│
├── scripts/
│   ├── final_combined_prediction.py
│   └── combined_predictions.ipynb
│
├── requirements.txt
└── README.md

🧠 Model Architecture

Both models are based on ResNet50 architecture and trained separately:

Model 1 – Damage Type Detector:

Labels: Front_Breakage, Front_Crushed, Normal, Rear_Breakage, Rear_Crushed

Model 2 – Severity Classifier:

Labels: Minor, Moderate, Severe

Both were trained on a custom dataset (~5,000 car images) manually collected and labeled.

💰 Cost & Insurance Estimation Logic

Repair Cost Formula:

Repair Cost = Car Price × Repair Percentage


Insurance Payout Formula:

Insurance Payout = (Repair Cost × Coverage %) × Severity Multiplier - Deductible