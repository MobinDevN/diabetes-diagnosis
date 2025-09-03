# 🩺 Smart Diabetes Diagnosis

A web-based **Artificial Intelligence Diabetes Detection System** built with **Python (scikit-learn)** for machine learning and **HTML/Bootstrap/jQuery** for the front-end.  
This project predicts whether a person has diabetes based on medical input data.

---

## 🚀 Features
- **Frontend**:
  - Modern responsive UI (Bootstrap 5 + custom CSS).
  - Light/Dark mode with smooth transition.
  - Form validation (ensures all fields are filled).
  - Shows prediction result dynamically without page reload.

- **Backend / Machine Learning**:
  - Trained on the **Pima Indians Diabetes Dataset**.
  - Logistic Regression model built using **scikit-learn**.
  - Flask API endpoint (`/dr`) to serve predictions.
  - Jupyter Notebook (`.ipynb`) for model training & evaluation.

---

## 🛠️ Tech Stack
- **Frontend**: HTML5, CSS3, Bootstrap 5, jQuery  
- **Backend**: Flask, Flask-CORS  
- **Machine Learning**: scikit-learn, pandas, numpy, seaborn, matplotlib  

---

## 📂 Project Structure
```
.
├── frontend/
│   ├── index.html
│   ├── css/style.css
│   ├── js/script.js
│   └── assets/images/
│
├── model/
│   ├── diabetes.ipynb   # Jupyter notebook (model training + Flask API)
│   └── diabetes.csv     # Dataset
│
├── requirements.txt
└── README.md
```

---

## ⚙️ Installation & Usage

### 1️⃣ Clone the repository
```bash
git clone https://github.com/MobinDevN/diabetes-diagnosis.git
cd diabetes-diagnosis
```

### 2️⃣ Create a virtual environment
```bash
python -m venv venv
source venv/bin/activate   # Linux / macOS
venv\Scripts\activate      # Windows
```

### 3️⃣ Install dependencies
```bash
pip install -r requirements.txt
```

### 4️⃣ Run the Flask server
```bash
python diabetes.ipynb
```
*(or export Flask part into `app.py` and run: `python app.py`)*  

Server runs on:
```
http://127.0.0.1:81/
```

### 5️⃣ Open frontend
Just open `index.html` in your browser.  
It will send requests to the backend and display prediction results.

---

## 📊 Dataset
The model is trained on the **Pima Indians Diabetes Dataset**, which includes features like:
- Pregnancies
- Glucose
- Blood Pressure
- Skin Thickness
- Insulin
- BMI
- Diabetes Pedigree Function
- Age

---

## 📌 Example Prediction
Input:
```json
{
  "d1": 2,
  "d2": 90,
  "d3": 60,
  "d4": 20,
  "d5": 80,
  "d6": 30,
  "d7": 1,
  "d8": 30
}
```

Output:
```json
"0"   # Negative (no diabetes)
```
or
```json
"1"   # Positive (diabetes detected)
```

---

## 👨‍💻 Author
**Mobin Nayebizade** 🩵  
Designed & developed for educational and research purposes.  
