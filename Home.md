<html>
<body>
<!--StartFragment--><html><head></head><body><h1>AI Meeting Summarizer &amp; Action Intelligence Platform</h1>
<p><strong>Term Project Blueprint &amp; Engineering Roadmap</strong>
4-Member Team Architecture, Role Allocation, Core Upgrades &amp; 4-Week Execution Plan</p>
<h2>Contents</h2>
<ol>
<li><a href="https://claude.ai/chat/771ea20f-61cb-46e9-aeae-472064721fb5#1-project-overview--objectives">Project Overview &amp; Objectives</a></li>
<li><a href="https://claude.ai/chat/771ea20f-61cb-46e9-aeae-472064721fb5#2-end-to-end-system-architecture">End-to-End System Architecture</a></li>
<li><a href="https://claude.ai/chat/771ea20f-61cb-46e9-aeae-472064721fb5#3-team-role-division-4-members">Team Role Division</a></li>
<li><a href="https://claude.ai/chat/771ea20f-61cb-46e9-aeae-472064721fb5#4-core--upgraded-feature-specifications">Core &amp; Upgraded Feature Specifications</a></li>
<li><a href="https://claude.ai/chat/771ea20f-61cb-46e9-aeae-472064721fb5#5-4-week-term-project-execution-timeline">4-Week Execution Timeline</a></li>
<li><a href="https://claude.ai/chat/771ea20f-61cb-46e9-aeae-472064721fb5#6-recommended-repository-structure">Recommended Repository Structure</a></li>
</ol>
<hr>
<h2>1. Project Overview &amp; Objectives</h2>
<p>The <strong>AI Meeting Summarizer</strong> is an end-to-end multimodal web application designed to convert raw multi-speaker meeting recordings into structured Minutes of Meeting (MoM), speaker-attributed transcripts, and searchable organizational memory. Built for a 4-person engineering team, the architecture replaces brittle multi-model speech pipelines with native multimodal audio processing using the Google GenAI SDK (<code>google-genai</code>), FastAPI, ChromaDB, and React.</p>
<blockquote>
<p><strong>Key Technical Upgrade Over Standard Summarizers</strong>
Instead of running separate local speech-to-text models and unstructured text prompts, this system leverages native multimodal audio understanding for simultaneous transcription, speaker diarization, code-switching support, and schema-enforced JSON extraction, paired with a vector database for cross-meeting Q&amp;A.</p>
</blockquote>
<h2>2. End-to-End System Architecture</h2>
<p>The application is structured into four decoupled processing stages so all four team members can develop, test, and integrate their modules concurrently without blocking one another.</p>

Stage | Component | Data Flow & Technical Function
-- | -- | --
Stage 1 | Client Capture & Upload | React frontend accepts recorded audio files (.mp3, .wav, .m4a) or browser microphone recordings and sends them to the REST backend.
Stage 2 | Audio & Diarization Engine | FastAPI uploads audio via the GenAI Files API, segments long recordings with FFmpeg, and generates speaker-labeled transcripts (Speaker 1, Speaker 2) with MM:SS timestamps.
Stage 3 | Structured Intelligence | Pydantic schemas enforce strict JSON extraction for the executive summary, final decisions, assigned action items (owner + deadline), and meeting sentiment.
Stage 4 | Storage & Cross-Meeting RAG | Meeting records are persisted in SQLite while transcript chunks are embedded into ChromaDB, enabling natural-language search across historical meetings.

</body></html><!--EndFragment-->
</body>
</html># AI Meeting Summarizer & Action Intelligence Platform

**Term Project Blueprint & Engineering Roadmap**
4-Member Team Architecture, Role Allocation, Core Upgrades & 4-Week Execution Plan

## Contents

