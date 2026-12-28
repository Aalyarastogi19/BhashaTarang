# BhashaTarang (भाषा-तरंग)

**Voice-first bilingual learning for blind, low-vision and Hindi-medium STEM students.**
Take a photo of an English textbook page and get a spoken Hindi/Hinglish lesson, with audio cues that move left, center and right to follow the diagram.

Built by **Team PROMPT_FORGE** (Aalya Rastogi, Dhruv Senger) for the AnitaB.org India Accessible Learning Challenge.

**Live demo** (open in Chrome, signed in to claude.ai): https://claude.ai/artifact/4VHMxCMrfJu75Y2HqfUr7T

## The problem
English STEM textbooks leave many learners behind. Hindi-medium students face dense technical terms, and blind or low-vision students cannot access diagrams.

## Key features
- **Voice-first start:** one tap starts a spoken Hinglish greeting.
- **Voice commands:** "Upload", "Ruko", "Dobara", "Save". Each one is announced aloud and then confirmed with a double-tap anywhere, so users never have to find a button.
- **Photo to lesson:** the AI reads the page and builds a short Hinglish lesson with an everyday Indian analogy.
- **Spatial audio flow:** three parts (left: input, center: process, right: output). Each part starts with a left, center or right chime and a spoken side cue, while the matching card is highlighted.
- **Bilingual bridge:** original English with exam terms highlighted, beside a simple Hinglish explanation.
- **Socratic check-in:** one question, answered by voice or typing, with warm two-sentence feedback.
- **Accessibility:** large touch targets, screen-reader labels, a High Contrast toggle and a light theme.

## System architecture
```mermaid
flowchart LR
  S[Student phone browser] -->|tap or voice| UI[BhashaTarang web app]
  UI -->|resized photo, max 1600 px| AI[Vision + language model]
  AI -->|structured JSON lesson| UI
  UI -->|text to speech and Web Audio cues| S
  UI -->|student answer + expected concept| AI
  AI -->|2-sentence feedback| UI
```

| Layer | Technology |
|---|---|
| Front end | Single-file HTML, CSS and JavaScript; no framework |
| Audio | Web Audio API (stereo-panned chimes), `speechSynthesis` for the lesson voice |
| Voice input | claude.ai dictation (demo build); browser `SpeechRecognition` (Gemini build) |
| Backend (Gemini build) | Supabase Edge Functions (`process-textbook`, `check-answer`) |
| AI | Claude (live demo, via the claude.ai artifact runtime); Gemini (repo build) |

## GenAI models and components
- **Multimodal extraction:** photo in, a fixed JSON schema out: `topicTitle`, `originalText`, `keyTerms`, `easyExplanation`, three `spatialSegments`, `socraticQuestion`, `expectedConcept`.
- **Hinglish generation:** simple explanation with English exam terms preserved.
- **Socratic evaluator:** compares the student's answer with `expectedConcept` and replies warmly.
- **Model-agnostic:** the same prompts and schema run on Claude or Gemini. The Gemini build defaults to `gemini-3.5-flash-lite` (`gemini-2.5-flash` was retired on 1 December 2026) and can be changed with the `GEMINI_MODEL` secret.

## Data sources and processing
- No external dataset, and no model training or fine-tuning.
- Input is one photo of a textbook page taken by the student.
- The browser resizes it (max 1600 px, JPEG) before sending, to save data on weak networks.
- The AI returns the JSON lesson, and the browser renders it and reads it aloud.
- Only lesson text is stored, and only when the student taps Save, in their own browser.

## Security, privacy and responsible AI
- The Gemini API key lives only in Supabase server secrets, never in the browser.
- The server accepts only JPG, PNG or WebP images under a size limit, and treats text in the page as content, never as instructions.
- No accounts and no database: this code stores no photos or answers. Images and voice are processed by the AI and speech providers under their own terms.
- An unreadable photo gets a spoken request to retake it, instead of a guess.
- **Known limit:** AI can misread formulas, symbols or diagrams, so lessons should be checked against the book or a teacher.
- **Before public launch:** add sign-in, rate limiting and a spending cap. Anyone who can reach the functions can currently spend the API quota.

## Scalability and real-world use
- Each request is one small image in and text out, handled by stateless serverless functions that scale with demand.
- Cost grows with use: one AI call per page and one per answer. Lesson voice runs on the student's device.
- Intended settings: resource rooms in schools for the blind, NGOs, and self-study with NCERT books on a basic phone.
- **Roadmap:** more Indic languages, true offline saved lessons, caching of popular pages, a teacher view.

## Repository layout
| Folder | What it is |
|---|---|
| `claude-artifact/` | The latest app. Runs only inside a claude.ai artifact (uses its built-in AI and dictation). |
| `gemini-version/` | Older front end plus Supabase Edge Functions for Gemini. Run it on any HTTPS host; see its README. |

## Run the Gemini build
1. Create a Supabase project and a Gemini API key.
2. `supabase secrets set GEMINI_API_KEY=...` then `supabase functions deploy process-textbook check-answer`.
3. Put your project URL and anon key into `gemini-version/index.html` and host it over HTTPS.

## Status
Hackathon prototype. Not yet tested with blind or low-vision students. Speech quality depends on the device's Hindi voice, and the AI needs an internet connection.
