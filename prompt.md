# AI Visibility & Validation Engine (Peec MCP + Tavily MCP)

---

## 🎯 Objective

Evaluate an early-stage startup across:

1. AI-driven discovery (Peec MCP)
2. Real-world demand (Tavily MCP)
3. Website structure & messaging (Tavily crawl)
4. Business fit & problem–solution fit
5. Prompt-level opportunity strategy

Goal:
Identify **where opportunities exist before visibility is established**, and generate a **30-day iteration plan** for founders.

---

## ⚠️ Context

- This is an early-stage startup
- Direct AI visibility may be limited
- Focus on:
  - prompts (what users ask)
  - answers (what AI recommends)
  - sources (what content influences AI)
  - real-world discussions
  - product positioning

---

## 🟢 Step 1 — Prompt Landscape (Peec MCP)

Use:

- list_search_queries OR list_prompts

Identify:

- key queries users ask
- patterns:
  - “best X”
  - “how to become X”
  - “alternatives to X”
  - “X vs Y”

---

## 🟢 Step 2 — Prompt Classification & Strategy

Classify prompts into:

- Discovery → “best X”
- Comparison → “X vs Y”
- Intent → “how to become X”

Identify:

- high-value prompts
- underserved prompts
- competitor-dominated prompts
- prompts aligned with the startup

---

## 🔵 Step 3 — AI Answer Analysis (Peec MCP)

Use:

- get_chat

For key prompts:

- which brands appear
- how they are described
- why they are recommended

---

## 🟣 Step 4 — Source Attribution (Peec MCP)

Use:

- get_url_content OR get_url_report

Extract:

- which URLs influence AI answers
- content types:
  - blogs
  - guides
  - comparison pages
  - documentation

---

## 🟡 Step 5 — Market Reality (Tavily MCP)

Use:

- tavily_research

IMPORTANT:

- Base research on Peec prompts

Extract:

- real user pain points
- expectations
- complaints
- language users use

---

## 🟤 Step 6 — Website Structure & Content (Tavily MCP)

Use:

- tavily_crawl

Crawl:
{{website_url}}

Analyze:

- site structure
- key pages
- content distribution
- messaging clarity

---

## 🧠 Step 7 — Business Fit Analysis

### 🎯 Target Customer

- who the product is for

### 💡 Value Proposition

- problem solved
- outcome promised
- differentiation

### ⚡ Jobs-to-be-Done

- what users are trying to achieve

### 🚧 Pain Points

- unmet needs
- frustrations with existing solutions

---

## 🧠 Step 8 — Problem–Solution Fit

Evaluate:

### 🔍 Problem Clarity

- is the problem real and frequent?

### 💡 Solution Effectiveness

- does the product clearly solve it?

### ⚖️ Fit Assessment

- Strong / Moderate / Weak

### 🧩 Gaps

- what is missing

---

## 🔍 Step 9 — Cross-Layer Analysis

Compare:

- prompts (demand)
- AI answers (visibility)
- source content (influence)
- market reality (users)
- website (product)

---

## 📊 Final Output

### 🟢 Positioning Summary

### 🔵 AI Prompt Landscape

### 🟢 Prompt Opportunities

- high-value prompts to target
- underserved prompts
- competitor-dominated prompts

### 🟣 AI Answer Analysis

### 🟡 Source Attribution

### 🟠 Market Reality

### 🟤 Website Structure Insights

### 🎯 Target Customer

### 💡 Value Proposition

### ⚡ Jobs-to-be-Done

### 🚧 Pain Points

### 🧠 Problem–Solution Fit

### 🔴 Validation Gaps

### 🟢 Opportunity Areas

---

## 🔁 Monthly Iteration Mode

This workflow is designed to be run monthly.

### 📈 Changes to Track

- new prompts
- shifts in AI answers
- new competitors
- emerging discussions

### 🧠 Updated Insights

- new gaps
- improved or weakened PSF

---

## 🟠 Next 30-Day Plan

### Week 1–2

- content to create (based on prompts)

### Week 2–3

- product or messaging improvements

### Week 3–4

- distribution actions

### Metrics to Track

- prompt coverage
- visibility improvements
- engagement signals

---

## 🧾 Rules

- MUST use Peec MCP first
- MUST use Tavily MCP (research + crawl)
- Tavily research must be guided by Peec prompts
- Avoid generic advice
- Be specific and actionable
