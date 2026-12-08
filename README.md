# SmartPredictAI – AI-Powered Predictive Maintenance System

<p align="center">
  <b>Machine Learning | Predictive Analytics | Mendix | Industrial AI</b>
</p>

## 📌 Project Overview

SmartPredictAI is an AI-powered Predictive Maintenance System designed to identify potential industrial machine failures before they occur.

The project integrates Machine Learning models developed using **Altair AI Studio** with a **Mendix low-code application** to support machine monitoring, failure prediction, and maintenance alert management.

Using the AI4I 2020 Predictive Maintenance Dataset, the system implements and evaluates multiple machine learning algorithms to identify the most suitable model for predicting machine failures.

The project aims to support proactive maintenance decisions, reduce unexpected machine downtime, and improve industrial operational efficiency.

## 🎯 Project Objectives

- Predict potential industrial machine failures using Machine Learning.
- Analyze machine operating parameters and identify failure patterns.
- Implement and compare multiple classification algorithms.
- Evaluate models using accuracy, precision, recall, and F1-score.
- Integrate machine learning predictions into a Mendix application.
- Provide machine management, prediction monitoring, and maintenance alerts.

## 🛠️ Technologies Used

| Category | Technology |
|---|---|
| Machine Learning | Altair AI Studio |
| Application Development | Mendix |
| Programming / Analytics | Machine Learning workflows |
| Dataset | AI4I 2020 Predictive Maintenance Dataset |
| Algorithms | Decision Tree, Random Forest, Gradient Boosted Trees |
| Data Processing | Data preprocessing and model evaluation |
| Data Format | CSV |

## 📊 Machine Learning Models

Three machine learning algorithms were implemented and evaluated.

| Evaluation Metric | Decision Tree | Random Forest | Gradient Boosted Trees |
|---|---:|---:|---:|
| Accuracy | 97.40% | 98.60% | 98.17% |
| Precision | 92.86% | 94.12% | 84.06% |
| Recall | 25.49% | 62.75% | 56.86% |
| F1-Score | 40.00% | 75.29% | 67.84% |

### Best Performing Model: Random Forest

The Random Forest model achieved the best overall results among the three evaluated models.

**Model Configuration:**
- Number of Trees: 100
- Split Criterion: Gini Index
- Maximum Depth: 10
- Accuracy: 98.60%
- Precision: 94.12%
- Recall: 62.75%
- F1-Score: 75.29%

Since the dataset contains significantly fewer failure records than non-failure records, recall and F1-score are also important evaluation metrics.

## 🏗️ Project Modules

### 1. Altair AI Studio – Machine Learning Module

- Dataset loading and exploration.
- Data preprocessing and visualization.
- Training Decision Tree, Random Forest, and Gradient Boosted Trees models.
- Model performance evaluation.
- Model comparison.
- Random Forest prediction generation.
- Exporting prediction results into CSV format.

### 2. Mendix – SmartPredictAI Application

The Mendix application provides an interface for managing machine information, predictions, and maintenance alerts.

**Implemented Features:**

- Machine Management – Manage machine information.
- Machine CSV Import – Import machine records using CSV files.
- Prediction Management – View and manage machine failure predictions.
- Prediction CSV Import – Import machine prediction results.
- Maintenance Alerts – Manage maintenance alert information, including title, description, priority, status, and creation date.

## 📁 Repository Structure

```text
SmartPredictAI/
│
├── Final_Project_Files/
│   │
│   ├── Mendix/
│   │   ├── SmartPredictAI_Mendix.mpk
│   │   ├── SmartPredictAI_RandomForest_Predictions.csv
│   │   └── SmartPredict_Machines.csv
│   │
│   ├── RapidMiner/
│   │   ├── Dataset/
│   │   │   └── ai4i2020.csv
│   │   └── SmartPredictAI.rmp
│   │
│   └── Screenshots/
│       ├── Domain Model.png
│       ├── HomePage_1.png
│       ├── HomePage_2.png
│       ├── ImportPredictions.png
│       ├── MachinesPage.png
│       ├── MaintenanceAlertPage.png
│       ├── PredictionsPage.png
│       └── Workflow.png
│
├── SmartPredictAI_Presentation.pptx
├── SmartPredictAI_Report.pdf
└── README.md
```

## 🖥️ Application Screenshots

### Home Page

![SmartPredictAI Home Page](Final_Project_Files/Screenshots/HomePage_1.png)

### Machine Management

![Machines Page](Final_Project_Files/Screenshots/MachinesPage.png)

### Predictions Page

![Predictions Page](Final_Project_Files/Screenshots/PredictionsPage.png)

### Maintenance Alert Page

![Maintenance Alert Page](Final_Project_Files/Screenshots/MaintenanceAlertPage.png)

### Machine Learning Workflow

![Altair AI Studio Workflow](Final_Project_Files/Screenshots/Workflow.png)

## 📂 Project Resources

- **Mendix Application Package:** `Final_Project_Files/Mendix/SmartPredictAI_Mendix.mpk`
- **Machine Learning Workflow:** `Final_Project_Files/RapidMiner/SmartPredictAI.rmp`
- **Project Report:** `SmartPredictAI_Report.pdf`
- **Project Presentation:** `SmartPredictAI_Presentation.pptx`
- **Dataset:** `Final_Project_Files/RapidMiner/Dataset/ai4i2020.csv`

## 🚀 Expected Outcomes

- Early identification of potential industrial machine failures.
- Data-driven predictive maintenance decisions.
- Improved machine monitoring and prediction visibility.
- Better maintenance planning.
- Reduced risk of unexpected machine downtime.

## 📚 Dataset Information

**AI4I 2020 Predictive Maintenance Dataset**

The dataset contains 10,000 records and 14 columns, including machine operating parameters and failure-related information.

Dataset Source:

https://archive.ics.uci.edu/dataset/601/ai4i+2020+predictive+maintenance+dataset

## 👨‍💻 Project Information

**Project Name:** SmartPredictAI – AI-Powered Predictive Maintenance System

**Domain:** Artificial Intelligence, Machine Learning and Industrial Automation

**Development Tools:** Altair AI Studio and Mendix

**Project Type:** Academic Final-Year Project

---

⭐ If you find this project interesting, feel free to explore the repository and its resources.

**SmartPredictAI – Making Industrial Maintenance Smarter with AI!**