# Employment Law Bot

> AI-powered Canadian employment law assistant covering federal, provincial, and municipal jurisdictions with agentic document retrieval.

## Overview

A comprehensive legal chatbot that answers questions across three levels of Canadian employment law: the federal Canada Labour Code, the Ontario Employment Standards Act, and Toronto's Municipal Fair Wage Policy. Users ask in plain language and receive jurisdiction-aware answers with specific section citations from ~1 MB of legislation.

The system uses an agentic tool-calling architecture where the LLM autonomously navigates the knowledge base — listing available documents, searching with keyword and context-line matching, reading specific line ranges, and generating structural overviews — to build accurate, well-sourced responses.

## Key Features

- **Multi-Jurisdiction Coverage** — Covers federal employment law (banks, airlines, railways, Crown corporations), Ontario provincial standards (minimum wage, overtime, leave types, termination, severance), and Toronto municipal fair wage rates for city contractors
- **Agentic Filesystem Tools** — Four purpose-built tools (`listDocuments`, `searchDocuments`, `readDocument`, `documentOverview`) give the LLM structured access to full legal documents with jurisdiction filtering, context windows, and line-range reading
- **Jurisdiction Disambiguation** — The system prompt trains the model to identify which law applies (e.g., a bank employee falls under federal jurisdiction, while most Ontario workers are covered by the ESA) and explain when multiple laws might be relevant
- **Live Rate Supplement** — A dedicated "Current Rates Supplement" document ensures dollar amounts (minimum wage, vacation pay rates) are always current, with the prompt instructing the model to prefer supplement values over statutory text
- **Streaming Chat with Tool Transparency** — Users see real-time streaming responses with expandable tool-call panels showing exactly which documents were searched, what queries were used, and the retrieved content

## Tech Stack

| Category | Technology |
|----------|-----------|
| Framework | Next.js 16 (App Router) |
| AI Runtime | Vercel AI SDK 6 |
| LLM | OpenAI GPT-4o-mini |
| Knowledge Base | Markdown documents deployed with the app (~1 MB) |
| Search | Full-text keyword search with context lines |
| Frontend | React 19, Tailwind CSS 4 |
| Schema Validation | Zod (tool input schemas) |
| Deployment | Vercel |
| Auth | Cookie-based |

## Highlights

- **~500+ sections of law indexed** — The knowledge base contains the full Canada Labour Code (4 Parts, ~297 sections), Ontario ESA (30 Parts, ~142 sections including modern provisions on AI job postings and electronic monitoring), and Toronto Fair Wage Policy — all parsed and navigable by the agent
- **Keyword + context search engine** — Unlike embedding-based retrieval, the searchDocuments tool performs case-insensitive substring matching across all documents with configurable context lines (0–10) before and after each match, returning exact line numbers for precise `readDocument` follow-ups
- **Zod-validated tool schemas** — All tool inputs are validated through Zod schemas with descriptive `describe()` text that doubles as documentation for the LLM, ensuring the agent calls tools with correct parameters
- **Up to 10 reasoning steps per query** — The `stepCountIs(10)` guard allows the agent to iteratively search, read, and refine its answer, mimicking how a legal researcher would cross-reference multiple provisions

## Live Demo

Similar architecture and deployment approach to the [Canadian EI Law Bot](https://canadian-ei-law-bot.vercel.app).

---

*Part of the [NabCom](https://github.com/agentic-nabcom) portfolio*
