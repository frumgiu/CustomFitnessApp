# Strava Personal Dashboard

Web app personale per visualizzare e analizzare gli allenamenti Strava.

> Uso privato — un singolo utente. I dati non vengono condivisi né inviati a servizi esterni.

---

## Screenshot

<!-- TODO: aggiungere screenshot della dashboard, lista attività e statistiche -->

---

## Prerequisiti

- **Node.js** 20+
- **Python** 3.11+
- Un account Strava con attività registrate
- Un'app Strava registrata su [strava.com/settings/api](https://www.strava.com/settings/api)

---

## Setup

### 1. Clona il repository

```bash
git clone <url-repo>
cd gf-strava
```

### 2. Crea il file `.env`

```bash
cp .env.example .env
```

Apri `.env` e compila le variabili:

```env
STRAVA_CLIENT_ID=       # ID numerico dell'app Strava
STRAVA_CLIENT_SECRET=   # Segreto dell'app Strava
NEXT_PUBLIC_API_URL=http://localhost:8000
```

> **Importante:** `.env` contiene credenziali — non committarlo mai su git.

### 3. Ottieni il refresh token Strava

1. Vai su [strava.com/settings/api](https://www.strava.com/settings/api) e crea un'app
2. Imposta **Authorization Callback Domain** a `localhost`
3. Apri nel browser (sostituendo `CLIENT_ID`):
   ```
   https://www.strava.com/oauth/authorize?client_id=CLIENT_ID&redirect_uri=http://localhost&response_type=code&scope=activity:read_all
   ```
4. Autorizza l'app — verrai reindirizzato a un URL tipo `http://localhost/?code=XXXX`
5. Copia il `code` e lancia:
   ```bash
   cd backend
   python scripts/test_auth.py --code XXXX
   ```
6. Copia il `refresh_token` restituito nel `.env`

### 4. Installa le dipendenze backend

```bash
cd backend
python -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

### 5. Installa le dipendenze frontend

```bash
cd frontend
npm install
```

---

## Avvio in sviluppo

Apri due terminali:

```bash
# Terminale 1 — backend
cd backend
source .venv/bin/activate
uvicorn main:app --reload

# Terminale 2 — frontend
cd frontend
npm run dev
```

Apri [http://localhost:3000](http://localhost:3000).

Al primo avvio la dashboard mostra il pulsante **"Sincronizza storico"** — cliccalo per importare tutte le attività da Strava.

---

## Struttura

```
/frontend    → Next.js 14+ (App Router), TypeScript, Tailwind, Recharts
/backend     → FastAPI, SQLite (cache attività), Python 3.11+
/docs        → Note API Strava, decisioni architetturali
```

**Flusso dati:**
```
Browser → Next.js Route Handlers → FastAPI backend → SQLite cache → Strava API
```

Il browser non chiama mai FastAPI né Strava direttamente.

---

## Comandi utili

```bash
# Backend — singolo test
cd backend && pytest tests/test_foo.py::test_bar

# Frontend — build di produzione
cd frontend && npm run build

# Sync manuale via API
curl -X POST http://localhost:8000/sync/all
curl http://localhost:8000/sync/status
```
