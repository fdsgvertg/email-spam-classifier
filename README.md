# Email Spam Classifier

Production-oriented email spam / phishing / legitimate classifier with:

- Feature extraction (sender, subject/body text, links, attachments)
- Baseline model: TF-IDF + Calibrated Multinomial Naive Bayes (or LinearSVC)
- Optional path to Hugging Face Transformers (DistilBERT)
- Confidence scores + token-level explainability
- User feedback loop stored in PostgreSQL for continuous retraining
- FastAPI backend + React dashboard skeleton
- Security hardening for attachments, SSRF, and per-user access control

## Quick Start

### 1. Backend (local development)

```bash
cd backend
python -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt

# Start Postgres (or use docker-compose)
export DATABASE_URL="postgresql+asyncpg://spam:spam@localhost:5432/spamclassifier"
export SECRET_KEY="change-me-in-production-use-openssl-rand-hex-32"

# Create tables + seed
python -m app.core.init_db

# Train baseline model (uses synthetic + sample data)
python ../ml/train_baseline.py

# Run API
uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```

API docs: http://localhost:8000/docs

### 2. Docker Compose (recommended)

```bash
docker-compose up --build
```

- API: http://localhost:8000
- Postgres: localhost:5432
- Frontend (if built): http://localhost:3000

### 3. Frontend

```bash
cd frontend
npm install
npm run dev
```

## Security Highlights

- **Attachments**: Only metadata + SHA-256 are extracted in the main process. Dangerous extensions are flagged. No unpacking or execution.
- **Links**: Passive features only (domain, path length, shortened-URL detection). No HTTP requests → no SSRF by default.
- **Access Control**: Every query is scoped to `current_user.id`. Ownership checks on every email/feedback endpoint. PostgreSQL RLS recommended for defense-in-depth.
- **Input limits**: Body size, attachment count/size, URL count are enforced.

## Project Layout

```
email-spam-classifier/
├── backend/               # FastAPI application
│   ├── app/
│   │   ├── api/           # Route handlers
│   │   ├── core/          # Config, security, database
│   │   ├── models/        # SQLAlchemy models
│   │   ├── schemas/       # Pydantic schemas
│   │   ├── services/      # Feature extraction, classification, explainability
│   │   └── ml/            # Model loading utilities
│   └── requirements.txt
├── ml/
│   ├── train_baseline.py  # Train TF-IDF + NB/SVM
│   ├── data/              # Sample / synthetic training data
│   └── models/            # Saved .joblib models
├── frontend/              # React + TypeScript dashboard (skeleton)
├── docker-compose.yml
└── scripts/
```

## API Overview

| Method | Endpoint                    | Description                          |
|--------|-----------------------------|--------------------------------------|
| POST   | /auth/register              | Create user                          |
| POST   | /auth/login                 | Obtain JWT                           |
| POST   | /emails/ingest              | Ingest email → features → classify   |
| GET    | /emails                     | List current user's emails           |
| GET    | /emails/{id}                | Get email + prediction + explanation |
| POST   | /emails/{id}/feedback       | Mark true label (FP/FN)              |
| GET    | /stats                      | User-level classification stats      |

## Retraining

New feedback is stored in the `feedback` table. Run:

```bash
python ml/train_baseline.py --include-feedback
```

to retrain on the combined public + user-labeled data. Promote the new model by copying it to `ml/models/baseline.joblib` (or implement a model registry).

## License

MIT
