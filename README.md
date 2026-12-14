# Shiksha AI — Complete Technical Summary 

> **Repository:** `Shiksha-AI`  
> **Target Audience:** Class 9 Students (NCERT Curriculum)  
> **Core Paradigm:** Offline-First, Hybrid Edge + Local-Server AI Tutoring Mobile Application  

---

## 1. Executive Summary (Project Overview)

**Shiksha AI** is a cross-platform, offline-first AI tutoring application built with **React Native (Expo SDK 54)**, **TypeScript**, **Node.js/Express**, **SQLite**, and **quantized on-device/local LLMs**. Designed specifically for Class 9 students following the NCERT curriculum, it provides personalized conversational tutoring, textbook/handwriting OCR scanning, step-by-step math problem solving, multilingual translation across 20 languages, voice input/output in 14 Indian and English locales, and local-first learning analytics (notes, flashcards, quizzes, streaks, and achievements).

The architecture supports **dual inference modes**:
1. **100% On-Device Offline Inference** via `llama.rn` (`llama.cpp` compiled with C++20 and OpenCL) running quantized GGUF models (`Qwen2.5-1.5B-Instruct Q4_K_M` / `Llama-3.2-1B-Instruct Q5_K_S`) downloaded from AWS S3 directly to device storage.
2. **Local/LAN Server Inference** via an Express.js backend orchestrating **Ollama** (`Qwen2.5-1.5B-Instruct`), **Tesseract.js** (`eng+hin` OCR), **SQLite WAL** analytics, and a **FastAPI + PyTorch** translation microservice (`facebook/nllb-200-distilled-600M`).

---


### Short Project Description (2–3 Lines)
> **Shiksha AI — Offline-First Multilingual AI Tutor** | *React Native (Expo), TypeScript, llama.rn, Node.js, Express, SQLite, Python (FastAPI, PyTorch)*  
> Engineered an offline-first mobile AI tutor for Class 9 NCERT students featuring on-device quantized LLM inference (`llama.cpp`), bilingual OCR scanning (`Tesseract.js`), symbolic math solving (`mathjs`), and a 3-tier multilingual translation pipeline (`ML Kit`, `NLLB-200`, cloud fallback).


#### Mobile & On-Device AI Engineering
- **Architected an offline-first mobile AI tutor** using **React Native (Expo SDK 54)**, **Expo Router**, and **TypeScript**, supporting seamless switching between on-device edge inference and local LAN backend execution.
- **Integrated on-device LLM inference** via `llama.rn` (`llama.cpp` with C++20 & OpenCL) to run quantized **GGUF models** (`Qwen2.5-1.5B-Instruct Q4_K_M`, 940 MB; `Llama-3.2-1B-Instruct Q5_K_S`, 800 MB) downloaded from **AWS S3** with `expo-file-system` and managed via **Expo SQLite**.
- **Implemented lifecycle-aware memory management** using React Native `AppState` listeners and a custom Android `largeHeap` Expo config plugin to automatically release native `LlamaContext` memory when backgrounded.

#### Backend, Microservices & AI Pipelines
- **Built a resilient Node.js + Express API** (`server.js`) with multi-endpoint URL fallback discovery (`fetchWithFallback`) and multi-stage **Ollama** inference retries (`/api/generate` → simplified prompt → `/api/chat` fallback) enforcing structured Class 9 NCERT tutoring responses.
- **Developed a bilingual OCR & document post-processing pipeline** combining `expo-camera`, `expo-image-manipulator` (custom crop box), and **Tesseract.js** (`eng+hin` trained data) with LLM-powered `correct`, `summarize`, `qa`, and `extract` workflows.
- **Engineered a 3-tier multilingual translation cascade** supporting 20 languages: on-device **Google ML Kit** (`@react-native-ml-kit/translate-text`) → **Python FastAPI + Hugging Face Transformers** microservice (`facebook/nllb-200-distilled-600M` on PyTorch) → `@vitalets/google-translate-api` cloud fallback.

#### Data, STEM & Accessibility Features
- **Implemented a deterministic Math Solver** (`mathjs`) that sanitizes Unicode math operators, extracts symbolic variables, evaluates arithmetic expressions, and solves single-variable linear equations with step-by-step explanations and LaTeX output.
- **Built an offline NCERT RAG preparation pipeline** in Python using `pdfplumber` and `sentence-transformers` (`all-MiniLM-L6-v2`) to clean, chapter-tag, chunk (150–250 words), and embed Class 9 Science textbooks for cosine-similarity retrieval.
- **Designed local-first persistence & gamified analytics** across **Expo SQLite** (`shiksha_ai.db`) and backend **Node.js `node:sqlite`** (WAL mode), tracking daily streaks, subject accuracy, XP points, achievements, study notes, flashcards, and quizzes.
- **Integrated multimodal voice accessibility** with a custom Android `NativeSpeechToText` bridge, Web Speech API fallback, and `expo-speech` Text-to-Speech supporting 14 Indian and English locales (`hi-IN`, `ta-IN`, `te-IN`, `mr-IN`, `bn-IN`, etc.).