1. [[Project Overview & Objectives](https://claude.ai/chat/771ea20f-61cb-46e9-aeae-472064721fb5#1-project-overview--objectives)](#1-project-overview--objectives)
2. [[End-to-End System Architecture](https://claude.ai/chat/771ea20f-61cb-46e9-aeae-472064721fb5#2-end-to-end-system-architecture)](#2-end-to-end-system-architecture)
3. [[Team Role Division](https://claude.ai/chat/771ea20f-61cb-46e9-aeae-472064721fb5#3-team-role-division-4-members)](#3-team-role-division-4-members)
4. [[Core & Upgraded Feature Specifications](https://claude.ai/chat/771ea20f-61cb-46e9-aeae-472064721fb5#4-core--upgraded-feature-specifications)](#4-core--upgraded-feature-specifications)
5. [[4-Week Execution Timeline](https://claude.ai/chat/771ea20f-61cb-46e9-aeae-472064721fb5#5-4-week-term-project-execution-timeline)](#5-4-week-term-project-execution-timeline)
6. [[Recommended Repository Structure](https://claude.ai/chat/771ea20f-61cb-46e9-aeae-472064721fb5#6-recommended-repository-structure)](#6-recommended-repository-structure)

---

## 1. Project Overview & Objectives

The **AI Meeting Summarizer** is an end-to-end multimodal web application designed to convert raw multi-speaker meeting recordings into structured Minutes of Meeting (MoM), speaker-attributed transcripts, and searchable organizational memory. Built for a 4-person engineering team, the architecture replaces brittle multi-model speech pipelines with native multimodal audio processing using the Google GenAI SDK (`google-genai`), FastAPI, ChromaDB, and React.

> **Key Technical Upgrade Over Standard Summarizers**
> Instead of running separate local speech-to-text models and unstructured text prompts, this system leverages native multimodal audio understanding for simultaneous transcription, speaker diarization, code-switching support, and schema-enforced JSON extraction, paired with a vector database for cross-meeting Q&A.

## 2. End-to-End System Architecture

The application is structured into four decoupled processing stages so all four team members can develop, test, and integrate their modules concurrently without blocking one another.

| Stage | Component | Data Flow & Technical Function |
|---|---|---|
| **Stage 1** | Client Capture & Upload | React frontend accepts recorded audio files (`.mp3`, `.wav`, `.m4a`) or browser microphone recordings and sends them to the REST backend. |
| **Stage 2** | Audio & Diarization Engine | FastAPI uploads audio via the GenAI Files API, segments long recordings with FFmpeg, and generates speaker-labeled transcripts (`Speaker 1`, `Speaker 2`) with `MM:SS` timestamps. |
| **Stage 3** | Structured Intelligence | Pydantic schemas enforce strict JSON extraction for the executive summary, final decisions, assigned action items (owner + deadline), and meeting sentiment. |
| **Stage 4** | Storage & Cross-Meeting RAG | Meeting records are persisted in SQLite while transcript chunks are embedded into ChromaDB, enabling natural-language search across historical meetings. |

## 3. Team Role Division (4 Members)

Each member owns a distinct vertical slice of the codebase, ensuring balanced workload distribution and clear accountability during project evaluations.

| Member | Module Ownership | Core Engineering Responsibilities | Primary Stack |
|---|---|---|---|
| **Member 1** | Audio Pipeline & Diarization | Build audio validation, format conversion/chunking for long files, speaker diarization prompts, and word/segment timestamp alignment. | Python, `google-genai` Files API, FFmpeg |
| **Member 2** | AI Summarizer & Action Extractor | Design Pydantic data models for structured JSON outputs: executive overview, key decisions, task assignments, deadlines, and topic segmentation. | Python, `google-genai` Structured Outputs, Pydantic |
| **Member 3** | Backend API & Cross-Meeting RAG | Implement FastAPI endpoints, SQLite relational storage, ChromaDB vector indexing, and the "Ask Across Meetings" retrieval endpoint. | FastAPI, SQLite, ChromaDB |
| **Member 4** | Frontend Dashboard & Export | Develop the React interface with synchronized audio waveform playback, clickable timestamps, editable task checklists, and PDF/Excel export. | React, Tailwind CSS, WaveSurfer.js |

## 4. Core & Upgraded Feature Specifications

- **Speaker-Attributed Transcripts with Timestamp Sync:** Separates speakers automatically and attaches clickable `MM:SS` timestamps so users can jump directly to any quote in the audio player.
- **Multilingual & Code-Switching Recognition:** Accurately transcribes and summarizes meetings conducted in English, regional languages, or mixed conversational speech without manual language toggles.
- **Action Item & Decision Matrix:** Extracts a structured table mapping *Task Description*, *Assigned Owner*, and *Target Deadline* alongside a dedicated list of finalized decisions.
- **Cross-Meeting Memory Chatbot (RAG):** Allows teams to query past sessions (e.g., *"What blockers were raised in last week's sprint review?"*) with source citations pointing to the exact meeting and timestamp.
- **One-Click Minutes of Meeting (MoM) Export:** Compiles the verified summary, decisions, and action items into formatted downloadable **PDF**, **Markdown**, or **Excel** reports.

## 5. 4-Week Term Project Execution Timeline

Follow this weekly milestone schedule to move from initial repository setup to a fully tested, presentation-ready application.

| Timeline | Phase Focus | Deliverables & Integration Checkpoints |
|---|---|---|
| **Week 1** | Architecture & Contract Setup | Initialize GitHub monorepo (`/backend` and `/frontend`), configure environment keys, set up FastAPI and React boilerplates, and lock the shared JSON API contract. |
| **Week 2** | Core AI & UI Foundations | **M1 & M2:** Complete audio upload, speaker diarization, and structured JSON summary pipeline.<br>**M3 & M4:** Build SQLite database schemas, upload endpoints, and dashboard wireframes. |
| **Week 3** | RAG Integration & Audio Sync | **M3:** Connect ChromaDB embeddings for cross-meeting Q&A.<br>**M4:** Integrate WaveSurfer audio player with clickable transcript timestamps and inline task editing. |
| **Week 4** | Testing, Export & Final Demo | Benchmark accuracy on 5–15 minute multi-speaker recordings, implement PDF/Excel MoM export, fix edge cases, and finalize the project report and live demo deck. |

## 6. Recommended Repository Structure

Organize the shared GitHub repository so each member works inside dedicated modules with minimal merge conflicts.

```text
.
├── backend/
│   └── app/
│       ├── audio/          # Member 1
│       ├── intelligence/   # Member 2
│       ├── rag/            # Member 3
│       └── api/            # Member 3
└── frontend/
    └── src/
        └── components/     # Member 4
```

| Path | Contents | Owner |
|---|---|---|
| `backend/app/audio/` | Audio preprocessing, FFmpeg chunking, and speaker diarization logic | **Member 1** |
| `backend/app/intelligence/` | Pydantic schemas, summary prompts, and action-item extraction | **Member 2** |
| `backend/app/rag/` & `backend/app/api/` | SQLite models, ChromaDB vector store, and REST routes | **Member 3** |
| `frontend/src/components/` | Audio player, transcript viewer, action-item table, RAG chat drawer, and export utilities | **Member 4** |