<div align="center">

# 🧠 Neural Network Interpretability Lab

**An interactive web application to investigate why deep neural networks recognize, classify, or generate particular patterns.**

[![Python](https://img.shields.io/badge/Python-3.10+-blue.svg)](https://python.org)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.100+-green.svg)](https://fastapi.tiangolo.com/)
[![React](https://img.shields.io/badge/React-18+-blue.svg)](https://reactjs.org/)
[![PyTorch](https://img.shields.io/badge/PyTorch-2.0+-red.svg)](https://pytorch.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

*Built for analyzing model behavior using state-of-the-art interpretability techniques.*

</div>

---

## 📖 Introduction

Deep Neural Networks are often considered "black boxes" — they make highly accurate predictions, but it's difficult to understand *why* they made a specific decision. The **Neural Network Interpretability Lab** is designed to break open this black box. 

This project provides a user-friendly, interactive web interface to visualize and understand the inner workings of Convolutional Neural Networks (CNNs) using models like **ResNet18** and **MobileNetV2**. It bridges the gap between complex machine learning concepts and human understanding using a modern tech stack and Google's **Gemini API**.

---

## ✨ Key Features

- 🔍 **Feature Visualization:** See exactly what neurons in the network are looking for (edges, textures, patterns) by maximizing activations.
- 🗺️ **Saliency Maps:** Understand which parts of the input image were most important for the prediction using Vanilla Gradient and Integrated Gradients.
- 🔥 **Grad-CAM:** Visualize class-specific heatmaps from the last convolutional layer to see the "attention" of the model.
- ⚔️ **Adversarial Examples:** Generate adversarial noise using the Fast Gradient Sign Method (FGSM) to see how easily the model can be fooled.
- 🤖 **Gemini AI Explainer:** Get human-readable, conversational explanations of model predictions by integrating Google's Gemini API.
- 📊 **Neuron Activation Explorer:** Inspect individual neurons and visualize their activation heatmaps across different layers.
- 🗄️ **Analysis History:** Keep track of all your past experiments, uploads, and generated heatmaps saved securely in the SQLite database.
- 🎨 **Modern UI/UX:** A beautiful, responsive dark-mode interface built with React, Tailwind CSS, and Framer Motion animations.

---

## 🛠️ Tech Stack

### **Frontend**
- **Framework:** React 18 (via Vite)
- **Styling:** Tailwind CSS, PostCSS
- **Animations:** Framer Motion
- **Icons:** Lucide React
- **Routing:** React Router DOM
- **HTTP Client:** Axios
- **State Management:** React Context API & Custom Hooks

### **Backend**
- **Framework:** FastAPI (Python)
- **Server:** Uvicorn
- **Machine Learning:** PyTorch (CPU Optimized), Torchvision
- **Interpretability:** Captum AI, OpenCV, NumPy
- **Image Processing:** Pillow (PIL)
- **Database ORM:** SQLAlchemy

### **Database**
- **Engine:** SQLite (Lightweight, file-based)
- **Models:** Uploads, Predictions, Saliency, GradCAM, Adversarial, Gemini Logs

### **AI Integration**
- **LLM:** Google Gemini API (`gemini-2.0-flash` model)

---

## 🏗️ System Architecture

```text
+-------------------+       HTTP/REST       +-------------------+
|                   | <-------------------> |                   |
|   React Frontend  |                       |   FastAPI Backend |
|   (Vite + Tailwind|                       |   (Python + Uvicorn)
|                   |                       |                   |
+-------------------+                       +---------+---------+
                                                      |
                                                      | Loads Model / Runs Inference
                                                      v
                                            +-------------------+
                                            |  PyTorch (CPU)    |
                                            |  ResNet18 / MNet  |
                                            +---------+---------+
                                                      |
                                                      | Computes Gradients, Heatmaps
                                                      v
                                            +-------------------+
                                            |  Captum AI        |
                                            |  (Saliency/GradCAM)
                                            +---------+---------+
                                                      |
                                                      | Saves Data & Paths
                                                      v
                                            +-------------------+
                                            |  SQLite Database  |
                                            |  (SQLAlchemy ORM) |
                                            +-------------------+


                                            neural-interpretability-lab/
│
├── backend/                  # Python FastAPI Backend
│   ├── app/
│   │   ├── api/              # API Route controllers
│   │   ├── core/             # Configurations & Settings
│   │   ├── db/               # Database session & init
│   │   ├── models/           # SQLAlchemy & Pydantic schemas
│   │   ├── services/         # ML Logic (Saliency, GradCAM, Gemini)
│   │   ├── utils/            # Helper functions
│   │   └── main.py           # FastAPI App Entry point
│   ├── database/             # SQLite DB files & schema.sql
│   ├── storage/              # Uploaded images & Output heatmaps
│   ├── requirements.txt      # Python dependencies
│   └── .env                  # Environment variables (Secrets)
│
├── frontend/                 # React Frontend
│   ├── src/
│   │   ├── api/              # Axios API calls
│   │   ├── components/       # Reusable UI (Buttons, Cards, Charts)
│   │   ├── hooks/            # Custom React hooks
│   │   ├── pages/            # Main Application Pages
│   │   ├── App.jsx           # Main Router Component
│   │   └── main.jsx          # React Entry point
│   ├── package.json          # Node dependencies
│   └── tailwind.config.js    # Tailwind CSS configurations
│
├── docs/                     # Documentation & Screenshots
├── docker-compose.yml        # (Optional) Containerization
└── README.md                 # Project Documentation


git clone https://github.com/vishakha2121/neural-interpretability-lab.git
cd neural-interpretability-lab


# Navigate to backend folder
cd backend

# Create a virtual environment
python -m venv venv

# Activate virtual environment (Windows)
venv\Scripts\activate
# (For Mac/Linux: source venv/bin/activate)

# Install dependencies (CPU optimized PyTorch)
pip install -r requirements.txt

# Setup environment variables
# Create a .env file and add your Gemini API key
echo "GEMINI_API_KEY=your_api_key_here" > .env

# Initialize Database and start server
uvicorn app.main:app --reload --port 8000

# Navigate to frontend folder
cd frontend

# Install dependencies
npm install

# Start the development server
npm run dev