---

## 3. Complete Tech Stack

| Layer | Technologies & Libraries |
| :--- | :--- |
| **Mobile / Frontend** | React Native `0.81.5`, React `19.1.0`, Expo SDK `~54.0.33`, Expo Router `~6.0.23`, TypeScript `^5.3.0`, `@expo/vector-icons`, `expo-linear-gradient`, `expo-blur`, `react-native-chart-kit`, `react-native-svg`, `react-native-webview` |
| **On-Device AI & Native** | `llama.rn` (`^0.11.2`, `llama.cpp` C++20 + OpenCL), `@react-native-ml-kit/translate-text` (`^0.5.0`), `expo-dev-client`, custom Expo Config Plugin (`withLargeHeap.js`), custom Android `NativeSpeechToText` native module |
| **Media, Camera & Speech** | `expo-camera`, `expo-image-picker`, `expo-image-manipulator`, `expo-speech` (TTS), `expo-file-system` |
| **Symbolic Math** | `mathjs` (`^15.1.0`) |
| **Frontend Storage** | `expo-sqlite` (`^16.0.10`, `shiksha_ai.db`), `@react-native-async-storage/async-storage` (`2.2.0`), `@react-native-community/netinfo` (`11.4.1`) |
| **Backend Server** | Node.js, Express (`^4.18.2`), CORS, dotenv, Axios (`^1.6.0`), `node:sqlite` (`DatabaseSync` with WAL mode) |
| **Backend AI & OCR** | Ollama (`hf.co/Qwen/Qwen2.5-1.5B-Instruct-GGUF:Q4_K_M`), Tesseract.js (`^5.1.0` backend / `^7.0.0` pkg) with local `eng.traineddata` & `hin.traineddata` |
| **Translation Microservice** | Python, FastAPI, Uvicorn, PyTorch, Hugging Face `transformers` (`facebook/nllb-200-distilled-600M`), `@vitalets/google-translate-api` (cloud fallback) |
| **RAG Data Pipeline** | Python, `pdfplumber`, `sentence-transformers` (`all-MiniLM-L6-v2`), NumPy |
| **Build & Deployment** | EAS Build (`eas.json` — development, preview APK, production), Android Gradle (`android/`), iOS (`ios/`), Metro bundler, Babel |

---

## 4. How the Project Works (Architecture & Data Flows)

### A. High-Level System Architecture

```text
┌──────────────────────────────────────────────────────────────────────────┐
│                     Expo React Native App (app/, src/)                   │
│                                                                          │
│  Screens: Tutor Chat │ Dashboard │ Notes │ Flashcards │ Quiz │ Settings  │
│           Model Manager │ Setup Choice │ History │ Progress │ Profile    │
│                                                                          │
│  ┌─────────────────────────┐   ┌──────────────────────────────────────┐  │
│  │   On-Device AI Layer    │   │      Local Persistence Layer         │  │
│  │ • llama.rn (GGUF LLMs)  │   │ • Expo SQLite (chats, progress,      │  │
│  │ • mathjs (Math Solver)  │   │   models, achievements, cached_resp) │  │
│  │ • ML Kit (Translation)  │   │ • AsyncStorage (prefs, profile)      │  │
│  │ • NativeSpeechToText    │   │ • SyncManager (local-only queue)     │  │
│  └────────────┬────────────┘   └──────────────────────────────────────┘  │
└───────────────┼──────────────────────────────────────────────────────────┘
                │ HTTP / Base64 JSON (Multi-URL Fallback Discovery)
                ▼
┌──────────────────────────────────────────────────────────────────────────┐
│                  Node.js + Express Backend (backend/server.js)           │
│                                                                          │
│  • POST /tutor            ──► Ollama (Qwen2.5-1.5B-Instruct)             │
│  • POST /process-document ──► Ollama (correct, summarize, qa, extract)   │
│  • POST /ocr              ──► Tesseract.js Worker (eng + hin)            │
│  • POST /translate        ──► FastAPI NLLB-200 ──► Google Translate API  │
│  • GET  /dashboard/:id    ──► node:sqlite (WAL) Analytics & Streaks      │
└──────────────────────────────────────────────────────────────────────────┘
                │
                ▼
┌──────────────────────────────────────────────────────────────────────────┐
│              Python Microservice & Offline RAG Data Pipeline             │
│  • backend/translator_service.py (FastAPI + facebook/nllb-200-600M)      │
│  • context_data/ (pdfplumber + all-MiniLM-L6-v2 → science_embeddings)    │
└──────────────────────────────────────────────────────────────────────────┘
```

