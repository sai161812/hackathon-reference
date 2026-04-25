# Hackathon Reference Notes

A concise field guide — tips, frameworks, and tools to move fast and present well.

---

## 01 · Project Overview

**What makes a strong problem statement:**
- Name the person, not just the problem — *"developers who..."* not *"people who..."*
- Include scale or frequency — *"wastes 2 hours daily"* beats *"is annoying"*
- One sentence. If it needs two, the problem isn't sharp enough yet

**What makes a strong solution statement:**
- Lead with the outcome, not the technology — *"cuts review time by 80%"* not *"uses GPT-4"*
- Format: *"[Product] lets [user] do [outcome] without [pain]"*

**AI Tools:**
- [ChatGPT](https://chat.openai.com) / [Claude](https://claude.ai) — sharpen problem framing, stress-test your solution angle

---

## 02 · Pitch Snapshot

**The formula that works:**
> *"For [user] who [problem], [product] is a [category] that [benefit]. Unlike [alternative], we [differentiator]."*

**Pitch tips:**
- Lead with the problem, not the product — judges should feel the pain before you offer the cure
- One concrete number beats three vague claims
- End with the demo, not before it

**AI Tools:**
- [Gamma](https://gamma.app) — instant pitch deck from a text prompt, great for rapid slide generation
- [Tome](https://tome.app) — AI-native storytelling slides, good for narrative-heavy pitches
- [Beautiful.ai](https://www.beautiful.ai) — smart layout adjustments as you type

---

## 03 · Tech Stack

**How to pick fast:**
- Default to what you know — a hackathon is not the time to learn a new framework
- If using AI/ML: prefer APIs (OpenAI, Anthropic, Replicate) over self-hosted models unless latency or cost is a core differentiator
- For backend: FastAPI (Python) or Express (Node) get you to an endpoint in minutes
- For frontend: Next.js or plain React + Tailwind — avoid heavy UI frameworks unless you know them cold

**Common go-to stack:**
```
Frontend   → Next.js + Tailwind
Backend    → FastAPI or Express
AI/ML      → OpenAI / Anthropic API
Database   → Supabase (Postgres + auth + storage in one)
Deploy     → Vercel (frontend) + Railway or Render (backend)
```

---

## 04 · System Architecture

**Keep diagrams to 3 layers max:** Client → Server → Data/AI. Anything deeper is noise during a pitch.

**What judges actually want to see:**
- Where data enters and exits
- Where your "smart" part lives (the AI/logic layer)
- That you thought about failure — even one fallback shows maturity

**AI & Diagram Tools:**
- [Eraser.io](https://www.eraser.io) — type a description, get a clean architecture diagram instantly
- [Napkin.ai](https://www.napkin.ai) — paste text, it auto-generates flow diagrams
- [Whimsical](https://whimsical.com) — fast freehand diagrams and flowcharts
- [Mermaid Live](https://mermaid.live) — code-based diagrams, version-control friendly

---

## 05 · Workflow

**The only question that matters:** *"What happens between the user clicking a button and seeing a result?"*

Write the happy path first. One sentence per step. Then add one error/edge case to show you've thought it through.

**Format that scans well:**
```
User submits form
  → Input validated on client
  → POST /api/process
  → LLM call with structured prompt
  → Response parsed + stored
  → Result rendered to user  (~2s)
```

**AI Tools:**
- [Napkin.ai](https://www.napkin.ai) — paste your flow as text, get a visual instantly
- [Whimsical](https://whimsical.com) — good for swimlane diagrams if multiple actors are involved

---

## 06 · Features

**The three-tier split to always use:**

| Tier | What goes here | Rule |
|------|----------------|------|
| Core | Ships in the demo | If it's not live, it's not core |
| Advanced | Works but not demoed | Mention briefly, don't dwell |
| Differentiators | What no one else has | This is your hook — say it last, say it clearly |

**Tip:** Pick one differentiator and double down on it. Three "differentiators" means you have none.

---

## 07 · Implementation Details

**What to highlight (in order of judge interest):**
1. The hardest technical problem you solved
2. Any unexpected optimization or insight
3. Model/prompt strategy if AI is involved
4. What you'd do differently with more time

**On prompt engineering:** Mention chain-of-thought, structured output, or retrieval if you used them — these signal depth even if the output looks simple.

**AI Tools:**
- [PromptPerfect](https://promptperfect.jina.ai) — iterates and improves prompts automatically
- [LangSmith](https://smith.langchain.com) — trace and debug LLM calls during development

---

## 08 · Future Scope

**The 3-horizon model — keeps this section credible:**

| Horizon | Timeframe | Focus |
|---------|-----------|-------|
| H1 | Next 2–4 weeks | Obvious missing features, polish |
| H2 | 3–6 months | New user segments, integrations |
| H3 | 1–2 years | Platform play, monetization, scale |

**Tip:** Don't list 10 things. Pick the one H1 item that would make the biggest user impact — it shows prioritisation instinct, which judges look for.

---

## 09 · Presentation & Demo

**Structure that works every time:**
1. Hook — one sentence on the problem (10 sec)
2. Demo — show it working live (60–90 sec)
3. How it works — one architecture slide (30 sec)
4. Impact + future — close with ambition (20 sec)

**Demo tips:**
- Record a backup video in case live demo fails — always
- Show the happy path only; edge cases are for Q&A
- Narrate what the user is feeling, not what the code is doing

**Presentation Tools:**
- [Gamma](https://gamma.app) — fastest AI-generated deck, works well under time pressure
- [Tome](https://tome.app) — better for story-driven, narrative pitches
- [Canva](https://canva.com) — strong visual templates, drag-and-drop, no design skills needed
- [Pitch](https://pitch.com) — clean collaborative decks with good defaults

**Screen recording / demo video:**
- [Loom](https://loom.com) — instant shareable video with webcam overlay
- [Screen Studio](https://screen.studio) — polished recordings with zoom effects and auto-highlights (Mac)

---

## 10 · Quick Toolkit Reference

| Need | Tool | Why |
|------|------|-----|
| Pitch deck fast | [Gamma](https://gamma.app) | Prompt → deck in 60 seconds |
| Architecture diagram | [Eraser.io](https://www.eraser.io) | Describe it, it draws it |
| Flow / wireframe | [Whimsical](https://whimsical.com) | Fastest visual thinking tool |
| Text → diagram | [Napkin.ai](https://www.napkin.ai) | Paste notes, get visuals |
| Demo video | [Loom](https://loom.com) | Record + share in one step |
| Slides (design-heavy) | [Canva](https://canva.com) | Templates + drag-and-drop |
| Refine your pitch text | [Claude](https://claude.ai) | Sharpen framing + wording |
| Debug LLM calls | [LangSmith](https://smith.langchain.com) | Trace + inspect prompts |

---

*Keep this open in a tab. Update it after every hackathon with what worked.*