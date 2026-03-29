# Garments AI

A predictive analytics SaaS web application tailored for the garment manufacturing industry. Uses machine learning models to forecast actual productivity across Sewing and Finishing departments based on operation parameters.

## Architecture

- **Frontend**: React, Vite, TailwindCSS (v4), Framer Motion, Recharts
- **Backend**: Python, FastAPI, Uvicorn, scikit-learn (1.2.2), numpy (1.24.3)
- **Models**: Pre-trained Random Forest/XGBoost models via Joblib

## How to Run the Application

The application requires two separate terminal windows—one for the backend API and one for the frontend development server.

### 1. Start the Backend API

Open your first terminal, navigate to the `backend` folder, and start Uvicorn:

```bash
cd backend
pip install -r requirements.txt
python -m uvicorn main:app --reload
```

The backend server will start on `http://127.0.0.1:8000`.

### 2. Start the Frontend App

Open your second terminal, navigate to the `frontend` folder, and start Vite:

```bash
cd frontend
npm install
npm run dev
```

The frontend server will start on `http://localhost:5173`. 
Open that URL in your browser to view and use the Garments AI Predictor.