### B. End-to-End Workflows

#### 1. Hybrid AI Tutoring Flow (`tutor.tsx` → `api.ts` / `offlineTutor.ts`)
1. **Input Capture:** Student types a question, selects a quick-topic chip, speaks via `SpeechToTextService` (Android native bridge or Web Speech API), or scans a textbook page.
2. **Pre-Processing & Routing:**
   - **Language Detection (`mlKitTranslation.ts`):** `detectLanguageRequest()` parses directives like *"in Hindi"* or *"translate to Tamil"* and strips the directive from the core prompt.
   - **Math Check (`mathSolver.ts`):** `detectMathExpression()` identifies arithmetic or algebraic equations and can solve them deterministically on-device via `mathjs`.
3. **Inference Execution:**
   - **Offline Mode (`offlineTutor.ts` + `nativeLlama.ts`):** Checks `llamaBridge.isAvailable()` and loads the active GGUF model path from `modelDownloadService.ts`. Initializes `LlamaContext` (`n_ctx: 1024`, `use_mlock: true`, `n_gpu_layers: 0`) and streams tokens. If no native model is loaded, falls back to a structured compact reasoning helper.
   - **Online/Local-Server Mode (`api.ts`):** Calls `POST /tutor` using `fetchWithFallback()` across candidate URLs (`EXPO_PUBLIC_API_URL`, Expo `hostUri`, `10.0.2.2:3000` for Android emulator, `localhost:3000`, and Vercel fallback).
   - **Backend Ollama Resilience (`server.js`):** Injects a Class 9 NCERT system prompt enforcing `"Simple Answer:"`, `"Steps:"`, and `"Final Answer:"` with plain-text math. If `/api/generate` fails or returns empty, it retries with a compact prompt and then falls back to `/api/chat`.
4. **Post-Processing & Persistence:**
   - If a target language was requested, `translateAssistantResponse()` translates the output.
   - The conversation is saved to **Expo SQLite** (`chats`, `messages`) and `recordQuestionAsked()` updates local progress, achievements, and backend `tutor_events`.

#### 2. On-Device Model Management (`model-manager.tsx` & `modelDownloadService.ts`)
- Preset GGUF models hosted on AWS S3 (`ap-south-1`):
  - `qwen-2.5-1.5b-q4`: **Qwen 2.5 (1.5B) - Q4_K_M** (~940 MB, default)
  - `llama-3.2-1b-q5`: **Llama 3.2 (1B) - Q5_K_S** (~800 MB, fast)
- Models are downloaded directly to the device filesystem via `expo-file-system` and tracked in the `models` SQLite table (`status`, `localPath`, `isDefault`).
- `app/_layout.tsx` monitors `AppState`; when the app moves to `background`, `llamaBridge.stop()` releases the native `LlamaContext` to prevent OOM crashes.

#### 3. Bilingual OCR & Document Processing Pipeline (`ocrService.ts` + `server.js`)
1. User captures an image via `expo-camera` or picks from gallery (`expo-image-picker`), then optionally crops it using `expo-image-manipulator`.
2. `OCRService.extractTextFromImage()` checks an in-memory cache (`localOCRCache`), converts the image to Base64, and sends it to `POST /ocr`.
3. Backend initializes a singleton **Tesseract.js** worker loaded with local `eng.traineddata` and `hin.traineddata` (`eng+hin`) and returns extracted text, word count, and confidence score.
4. Extracted text can be sent to `POST /process-document` with tasks `correct` (fix OCR typos), `summarize`, `qa` (document-grounded QA), or `extract` (structured JSON concepts/dates).

#### 4. 3-Tier Multilingual Translation Cascade (`mlKitTranslation.ts` + `server.js` + `translator_service.py`)
Supports **20 languages** (10 Indian: Hindi, Marathi, Bengali, Tamil, Telugu, Kannada, Malayalam, Gujarati, Punjabi, Urdu; 10 International: Spanish, French, German, Arabic, Portuguese, Italian, Russian, Japanese, Korean, Chinese):
1. **Tier 1 (On-Device):** `@react-native-ml-kit/translate-text` downloads/runs offline translation models directly on the phone.
2. **Tier 2 (Local Microservice):** Backend `POST /translate` calls `translator_service.py` (FastAPI on port `3001`) running `facebook/nllb-200-distilled-600M` via Hugging Face `transformers` + PyTorch (auto-selects CUDA GPU or CPU).
3. **Tier 3 (Cloud Fallback):** If the microservice is unreachable, `server.js` maps NLLB codes (`hin_Deva`) to ISO codes (`hi`) and uses `@vitalets/google-translate-api`.

