
FastAPI backend + Vite/React frontend. Includes:
- Lead finder (stub)
- Research + Proposal (prompted LLM stubs)
- Emailer (stub)
- MongoDB via Motor (optional—safe to run without DB if you skip storing)

## Quick start

### Prereqs
- Python 3.10+
- Node 18+
- (Optional) MongoDB Atlas connection string

### Backend
```bash
cd backend
python -m venv .venv && source .venv/bin/activate    # Windows: .venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env                                  # fill values
uvicorn app:app --reload --port 8000
