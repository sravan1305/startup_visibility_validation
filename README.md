# Startup Visibility & Validation

A monthly AI visibility and validation workflow for early-stage startups, built as a Claude Project that combines [Peec AI MCP](https://peec.ai/) and [Tavily MCP](https://tavily.com/) to surface where opportunities exist *before* visibility is established — and produce a concrete 30-day iteration plan.
---

## Sample run

See an example of the workflow in action: [sample chat](https://claude.ai/share/4ed07188-6d98-4b81-87ee-d19e2b317abd)

---

## What it does

Running this analysis evaluates a startup across five layers:

1. **AI-driven discovery** — what users ask AI and how AI answers (Peec MCP)
2. **Real-world demand** — pain points, complaints, and language users actually use (Tavily MCP)
3. **Website structure & messaging** — site crawl and clarity check (Tavily crawl)
4. **Business fit** — target customer, value prop, JTBD, pain points
5. **Problem–solution fit** — clarity, effectiveness, gaps, and a fit grade

It then cross-compares the layers (demand vs. visibility vs. influence vs. users vs. product) and outputs a prioritized opportunity map plus a week-by-week 30-day plan.

---

## How to run it

This project is set up as a **Claude Project** with [prompt.md](prompt.md) as the system prompt.

1. Open the project in Claude.
2. Make sure both MCP servers are connected:
   - **Peec AI MCP** — for prompts, AI chats, and source attribution
   - **Tavily MCP** — for market research and website crawling
3. In chat, send:

   ```
   Run my monthly AI visibility and validation analysis
   ```

4. Provide the `{{website_url}}` for the startup being analyzed when prompted (or include it in the message).

---

## Workflow steps

The full prompt drives Claude through 9 steps:

| Step | Stage | Tool |
|------|-------|------|
| 1 | Prompt landscape | Peec — `list_search_queries` / `list_prompts` |
| 2 | Prompt classification & strategy | — |
| 3 | AI answer analysis | Peec — `get_chat` |
| 4 | Source attribution | Peec — `get_url_content` / `get_url_report` |
| 5 | Market reality | Tavily — `tavily_research` |
| 6 | Website structure & content | Tavily — `tavily_crawl` |
| 7 | Business fit analysis | — |
| 8 | Problem–solution fit | — |
| 9 | Cross-layer analysis | — |

Output sections include positioning summary, prompt opportunities (high-value / underserved / competitor-dominated), AI answer analysis, source attribution, market reality, website insights, target customer, value proposition, JTBD, pain points, PSF grade, validation gaps, opportunity areas, and a 30-day plan.

---

## Monthly iteration

The workflow is designed to be re-run monthly to track:

- new prompts entering the landscape
- shifts in AI answers and recommended brands
- new competitors
- emerging discussions and pain points
- changes in problem–solution fit

### Metrics tracked

- prompt coverage
- visibility improvements
- engagement signals

---

## Rules the analysis follows

- Peec MCP is used first to ground the analysis in real AI prompts
- Tavily research is guided by Peec prompts (not the other way around)
- Tavily crawl is used for the website layer
- Output must be specific and actionable — no generic advice

---

## Files

- [prompt.md](prompt.md) — the full system prompt driving the analysis

