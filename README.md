# Yousef Elkashef

**AI Engineer · AI automation and agentic systems** · Cairo, Egypt · Arabic and English

I build AI systems that take slow, manual work off teams: RAG assistants, multi-agent pipelines, voice agents, n8n automations and full-stack AI apps. Today I am the AI Engineer at Masar Architects, where I build AI systems for teams across the company that cut manual work and raise productivity with less time and money. I also run GrowStation Studio, a small AI studio.

Portfolio with case studies: **[growstation-ai.com/work](https://growstation-ai.com/work?via=direct)** · LinkedIn: **[linkedin.com/in/yousef-elkashef](https://www.linkedin.com/in/yousef-elkashef)**

---

## Projects

| # | Project | Type | Headline result |
|---|---|---|---|
| 1 | [Tender and contract audit RAG](#1-tender-and-contract-audit-rag) | RAG · Document AI | Review cut from about 2 months to 6 hours |
| 2 | [GrowStation](#2-growstation) | Full AI app · Multi-agent | 150+ coordinated agents, live in production |
| 3 | [Masar CRM](#3-masar-crm-in-build) | AI-first B2B CRM | Targeting and revenue waves live |
| 4 | [Sales research and outreach system](#4-sales-research-and-outreach-system) | Automation · Arabic AI | Every contact arrives with an Arabic brief and a tailored email |
| 5 | [Cold email system](#5-cold-email-system) | Automation · Outreach | Every reply stops the sequence on its own |
| 6 | [Voice AI receptionist](#6-voice-ai-receptionist) | Voice AI | Most manual phone work removed |
| 7 | [AI meeting and knowledge assistant](#7-ai-meeting-and-knowledge-assistant) | RAG · Assistant | Searchable audit trail of every decision |
| 8 | [Legal document assistant](#8-legal-document-assistant) | RAG · Legal | Faster clause lookup, every step logged |
| 9 | [Recruitment CRM](#9-recruitment-crm) | CRM · Automation | Intake and scoring automated |
| 10 | [Competitor analysis engine](#10-competitor-analysis-engine) | Scraping · AI research | 300+ videos analyzed |
| 11 | [Brand bible pipeline](#11-brand-bible-pipeline) | Multi-agent · Structured outputs | 12 structured sections behind every piece of content |
| 12 | [LinkedIn posting agent](#12-linkedin-posting-agent) | RAG · Content agent | Posts 3 times a day on its own |
| 13 | [Beyond the Map](#13-beyond-the-map) | Website · Booking system | 74 of 74 end-to-end checks passed before launch |
| 14 | [Claude Code engineering setup](#14-claude-code-engineering-setup) | AI coding agents | Ships and maintains production apps |

---

## 1. Tender and contract audit RAG
**Oil and gas company, Kuwait** · A RAG audit pipeline that reads tender, contract and bidder-query PDFs and turns them into traceable risk reports.

**Problem:** every tender meant weeks of manual reading across legal, technical and commercial documents, and each reviewer reported findings in a different format.

**How it works**
1. Ingest tender, contract and bidder-query PDFs.
2. Parse, chunk and embed them into a vector database.
3. Extract risks, obligations, inconsistencies and key fields with structured LLM outputs.
4. Assemble one report where every finding links back to its source page.

**Stack:** RAG · embeddings · vector database · PDF parsing · structured outputs

**Result:** manual review went from about **2 months to 6 hours**, with one standard format for legal, technical, commercial and bidder-query analysis.

---

## 2. GrowStation
**My own product, live at [growstation-ai.com](https://growstation-ai.com)** · An AI marketing platform that turns a brand's direction into strategy, content, publishing and learning, with the owner approving what matters.

**Problem:** small brands need a full marketing team's output without hiring one or learning a dozen tools.

**How it works**
1. Onboarding forms and guided interviews capture the brand.
2. Agents analyze the brand and its competitors.
3. A 12-section Brand Bible becomes the foundation for everything.
4. Agents plan, create and schedule content.
5. The owner approves, then it publishes.

**Stack:** React · TypeScript · Express · Supabase · PostgreSQL with row-level security · n8n · Claude · OpenAI · Gemini · Cloudflare

**Result:** built end to end (frontend, backend, database, auth and security, automation and agents). **150+ coordinated AI agents** run as a marketing department behind a simple UI, live in production.

---

## 3. Masar CRM (in build)
**Masar Architects** · An AI-first B2B sales CRM for the company's sales agents, where every rule is set per company. The company record is the centre of the app, and the AI does the repetitive work while a person approves every message that goes out.

**Problem:** sales agents spent their time on repetitive CRM work (tracking connections and replies, researching accounts, drafting follow-ups) instead of selling.

**What the finished product does**
1. **Targeting:** every company gets a Fit score, a Why and a Why now, from the company's own ideal-customer rules and daily buying signals (new projects, hiring, news). Buying-center map per account and automatic job-change detection.
2. **Revenue:** deal scores and risk flags, a pipeline page, a forecast, a team leaderboard and AI coaching points per sales agent.
3. **Auto-capture:** business email and calendar sync (Gmail and Outlook), one timeline per company and person, an AI meeting notetaker, and a "Needs your OK" queue where the AI proposes updates and the agent approves them.
4. **AI brain:** "Ask the CRM" questions in plain language, a messaging matrix with proof points, AI sequences written in each agent's own style, reply reading and next-step suggestions, and an Arabic quality score.
5. **Outreach:** LinkedIn, WhatsApp and email sequences from one place, with every message approved by the sales agent before it goes out.
6. **Built for teams:** Member, Team Leader and Company admin roles, one company owned by one agent, Arabic and English, light and dark.

**Stack:** React · TypeScript · Supabase (PostgreSQL, row-level security, Edge Functions, Vault) · n8n AI workers on low-cost models with quality checks · pgTAP (1,000+ tests) · Chrome extension

**Status:** the targeting and revenue waves are live; email and calendar capture is in build, then the AI brain.

---

## 4. Sales research and outreach system
**Masar Architects, Cairo** · An AI pipeline that finds, qualifies and briefs real-estate developers for the sales team, delivered as CRM-ready sheets.

**Problem:** sales agents found and researched developers by hand, and outreach was generic.

**How it works**
1. Source developer accounts with Apollo and n8n.
2. Deduplicate and qualify them against the ideal customer profile.
3. Watch for dated new-project signals.
4. Write an Arabic research brief per contact.
5. Draft a role-based outreach email.
6. Deliver CRM-ready sheets to the team.

**Stack:** n8n · Apollo · Claude · Google Sheets · Arabic AI briefs

**Result:** repetitive CRM tasks automated across teams; every contact arrives with an Arabic brief and a tailored email; the first signal run surfaced 64 dated project signals.

---

## 5. Cold email system
**GrowStation, internal** · The cold email engine GrowStation runs for itself: it writes, sends, listens and stops on its own.

**Problem:** personal outreach at volume is slow by hand and risky when sends, replies and opt-outs are not tracked.

**How it works**
1. A dedicated sending domain and mailboxes, warmed up before any campaign.
2. Leads are sourced and scored.
3. Each lead is researched and gets a personal draft.
4. Sends ramp up to each mailbox's daily cap.
5. Replies are classified, and any reply stops the sequence.
6. Erase on request and export for compliance.

**Stack:** n8n · Instantly · Supabase · Claude

**Result:** every reply stops the sequence automatically, and sends never exceed a mailbox's daily allowance.

---

## 6. Voice AI receptionist
**Dental clinic** · A voice agent answers the clinic's calls and manages appointments in every doctor's calendar.

**Problem:** staff spent much of the day on the phone booking and rescheduling, and calendars drifted out of sync.

**How it works**
1. The caller speaks to the voice agent.
2. The agent checks availability.
3. It books, reschedules or cancels.
4. It syncs Airtable and each doctor's Google Calendar.
5. The team gets a daily operations briefing.

**Stack:** Retell · n8n · Airtable · Google Calendar

**Result:** most manual phone work removed, every doctor's calendar in sync, automated daily briefings.

---

## 7. AI meeting and knowledge assistant
**US client** · A transcript-to-RAG assistant that remembers client decisions and acts on them.

**Problem:** decisions made in meetings were scattered across notes, and follow-ups depended on memory.

**How it works**
1. Meeting transcripts come in.
2. They are indexed for retrieval.
3. Decisions are recalled on request.
4. The assistant creates Google Calendar events, Gmail follow-ups and Asana tasks.

**Stack:** RAG · Gmail · Google Calendar · Asana

**Result:** less context switching and a searchable audit trail of every decision.

---

## 8. Legal document assistant
**Law office, Saudi Arabia** · A contract and case-file RAG assistant that retrieves clauses, summarizes complex text and drafts follow-ups.

**Problem:** finding the right clause across long contracts and case files took hours, with no record of what was checked.

**How it works**
1. Contracts and case files are indexed.
2. A lawyer asks a question.
3. Relevant clauses are retrieved and summarized.
4. A follow-up is drafted.
5. Every retrieval and action is logged.

**Stack:** RAG · vector database · structured outputs

**Result:** faster clause lookup with full traceability of every retrieval and action.

---

## 9. Recruitment CRM
**Recruitment agency** · An end-to-end recruitment CRM from intake to interview booking.

**Problem:** recruiters screened every applicant by hand before knowing who fit the role.

**How it works**
1. Applicants come in through Typeform.
2. Profiles are enriched from LinkedIn.
3. Each applicant is scored on role, experience, salary, language and top-10 skills.
4. Applicants are routed as Qualified, Negotiable or Rejected.
5. AI writes the outreach and books the interview.

**Stack:** Typeform · Airtable · n8n · LinkedIn enrichment

**Result:** candidate intake and scoring automated, with a full audit trail on every decision.

---

## 10. Competitor analysis engine
**Beauty and D2C brand** · An analysis engine that breaks competitor videos down into what works, and later became the foundation of GrowStation's campaign builder.

**Problem:** understanding what competitors' videos did well meant watching hundreds of them by hand.

**How it works**
1. Collect competitor videos with Apify.
2. Transcribe them.
3. Break each one down into hook, scenes and call to action.
4. Write the reports.

**Stack:** n8n · Apify · transcription · structured outputs

**Result:** 300+ videos analyzed; delivered a 10-chapter brand report, three 10-page competitor reports and 10 priority customer personas.

---

## 11. Brand bible pipeline
**GrowStation** · A multi-agent pipeline that turns what a brand knows about itself into a machine-readable foundation for every content agent.

**Problem:** AI content drifts off-brand when the agents have no single, structured source of truth about the brand.

**How it works**
1. Onboarding forms and guided interviews collect the brand's own answers.
2. Brand data and competitor analysis are added.
3. Agents write 12 structured Markdown sections.
4. Every content agent reads from those sections.

**Stack:** n8n · LLM agents · Supabase · structured outputs

**Result:** a consistent, machine-readable brand foundation behind every piece of GrowStation content.

---

## 12. LinkedIn posting agent
**GrowStation** · A RAG agent that writes and schedules on-brand LinkedIn posts from a brand knowledge base.

**Problem:** posting consistently takes time every day, and generic AI posts do not sound like the person behind them.

**How it works**
1. A brand knowledge base is embedded for retrieval.
2. For each post, the agent retrieves the relevant knowledge.
3. It writes the post in the brand's voice.
4. It schedules and publishes 3 times a day.

**Stack:** n8n · Claude · Gemini embeddings · Supabase · LinkedIn API

**Result:** runs daily on its own, 3 posts a day.

---

## 13. Beyond the Map
**Adventure trips in Egypt, client website** · A cinematic site, a booking flow that holds a spot for 24 hours, and an admin panel the team runs from their phones.

**Problem:** bookings lived in Instagram DMs, with no clear record of who had paid or how many spots were left.

**How it works**
1. The visitor enters through a consent gate.
2. They browse live trips.
3. They book, and the spot is held for 24 hours.
4. They pay by InstaPay and send proof on WhatsApp.
5. The admin confirms with one tap.

**Stack:** Framer · Cloudflare Workers · Supabase · PostgreSQL · WebGL

**Result:** bookings move from DMs to one tracked flow, admin login with Face ID or fingerprint, and 74 of 74 end-to-end checks passed before launch.

---

## 14. Claude Code engineering setup
**How I build** · The AI coding setup I use to ship GrowStation and client work.

**Problem:** one engineer shipping full-stack products, automations and client systems needs a repeatable way to build, test and review at team speed without dropping quality.

**How it works**
1. Custom skills encode each workflow (frontend, backend, n8n, research, deploys).
2. Subagents take focused jobs: bulk edits, QA testing in a real browser, fixing.
3. MCP servers connect the agents to n8n, the database and the browser.
4. A build, test and fix loop runs until every check is clean, with audit and verify steps before anything ships.

**Stack:** Claude Code · custom skills and subagents · MCP servers · OpenAI Codex

**Result:** ships and maintains production apps, including the projects on this page.

---

## Stack

- **AI:** OpenAI, Claude and Gemini APIs · RAG (chunking, embeddings, Supabase pgvector) · structured outputs · multi-agent systems · voice AI (Retell)
- **Automation:** n8n · webhooks · REST and GraphQL APIs · OAuth · Apify · Apollo · Instantly · Airtable · Google Workspace · Asana · Slack · WhatsApp · Telegram
- **Apps:** React / Vite · Express / TypeScript · JavaScript · Python · Supabase / PostgreSQL / RLS · Cloudflare Pages and Workers · Docker
- **AI coding:** Claude Code (custom skills, subagents, MCP servers, build/test/fix loops) · OpenAI Codex

---

BBA in Marketing, Future University in Egypt. Before AI engineering I worked inside a marketing agency, so I build for how real teams work.
