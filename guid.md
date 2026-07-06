# RefillOps Execution Guide

This guide provides step-by-step instructions to set up, configure, and run the RefillOps project locally. RefillOps is a full-stack operations management tool for extinguisher refilling businesses. It consists of a **Python FastAPI backend** and a **React frontend (built with CRA & Craco)**, with data persisted in **MongoDB**.

---

## Quick Start: Run Backend & Frontend Together

You can start both servers concurrently with a single command from the root directory:

1. **Install root dependencies:**
   ```powershell
   npm install
   ```
2. **Run both servers:**
   ```powershell
   npm run dev
   ```

> [!NOTE]
> Ensure your MongoDB instance is running on port `27017` and that you have configured your environment variables in both `backend/.env` and `frontend/.env` before starting the servers.

---

## System Requirements & Prerequisites

Before starting, ensure you have the following installed on your system:
- **Python 3.8+** (Tested with Python 3.14+)
- **Node.js** (Tested with v25+)
- **Yarn** package manager (or npm)
- **MongoDB** running locally on port `27017` (or accessible via a URI)

---

## Step 1: MongoDB Database Configuration

Ensure your MongoDB instance is active and running. 

- **Local Service (Windows):** Open Services and verify that the `MongoDB Server` service is running.
- **Docker Command (Alternative):**
  ```bash
  docker run -d -p 27017:27017 --name refillops-mongo mongo:latest
  ```

---

## Step 2: Backend Setup & Execution

The backend handles core calculations, job dispatch states, inventory (spare parts), and logging.

### 1. Navigate to the backend directory
```powershell
cd backend
```

### 2. Configure Environment Variables
Create a file named `.env` in the `backend` folder (if it doesn't already exist) and define the following variables:
```env
MONGO_URL="mongodb://localhost:27017"
DB_NAME="refillops"
CORS_ORIGINS="*"
LOGIN_USER="suresafe"
LOGIN_PASS="suresafe123"
JWT_SECRET="refillops-secret-2026-change-in-production"
```

### 3. Install Python Dependencies
It is recommended to run this in a virtual environment, but you can also install globally:
```powershell
# Create and activate virtual environment (optional)
python -m venv venv
venv\Scripts\activate

# Install requirements
pip install -r requirements.txt
```

### 4. Start the FastAPI Server
Launch Uvicorn to run the server locally:
```powershell
uvicorn server:app --host 127.0.0.1 --port 8000
```
- The backend API will be available at: **`http://127.0.0.1:8000`**
- Swagger interactive API docs will be at: **`http://127.0.0.1:8000/docs`**

---

## Step 3: Frontend Setup & Execution

The frontend is a React application styled with TailwindCSS and customized using Craco.

### 1. Navigate to the frontend directory
```powershell
cd ../frontend
```

### 2. Configure Environment Variables
Create a `.env` file in the `frontend` folder (if it doesn't already exist):
```env
REACT_APP_BACKEND_URL=http://localhost:8000
WDS_SOCKET_PORT=3000
ENABLE_HEALTH_CHECK=false
```

### 3. Install Node packages
Ensure your dependencies are fully installed:
```powershell
yarn install
```

### 4. Start the Frontend Server
Launch the Craco-powered React build in development mode:
```powershell
yarn dev
```
- The React application will automatically open in your default browser at: **`http://localhost:3000`**

---

## Step 4: Login and Verification

1. Open your browser and navigate to **`http://localhost:3000`**.
2. Enter the default administrator credentials:
   - **Username:** `suresafe`
   - **Password:** `suresafe123`
3. Click **Sign In**.
4. You will be redirected to the main dashboard displaying real-time statistics (Active Jobs, Extinguishers in Shop, Low Stock Parts, and Monthly Revenue).
