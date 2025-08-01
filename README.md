# Multiple_Disease_Prediction

This project uses machine learning models to predict the likelihood of various diseases based on user input. The diseases targeted in this project include **Diabetes**, **Heart Disease**, and **Parkinson's Disease**.

## 🚀 Overview

The goal of this project is to provide a web-based interface for users to input medical parameters and receive a prediction on whether they are at risk for specific diseases. The system is powered by pre-trained machine learning models.

## 📁 Project Structure
Multiple_Disease_Prediction/
│
├── app.py # Streamlit or Flask app for the frontend
├── README.md # Project documentation
├── saved_models/ # Pre-trained models for each disease
├── notebooks/ # Jupyter notebooks for data preprocessing and model training
├── dataset/ # Raw and cleaned datasets
├── spell/ # (Optional) Spelling correction or related utility
└── srccode/ # Source code/scripts used in building models


## 💡 Features

- Clean and interactive user interface.
- Real-time prediction based on medical input.
- Separate models trained for:
  - Diabetes
  - Heart Disease
  - Parkinson’s Disease

## 🛠️ Tech Stack

- Python
- Scikit-learn
- Pandas & NumPy
- Streamlit / Flask (for web app)
- Jupyter Notebooks
- Git & GitHub

## 📊 How to Use

1. Clone the repository:

   ```bash
   git clone https://github.com/divya4171/Multiple_Disease_Prediction.git
   cd Multiple_Disease_Prediction
   
2. Install dependencies:

bash
Copy
Edit
pip install -r requirements.txt

3.Run the application:

bash
Copy
Edit
streamlit run app.py

Open your browser and access the app at http://localhost:8501
