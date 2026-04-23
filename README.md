# Ediloja Analytics

Sistema de analítica de recursos académicos para EDILOJA Cía. Ltda.

## Stack
- **Frontend:** Next.js + TypeScript + Tailwind
- **Backend:** Django + Django REST Framework
- **Base de datos:** PostgreSQL
- **Monorepo:** Turborepo

## Estructura
\`\`\`
apps/
  web/    → Dashboard (Next.js)
  api/    → API REST (Django)
tracker/  → Script embebible tracker.js
\`\`\`

## Inicio rápido

### Backend
\`\`\`bash
cd apps/api
python3 -m venv venv && source venv/bin/activate
pip install -r requirements.txt
python manage.py migrate
python manage.py runserver
\`\`\`

### Frontend
\`\`\`bash
cd apps/web
npm install
npm run dev
\`\`\`
