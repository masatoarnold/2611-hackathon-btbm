# Construction Cockpit

**An AI assistant for construction site managers: capture incidents by voice on site, turn them into daily reports and formal notices in the office.**

Built in 24 hours at the [TUM.ai](https://www.tum-ai.com) Construction Hackathon (21–22 Nov 2026) for *Challenge B: AI Site Manager Assistant for Documentation* ([challenge brief](CHALLENGE.md)).

![The problem: on-site capture and office paperwork don't connect](docs/images/problem.png)

Site managers split their day between the site (checking quality, accepting deliveries, recording defects) and the office (writing reports, chasing defects, sending formal notices). Information gets lost in between: notes are taken sporadically and in many formats, and in the office they have to be dug out of a large, scattered pile of documents under time pressure.

Construction Cockpit connects the two with a mobile app for the site and a desktop dashboard for the office, sharing one live database.

## Satellite: on site (mobile)

![Satellite: recording, incident details, report list, daily plan](docs/images/satellite.png)

- **Voice reports.** Record a situation by voice. It is transcribed and summarized by an LLM in one step.
- **Photos and location** are attached directly to the report.
- **Report list** with priority flags and status.
- **Daily plan** with today's appointments and a task list.

## Cockpit: in the office (desktop)

![Cockpit: sorted reports, generated daily report, contract search and notice drafting](docs/images/cockpit.png)

- **Sorted reports.** Incoming reports from the site appear live, sorted by priority.
- **Generated daily report.** A daily report draft is built from the day's reports and can be edited in place.
- **Contract search and notices.** For an incident, an LLM suggests search keywords, which find the relevant contract clauses in a full-text index of the contracts. The incident then becomes a formal notice, e.g. an obstruction notice under § 6 VOB/B, which the site manager edits before sending.
- **Export** to PDF and Word, or send by email.

The site manager stays in control: every generated text is a draft to review, not a finished legal document.

> **Prototype status.** Voice transcription, summaries and keyword suggestions call real models. The project data (contracts, appointments, subcontractors), the notice templates, the AI chat in the notice view and email sending are mocked for the demo.

## How it works

```mermaid
flowchart LR
    subgraph Site["Satellite (mobile)"]
        A[Voice recording] --> B[Transcription]
        B --> C[LLM summary]
        P[Photos and location] --> R
        C --> R[Report]
    end
    R -->|REST + WebSocket live updates| DB[(SQLite)]
    DB --> K
    subgraph Office["Cockpit (desktop)"]
        K[Reports by priority] --> T[Daily report draft]
        K --> S[Keyword extraction]
        S --> V[Contract search]
        V --> N[Notice draft]
        N --> E[PDF / Word / email]
    end
```

| Part | Technology |
|---|---|
| Runtime and server | [Bun](https://bun.sh) (HTTP routes, WebSocket, `bun:sqlite`) |
| Frontend | React 19, Tailwind CSS 4, [shadcn/ui](https://ui.shadcn.com), Tiptap editor |
| Transcription | `microsoft/mai-transcribe-2` via [OpenRouter](https://openrouter.ai) |
| Summaries and keywords | Claude Haiku via the Anthropic API |
| Contract search | [MiniSearch](https://github.com/lucaong/minisearch) full-text index |
| Export | jsPDF, Word (HTML-based `.doc`) |

The UI is in German, since it was built for German construction sites.

## Running it locally

Requires [Bun](https://bun.sh).

```sh
bun install
bun run dev
```

Then open:

- `http://localhost:3000/satellite` for the mobile app (use your browser's device toolbar or a phone on the same network)
- `http://localhost:3000/cockpit` for the desktop dashboard

**API keys.** Transcription needs an OpenRouter key and summaries need an Anthropic key. Set them as environment variables:

```sh
export OPENROUTER_API_KEY=sk-or-...
export ANTHROPIC_API_KEY=sk-ant-...
```

or put them, one per line, in an `API_key.txt` in the project root (it is git-ignored).

**Data.** Reports and uploaded files are stored in `data/`, which is created and seeded with example reports on first start. Reset it with `bun run db:reset`.

## Project structure

```
src/
  index.ts          Bun server: API routes and WebSocket
  server/           Handlers for reports, files, transcription, summaries, keywords; SQLite setup and seed data
  pages/            Satellite (mobile), Cockpit, and the incident-to-notice workflow
  components/       Daily report editor, header, priority flags, shadcn/ui components
  lib/              Client helpers: recording, API calls, contracts, PDF/Word export
docs/
  pitch-deck.pdf    Pitch slides
  demo.mp4          Demo video
  plan.excalidraw   Early design sketch (open at excalidraw.com)
```

## Team

[Masato Arnold](https://github.com/masatoarnold) · [Alex Burg](https://github.com/alexburg14) · [BTotev1](https://github.com/BTotev1) · [ndkryu](https://github.com/ndkryu)
