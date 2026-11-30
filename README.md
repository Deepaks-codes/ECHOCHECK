# ECHOCHECK
### Don't just hear what people say. Make sure you heard it right.

**An AI-powered, voice-first verification system that catches uncertain speech details and confirms them with the user before they become mistakes.**

> Speak. Verify. Trust.

---

## About ECHOCHECK

Voice technology is making digital services easier to access. But speech recognition is not always reliable.

A person's name, address, phone number, date, time, or location can be misunderstood because of regional accents, background noise, pronunciation differences, and multilingual speech.

Most speech-to-text tools focus on converting speech into text. They often leave users responsible for finding important mistakes themselves.

**ECHOCHECK adds an intelligent verification layer between speech recognition and the final result.**

It identifies important details, detects potential recognition errors, asks focused clarification questions, and allows users to confirm or correct information through voice or text.

The goal is simple: make everyday voice interactions more dependable.

## The Problem

Imagine someone says:

"I'm sending the parcel to 24, Vasantha Nagar, Coimbatore."

A speech recognition system might interpret the locality as "Vasanth Nagar."

The transcription may look perfectly readable, but an important detail has changed.

For people who depend on voice input, especially regional-language speakers and first-time smartphone users, these small errors can create real-world problems.

### Why existing approaches are not enough

- Speech-to-text tools primarily focus on transcription.
- Important details can be incorrect even when a sentence looks natural.
- Regional accents and code-switching can make recognition more difficult.
- Users may not notice mistakes in names, numbers, or addresses.
- Repeating the entire sentence is inconvenient when only one detail is uncertain.

## Our Solution

ECHOCHECK focuses on **critical-detail verification rather than transcription alone**.

It analyzes recognized speech, identifies important information, detects potentially uncertain details, and asks users to clarify only what needs attention.

### How It Works

1. **Speak:** The user provides a voice message.
2. **Transcribe:** Speech recognition converts the audio into text.
3. **Extract:** AI identifies important details such as names, addresses, dates, times, and numbers.
4. **Analyze:** The system evaluates uncertainty using available recognition signals and contextual checks.
5. **Clarify:** ECHOCHECK asks a focused question about a potentially incorrect detail.
6. **Confirm:** The user confirms or corrects the information.
7. **Generate:** The system produces structured, user-confirmed information.

## Key Features

- **Voice-First Interaction:** Complete the verification process using speech, with text as an alternative.
- **Critical Detail Extraction:** Identify names, addresses, locations, dates, times, quantities, and reference numbers.
- **Uncertainty Detection:** Highlight details that may have been incorrectly recognized.
- **Smart Clarification:** Ask targeted questions instead of making users repeat the entire message.
- **User Confirmation:** Clearly distinguish confirmed, corrected, and unresolved information.
- **Multilingual Focus:** Designed initially around Tamil, English, and Tanglish.
- **Structured Output:** Convert confirmed information into organized, usable data.

## Example Scenario

**User says:**

"Deliver my parcel to 24, Vasantha Nagar, Coimbatore."

**Speech recognition output:**

"Deliver my parcel to 24, Vasanth Nagar, Coimbatore."

**ECHOCHECK detects:**

The locality name may need confirmation.

**ECHOCHECK asks:**

"Did you say Vasanth Nagar or Vasantha Nagar?"

**User confirms:**

"Vasantha Nagar."

**Final result:**

- House number: 24
- Locality: Vasantha Nagar
- City: Coimbatore
- Verification status: User confirmed

*This example illustrates the workflow. ECHOCHECK asks the user rather than assuming which spelling is correct.*

## Target Users

- Older adults who prefer speaking over typing.
- First-time smartphone users.
- People who find text-based interfaces difficult.
- Regional-language speakers.
- Users who frequently rely on voice input.
- People interacting with digital services in noisy environments.

## Technology Stack

| Component | Technology |
|---|---|
| Frontend | React.js, Vite |
| UI Styling | Tailwind CSS |
| Backend | Python, FastAPI |
| Speech Recognition | Whisper or a suitable multilingual ASR model |
| AI / NLP | NLP models and LLM-based structured extraction |
| Database | Supabase / Firebase |
| Voice Output | Text-to-Speech |
| Deployment | Vercel / Render |

