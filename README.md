# 🛡️ End-to-End Real-Time Credit Card Fraud Detection System

An enterprise-grade, microservices-based architecture for simulating, streaming, detecting, and monitoring credit card fraud in real-time. This project leverages **Machine Learning (XGBoost)**, **Apache Kafka**, **Spring Boot**, and **Angular** to provide a complete pipeline from data ingestion to predictive analytics and visualization.

---

## 📸 Project Screenshots

### 1. System Access & Identity
<div align="center">
  <img src="./assets/welcome_page.png" alt="Welcome Page" width="80%">
  <br><em>Fig 1: System Welcome Interface</em>
</div>
<br>
<div align="center">
  <img src="./assets/login.png" alt="Login" width="80%">
  <br><em>Fig 2: Secure Login Gateway</em>
</div>
<br>
<div align="center">
  <img src="./assets/AddingAgent&PasswordGeneration.png" alt="Agent Creation" width="80%">
  <br><em>Fig 3: Secure Agent Addition & Password Generation</em>
</div>

### 2. Live Monitoring & Fraud Detection
<div align="center">
  <img src="./assets/LiveTacticalRadar.png" alt="Live Tactical Radar" width="80%">
  <br><em>Fig 4: Live Tactical Radar Dashboard</em>
</div>
<br>
<div align="center">
  <img src="./assets/RealTimeTransaction.png" alt="Real-Time Transactions" width="80%">
  <br><em>Fig 5: Streaming Transaction Monitoring</em>
</div>
<br>
<div align="center">
  <img src="./assets/RealTimeSecurityAlert.png" alt="Security Alerts" width="80%">
  <br><em>Fig 6: Active Threat & Security Alerts</em>
</div>

### 3. Auditing & Access Control
<div align="center">
  <img src="./assets/SystemAuditRegistery.png" alt="System Audit Registry" width="80%">
  <br><em>Fig 7: Immutable System Audit Registry</em>
</div>
<br>
<div align="center">
  <img src="./assets/Indentity&Access.png" alt="Identity & Access" width="80%">
  <br><em>Fig 8: Identity & Access Control Matrix</em>
</div>
<br>
<div align="center">
  <img src="./assets/zeroTrustAccessPrevention&Alert.png" alt="Zero Trust Alerts" width="80%">
  <br><em>Fig 9: Zero-Trust Access Prevention System</em>
</div>

### 4. Infrastructure Telemetry (Grafana)
<div align="center">
  <img src="./assets/Grafana1.png" alt="Grafana Overview" width="80%">
  <br><em>Fig 10: Grafana Infrastructure Overview</em>
</div>
<br>
<div align="center">
  <img src="./assets/Grafana2.png" alt="Grafana Metrics" width="80%">
  <br><em>Fig 11: Application Metrics & Event Throughput</em>
</div>

---

## 🏛️ System Architecture & Tech Stack

The project is built using a modern, highly scalable, and fully containerized stack designed to mimic a real-world banking infrastructure:

*   **Frontend Dashboard:** Angular 16+, Tailwind CSS
*   **Backend API:** Java 17, Spring Boot 3, Spring Data JPA
*   **Message Broker:** Apache Kafka & Zookeeper (Confluent Inc.)
*   **Data Simulator:** Python (Kafka Producer)
*   **Machine Learning:** Python, scikit-learn, XGBoost, imbalanced-learn
*   **Database:** PostgreSQL 15
*   **Monitoring & DevOps:** Prometheus (Metrics Scraping) & Grafana (Visualization)
*   **Containerization:** Docker & Docker Compose

---

## 🚀 Quick Start (Running Locally)

The entire infrastructure is containerized. To spin up the complete system (Backend, Frontend, Database, Kafka, Simulator, and Monitoring) with a single command:

### Prerequisites
*   Docker Desktop installed and running.
*   Git

### Commands

1.  **Clone the repository and navigate to the project root:**
    ```bash
    git clone <your-repo-url>
    cd Fraud_Detection_System
    ```

2.  **Build and start all services in the background:**
    ```bash
    docker compose up -d --build
    ```

3.  **To safely shut down the system:**
    ```bash
    docker compose down
    ```

---

## 🌐 Accessing the Services

Once the `docker compose up` command finishes, you can access the various services at the following local URLs:

| Service | Technology | URL / Port | Credentials (If applicable) |
| :--- | :--- | :--- | :--- |
| **Web Dashboard** | Angular | `http://localhost:4200` | - |
| **Backend API** | Spring Boot | `http://localhost:2006` | - |
| **Monitoring UI** | Grafana | `http://localhost:3001` | Admin / admin |
| **Metrics Server** | Prometheus | `http://localhost:9090` | - |
| **Database** | PostgreSQL | `localhost:5433` | User: `postgres` \| Pass: `password` |

---

## 🧩 Deep Dive: System Components

### 1. The Data Streaming Pipeline (`fraud-simulator-python`)
Waiting for real credit card transactions to test a system is impractical. Instead, this Python application acts as a real-time **Kafka Producer**. It reads historical credit card transactions from a massive 150MB dataset (`fraudTest.csv`) and streams them continuously into an Apache Kafka topic. This perfectly mimics a high-throughput, live financial environment.

### 2. The Core Backend Engine (`fraud-detection-api`)
A robust Spring Boot application that acts as a **Kafka Consumer**. 
*   **Event Driven:** It continuously listens to the Kafka topic for new incoming transactions.
*   **Real-time Inference:** As soon as a transaction arrives, it is processed and run through the pre-trained XGBoost machine learning model.
*   **Persistence:** It saves the transaction and its classification (Fraud vs. Legitimate) into a PostgreSQL database.
*   **Observability:** It exposes `/actuator/prometheus` endpoints so the DevOps stack can monitor its health.

### 3. Machine Learning & Threat Analysis (`TrainingPhase_PythonXgboost`)
The AI engine is divided into two highly specialized phases:

**Phase 1: Predictive Modeling (The "Fraud Detector")**
Uses an `ImbPipeline` to handle the massive class imbalance inherent in fraud data. It engineers context features (like distance from user to merchant), scales the data, and trains an **XGBClassifier**.
*   **Tuning:** The model is not tuned for generic accuracy; it uses a Precision-Recall curve to find the exact mathematical threshold required to guarantee an **85% Recall rate** (catching 85% of all frauds). 
*   **Deployment:** The entire pipeline is exported as a `.joblib` file for instant backend consumption.

**Phase 2: Persona Clustering (The "Threat Analyst")**
Uses Unsupervised Learning (`KMeans`) exclusively on confirmed fraudulent transactions. It groups the thousands of frauds into 4 distinct behavioral "personas", outputting analytical reports so human security teams can understand *how* the attackers operate, not just *that* an attack occurred.

### 4. Frontend UI (`PfeFraud copy`)
A modern Angular dashboard styled with Tailwind CSS. It connects to the Spring Boot backend to provide banking administrators with a real-time operational view. It displays live analytics, recent transactions, and critical security alerts when fraud is detected.

### 5. Infrastructure & Monitoring (`docker-compose.yml`)
The entire ecosystem is orchestrated via Docker Compose. Beyond just running the apps, it hooks up **Prometheus** to scrape metrics from the Java backend, which are then visualized beautifully on **Grafana**. This allows you to monitor Kafka Network Speed, API Latency, and JVM Memory in real-time.

---
*Developed as a sophisticated end-to-end data engineering and machine learning project.*
