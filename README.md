<div align="center">

# CourseCraft
### Turn curiosity into a structured learning experience.

**AI-powered course generation, interactive quizzes and animated educational videos.**

![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black) ![Node.js](https://img.shields.io/badge/Node.js-Express-339933?logo=node.js&logoColor=white) ![Gemini](https://img.shields.io/badge/AI-Google%20Gemini-4285F4?logo=google&logoColor=white) ![Firebase](https://img.shields.io/badge/Firebase-Firestore-FFCA28?logo=firebase&logoColor=black) ![Python](https://img.shields.io/badge/Python-Manim-3776AB?logo=python&logoColor=white)

[Overview](#overview) · [Features](#features) · [Architecture](#architecture) · [Getting started](#getting-started) · [API](#api-reference)

</div>

## Overview

CourseCraft is a full-stack generative AI learning platform that transforms a learner's chosen topic and difficulty level into a structured course. It combines Google Gemini for curriculum and lesson generation, YouTube resource discovery, interactive assessments, and Python-based Manim animations to make complex concepts easier to explore.

Rather than searching through disconnected tutorials, learners can generate a course, study its modules, practice with quizzes and request visual explanations from a single interface.

## Features

| Feature | Description |
| --- | --- |
| AI course builder | Generates course outlines, learning objectives, modules and lessons based on topic and difficulty. |
| Rich lesson content | Explanations, key concepts, examples and takeaways presented in a learning interface. |
| Visual learning | Generates Manim Python scripts and renders educational animations asynchronously. |
| Interactive quizzes | Generates lesson-specific questions using Gemini. |
| YouTube recommendations | Retrieves up to two relevant embeddable educational videos per lesson when the API is configured. |
| Course library | Save and retrieve generated courses using Firestore-backed storage. |
| Authentication | Firebase Authentication and protected React routes. |
| Progress tracking | Backend endpoint for recording lesson completion in Firestore. |
| Modern interface | React, Tailwind CSS, Framer Motion and Three.js. |

The community and analytics pages currently contain demonstration data; they are not live community or analytics services.

## Architecture

```mermaid
flowchart TD
    U[Learner] --> F[React and Vite frontend]
    F --> A[Express REST API]
    F --> FA[Firebase Authentication]
    F --> DB[(Cloud Firestore)]
    A --> G[Gemini AI engine]
    G --> C[Course content and quizzes]
    A --> Y[YouTube Data API v3]
    A --> DB
    G --> S[Generated Manim script]
    S --> Q[Asynchronous render queue]
    Q --> M[Python and Manim]
    M --> V[MP4 output]
    V --> A
    A --> F
```

### How it works

1. The learner enters a topic and difficulty in the course builder.
2. The backend requests a structured curriculum and lesson content from Gemini using prompt templates.
3. Each lesson is enriched with YouTube suggestions in parallel; unavailable recommendations do not block course generation.
4. The course can be saved and retrieved through the backend and Firebase storage helpers.
5. Learners request quizzes or visual explanations for individual lessons.
6. For animations, Gemini generates a Python Manim script. The backend queues the render, records job status and exposes the resulting video through a static media endpoint.

### Engineering highlights

- Structured LLM prompting and model fallback/retry configuration.
- Modular separation of UI, REST controllers, AI services, persistence and video rendering.
- Asynchronous render queue with configurable concurrency (default: two concurrent renders).
- Polling-based render lifecycle: queued, rendering, completed or failed.
- Development-only in-memory database fallback when Firebase Admin is unavailable.

## Technology stack

| Layer | Technologies |
| --- | --- |
| Frontend | React 19, Vite 7, React Router, Tailwind CSS, Radix UI |
| UI and motion | Framer Motion, Three.js, React Three Fiber, Drei, Lucide |
| Backend | Node.js, Express 5, REST API |
| Generative AI | Google Gemini SDK, prompt templates |
| Video engine | Python, Manim |
| Database and authentication | Cloud Firestore, Firebase Authentication, Firebase Admin SDK |
| External resources | YouTube Data API v3 |

## Repository structure

```text
Course-craft/
├── ai-engine/
│   ├── gemini.service.js
│   └── prompt.templates.js
├── backend/
│   ├── config/
│   ├── controllers/
│   ├── routes/
│   ├── services/
│   ├── .env.example
│   └── index.js
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── components/
│   │   ├── contexts/
│   │   ├── pages/
│   │   ├── services/
│   │   └── firebase.js
│   └── vite.config.js
├── shared/
│   └── data-schemas.json
├── video-engine/
│   ├── video_engine.py
│   ├── generated_scene.py
│   └── requirements.txt
├── .env.example
└── package.json
```

## Getting started

### Prerequisites

- Node.js 22.12+ and npm (recommended for Vite 7)
- Python 3.11 (recommended) and Manim system dependencies, including Cairo/Pango and FFmpeg where required
- LaTeX installation for scenes using mathematical typesetting
- Google Gemini API key
- Firebase project with Authentication and Firestore enabled
- YouTube Data API v3 enabled for resource recommendations

### 1. Clone and install

```bash
git clone https://github.com/mdshahid286/Course-craft.git
cd Course-craft
npm install
npm ci --prefix backend
npm ci --prefix frontend
python -m venv .venv
```

Activate the Python environment (PowerShell: `.venv\Scripts\Activate.ps1`; macOS/Linux: `source .venv/bin/activate`), then install the video dependencies:

```bash
python -m pip install -r video-engine/requirements.txt
```

See the [Manim installation guide](https://docs.manim.community/en/stable/installation.html) for platform-specific prerequisites.

### 2. Configure the backend

Copy `backend/.env.example` to `backend/.env` and supply your own values:

```dotenv
PORT=5000
GEMINI_API_KEY=your_api_key
GEMINI_MODEL=gemini-2.5-flash-lite
GEMINI_FALLBACK_MODELS=gemini-2.5-flash
GEMINI_MAX_RETRIES=2
COURSE_LESSON_CONCURRENCY=1
MAX_CONCURRENT_RENDERS=2
FIREBASE_CREDENTIALS=/absolute/path/to/service-account.json
```

The YouTube service currently uses `GEMINI_API_KEY` for YouTube requests too. The key must have access to the YouTube Data API for recommendations to work. A separate restricted key is a recommended improvement.

### 3. Configure the frontend

Create `frontend/.env.local` with the web app configuration from your Firebase project:

```dotenv
VITE_FIREBASE_API_KEY=your_firebase_web_api_key
VITE_FIREBASE_AUTH_DOMAIN=your-project.firebaseapp.com
VITE_FIREBASE_PROJECT_ID=your-project
VITE_FIREBASE_STORAGE_BUCKET=your-storage-bucket
VITE_FIREBASE_MESSAGING_SENDER_ID=your_sender_id
VITE_FIREBASE_APP_ID=your_app_id
VITE_API_URL=/api
```

Never commit service account credentials or Gemini API keys. Variables prefixed with `VITE_` are exposed to the browser; keep privileged AI credentials on the server.

### 4. Run locally

In two terminals from the repository root (activate the Python environment in the backend terminal):

```bash
npm run dev:backend
```

```bash
npm run dev:frontend
```

Open the URL printed by Vite (normally `http://localhost:5173`). The backend defaults to `http://localhost:5000`. Vite proxies `/api` and `/videos` to that port.

## API reference

All application endpoints below use the `/api` prefix, except `/health` and static video URLs.

| Method | Endpoint | Purpose |
| --- | --- | --- |
| GET | `/health` | Server health check |
| GET | `/api/ping` | API connectivity check |
| POST | `/api/course/create` | Generate a course |
| POST | `/api/course/save` | Persist a generated course |
| GET | `/api/course/list` | List courses |
| GET | `/api/course/:id` | Retrieve a course |
| GET | `/api/lesson/:id` | Generate lesson content from query parameters |
| POST | `/api/lesson/:id/quiz` | Generate a lesson quiz |
| POST | `/api/lesson/:id/video` | Start a lesson animation job |
| POST | `/api/video/generate` | Generate an animation from a topic |
| GET | `/api/video/status/:jobId` | Poll render status |
| POST | `/api/progress/update` | Record lesson completion |
| GET | `/videos/...` | Serve rendered video files |

### Example: generate a course

```bash
curl -X POST http://localhost:5000/api/course/create \
  -H 'Content-Type: application/json' \
  -d '{"topic":"Data Structures","difficulty":"Beginner","save":false}'
```

### Example: request an animation

```bash
curl -X POST http://localhost:5000/api/video/generate \
  -H 'Content-Type: application/json' \
  -d '{"topic":"Binary Search","async":true}'
```

Use the returned `jobId` to query `/api/video/status/:jobId`. When completed, the response can include a video URL.

## Development checks

```bash
npm run lint --prefix frontend
npm run build --prefix frontend
curl http://localhost:5000/health
curl http://localhost:5000/api/ping
```

These are suggested verification commands, not a claim that the current build has passed. API generation and rendering require configured dependencies and credentials.

## Current limitations and production readiness

- AI-generated educational material may contain errors and should be reviewed.
- Analytics and community screens use sample data.
- The in-memory storage fallback is not durable across server restarts.
- Protected frontend routes do not replace backend authorization. Add Firebase ID token verification and ownership checks before exposing user data publicly.
- The video pipeline executes AI-generated Python. Run it only in an isolated, least-privilege environment with resource limits and no access to secrets; sandboxing is essential before accepting untrusted requests.
- The render queue is process-local; production deployments need durable job orchestration and media storage.
- API quotas and rendering dependencies can affect generation availability.

## Roadmap

- Live learning analytics and persistent community interactions.
- Adaptive learning paths based on quiz performance.
- Secure, isolated animation workers and durable rendering queues.
- Content validation and improved assessment quality.
- Automated integration tests and deployment pipelines.

## Contributing

Open an [issue](https://github.com/mdshahid286/Course-craft/issues) to discuss a bug or feature, or submit a pull request with a focused change and verification steps.

## Author

**Mohammed Shahid K** · [GitHub](https://github.com/mdshahid286)

## License

No license file was found in the repository at the time of documentation. Contact the repository owner for reuse permissions.

---
<div align="center">

**CourseCraft — Learn it. Visualize it. Practice it.**

</div>
