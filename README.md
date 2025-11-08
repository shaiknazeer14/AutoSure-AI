🚗 AutoSure AI
AI-Powered Car Damage Detection and Insurance Claim Estimation System

By Shaik Nazeer

🧠 Project Overview

AutoSure AI is an intelligent deep learning system that automatically detects car damage from images, predicts its severity, estimates the repair cost, and calculates the insurance claim amount — all from a single uploaded image.

This system integrates computer vision and rule-based insurance analytics, offering a complete automation pipeline for vehicle inspection and insurance claim estimation.

⚙️ Key Features

🔍 Damage Detection: Identifies damaged areas of the vehicle (Front, Rear, Crushed, Breakage).

💥 Severity Classification: Predicts whether the damage is Minor, Moderate, or Severe.

💰 Repair Cost Estimation: Calculates approximate repair cost using severity levels and car model data.

🏦 Insurance Claim Prediction: Computes estimated insurance payout using coverage %, deductible, and severity multiplier.

📊 Single Output JSON: Provides a clean, structured result containing all relevant details.

🧩 Example JSON Output

When you run the script, you’ll get:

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

Both models are built on ResNet50 architecture:

Model 1: Damage Detection

Labels → Front_Breakage, Front_Crushed, Normal, Rear_Breakage, Rear_Crushed

Model 2: Severity Classification

Labels → Minor, Moderate, Severe

These models were trained using a custom dataset (~5,000 manually labeled car images) without using external datasets like Stanford Cars.

💰 Cost and Insurance Estimation Logic

Repair Cost Formula:

Repair Cost = Car Price × Repair Percentage


Insurance Payout Formula:

Insurance Payout = (Repair Cost × Coverage %) × Severity Multiplier - Deductible

⚙️ Setup and Execution
1️⃣ Clone the Repository
git clone https://github.com/shaiknazeer14/AutoSure-AI.git
cd AutoSure-AI

2️⃣ Install Dependencies
pip install -r requirements.txt

3️⃣ Run the Script
python scripts/final_combined_prediction.py

4️⃣ Update Inputs

Inside the script:

image_path = r"C:\Users\nazee\OneDrive\Desktop\Car Damge Detector Nazeer\Car_Damage_Project_with_insurance_predictor\test_images\car1.JPEG"
make = "Hyundai"
model = "i20"
year = 2022
country = "India"

5️⃣ View Output

The full structured JSON result will be printed in your console.

🧰 Tools & Libraries
Category	Tools
Deep Learning	PyTorch, TorchVision
Image Processing	OpenCV, Pillow
Data Handling	Pandas, NumPy
Visualization	Matplotlib
Utilities	tqdm, json
🚀 Future Enhancements

🔗 Integration with real-time car price APIs (e.g., CarDekho, SurePass)

📸 YOLOv8 segmentation for exact damage region detection

🧾 PDF report generation for each insurance claim

☁️ Cloud deployment on AWS or HuggingFace

📊 Dashboard analytics for insurance insights

👨‍💻 Author

Shaik Nazeer
B.Tech CSE (Artificial Intelligence Specialization)
Uttaranchal University

📍 Project: AutoSure AI
🔗 GitHub: shaiknazeer14

🛡️ License

This project is licensed under the MIT License — free for academic and research purposes.

⭐ If you find this project useful, please star the repository on GitHub!
🧠 AutoSure AI — Empowering smart, automated insurance systems through deep learning.
