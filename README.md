# MERIT

PUP IT Capstone project. MERIT is a web app for managing instructional materials across PUP colleges, departments and subjects.

## Stack

- **Frontend:** React 19 + TypeScript, Vite, Tailwind CSS, React Router
- **Backend:** Flask, SQLAlchemy + Flask-Migrate, JWT auth (flask-jwt-extended)
- **Storage:** AWS S3 for uploaded files
- **Deployment:** Docker (backend image runs gunicorn on port 8080)

## Layout

```
backend/    Flask API (api/, migrations/, tests/, app.py, Dockerfile)
frontend/   React app (src/, public/, vite.config.js)
```

## Running locally

### Backend

```bash
cd backend
python -m venv .venv
# Windows: .venv\Scripts\activate    macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env    # then fill in the values
flask db upgrade
python app.py           # http://localhost:8080
```

Run the tests with `pytest`.

Or with Docker:

```bash
cd backend
docker build -t merit-backend .
docker run --env-file .env -p 8080:8080 merit-backend
```

### Frontend

```bash
cd frontend
npm install
npm run dev
```

The API base URL is set in `frontend/src/api/config.ts`. Point it at `http://localhost:8080` for local work.

## Configuration

Secrets live in `backend/.env`, which is git-ignored. Start from `backend/.env.example`. Besides the keys listed there, the backend reads `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_REGION`, `AWS_BUCKET_NAME`, `BREVO_API_KEY`, `EMAIL_SENDER` and the `SMTP_*` settings. Never commit real values.
