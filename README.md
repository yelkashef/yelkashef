# Yousef Elkashef

**AI Engineer · AI automation and agentic systems** · Cairo, Egypt · Arabic and English

I build AI systems that take slow, manual work off teams: RAG assistants, multi-agent pipelines, voice agents, n8n automations and full-stack AI apps. Today I am the AI Engineer at Masar Architects, where I build AI systems for teams across the company that cut manual work and raise productivity with less time and money. I also run GrowStation Studio, a small AI studio.

Portfolio with case studies: **[growstation-ai.com/work](https://growstation-ai.com/work?via=direct)**

---

## Selected work

| Project | What I built | Result |
|---|---|---|
| **Tender and contract audit RAG** · oil and gas company, Kuwait | A pipeline that reads tender, contract and bidder-query PDFs, chunks and embeds them into a vector database, then extracts risks, obligations, inconsistencies and key fields into one report where every finding links to its source page | Manual review cut from about **2 months to 6 hours**; one standard format for legal, technical and commercial review |
| **GrowStation** · my own product, [growstation-ai.com](https://growstation-ai.com) | An AI marketing platform built end to end: React frontend, Express/TypeScript API, Supabase/PostgreSQL with row-level security, n8n automation layer and AI-agent infrastructure | **150+ coordinated AI agents** run a marketing department behind a simple UI; live in production |
| **Masar CRM** · B2B sales CRM, AI first (in build) | See the full write-up below | Targeting and revenue waves live |
| **Legal document assistant (RAG)** · law office, Saudi Arabia | Contract and case-file RAG that retrieves clauses, summarizes complex legal text and drafts follow-ups | Every retrieval and action logged for traceability |
| **AI meeting and knowledge assistant** · US client | Transcript-to-RAG assistant that recalls client decisions and turns conversations into Google Calendar events, Gmail follow-ups and Asana tasks | Searchable audit trail, less context switching |
| **Voice AI receptionist** · dental clinic | Retell + n8n voice agent that books, reschedules and cancels appointments, syncs Airtable and each doctor's Google Calendar, and sends daily briefings | Most manual phone work removed |
| **Recruitment CRM and outreach** · recruitment agency | Typeform + LinkedIn enrichment into Airtable; applicants scored and routed on role, experience, salary, language and skills; AI-written outreach and interview booking | Hands-off intake with a full audit trail |
| **Competitor analysis engine** · beauty / D2C brand | n8n + Apify engine that transcribes and breaks down 300+ competitor videos into hooks, scenes and calls to action | A 10-chapter brand report, three competitor reports and 10 customer personas |
| **Brand bible pipeline** · GrowStation | Multi-agent pipeline that turns onboarding forms, guided interviews and competitor data into 12 structured Markdown sections | Machine-readable brand foundation for every content agent |
| **Beyond the Map** · client website | Website with live booking, backend and a passkey-protected admin panel | Built and launched for the client |
| **LinkedIn posting agent** · personal | RAG agent that writes and schedules on-brand posts three times a day | Runs daily on its own |

---

## Masar CRM (in build)

A B2B sales CRM for Masar Architects' sales agents, where every rule is set per company. The company record is the centre of the app, and the AI does the repetitive work while a person approves every message that goes out.

**What the finished product does**

- **Targeting:** every company gets a Fit score, a Why and a Why now, from the company's own ideal-customer rules and daily buying signals (new projects, hiring, news). Buying-center map per account and automatic job-change detection.
- **Revenue:** deal scores and risk flags, a pipeline page, a forecast, a team leaderboard and AI coaching points per sales agent.
- **Auto-capture:** business email and calendar sync (Gmail and Outlook), one timeline per company and person, an AI meeting notetaker, and a "Needs your OK" queue where the AI proposes updates and the agent approves them.
- **AI brain:** "Ask the CRM" questions in plain language, a messaging matrix with proof points, AI sequences written in each agent's own style, reply reading and next-step suggestions, and an Arabic quality score.
- **Outreach:** LinkedIn, WhatsApp and email sequences from one place, with every message approved by the sales agent before it goes out.
- **Built for teams:** Member, Team Leader and Company admin roles, one company owned by one agent, Arabic and English, light and dark.

**Stack:** React + TypeScript, Supabase (PostgreSQL, row-level security, Edge Functions, Vault), n8n AI workers on low-cost models with quality checks, pgTAP tests (1,000+), a Chrome extension.

**Status:** the targeting and revenue waves are live; email and calendar capture is in build, then the AI brain.

---

## Stack

- **AI:** OpenAI, Claude and Gemini APIs · RAG (chunking, embeddings, Supabase pgvector) · structured outputs · multi-agent systems · voice AI (Retell)
- **Automation:** n8n · webhooks · REST and GraphQL APIs · OAuth · Apify · Airtable · Google Workspace · Asana · Slack · WhatsApp · Telegram
- **Apps:** React / Vite · Express / TypeScript · JavaScript · Python · Supabase / PostgreSQL / RLS · Cloudflare Pages and Workers · Docker
- **AI coding:** Claude Code (custom skills, subagents, MCP servers, build/test/fix loops) · OpenAI Codex

---

BBA in Marketing, Future University in Egypt. Before AI engineering I worked inside a marketing agency, so I build for how real teams work.

Portfolio: [growstation-ai.com/work](https://growstation-ai.com/work?via=direct) · LinkedIn: [linkedin.com/in/yousef-elkashef](https://www.linkedin.com/in/yousef-elkashef)
