<p align="center">
  <img src=".github/assets/luma-hero.svg" alt="LUMA AI — Multimodal accessibility platform" width="100%" />
</p>

Multimodal accessibility web application supporting voice-guided forms, Indian Sign Language (ISL) gesture recognition, hands-free head-tracking navigation, plain-language document simplification, and multilingual interaction in English (`en`), Hindi (`hi`), and Marathi (`mr`).

## Features

- **Indian Sign Language (`SignLanguageView`)**: Webcam-based real-time ISL gesture detection (`HandGestureDetector`), spoken output via Web Speech API, emergency SOS alert trigger, and a 12-sign ISL reference dictionary.
- **Hands-Free Gaze Navigation (`HandsFreeGazeView`)**: Webcam head-pose cursor steering (`FaceHeadTracker`), configurable sensitivity (`0.8x`–`3.5x`) and dwell-time auto-click (default `1.5s`), recalibration, mouse simulation fallback, and an on-screen keyboard with speech playback.
- **Voice-Guided Form Assistant (`VoiceFormAssistant`)**: Step-by-step voice and text form filling (`Full Name`, `Date of Birth`, `Mobile Number`, `City & District`) with spoken prompts, Web Speech recognition, Web Audio input reactivity, EN/HI/MR spoken-number parsing, and field validation.
- **Document Simplifier (`DocumentSimplifierView`)**: Converts government, medical, and legal notices into plain-language summaries, action items, deadlines, and warnings in English, Hindi, or Marathi.
- **Accessibility & Comfort Controls (`AccessibilitySheet`)**: Text scaling (`100%`, `125%`, `150%`, `175%`), high-contrast mode, reduced-motion controls, language switcher (`en`, `hi`, `mr`) persisted in `localStorage`, explicit camera/mic consent prompts, and a floating Emergency SOS button.
- **Showcase Sandbox (`ShowcaseSandboxView`)**: Interactive walkthrough of 9 LUMA core states (`IDLE`, `LISTENING`, `VISION`, `SIGN`, `THINKING`, `RESOLVE`, `TRANSLATE`, `FORM_ASSIST`, `ALERT`).
- **Additional Included Modules**: `VisualNarratorView` (scene, medicine, and `tesseract.js` OCR narration) and `SchemeAssistantView` (welfare scheme eligibility lookup) are present in `src/components/experiences/` with matching backend routes.

## System Flow

<p align="center">
  <img src=".github/assets/luma-pipeline.svg" alt="LUMA AI multimodal processing pipeline" width="100%" />
</p>

## Tech Stack

- **Frontend**: React 19, TypeScript, Vite 8, Tailwind CSS 4, Framer Motion, Lucide React
- **Browser Vision, OCR & Speech**: `@mediapipe/tasks-vision`, canvas-based `FaceHeadTracker` and `HandGestureDetector`, `tesseract.js`, Web Speech API (`SpeechRecognition` / `speechSynthesis`), Web Audio API (`AnalyserNode`)
- **Backend**: Node.js, Express 5, `tsx`, `cors`, `dotenv`
- **Optional Vision LLM**: Google Gemini (`gemini-1.5-flash`) via `GEMINI_API_KEY` (falls back to deterministic multilingual responses when unset)

## Project Structure

```text
├── .github/assets/                # Animated SVG banners for documentation
├── public/                        # Static assets (logo, favicon, icons, background)
├── server/
│   └── index.ts                   # Express API server (default port 3001)
├── src/
│   ├── components/
│   │   ├── core/                  # LumaCore orb, intro splash, GazeCursor, FocusThread
│   │   ├── experiences/           # Feature views and onboarding modal
│   │   ├── navigation/            # Navbar, AccessibilitySheet, ConsentModal, Emergency SOS
│   │   └── ui/                    # MotionFooter
│   ├── context/
│   │   └── LumaStateContext.tsx   # Global state, localStorage preferences, consent, speech
│   ├── locales/
│   │   └── translations.ts        # English, Hindi, and Marathi UI strings
│   ├── types/
│   │   └── luma.ts                # Core TypeScript types
│   ├── utils/                     # Head tracker, gesture detector, OCR, camera, speech, audio
│   ├── App.tsx                    # Root layout, module routing, keyboard shortcuts
│   └── main.tsx                   # React entry point
├── index.html
├── package.json
└── vite.config.ts                 # Vite dev server and /api proxy to localhost:3001
```

## Setup & Run

### Prerequisites

- Node.js 18+ and npm
- Browser with webcam and microphone permissions (for sign, gaze, and voice modules)

### Installation

```bash
git clone https://github.com/Tanmay-Deore/New-LUMA-AI.git
cd New-LUMA-AI
npm install
```

### Environment Variables (Optional)

Create a `.env` file in the project root if you want live Gemini vision narration or a custom backend port:

| Variable | Purpose | Default |
|---|---|---|
| `GEMINI_API_KEY` | Enables live `gemini-1.5-flash` responses on `POST /api/vision/narrate` | Unset (uses deterministic fallback) |
| `PORT` | Express backend server port | `3001` |

### Scripts

| Command | Description |
|---|---|
| `npm run dev` | Starts Express backend (`:3001`) and Vite frontend (`:5173`) concurrently |
| `npm run dev:client` | Starts Vite frontend only |
| `npm run dev:server` | Starts Express backend only (`tsx server/index.ts`) |
| `npm run build` | Type-checks (`tsc -b`) and builds production bundle (`vite build`) |
| `npm run lint` | Runs `oxlint` |
| `npm run preview` | Previews production build |

## API Endpoints

During development, Vite proxies `/api/*` requests to `http://localhost:3001` (`vite.config.ts`):

- `GET /api/health` — Returns service status, supported languages (`en`, `hi`, `mr`), and feature identifiers.
- `POST /api/vision/narrate` — Accepts `{ mode, image, prompt, language }` (`scene`, `medicine`, `ocr`); calls `gemini-1.5-flash` when `GEMINI_API_KEY` is set or returns deterministic fallback output.
- `POST /api/documents/simplify` — Accepts `{ text, title, language }` and returns plain-language fields (`whatIsThis`, `whatItSays`, `actionRequired`, `importantDates`, `warningsAndNotes`, `simplifiedSummary`).
- `POST /api/schemes/evaluate` — Evaluates disability welfare schemes (`ADIP`, `Niramaya`, `UDID`, `Divyangjan Swavalamban`) in `en`, `hi`, and `mr`.
- `POST /api/translate` — Translates supported sample phrases across `en`, `hi`, and `mr`.
- `GET /api/sign/dictionary` — Returns ISL gesture dictionary entries.

## Keyboard Shortcuts

- `Alt + H` — Home
- `Alt + S` — Sign Language
- `Alt + G` — Hands-Free Gaze
- `Alt + V` — Voice Forms
- `Alt + D` — Document Simplifier
- `Alt + A` or `?` — Toggle Accessibility Sheet
- `Alt + L` — Cycle language (`en` -> `hi` -> `mr`)
