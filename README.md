# Full Stack Expense Sharing System

Folders:
- `backend` — Express server and JSON storage
- `frontend` — Static React frontend (served by backend)

Quick start:

1. Open a terminal and install dependencies for the backend:

```powershell
cd "c:/Users/sk694/Desktop/project 2/backend"
npm install
npm start
```

2. Open your browser to `http://localhost:3000`.

APIs implemented:
- `POST /members` — body `{ name }`
- `GET /members`
- `POST /expenses` — body `{ paidBy, amount, description }`
- `GET /expenses`
- `GET /transactions`
- `GET /debts` — optional query `?member=Name`

Data is stored in `backend/data.json`.
