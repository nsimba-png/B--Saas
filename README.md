# BI SaaS

Plateforme Business Intelligence SaaS multi-entreprises et multi-secteurs.

- **Frontend** : React + TypeScript + Vite + Tailwind (Plotly arrive en Phase 7)
- **Backend** : Python + FastAPI + Pydantic + Pandas + NumPy + OpenPyXL
- **Base de données** : Supabase (PostgreSQL, Auth, RLS) : Phase 2
- **Hébergement** : Render (plan gratuit, Francfort)

## Lancer en local

Backend :
```bash
cd backend
python -m venv .venv && source .venv/bin/activate   # Windows : .venv\Scripts\activate
pip install -r requirements-dev.txt
cp .env.example .env
pytest                                  # tests
uvicorn app.main:app --reload           # http://localhost:8000/health
```

Frontend :
```bash
cd frontend
cp .env.example .env
npm install
npm run build                           # vérifie types + build
npm run dev                             # http://localhost:5173
```

## Déployer sur Render (gratuit)

Deux services, tous deux en plan **Free**, région Francfort (le backend gratuit se met en veille après inactivité : le premier appel peut prendre ~1 minute).

| | Backend (Web Service) | Frontend (Static Site) |
|---|---|---|
| Root Directory | `backend` | `frontend` |
| Build Command | `pip install -r requirements.txt` | `npm install && npm run build` |
| Start / Publish | `uvicorn app.main:app --host 0.0.0.0 --port $PORT` | Publish directory : `dist` |
| Variables | `PYTHON_VERSION=3.12.3`, `ENVIRONMENT=production`, `CORS_ORIGINS=<URL du frontend>` | `NODE_VERSION=20`, `VITE_API_URL=<URL du backend>` |
| Autre | Health Check Path : `/health` | Règle de réécriture `/*` → `/index.html` |

Le fichier `render.yaml` décrit la même chose (optionnel).

## Sécurité

- Aucun secret dans le dépôt : `.env` est ignoré par Git.
- La clé Supabase `service_role` ne doit jamais être dans GitHub ni dans le frontend (variables Render du backend uniquement).

Voir `docs/ARCHITECTURE.md` et `docs/PHASES.md`.
