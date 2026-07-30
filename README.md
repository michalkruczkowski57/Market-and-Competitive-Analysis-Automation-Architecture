# Market and Competitive Analysis Automation Architecture

A solution-architecture portfolio project designing (without physical deployment) an automated **market and competitive analysis** pipeline: given a product's URL and instruction manual, the system researches competitors, extracts comparable technical/pricing data, and generates a structured Markdown report with gap analysis and R&D recommendations — built on the **n8n** automation platform.

> ⚠️ **Note:** This is a conceptual portfolio project completed as a recruitment task. "Company X" and the VertiHelp product are used as the case subject to demonstrate automation and AI-pipeline architecture design — the workflow was not physically deployed.

---

## 🎯 Goal & Process Logic

Input: a product URL + its instruction manual (PDF). Output: a structured Markdown report containing a technical/pricing comparison matrix, a competitive gap analysis, and specific R&D recommendations for the Board.

The process is designed as a **14-stage pipeline**, grouped into **6 functional sections**, mapped to n8n nodes, and triggered **on-demand** (form trigger) rather than on a fixed schedule — so the analysis can be refreshed whenever a new product version ships or a quarterly review is needed.

## 🏗️ Architecture

![Pipeline architecture diagram](assets/architecture-diagram.png)

**Pipeline flow:** Trigger (product URL + manual PDF) → PDF extraction → AI builds a structured product profile → AI generates multilingual search queries → Search API finds competitor candidates → domain filtering & AI relevance ranking → compliance check → competitor offer scraping (with error handling) → AI extracts competitor parameters → data aggregation into a comparison table → AI gap analysis & R&D recommendations → AI executive summary → Markdown report assembly → optional human-in-the-loop analyst approval → cloud storage + notification.

### Section → Stage → n8n Node Mapping

| Section | Stages | Key n8n nodes |
|---|---|---|
| Trigger | 1 | Form Trigger |
| PDF file processing | 2–3 | Extract from File, HTTP Request, AI Agent |
| Search module | 4–6 | AI Agent, HTTP Request (Search API), Filter |
| Data retrieval (scraping) | 7–8 | HTTP Request, IF, Loop Over Items, Firecrawl/HTML Extract |
| AI processing | 9–12 | AI Agent (×3), Code/Merge |
| Saving results | 13–15 | Code, Wait, Google Drive/SharePoint, Slack/Email |

## 🛡️ Key Design Decisions

| Decision | Rationale |
|---|---|
| Form-triggered, not cyclic (Cron) | Enables ad-hoc analysis on demand, without a rigid schedule |
| PDF parser with Vision/OCR fallback | Technical manuals contain tables that plain text extraction often misses |
| Dynamic AI-generated search queries | Improves global market coverage across languages/markets vs. a static query list |
| Scraping via Firecrawl-style API, not raw HTML | Clean Markdown output reduces noise and LLM token cost |
| Map-Reduce (per-competitor extraction, then synthesis) | Reduces hallucination risk when processing large volumes of input |
| Structured Output (JSON Schema) at every AI stage | Guarantees predictable, easily aggregated data |
| Error handling (Continue on Fail) | One unreachable competitor page doesn't block the whole report |
| Human-in-the-loop before publication | A verification layer before the report reaches Management — critical in the medical device domain |
| Parameterized architecture (URL + PDF as only inputs) | The same workflow is reusable across any product in the portfolio |
| Compliance check before scraping | Only public facts are collected — legal/reputational protection |

## 📐 Final Report Structure (Markdown)

1. Title & metadata (generation date, market scope)
2. Executive Summary
3. Comparative Matrix — technical specs & pricing across competitors
4. Gap Analysis — where the product leads or lags
5. Design & R&D Recommendations
6. Sources — all analyzed competitor URLs

## 🔀 Alternative Architectures Considered

| Criterion | A: Pipeline (chosen) | B: Agentic (tool-calling) | C: Data Warehouse / RAG |
|---|---|---|---|
| Data freshness | High (live scraping) | High (live) | Medium (cycle-dependent) |
| Predictability / control | High | Low/medium | High |
| Report generation time | Minutes | Minutes–longer | Seconds |
| Cost per report | Medium | Variable, hard to estimate | Low |
| Implementation complexity | Medium | Low (fewer nodes) | High (added infra) |
| Best for | Ad-hoc / occasional analyses | Prototypes, MVPs, rapid iteration | Ongoing market monitoring |

- **Variant B — Agentic:** a single AI Agent with tool-calling (Web Search, HTTP scraping, PDF reading, Code) runs a ReAct loop instead of a fixed pipeline. Fewer nodes and more flexible, but less predictable and harder to debug/cost-control.
- **Variant C — Data Warehouse / RAG:** a curated, periodically-updated vector database of known competitors, queried on demand instead of live scraping. Faster and cheaper per report, but requires extra infrastructure and can go stale between refresh cycles.

## 📈 Scalability & Cost Considerations

- **Result caching** — competitor data can be cached to avoid re-querying the same sources on repeat report runs, cutting search/scraping/LLM API costs
- **Token management** — filtering page content to clean Markdown before sending it to the LLM meaningfully reduces input tokens
- **Reusability** — parameterized inputs (link + PDF) mean the same workflow handles any product in the portfolio without logic changes

## 🚀 Further Development Directions

- A dedicated **Error Workflow** in n8n to alert an administrator on critical failures (e.g. an expired API key)
- **Credential security** — all API keys stored exclusively as encrypted n8n Credentials, relevant given medical-industry compliance requirements (GDPR, ISO 13485)
- **Report versioning/archiving** — save each refresh with a date/version in the filename rather than overwriting, so Management can compare market changes over time

## 🧩 Repository Structure

```
├── docs/
│   └── report.pdf                  # Full architecture report (9 sections)
├── assets/
│   └── architecture-diagram.png    # n8n pipeline diagram
└── README.md
```

## 📄 Documents

- 📘 [Full Architecture Report (PDF)](docs/report.pdf) — process logic, full pipeline stages, node mapping, design rationale, alternative architectures, scalability, and next steps

---

*This project was completed as a recruitment task and is shared as a portfolio piece to demonstrate AI-augmented automation architecture design and technical decision-making.*
