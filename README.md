# Iris Dataset Machine Learning Project
## End-to-End ML Pipeline with Training, Testing & Deployment

![Machine Learning](https://img.shields.io/badge/Machine%20Learning-Classification-blue)
![Python](https://img.shields.io/badge/Python-Scikit--learn-green)
![Model Deployment](https://img.shields.io/badge/Deployment-API%20%7C%20Docker-orange)


---

**Author:** Tirumala Teja Yegineni  
 

---

## 📌 Overview

This project demonstrates an **end-to-end Machine Learning workflow** using the classic **Iris dataset**, covering the **entire ML lifecycle**:

- Data preparation
- Model training
- Model testing & validation
- Model serialization
- API-based inference
- Containerized deployment

Although the Iris dataset is simple, this project is intentionally designed to show **production-oriented ML thinking**, not just model training.

---

## 📂 Repository Structure

```
Iris_dataset_Project-main/
│
├── train.py            # Model training pipeline
├── test.py             # Model testing & validation
├── iris_model.pkl      # Serialized trained ML model
├── app.py              # API for model inference
├── requirements.txt    # Project dependencies
├── Dockerfile          # Containerized deployment
```

---

# 🧪 Project Components 

---

## 1️⃣ Model Training Pipeline

**File:** `train.py`

### Objective
Train a machine learning classifier on the Iris dataset.

### Work Performed
- Loaded the Iris dataset
- Split data into training and testing sets
- Trained a classification model using **scikit-learn**
- Evaluated training performance
- Serialized the trained model using `pickle`

### Concepts Demonstrated
- Supervised learning
- Train–test split
- Model persistence
- Reproducible training workflows

---

## 2️⃣ Model Testing & Validation

**File:** `test.py`

### Objective
Validate the trained model’s performance on unseen data.

### Work Performed
- Loaded the saved model artifact
- Ran predictions on test data
- Evaluated classification accuracy

### Concepts Demonstrated
- Model evaluation
- Separation of training and testing logic
- Validation of saved models

---

## 3️⃣ Model Serialization

**Artifact:** `iris_model.pkl`

### Objective
Persist the trained model for reuse and deployment.

### Concepts Demonstrated
- Model artifact management
- Decoupling training from inference
- Production ML best practices

---

## 4️⃣ API-Based Model Inference

**File:** `app.py`

### Objective
Expose the trained model via an API for real-time predictions.

### Work Performed
- Loaded the serialized ML model
- Accepted feature inputs via API
- Returned predicted Iris class

### Concepts Demonstrated
- ML model serving
- Inference pipelines
- API-based ML systems

---

## 5️⃣ Containerized Deployment

**File:** `Dockerfile`

### Objective
Package the ML application into a portable container.

### Work Performed
- Defined a Docker image for the ML API
- Installed dependencies
- Configured container startup

### Concepts Demonstrated
- Docker-based ML deployment
- Environment reproducibility
- Portable ML services

---

## 🧠 Key Skills Demonstrated

- End-to-end ML pipeline design
- Supervised classification using scikit-learn
- Model serialization and reuse
- API-based ML inference
- Dockerized deployment
- Production-oriented ML thinking

---

## ⚙️ How to Run Locally

### Option 1: Run without Docker

```bash
python -m venv .venv
# Windows
.venv\Scripts\activate
# macOS/Linux
source .venv/bin/activate

pip install -r requirements.txt
python train.py
python test.py
python app.py
```

---

### Option 2: Run with Docker

```bash
docker build -t iris-ml-app .
docker run -p 5000:5000 iris-ml-app
```

---

## 🧾Points 

- Built an **end-to-end machine learning pipeline** using the Iris dataset, covering **model training, testing, serialization, and deployment**.  
- Trained and evaluated a **classification model using scikit-learn**, following clean train–test separation.  
- Implemented **API-based model inference** to serve predictions programmatically.  
- Containerized the ML application using **Docker**, enabling reproducible and portable deployment.  
- Demonstrated **production-oriented ML practices**, including model persistence and decoupled inference pipelines.

---

## 🧠 I Points

- “This project shows my understanding of the full ML lifecycle.”
- “I separate training, testing, and inference clearly.”
- “I know how to deploy ML models, not just train them.”

---

## 👤 Author

**Tirumala Teja Yegineni**  
GitHub: https://github.com/TIRUMALA9999