#### 5. Symbolic Math Solver (`mathSolver.ts`)
- Sanitizes Unicode symbols (`×`, `÷`, `π`, `√`, em-dashes) into `mathjs`-compatible syntax.
- Parses expressions into an AST (`math.parse`), extracts non-constant symbols, evaluates numeric expressions, and solves single-variable linear equations `f(x) = a*x + b = 0` by sampling `f(0)` and `f(1)` to compute `-b / a`, returning both plain text and LaTeX (`$$x = ...$$`).

#### 6. NCERT RAG Data Preparation (`context_data/`)
- `extract_chunks.py`: Uses `pdfplumber` to extract text from `science_book.pdf` (NCERT Class 9 Science, 15 chapters), strips page numbers/headers, detects chapter headings, and splits text into 150–250 word chunks (`data/science_chunks.json`).
- `generate_embeddings.py`: Encodes chunks in batches of 64 using `sentence-transformers` (`all-MiniLM-L6-v2`, 22 MB) and outputs `data/science_embeddings.json` with a NumPy cosine-similarity query demo.

---

## 5. Database Architecture

### Frontend: Expo SQLite (`shiksha_ai.db` in `src/core/database/init.ts`)
- `users`: `id`, `name`, `grade`, `createdAt`
- `chats`: `id`, `userId`, `title`, `subject`, `messageCount`, `createdAt`, `updatedAt`, `synced`
- `messages`: `id`, `chatId`, `role`, `content`, `modelUsed`, `tokens`, `timestamp`, `synced`
- `progress`: `id`, `userId`, `subject`, `questionsAsked`, `correctAnswers`, `accuracy`, `timeSpent`, `difficulty`, `streak`, `lastAccessed`, `synced`
- `achievements`: `id`, `userId`, `achievementType`, `progress`, `target`, `unlockedAt`, `synced`
- `settings`: `id`, `userId`, `offlineMode`, `dailyGoal`, `soundEnabled`, `notificationsEnabled`, `selectedSubjects`
- `cached_responses`: `id`, `question`, `answer`, `subject`, `modelUsed`, `createdAt`
- `sync_queue`: `id`, `table_name`, `operation`, `record_id`, `payload`, `synced`
- `app_meta`: `key`, `value`
- `models`: `id`, `name`, `localPath`, `remoteUrl`, `size`, `status`, `isDefault`, `type`, `ollamaModel`, `createdAt`

### Backend: Node.js `node:sqlite` (`shiksha_ai_backend.db` in `backend/db/database.js`)
- Uses `PRAGMA journal_mode = WAL;` for concurrent read/write performance.
- `users`: `id`, `name`, `grade`, `created_at`
- `tutor_events`: `id`, `user_id`, `subject`, `question`, `response_time_ms`, `created_at` (indexed on `user_id` and `created_at`).
- Computes real-time daily streaks, 7-day activity histograms, subject breakdown, accuracy estimates, XP points (`totalQuestions * 10 + streak * 20`), and rank tiers.

---

## 6. Backend API Endpoints (`backend/server.js`)

| Method | Endpoint | Purpose |
| :--- | :--- | :--- |
| `GET` | `/` | Health check returning server status, Ollama connection state, active AI model, and SQLite DB health. |
| `GET` | `/dashboard/:userId` | Aggregates `tutor_events` into streaks, weekly question counts, subject mastery, XP points, and rank. |
| `POST` | `/tutor` | Generates Class 9 NCERT-tailored answers via Ollama with multi-stage retry/fallback and logs event metrics. |
| `POST` | `/process-document` | Runs LLM post-processing (`correct`, `summarize`, `qa`, `extract`) on OCR-extracted or raw text. |
| `POST` | `/ocr` | Accepts Base64 images (up to 50 MB payload), runs Tesseract.js (`eng+hin`), returns text & confidence. |
| `POST` | `/translate` | Translates text via local FastAPI NLLB-200 service with `@vitalets/google-translate-api` fallback. |

---

## 7. Project Directory Structure