*The final stack may change as the prototype develops. Recognition confidence and alternative hypotheses depend on the selected speech recognition model.*

## System Architecture

```mermaid
flowchart TD
    A[User Voice Input] --> B[Speech Recognition]
    B --> C[Transcribed Text]
    C --> D[Critical Detail Extraction]
    D --> E[Uncertainty Analysis]
    E --> F{Needs Clarification?}
    F -->|Yes| G[Ask Targeted Question]
    G --> H[User Confirms or Corrects]
    H --> I[Structured Verified Output]
    F -->|No| J[User Review]
    J --> I
```

## Verification Status

ECHOCHECK distinguishes between different stages of verification:

| Status | Meaning |
|---|---|
| Pending | Awaiting review |
| Needs Review | A detail may be uncertain |
| Asked User | Clarification requested |
| User Confirmed | User confirmed the recognized detail |
| User Corrected | User supplied a correction |
| Unresolved | The detail remains unclear |

**Important:** User confirmation means the user approved the information. It does not mean the information has been independently verified against an external source.

## Getting Started

### Prerequisites

- Node.js
- Python 3.10+
- npm
- Git
- API credentials for the selected AI and speech recognition services, if required

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR-USERNAME/ECHOCHECK.git
cd ECHOCHECK
```

### 2. Set Up the Backend

```bash
cd backend

python -m venv venv
```

Activate the virtual environment:

**Windows**
```bash
venv\Scripts\activate
```

**Linux / macOS**
```bash
source venv/bin/activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Start the backend:

```bash
uvicorn app.main:app --reload
```

### 3. Set Up the Frontend

Open another terminal:

```bash
cd frontend
npm install
npm run dev
```

Open the local development URL displayed by Vite.

*These commands assume the repository uses the suggested `frontend` and `backend` folder structure. Adjust them to match the actual project files.*

## Project Structure

```text
ECHOCHECK/
│
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── services/
│   │   └── App.jsx
│   └── package.json
│
├── backend/
│   ├── app/
│   │   ├── main.py
│   │   ├── routes/
│   │   ├── services/
│   │   └── models/
│   └── requirements.txt
│
├── README.md
└── .gitignore
```

## Privacy and Responsible AI

ECHOCHECK is designed with user control and privacy in mind.

- Request permission before recording.
- Make recording status visible.
- Avoid storing raw audio unless necessary and explicitly disclosed.
- Allow users to review and correct extracted information.
- Provide a way to delete stored session data.
- Protect API credentials and sensitive information.
- Never silently guess uncertain information.
- Do not automatically submit consequential actions using unconfirmed details.

## Current Development Status

**Project Stage:** Hackathon Prototype

Planned development milestones:

- [ ] Voice input and transcription
- [ ] Tamil, English, and Tanglish support
- [ ] Critical detail extraction
- [ ] Uncertainty detection
- [ ] Targeted clarification questions
- [ ] Voice-based confirmation
- [ ] Structured verified output
- [ ] Testing with real-world speech samples
- [ ] Performance evaluation

## Future Scope

- Support for more Indian languages and regional dialects.
- Personal vocabulary for names and local place names.
- Better handling of noisy environments.
- On-device processing where supported.
- Integration with everyday digital services.
- Improved accessibility for users with different levels of digital experience.

## Impact

ECHOCHECK aims to make voice-driven digital interactions more reliable by addressing a problem that often goes unnoticed: **a system can recognize most of a sentence correctly and still misunderstand the one detail that matters most.**

By making uncertainty visible and giving users control over corrections, ECHOCHECK works toward a more inclusive and dependable voice-first digital experience.

---

## Hackathon Track

**India Runs on Voice — Everyday Access**

## Project Identity

**ECHOCHECK**

*Don't just hear what people say. Make sure you heard it right.*

**Speak. Verify. Trust.**

---

*Built as a hackathon project focused on making everyday digital interactions more accessible and reliable through voice AI.*
