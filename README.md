# AI-Powered Transaction Processing Pipeline

A backend system that processes raw financial transaction CSV files asynchronously using a job queue, performs data cleaning, anomaly detection, LLM-powered transaction classification, and generates structured summary reports.

## 🚀 Features

- CSV Upload API
- Asynchronous Processing with Celery + Redis
- PostgreSQL Database
- Data Cleaning & Normalization
- Statistical Anomaly Detection
- LLM-Based Category Classification
- LLM Narrative Summary Generation
- Dockerized Deployment
- REST APIs for Job Tracking & Results

---

## 🏗️ System Architecture

```text
Client
   |
   v
FastAPI
   |
   v
PostgreSQL <----> Redis
                  |
                  v
             Celery Worker
                  |
                  v
             Gemini/OpenAI
```

---

## 📂 Project Structure

```text
project/
│
├── app/
│   ├── api/
│   ├── models/
│   ├── services/
│   ├── workers/
│   ├── utils/
│   └── main.py
│
├── uploads/
├── reports/
│
├── docker-compose.yml
├── Dockerfile
├── requirements.txt
└── README.md
```

---

## 🛠️ Tech Stack

| Component | Technology |
|------------|------------|
| API | FastAPI |
| Database | PostgreSQL |
| Queue | Celery + Redis |
| ORM | SQLAlchemy |
| LLM | Gemini 1.5 Flash |
| Containerization | Docker & Docker Compose |

---

## ⚙️ Setup Instructions

### Clone Repository

```bash
git clone https://github.com/your-username/transaction-processing-pipeline.git

cd transaction-processing-pipeline
```

### Configure Environment Variables

Create a `.env` file:

```env
POSTGRES_DB=transactions_db
POSTGRES_USER=postgres
POSTGRES_PASSWORD=postgres

DATABASE_URL=postgresql://postgres:postgres@db:5432/transactions_db

REDIS_URL=redis://redis:6379/0

GEMINI_API_KEY=your_api_key
```

---

## 🐳 Run Using Docker

Start the entire application:

```bash
docker compose up --build
```

Services started:

- FastAPI
- PostgreSQL
- Redis
- Celery Worker

---

## 📡 API Endpoints

### Upload CSV

```http
POST /jobs/upload
```

Example:

```bash
curl -X POST \
  -F "file=@transactions.csv" \
  http://localhost:8000/jobs/upload
```

Response:

```json
{
  "job_id": "12345",
  "status": "pending"
}
```

---

### Get Job Status

```http
GET /jobs/{job_id}/status
```

Example:

```bash
curl http://localhost:8000/jobs/12345/status
```

Response:

```json
{
  "job_id": "12345",
  "status": "completed",
  "summary": {
    "anomaly_count": 5,
    "total_transactions": 87
  }
}
```

---

### Get Job Results

```http
GET /jobs/{job_id}/results
```

Example:

```bash
curl http://localhost:8000/jobs/12345/results
```

Response:

```json
{
  "cleaned_transactions": [],
  "anomalies": [],
  "category_breakdown": {},
  "summary": {}
}
```

---

### List All Jobs

```http
GET /jobs
```

Filter by status:

```http
GET /jobs?status=completed
```

Example:

```bash
curl http://localhost:8000/jobs
```

---

## 🔄 Processing Pipeline

### 1. Data Cleaning

- Normalize dates to ISO-8601
- Remove currency symbols
- Standardize currency values
- Convert status to uppercase
- Fill missing categories
- Remove duplicate rows

### 2. Anomaly Detection

Flags:

- Amount > 3× account median
- USD transactions with domestic-only merchants
  - Swiggy
  - Ola
  - IRCTC

### 3. LLM Classification

Missing categories are classified into:

- Food
- Shopping
- Travel
- Transport
- Utilities
- Cash Withdrawal
- Entertainment
- Other

### 4. LLM Summary Generation

Generates:

- Total spend by currency
- Top 3 merchants
- Anomaly count
- Spending narrative
- Risk level

### 5. Retry Logic

- Maximum 3 retries
- Exponential backoff
- Continues processing even if LLM fails

---

## 🗄️ Database Schema

### Job

| Field | Type |
|---------|---------|
| id | UUID |
| filename | String |
| status | String |
| row_count_raw | Integer |
| row_count_clean | Integer |
| created_at | Timestamp |
| completed_at | Timestamp |

### Transaction

| Field | Type |
|---------|---------|
| txn_id | String |
| date | Date |
| merchant | String |
| amount | Float |
| currency | String |
| category | String |
| account_id | String |
| is_anomaly | Boolean |
| anomaly_reason | String |

### JobSummary

| Field | Type |
|---------|---------|
| job_id | UUID |
| total_spend_inr | Float |
| total_spend_usd | Float |
| anomaly_count | Integer |
| narrative | Text |
| risk_level | String |

---

## 📈 Future Improvements

- JWT Authentication
- Swagger Security
- Kubernetes Deployment
- Prometheus Monitoring
- Grafana Dashboard
- S3 File Storage
- Advanced Fraud Detection Models

---

## 👨‍💻 Author

Vishal

Backend + DevOps Internship Assignment