```text
Shiksha-AI/
├── app/                          # Expo Router file-based navigation
│   ├── _layout.tsx               # Root stack, AppState LLM unloading, NetInfo hooks
│   ├── index.tsx                 # Entry route / initial redirect
│   ├── setup-choice.tsx          # Online vs. Offline AI setup wizard
│   ├── model-manager.tsx         # GGUF model download & selection UI
│   └── (tabs)/                   # Main bottom-tab screens
│       ├── _layout.tsx           # Tab navigator configuration
│       ├── tutor.tsx             # AI chat, camera/OCR, math solver, voice input
│       ├── dashboard.tsx         # Learning overview, streaks, daily goals
│       ├── notes.tsx             # Class 9 Science chapter notes
│       ├── flashcards.tsx        # Interactive chapter flashcards
│       ├── quiz.tsx              # Chapter-wise quizzes & scoring
│       ├── progress.tsx          # Charts & subject mastery analytics
│       ├── history.tsx           # Saved chat history
│       ├── profile.tsx           # Student profile & achievements
│       └── settings.tsx          # Offline mode, language, theme settings
├── src/
│   ├── core/
│   │   └── database/             # SQLite schema, migrations (init.ts) & SyncManager (sync.ts)
│   ├── features/
│   │   ├── ai/services/          # api.ts, nativeLlama.ts, offlineTutor.ts, modelDownloadService.ts,
│   │   │                         # ocrService.ts, mathSolver.ts, mlKitTranslation.ts, speechToText.ts
│   │   ├── auth/                 # AuthScreen.tsx
│   │   ├── chat/                 # ChatBubble.tsx, chatStore.ts
│   │   ├── content/data/         # class9Science.ts, class9ScienceNotes.ts, class9ScienceQuiz.ts, studyProgress.ts
│   │   ├── onboarding/           # WelcomeSplash.tsx, SpotlightTutorial.tsx, SVG illustrations
│   │   ├── progress/services/    # dashboardService.ts, activityTracker.ts, achievementService.ts
│   │   └── user/storage/         # authStore.ts, profileStore.ts, settingsStore.ts
│   └── shared/                   # appTheme.tsx (Light/Dark), designSystem.ts
├── backend/
│   ├── server.js                 # Express API (Ollama, Tesseract OCR, Translation, Dashboard)
│   ├── translator_service.py     # FastAPI + NLLB-200-distilled-600M microservice
│   ├── db/database.js            # node:sqlite WAL database & analytics queries
│   ├── eng.traineddata           # Tesseract English language data
│   └── hin.traineddata           # Tesseract Hindi language data
├── context_data/
│   ├── extract_chunks.py         # NCERT PDF → chapter-tagged JSON chunks (pdfplumber)
│   ├── generate_embeddings.py    # Chunks → 384-d embeddings (all-MiniLM-L6-v2)
│   ├── class_nine_sci.py         # End-to-end local RAG prototype
│   └── data/science/             # Extracted text chunks & JSON datasets
├── scripts/
│   └── withLargeHeap.js          # Expo config plugin enabling android:largeHeap for LLM RAM
├── android/ & ios/               # Native mobile build projects
├── docs/                         # Architecture, features, getting started & legacy docs
├── app.json / eas.json           # Expo & EAS Build configuration
└── package.json                  # Frontend dependencies & scripts
```

---

## 8. Key Engineering Highlights (For Technical Interviews)

1. **Why Hybrid Edge + Local Server?** Low-end Android devices may struggle with 1B+ parameter LLMs, while rural/offline environments lack reliable internet. Shiksha AI solves both by allowing users to run quantized GGUF models directly on-device via `llama.rn` (with `android:largeHeap="true"` and automatic `AppState` context unloading) OR connect to a local-network Ollama server.
2. **Resilient Networking (`fetchWithFallback`):** Mobile development across emulators (`10.0.2.2`), physical devices on LAN (`hostUri`), and cloud endpoints often breaks due to hardcoded URLs. `api.ts` dynamically builds an ordered candidate list and automatically fails over on 404/5xx/network errors.
3. **Graceful Degradation Everywhere:**
   - **LLM:** `Ollama /api/generate` → compact retry → `Ollama /api/chat` → `nativeLlama` → compact local study helper.
   - **Translation:** `ML Kit` (on-device) → `NLLB-200` (local Python microservice) → `Google Translate API` (cloud) → original text.
   - **Speech:** Android `NativeSpeechToText` → Web Speech API.
4. **Prompt Engineering for Small Models:** Small 1B–1.5B models tend to hallucinate or ramble. `server.js` and `offlineTutor.ts` enforce strict output scaffolding (`Simple Answer:`, `Steps:`, `Final Answer:`) and plain-text math formatting for Class 9 readability.
