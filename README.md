# RefillOps - Operations & Refilling Management

RefillOps is a full-stack operations management system designed for extinguisher refilling businesses. It provides features for job tracking, inventory management of spare parts, client directory management, and real-time dashboard analytics.

## Technologies Used

- **Backend:** FastAPI (Python), Motor (Async MongoDB Driver), JWT-based authentication
- **Frontend:** React.js, Tailwind CSS, Craco, Lucide icons, Framer Motion
- **Database:** MongoDB

---

## Setup & Running Guide

For a complete step-by-step setup guide including environment variables, database connections, and startup commands, please refer to the:
👉 **[RefillOps Execution Guide (guid.md)](./guid.md)**

---

## Quick Start

### 1. Run the Database
Ensure MongoDB is running locally on port `27017`.

### 2. Run the Backend
```bash
cd backend
pip install -r requirements.txt
uvicorn server:app --host 127.0.0.1 --port 8000
```
API Documentation is available at `http://127.0.0.1:8000/docs`.

### 3. Run the Frontend
```bash
cd frontend
yarn install
yarn dev
```
Access the application at `http://localhost:3000`.

### 4. Credentials
- **Username:** `suresafe`
- **Password:** `suresafe123`
