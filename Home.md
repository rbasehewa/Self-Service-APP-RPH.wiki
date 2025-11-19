# 🧪 Self-Service APP – RPH

Welcome to the **Self-Service APP – RPH** wiki.

This wiki documents how the app works, how to run it locally, and how the AI + JSON
query playground is wired together.

---

## 🔍 What this app does

This project is a small **playground app** that demonstrates:

- **Angular 20** (standalone components + signals)
- **Tailwind CSS** for styling
- **Node/Express backend** as a secure proxy
- **Google Gemini** (`@google/genai` / `@google/generative-ai`)
- A **synthetic staff dataset (JSON)** that can be filtered using natural-language queries

Typical use case:

> An immunisation nurse can type questions like  
> **“Give me all non immune users born after 1990”**  
> and the app will query the JSON dataset via Gemini and show the results in a users table.

---

## 🏗 High-level architecture

- **Frontend (Angular)**
  - Standalone components + signals
  - `UserTable` displaying staff records
  - “Query Users JSON / AI” card that sends prompt text to the backend
  - Handles loading state + error display

- **Backend (Node/Express)**
  - `server.js` exposes endpoints like:
    - `POST /api/generate` – free-text Gemini calls
    - `POST /api/query-users` – prompts Gemini with the staff JSON
  - Reads the **Gemini API key from `.env`** (never from frontend code)
  - Adds basic error handling and logging

- **AI Layer (Gemini)**
  - Uses Google’s **Generative AI / GenAI SDK**
  - System instructions tell the model:
    - how to interpret the staff dataset
    - how to respond with structured JSON for the table

---

## 🚀 Getting started (local setup)

### 1. Clone the repo

```bash
git clone https://github.com/rbasehewa/Self-Service-APP-RPH.git
cd Self-Service-APP-RPH

2. Install dependencies
npm install

3. Create your .env file (backend only)

Create a file called .env in the project root:

GEMINI_API_KEY=your-google-gemini-api-key-here
PORT=3000

🔐 Important:
.env is listed in .gitignore, so your API key is never committed to GitHub.

4. Run backend + frontend

Option A – separate commands

# Terminal 1 – backend
npm run server

# Terminal 2 – Angular dev server
npm start

Option B – concurrently (if configured later): run both from a single script.

Angular dev server will typically be at:

* Frontend: http://localhost:4200

* Backend API: http://localhost:3000/api/...

📚 Useful links

* Google AI Studio – for managing API keys and testing prompts

* Angular docs – standalone components, signals

* Tailwind CSS – utility classes used throughout the UI
