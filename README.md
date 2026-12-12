# Yousef Elkashef

**AI Engineer · RAG, AI agents, n8n automation and full-stack AI apps** · Cairo, Egypt · Arabic and English

I build AI systems that take slow, manual work off teams. Today I am the AI Engineer at Masar Architects, where I build AI systems for teams across the company that cut manual work and raise productivity with less time and money. I also run GrowStation Studio, a small AI studio, and built GrowStation, a live AI marketing platform.

**Portfolio:** [growstation-ai.com/work](https://growstation-ai.com/work?via=direct) · **LinkedIn:** [linkedin.com/in/yousef-elkashef](https://www.linkedin.com/in/yousef-elkashef)

> Most of my work is client or employer work, so the code is private. Each project below is written as a case study: the problem, how the system works, the stack and the result.

## Projects

| # | Project | Type | Result |
|---|---|---|---|
| 1 | [Tender and contract audit RAG](#1-tender-and-contract-audit-rag) | RAG · Document AI · client | Review cut from about 2 months to 6 hours |
| 2 | [GrowStation](#2-growstation) | Full AI app · Multi-agent · my product | 150+ coordinated agents, live in production |
| 3 | [Masar CRM](#3-masar-crm-in-build) | AI-first B2B CRM · employer | AI search: 20 of 20 test queries found in the top 3 |
| 4 | [AI automation for teams, Masar Architects](#4-ai-automation-for-teams-masar-architects) | Automation · Arabic AI · employer | Every contact arrives with an Arabic brief and a tailored email |
| 5 | [Cold email system](#5-cold-email-system) | Automation · Outreach · internal | Every reply stops the sequence on its own |
| 6 | [Voice AI receptionist](#6-voice-ai-receptionist) | Voice AI · client | Most manual phone work removed |
| 7 | [AI meeting and knowledge assistant](#7-ai-meeting-and-knowledge-assistant) | RAG · Assistant · client | Searchable audit trail of every decision |
| 8 | [Legal document assistant](#8-legal-document-assistant) | RAG · Legal · client | Faster clause lookup, every step logged |
| 9 | [Recruitment CRM](#9-recruitment-crm) | CRM · Automation · client | Intake and scoring automated |
| 10 | [Competitor analysis engine](#10-competitor-analysis-engine) | Scraping · AI research · client | 300+ videos analyzed |
| 11 | [Brand bible pipeline](#11-brand-bible-pipeline) | Multi-agent · Structured outputs · my product | 12 structured sections behind every piece of content |
| 12 | [LinkedIn posting agent](#12-linkedin-posting-agent) | RAG · Content agent · internal | Posts 3 times a day on its own |
| 13 | [Beyond the Map](#13-beyond-the-map) | Website · Booking system · client | 74 of 74 end-to-end checks passed before launch |
| 14 | [Claude Code engineering setup](#14-claude-code-engineering-setup) | AI coding agents · how I build | Ships and maintains production apps |

**Stack:** OpenAI, Claude and Gemini APIs · RAG (chunking, embeddings, Supabase pgvector) · structured outputs · multi-agent systems · voice AI (Retell) · n8n · REST and GraphQL APIs · webhooks · OAuth · React / Vite · Express / TypeScript · Python · Supabase / PostgreSQL / RLS · Cloudflare Pages and Workers · Docker · Claude Code · OpenAI Codex

---

## 1. Tender and contract audit RAG
**Oil and gas company, Kuwait (client, code private)** · A RAG audit pipeline that reads tender, contract and bidder-query PDFs and turns them into traceable risk reports.

**Problem:** every tender meant weeks of manual reading across legal, technical and commercial documents, and each reviewer reported findings in a different format.

```mermaid
flowchart LR
    A["Tender, contract and<br/>bidder-query PDFs"] --> B["Parse and chunk"]
    B --> C["Embed into a<br/>vector database"]
    C --> D["LLM extraction with structured outputs:<br/>risks, obligations, inconsistencies, key fields"]
    D --> E["One report, every finding<br/>linked to its source page"]
```

**Stack:** RAG · embeddings · vector database · PDF parsing · structured outputs

**Result:** manual review went from about **2 months to 6 hours**, with one standard format for legal, technical, commercial and bidder-query analysis, and every finding traceable to the page it came from.

---

## 2. GrowStation
**My own product, live at [growstation-ai.com](https://growstation-ai.com)** · An AI marketing platform that turns a brand's direction into strategy, content, publishing and learning, with the owner approving what matters.

**Problem:** small brands need a full marketing team's output without hiring one or learning a dozen tools.

```mermaid
flowchart LR
    A["Onboarding forms and<br/>guided interviews"] --> B["Brand and<br/>competitor analysis"]
    B --> C["12-section<br/>Brand Bible"]
    C --> D["Agents plan, create<br/>and schedule content"]
    D --> E{"Owner<br/>approves"}
    E --> F["Publish"]
```

**Stack:** React · TypeScript · Express · Supabase · PostgreSQL with row-level security · n8n · Claude · OpenAI · Gemini · Cloudflare

**Result:** built end to end (frontend, backend, database, auth and security, automation and agents). **150+ coordinated AI agents** run as a marketing department behind a simple UI, live in production.

---

## 3. Masar CRM (in build)
**Masar Architects (employer, code private)** · An AI-first B2B sales CRM for the company's sales agents, where every rule is set per company. The company record is the centre of the app, and the AI does the repetitive work while a person approves every message that goes out.

**Problem:** sales agents did repetitive work by hand (LinkedIn connections, tracking message status, drafting replies), and their existing CRM could not automate it.

```mermaid
flowchart LR
    A["Ideal-customer rules +<br/>daily buying signals"] --> B["Fit, Why and Why now<br/>for every company"]
    B --> C["AI drafts the next step<br/>in the agent's own style"]
    C --> D{"Sales agent<br/>approves"}
    D --> E["LinkedIn, WhatsApp<br/>or email"]
    E --> F["Replies read, timeline updated,<br/>next step suggested"]
```

**What the finished product does**
1. **Targeting:** a Fit score, a Why and a Why now for every company, from the company's own ideal-customer rules and daily buying signals (new projects, hiring, news). Buying-center map per account and automatic job-change detection.
2. **Revenue:** deal scores and risk flags, a pipeline page, a forecast, a team leaderboard and AI coaching points per sales agent.
3. **Auto-capture:** business email and calendar sync (Gmail and Outlook), one timeline per company and person, an AI meeting notetaker, and a "Needs your OK" queue where the AI proposes updates and the agent approves them.
4. **AI brain:** "Ask the CRM" questions in plain language, a messaging matrix with proof points, AI sequences written in each agent's own style, reply reading and next-step suggestions, and an Arabic quality score.
5. **Outreach:** LinkedIn, WhatsApp and email sequences from one place, with every message approved by the sales agent before it goes out.
6. **Built for teams:** Member, Team Leader and Company admin roles, one company owned by one agent, Arabic and English, light and dark.

**How it is measured:** AI search eval: 20 of 20 test queries returned the right record in the top 3, in about 4 seconds and $0.0005 per search. 1,000+ database tests (pgTAP) pass on a clean rebuild.

**Stack:** React · TypeScript · Supabase (PostgreSQL, row-level security, Edge Functions, Vault) · n8n AI workers on low-cost models with quality checks · pgTAP · Chrome extension

**Status:** the targeting and revenue waves are live; email and calendar capture is in build, then the AI brain.

---

<details>
<summary><b>4. AI automation for teams, Masar Architects</b> · every contact arrives with an Arabic brief and a tailored email</summary>

## 4. AI automation for teams, Masar Architects
**Masar Architects, Cairo (employer, code private)** · I build AI systems for teams across the company that cut manual work and raise productivity with less time and money. One of them is the sales team's research and outreach pipeline, delivered as CRM-ready sheets.

**Problem:** the sales team researched real-estate developers by hand, and outreach was generic.

**How it works**
1. Source developer accounts with Apollo and n8n.
2. Deduplicate and qualify them against the ideal customer profile.
3. Watch for dated new-project signals.
4. Write an Arabic research brief per contact.
5. Draft a role-based outreach email.
6. Deliver CRM-ready sheets to the team.

**Stack:** n8n · Apollo · Claude · Google Sheets · Arabic AI briefs

**Result:** repetitive CRM tasks automated across teams; every contact arrives with an Arabic brief and a tailored email; the first signal run surfaced 64 dated project signals.

</details>

<details>
<summary><b>5. Cold email system</b> · every reply stops the sequence on its own</summary>

## 5. Cold email system
**GrowStation (internal)** · The cold email engine GrowStation runs for itself: it writes, sends, listens and stops on its own.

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

</details>

<details>
<summary><b>6. Voice AI receptionist</b> · most manual phone work removed</summary>

## 6. Voice AI receptionist
**Dental clinic (client, code private)** · A voice agent answers the clinic's calls and manages appointments in every doctor's calendar.

**Problem:** staff spent much of the day on the phone booking and rescheduling, and calendars drifted out of sync.

**How it works**
1. The caller speaks to the voice agent.
2. The agent checks availability.
3. It books, reschedules or cancels.
4. It syncs Airtable and each doctor's Google Calendar.
5. The team gets a daily operations briefing.

**Stack:** Retell · n8n · Airtable · Google Calendar

**Result:** most manual phone work removed, every doctor's calendar in sync, automated daily briefings.

</details>

<details>
<summary><b>7. AI meeting and knowledge assistant</b> · searchable audit trail of every decision</summary>

## 7. AI meeting and knowledge assistant
**US client (code private)** · A transcript-to-RAG assistant that remembers client decisions and acts on them.

**Problem:** decisions made in meetings were scattered across notes, and follow-ups depended on memory.

**How it works**
1. Meeting transcripts come in.
2. They are indexed for retrieval.
3. Decisions are recalled on request.
4. The assistant creates Google Calendar events, Gmail follow-ups and Asana tasks.

**Stack:** RAG · Gmail · Google Calendar · Asana

**Result:** less context switching and a searchable audit trail of every decision.

</details>

<details>
<summary><b>8. Legal document assistant</b> · faster clause lookup, every step logged</summary>

## 8. Legal document assistant
**Law office, Saudi Arabia (client, code private)** · A contract and case-file RAG assistant that retrieves clauses, summarizes complex text and drafts follow-ups.

**Problem:** finding the right clause across long contracts and case files took hours, with no record of what was checked.

**How it works**
1. Contracts and case files are indexed.
2. A lawyer asks a question.
3. Relevant clauses are retrieved and summarized.
4. A follow-up is drafted.
5. Every retrieval and action is logged.

**Stack:** RAG · vector database · structured outputs

**Result:** faster clause lookup with full traceability of every retrieval and action.

</details>

<details>
<summary><b>9. Recruitment CRM</b> · intake and scoring automated</summary>

## 9. Recruitment CRM
**Recruitment agency (client, code private)** · An end-to-end recruitment CRM from intake to interview booking.

**Problem:** recruiters screened every applicant by hand before knowing who fit the role.

**How it works**
1. Applicants come in through Typeform.
2. Profiles are enriched from LinkedIn.
3. Each applicant is scored on role, experience, salary, language and top-10 skills.
4. Applicants are routed as Qualified, Negotiable or Rejected.
5. AI writes the outreach and books the interview.

**Stack:** Typeform · Airtable · n8n · LinkedIn enrichment

**Result:** candidate intake and scoring automated, with a full audit trail on every decision.

</details>

<details>
<summary><b>10. Competitor analysis engine</b> · 300+ videos analyzed</summary>

## 10. Competitor analysis engine
**Beauty and D2C brand (client, code private)** · An analysis engine that breaks competitor videos down into what works, and later became the foundation of GrowStation's campaign builder.

**Problem:** understanding what competitors' videos did well meant watching hundreds of them by hand.

**How it works**
1. Collect competitor videos with Apify.
2. Transcribe them.
3. Break each one down into hook, scenes and call to action.
4. Write the reports.

**Stack:** n8n · Apify · transcription · structured outputs

**Result:** 300+ videos analyzed; delivered a 10-chapter brand report, three 10-page competitor reports and 10 priority customer personas.

</details>

<details>
<summary><b>11. Brand bible pipeline</b> · 12 structured sections behind every piece of content</summary>

## 11. Brand bible pipeline
**GrowStation (my product)** · A multi-agent pipeline that turns what a brand knows about itself into a machine-readable foundation for every content agent.

**Problem:** consistent content needs one structured, machine-readable source of truth about the brand that every content agent can read.

**How it works**
1. Onboarding forms and guided interviews collect the brand's own answers.
2. Brand data and competitor analysis are added.
3. Agents write 12 structured Markdown sections.
4. Every content agent reads from those sections.

**Stack:** n8n · LLM agents · Supabase · structured outputs

**Result:** a consistent, machine-readable brand foundation behind every piece of GrowStation content.

</details>

<details>
<summary><b>12. LinkedIn posting agent</b> · posts 3 times a day on its own</summary>

## 12. LinkedIn posting agent
**GrowStation (internal)** · A RAG agent that writes and publishes on-brand LinkedIn posts in the founder's own voice.

**Problem:** showing up on LinkedIn every day takes time, and every post has to stay on-brand.

**How it works**
1. A brand knowledge base is embedded with Gemini embeddings.
2. Three times a day, the agent retrieves the relevant knowledge.
3. Claude writes the post in the founder's first-person voice.
4. A brand guard checks the post against a forbidden-word list.
5. The post is published to LinkedIn.

**Stack:** n8n · Gemini embeddings · Claude · LinkedIn API

**Result:** runs daily on its own, 3 posts a day.

</details>

<details>
<summary><b>13. Beyond the Map</b> · 74 of 74 end-to-end checks passed before launch</summary>

## 13. Beyond the Map
**Adventure trips in Egypt (client website)** · A cinematic site, a booking flow that holds a spot for 24 hours, and an admin panel the team runs from their phones.

**Problem:** bookings lived in Instagram DMs, with no clear record of who had paid or how many spots were left.

**How it works**
1. The visitor enters through a consent gate.
2. They browse live trips.
3. They book, and the spot is held for 24 hours.
4. They pay by InstaPay and send proof on WhatsApp.
5. The admin confirms with one tap.

**Stack:** Framer · Cloudflare Workers · Supabase · PostgreSQL · WebGL

**Result:** bookings move from DMs to one tracked flow, admin login with Face ID or fingerprint, and 74 of 74 end-to-end checks passed before launch.

</details>

<details>
<summary><b>14. Claude Code engineering setup</b> · ships and maintains production apps</summary>

## 14. Claude Code engineering setup
**How I build** · The AI coding setup I use to ship GrowStation and client work.

**What it does:** lets one engineer build, test and fix production apps and client systems with AI coding agents.

**How it works**
1. Custom skills encode each workflow (frontend, backend, n8n, research, deploys).
2. Subagents take focused jobs: bulk edits, QA testing in a real browser, fixing.
3. MCP servers connect the agents to tools such as n8n.
4. A build, test and fix loop runs until every check is clean.

**Stack:** Claude Code · custom skills and subagents · MCP servers · OpenAI Codex

**Result:** ships and maintains production apps, including GrowStation and client work.

</details>

---

BBA in Marketing, Future University in Egypt. Before AI engineering I worked inside a marketing agency, so I build for how real teams work.
