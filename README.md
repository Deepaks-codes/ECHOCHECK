# ECHOCHECK
Voice. Verify. Trust.

A self-contained browser prototype of the ECHOCHECK verification workflow. Open index.html for manual input or serve over HTTPS/localhost for microphone features. Chrome/Edge are recommended; browser speech recognition and Tamil voices depend on platform support and connectivity. No API key is required by the application.

## Run
Open index.html directly, or run `python -m http.server 8000` from this folder and visit http://localhost:8000. For Vercel, import the folder as a static project (no build command). This prototype does not deploy itself.

## Docker
From this folder, start the complete keyless prototype:

```sh
docker compose up --build
```

Open http://localhost:3000. No `.env` file or API key is required.

## Test
Start verification, choose a language, speak or type an instruction, analyze, review each extracted detail, confirm/correct or mark unresolved, finish, export and reopen history. The explicitly labeled example uses illustrative recognition alternatives, not live ASR output. Evaluation counters exclude that example.

## Implementation boundaries
Browser Web Speech API, MediaRecorder, speech synthesis, deterministic multilingual-pattern extraction and heuristic priority scoring. Tanglish uses Tamil recognition with manual editing; no dedicated code-switching model or transliteration. Browser confidence is utterance-level when provided. Alternatives are compared conservatively by field type. Extraction is limited to supported patterns; it does not guarantee all important details are found. Audio replay is temporary and not word-aligned. LocalStorage saves sessions and optional vocabulary notes; vocabulary is not connected to ASR adaptation. No FastAPI, Whisper, LLM, cloud database or direct Wispr Flow integration is configured. User confirmation does not constitute independent validation. No real evaluation dataset or benchmark results are supplied. Browser/provider speech processing can use remote servers. No raw audio is persisted by the app. Do not use sensitive data in the prototype without assessing the speech provider's privacy practices.

## Palette
Charcoal #202124, Crimson #B7193F, White #FFFFFF; opacity variants only. No emoji or third-party assets.
