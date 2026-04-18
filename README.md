<div align="center">

# 👩‍💻 Employee Performance Predictor: AI-Powered HR Analytics

> An end-to-end Machine Learning pipeline and interactive dashboard that predicts employee performance, explains key driving factors, and provides actionable HR recommendations.

![Python](https://img.shields.io/badge/Python-3.10+-blue.svg?style=for-the-badge&logo=python&logoColor=white)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-Machine%20Learning-orange?style=for-the-badge&logo=scikit-learn&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-Dashboard-red?style=for-the-badge&logo=streamlit&logoColor=white)
![Status](https://img.shields.io/badge/Project-Completed-success?style=for-the-badge)

</div>

---

## 🌟 Project Highlights

* **End-to-end Data Science pipeline:** From data generation to interactive deployment.
* **Real-world business problem:** Solving actual HR talent management challenges.
* **Explainable AI system:** Moving beyond "black box" models to provide transparent insights.
* **Interactive dashboard:** User-friendly UI for both single and bulk predictions.
* **Industry-relevant design:** Architected to mimic enterprise-grade People Analytics systems.

---

## 📌 Project Overview

Developed a comprehensive AI-powered HR analytics system designed to predict employee performance (High / Medium / Low). This tool goes beyond basic prediction by incorporating Explainable AI (XAI) to help HR teams understand *why* a prediction was made, offering concrete, actionable insights for decision-making.

### 💼 Business Impact

* Enables HR teams to **identify low-performing employees early** for proactive intervention.
* Supports **data-driven promotion and training decisions**, reducing managerial bias.
* Provides **actionable recommendations for performance improvement** based on specific skill gaps or environmental factors.
* Simulates real-world **People Analytics systems used in industry** today.

---

## ✨ Key Features

* 🔹 **Synthetic HR Dataset:** Engineered with realistic feature correlations to mimic complex organizational dynamics.
* 🔹 **Robust ML Pipeline:** End-to-end preprocessing, feature scaling, and model training using `Scikit-learn`.
* 🔹 **Class Imbalance Handling:** Utilizes dynamic class weights to ensure minority classes are accurately predicted.
* 🔹 **Explainable AI (XAI):** Implements Permutation Importance to rank the top contributing factors for individual predictions.
* 🔹 **HR Recommendation Engine:** Translates model outputs into concrete, personalized HR interventions.
* 🔹 **Interactive Dashboard:** A fully responsive Streamlit interface.
* 🔹 **Bulk Prediction Support:** Allows HR teams to upload CSVs for department-wide analysis.

---

## 🏗️ System Architecture

```mermaid
flowchart TD
    %% Styling
    classDef default fill:#f9f9f9,stroke:#333,stroke-width:1px,color:#333;
    classDef highlight fill:#e1f5fe,stroke:#0288d1,stroke-width:2px,color:#000;
    classDef final fill:#e8f5e9,stroke:#388e3c,stroke-width:2px,color:#000;
    classDef ui fill:#fff3e0,stroke:#f57c00,stroke-width:2px,color:#000;

    A[Data Generation<br/>Synthetic HR Data]:::highlight --> B[Preprocessing Pipeline]
    B --> C[ML Model Training]
    
    C --> D[Prediction Engine]
    D --> E[Explainability Module<br/>Permutation Importance]
    D --> F[Recommendation Engine]
    
    E --> G[Streamlit Dashboard]:::ui
    F --> G
    
    G --> H[Single Prediction Insights]:::final
    G --> I[Bulk Prediction CSV Analytics]:::final
```
### ⚙️ Tech Stack

| Category | Tools & Libraries |
| :--- | :--- |
| **Language** | Python |
| **Data Processing** | Pandas, NumPy |
| **Machine Learning** | Scikit-learn |
| **Visualization** | Matplotlib, Seaborn |
| **Web Dashboard** | Streamlit |

### 📊 Model Performance
The predictive model achieved robust metrics, specifically balancing performance across the majority and minority classes:

Overall Accuracy: 89%

Macro F1 Score: 0.84

Optimization: Improved minority class recall using strategic class balancing techniques.

## 💻 Dashboard Preview


| 🏠 Main Dashboard | 🎯 Prediction Result |
| :---: | :---: |
| <img src="images/dashboard_home.png" width="400" alt="Dashboard Home"> | <img src="images/prediction_result.png" width="400" alt="Prediction Result"> |
| **📂 Bulk Prediction Mode** | **📊 Bulk Insights** |
| <img src="images/bulk_prediction.png" width="400" alt="Bulk Prediction"> | <img src="images/bulk_insights.png" width="400" alt="Bulk Insights"> |

### 🧠 Key Learnings
Through building this project, I successfully:

Built a complete end-to-end ML system from scratch.

Applied complex feature engineering & preprocessing pipelines.

Solved the class imbalance problem commonly found in real HR data.

Implemented Explainable AI to translate model math into business value.

Designed a user-friendly data product UI tailored for non-technical stakeholders.

### 🎯 Future Improvements
[ ] Real HR Dataset Integration: Transitioning from synthetic data to anonymized, real-world data.

[ ] Deep Learning Models: Exploring advanced neural network architectures.

[ ] Real-Time API: Developing a REST API for real-time inference integration with existing HR software.

[ ] Advanced Analytics: Adding dynamic organizational network analysis or historical trend tracking to the dashboard.

### 💬 How to Run
Follow these steps to run the project locally:

1. Clone the repository:

Bash
git clone https://github.com/Vani691/employee-performance-predictor-ml.git
cd employee-performance-predictor

2. Install dependencies:

Bash
pip install -r requirements.txt

3. Launch the dashboard:

Bash
streamlit run app.py

<div align="center">


### 👩‍💻 Author
**Shravani Mane** 
CSE-AIML Undergraduate | Machine Learning Developer | Building Data Science & ML Systems

⭐ If you found this project helpful or interesting, please consider starring the repository!

