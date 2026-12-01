# DevIllustrate AI – Technical Diagram & Graphic Generator

> **An AI-powered workspace for generating accurate, structured, and editable technical documentation diagrams, software architecture schematics, and conceptual system visuals.**  
> Built with **FastAPI**, **React 19**, **React Flow (`@xyflow/react`)**, **Dagre (`@dagrejs/dagre`)**, and **Cloudflare Workers AI**.

![FastAPI](https://img.shields.io/badge/FastAPI-0.115%2B-009688?style=flat-square&logo=fastapi&logoColor=white)
![React](https://img.shields.io/badge/React-19.3-61DAFB?style=flat-square&logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-7.0-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-8.3-646CFF?style=flat-square&logo=vite&logoColor=white)
![Cloudflare Workers AI](https://img.shields.io/badge/Cloudflare-Workers%20AI-F38020?style=flat-square&logo=cloudflare&logoColor=white)

---

## Table of Contents

- [Why DevIllustrate AI?](#why-devillustrate-ai)
- [Key Features](#key-features)
- [Architecture](#architecture)
- [Project Structure](#project-structure)
- [Prerequisites](#prerequisites)
- [Quickstart (Local Development)](#quickstart-local-development)
- [Environment Variables](#environment-variables)
- [Usage Guide](#usage-guide)
- [Visual Styles & Categories](#visual-styles--categories)
- [REST API Reference](#rest-api-reference)
- [Testing & Verification](#testing--verification)

---

## Why DevIllustrate AI?

Pure text-to-image diffusion models frequently struggle with technical documentation graphics:
- **Garbled text & labels**: Latent pixel denoising often corrupts component names and protocol annotations.
- **Broken topology**: Arrows may terminate in empty space or misrepresent system flow.
- **No editability**: Outputting a flat raster image forces complete regeneration just to rename a node or re-route a connection.

**DevIllustrate AI** separates **semantic understanding** from **visual rendering**:
1. **LLM Graph Extraction**: `@cf/meta/llama-3.1-8b-instruct` extracts nodes, types, shapes, groups, and labeled edges into a strict JSON schema.
2. **Deterministic Validation**: `DiagramValidator` (Pydantic + custom sanitization) deduplicates node IDs, prunes dangling edges, and ensures graph integrity.
3. **Interactive Vector Rendering**: `@xyflow/react` and `@dagrejs/dagre` render an interactive, themeable, auto-laid-out canvas that you can edit in real time and export to **SVG**, **2x PNG**, or **JSON**.

---

## Key Features

### Three Generation Modes
1. **AI Structured Diagram (`diagram-ai` · Default)**  
   Natural language prompt → Cloudflare Workers AI LLM (`@cf/meta/llama-3.1-8b-instruct`) → `DiagramValidator` → Interactive React Flow canvas.
2. **AI Artistic Illustration (`api`)**  
   Enhances your prompt via `PromptService` and generates conceptual raster graphics using Cloudflare Workers AI **FLUX.1 Schnell** (`@cf/black-forest-labs/flux-1-schnell`).
3. **Offline Vector Engine (`vector-engine`)**  
   Generates technical SVG blueprints locally in the browser without requiring external API calls.

### Interactive Diagram Canvas
- **Live Graph Editing**: Drag nodes to reposition, click/double-click labels to rename components, add new nodes (`+ Add Node`), draw edges between node handles, and delete nodes.
- **Automatic Layout**: Toggle flow direction between **Left-to-Right (`LR Flow`)** and **Top-to-Bottom (`TB Flow`)**, or trigger **Auto Align** to re-run Dagre layout.
- **Navigation & Workspace**: Toggle the **Minimap**, pan/zoom, or enter **Fullscreen** editing mode.
- **Multi-Format Export**: Export **SVG**, **PNG (2x)** high-DPI raster, or copy the underlying `DiagramDefinition` **JSON**.

### Studio Workspace & Persistence
- **6 Navigation Views**: `Dashboard`, `Generate Illustration`, `My Creations`, `Templates`, `Settings`, and `Help & Docs`.
- **Client-Side Persistence**: Saved creations are persisted in browser **IndexedDB** (`devillustrate_db`, with automatic migration from legacy `localStorage`), and studio preferences are stored in `localStorage`.
- **Re-Editable Creations**: Reopen any saved structured diagram from **My Creations** back into the interactive **Generate** workspace.

---

## Architecture

```text
┌──────────────────────────────────────────────────────────────┐
│                 Natural Language User Prompt                 │
│  "Zero Trust architecture with WAF, API Gateway, IdP, DB"    │
└──────────────────────────────┬───────────────────────────────┘
                               │
           ┌───────────────────┴───────────────────┐
           ▼                                       ▼
┌──────────────────────────────┐     ┌─────────────────────────┐
│  AI Structured Diagram Flow  │     │  Artistic Image Flow    │
│  POST /api/diagrams/generate │     │  POST /api/generate     │
└──────────────┬───────────────┘     └────────────┬────────────┘
               ▼                                  ▼
┌──────────────────────────────┐     ┌─────────────────────────┐
│ Cloudflare Workers AI (LLM)  │     │ PromptService +         │
│ @cf/meta/llama-3.1-8b-instruct     │ FLUX.1 Schnell          │
└──────────────┬───────────────┘     └────────────┬────────────┘
               ▼                                  │
┌──────────────────────────────┐                  │
│ DiagramValidator (FastAPI)   │                  │
│ - Deduplicates node IDs      │                  │
│ - Drops dangling edges       │                  │
│ - Normalizes groups/shapes   │                  │
└──────────────┬───────────────┘                  │
               ▼                                  ▼
┌──────────────────────────────────────────────────────────────┐
│           React Frontend (Vite + TypeScript)                 │
│  - Interactive @xyflow/react + @dagrejs/dagre Canvas         │
│  - 6 Visual Themes (Flat Vector, Isometric, Blueprint, ...)  │
│  - Export to SVG / 2x PNG / JSON + IndexedDB Persistence     │
└──────────────────────────────────────────────────────────────┘
```

---

## Project Structure

```text
Devlllustrate-Al/
├── README.md
├── backend/
│   ├── .env.example                    # Backend environment template
│   ├── requirements.txt                # Python dependencies (FastAPI, Uvicorn, Pydantic, httpx, pytest)
│   ├── app/
│   │   ├── main.py                     # FastAPI app entrypoint, CORS & route registration
│   │   ├── core/
│   │   │   └── config.py               # Pydantic settings & .env loader
│   │   ├── api/routes/
│   │   │   ├── health.py               # GET /api/health
│   │   │   ├── models.py               # GET /api/models
│   │   │   ├── diagrams.py             # POST /api/diagrams/{understand,validate,generate}
│   │   │   └── generation.py           # POST /api/generate (FLUX.1 Schnell)
│   │   ├── schemas/
│   │   │   └── diagram.py              # DiagramDefinition, DiagramNode, DiagramEdge, DiagramGroup
│   │   └── services/
│   │       ├── diagram_service.py      # LLM prompt & structured JSON extraction
│   │       ├── diagram_validator.py    # Graph validation & sanitization
│   │       └── cloudflare_service.py   # Cloudflare Workers AI HTTP client
│   └── tests/
│       ├── test_diagrams.py            # DiagramValidator & API unit tests
│       ├── test_generation.py          # FLUX.1 generation mocked endpoint tests
│       └── verify_acceptance_tests.py  # 6-scenario acceptance verification script
└── frontend/
    ├── .env.example                    # Frontend Vite API base URL template
    ├── index.html
    ├── package.json                    # React 19, Vite 8, @xyflow/react, @dagrejs/dagre, oxlint
    ├── vite.config.ts
    └── src/
        ├── App.tsx                     # Root state, navigation, settings & IndexedDB sync
        ├── types/index.ts              # Shared TypeScript interfaces & enums
        ├── pages/Generate.tsx          # Main diagram & illustration studio page
        ├── services/
        │   ├── generationService.ts    # Backend API client & offline SVG generator
        │   └── storageService.ts       # IndexedDB + legacy localStorage persistence
        └── components/
            ├── Sidebar.tsx             # Primary workspace navigation
            ├── GenerationSettings.tsx  # Method, dimensions, steps, guidance & seed controls
            ├── ImagePreview.tsx        # Preview panel & export actions
            └── diagram/
                ├── DiagramCanvas.tsx   # Interactive React Flow + Dagre canvas & toolbar
                └── diagramTheme.ts     # 6 visual theme palettes
```

---

## Prerequisites

- **Python**: 3.11+ (for the FastAPI backend)
- **Node.js**: v18+ and **npm** (for the React + Vite frontend)
- **Cloudflare Account** *(required for AI Structured Diagram & FLUX.1 modes)*:  
  Workers AI enabled with a `CLOUDFLARE_ACCOUNT_ID` and a `CLOUDFLARE_API_TOKEN` with `Workers AI - Read / Edit` permissions.  
  *(You can still run the app and use the offline Vector Engine mode without Cloudflare credentials.)*

---

## Quickstart (Local Development)

Open two terminals in the repository root.

### 1. Configure Environment Files

Create `backend/.env` from `backend/.env.example`:

```powershell
# PowerShell
Copy-Item backend\.env.example backend\.env
```

Edit `backend/.env` and add your `CLOUDFLARE_ACCOUNT_ID` and `CLOUDFLARE_API_TOKEN`.  
*(Optionally copy `frontend\.env.example` to `frontend\.env` if your backend runs on a non-default URL.)*

### 2. Start the Backend (Terminal 1)

**Windows PowerShell:**
```powershell
cd backend
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
uvicorn app.main:app --reload --host 127.0.0.1 --port 8000
```

**macOS / Linux (bash/zsh):**
```bash
cd backend
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
uvicorn app.main:app --reload --host 127.0.0.1 --port 8000
```

- Backend API: `http://127.0.0.1:8000`
- Swagger / OpenAPI Docs: `http://127.0.0.1:8000/docs`

### 3. Start the Frontend (Terminal 2)

```powershell
cd frontend
npm install
npm run dev
```

- Frontend App: `http://localhost:5173`

---

## Environment Variables

### Backend (`backend/.env` or root `.env`)

Loaded by [backend/app/core/config.py](backend/app/core/config.py):

| Variable | Default | Description |
| :--- | :--- | :--- |
| `CLOUDFLARE_ACCOUNT_ID` | `""` | Your Cloudflare Account ID |
| `CLOUDFLARE_API_TOKEN` | `""` | Cloudflare API Token with Workers AI permissions |
| `CLOUDFLARE_IMAGE_MODEL` | `@cf/black-forest-labs/flux-1-schnell` | Diffusion model for `/api/generate` |
| `CLOUDFLARE_TEXT_MODEL` | `@cf/meta/llama-3.1-8b-instruct` | LLM model for `/api/diagrams/*` |
| `FRONTEND_ORIGIN` | `http://localhost:5173` | Allowed CORS origin (in addition to `localhost:5173` / `127.0.0.1:5173`) |
| `API_TIMEOUT` | `60.0` | HTTP client timeout (seconds) for Cloudflare API calls |
| `ENVIRONMENT` | `development` | Application environment label |

### Frontend (`frontend/.env`)

| Variable | Default | Description |
| :--- | :--- | :--- |
| `VITE_API_BASE_URL` | `http://localhost:8000/api` | Base URL for FastAPI backend requests |

---

## Usage Guide

1. Open `http://localhost:5173` and navigate to **Generate Illustration** (or select a preset from **Templates**).
2. Choose **AI Structured Diagram** as the generation method (default).
3. Pick an **Illustration Category** and **Visual Style**.
4. Enter a technical prompt, for example:
   > *"Zero Trust security architecture with Internet, WAF, API Gateway, Identity Provider, Application Server, and Encrypted Database."*
5. Click **Generate** to build and render the interactive graph.
6. Edit nodes, labels, edges, or layout direction directly on the canvas, then export via **SVG**, **PNG (2x)**, or **JSON**, or view your saved work under **My Creations**.

---

## Visual Styles & Categories

### Visual Styles (`diagramTheme.ts`)

| ID | Display Name | Canvas Background | Accent / Edge Color | Grid Pattern |
| :--- | :--- | :--- | :--- | :--- |
| `flat-vector` | Flat Vector | `#090d16` | `#38bdf8` | Dots |
| `isometric` | Isometric 2.5D | `#080c14` | `#818cf8` | Lines |
| `blueprint` | Blueprint CAD | `#02142e` | `#38bdf8` | Lines |
| `minimalist` | Minimalist Wireframe | `#030712` | `#9ca3af` | Dots |
| `3d-technical` | 3D Technical | `#070a14` | `#c084fc` | Cross |
| `line-art` | Line Art CAD | `#000000` | `#ffffff` | Cross |

### Supported Categories
- `software-architecture`
- `cloud-computing`
- `database-systems`
- `cybersecurity`
- `artificial-intelligence`
- `networking`
- `operating-systems`
- `general`

---

## REST API Reference

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/` | Service status banner and discovery links |
| `GET` | `/api/health` | Returns `status`, `service`, `version`, `isCloudflareConfigured`, `defaultModel`, `textModel`, `environment` |
| `GET` | `/api/models` | Returns `activeModel` metadata, `availableCategories`, and `availableStyles` |
| `POST` | `/api/diagrams/understand` | Converts `DiagramUnderstandRequest` into a validated `DiagramDefinition` |
| `POST` | `/api/diagrams/validate` | Validates and sanitizes a raw diagram JSON payload (`DiagramValidationResult`) |
| `POST` | `/api/diagrams/generate` | End-to-end LLM extraction + validation + metadata (`DiagramGenerateResponse`) |
| `POST` | `/api/generate` | Enhances prompt and generates a raster image via FLUX.1 Schnell (`GenerationResponse`) |

### Example `DiagramDefinition` Payload

```json
{
  "title": "React Frontend with FastAPI Backend and MySQL Database",
  "diagram_type": "software_architecture",
  "description": "Three-tier web architecture with Redis cache",
  "layout_direction": "LR",
  "groups": [],
  "nodes": [
    {
      "id": "react_frontend",
      "label": "React Frontend",
      "type": "frontend",
      "description": "Client-side SPA",
      "shape": "rounded"
    },
    {
      "id": "fastapi_backend",
      "label": "FastAPI Backend",
      "type": "backend",
      "description": "REST API service",
      "shape": "rounded"
    }
  ],
  "edges": [
    {
      "id": "e_react_fastapi_1",
      "source": "react_frontend",
      "target": "fastapi_backend",
      "label": "REST API (HTTPS)",
      "direction": "unidirectional",
      "style": "solid",
      "animated": false
    }
  ]
}
```

---

## Testing & Verification

### Backend Unit Tests (Pytest)
```powershell
cd backend
.\.venv\Scripts\python.exe -m pytest tests
```

### Live Acceptance Test Suite (Requires Configured Cloudflare Credentials)
```powershell
cd backend
.\.venv\Scripts\python.exe tests/verify_acceptance_tests.py
```

### Frontend Lint & Production Build
```powershell
cd frontend
npm run lint
npm run build
```
