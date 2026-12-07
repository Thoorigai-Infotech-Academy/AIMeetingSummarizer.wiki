# AI Meeting Summarizer

Four-member internship project. A user uploads a meeting recording, and the app returns a transcript, speaker segments, a short summary, key points, decisions, action items and a downloadable PDF report.

**Stack:** React, Python FastAPI, Whisper, an audio and diarization service, Gemini API, Supabase, ReportLab, GitHub.

## Workflow

1. Upload an MP3 or WAV recording.
2. Whisper converts speech to text.
3. Audio processing and diarization organise the speaker segments.
4. Gemini finds topics, decisions and follow-up tasks.
5. The backend saves the results and shows them; ReportLab creates the PDF.

## Expected output

- Meeting transcript
- Speaker segments, where the audio service supports it
- Short summary and key discussion points
- Decisions and action items, with owners and due dates only when clearly stated
- Meeting history
- PDF report

## Team

| Member | Role | Responsibilities |
| --- | --- | --- |
| Vignesh Waran | Frontend (React) | Dashboard, upload screen, transcript and summary screens, responsive UI, connect to the backend APIs |
| HariharaSuthan | Backend API and database | Backend APIs, database design and integration, data flow across the app |
| Lingam Moorthi | Report generation | PDF meeting reports with ReportLab |
| Parthiban | Audio processor | Audio processing, Whisper and speaker diarization service |

All four share GitHub collaboration, code reviews, integration testing and the final demo.

## 10-day plan

| Day | Work | Result |
| --- | --- | --- |
| 1 | Requirements, repository, API and database design | Plan and repository |
| 2-3 | React UI; backend APIs and database set up | Frontend and backend foundations |
| 4-5 | Audio processor, Whisper, diarization; ReportLab PDF | Audio and PDF foundations |
| 6-7 | Gemini summary, connect APIs, show results in React | AI summary workflow |
| 8 | Database integration, meeting history, PDF check | Saved meetings and PDF reports |
| 9 | End-to-end tests and bug fixes | Stable application |
| 10 | Demo, slides and documentation | Final presentation |

Tasks are on the project board: Project 5 in the Thoorigai-Infotech-Academy organisation (issues #12 to #24).

## Working with GitHub

- Work on your own branch and open a pull request for review.
- Merge tested features into main.
- Keep API keys in environment variables. Never commit secrets.

## Important notes

- Basic transcription does not identify speakers; diarization is handled by the audio module.
- AI summaries can contain mistakes, so users should review and edit them.
- Do not invent task owners or deadlines that were not mentioned.
- Check audio size, duration, format and privacy before upload.
