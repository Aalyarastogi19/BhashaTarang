# BhashaTarang (भाषा-तरंग)

Voice-first bilingual (Hindi/Hinglish) learning app for visually impaired, low-vision and vernacular-medium STEM students. Upload a photo of an English textbook page, listen to a simple Hindi/Hinglish explanation with left, center and right audio cues, read English and Hinglish side by side, and answer one check-in question.

**Live demo (needs a claude.ai sign-in, best in Chrome):** https://claude.ai/artifact/4VHMxCMrfJu75Y2HqfUr7T

## Two versions

| Folder | AI | Voice commands | Runs on |
|---|---|---|---|
| `claude-artifact/` | Claude, built into claude.ai | claude.ai dictation | Only inside a claude.ai artifact |
| `gemini-version/` | Gemini via Supabase Edge Functions | Needs adapting (older browser speech version) | Any HTTPS host, after setup |

The Gemini version is older: it lacks the latest greeting text and colors. Setup for it is in `gemini-version/README.md`.

## Features
- Voice commands: Upload, Ruko, Dobara, Save, each confirmed by a double-tap
- Spoken lesson in Hindi using the device voice
- High Contrast mode, large touch targets, screen-reader labels

## Status
Hackathon prototype. Not yet tested with real screen-reader users.
