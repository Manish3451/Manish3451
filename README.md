### Hi, I'm Manish

**I build AI products and ship them.** Calls nobody answers, documents someone retypes, answers buried in files: I find
what is costing a business time, design the fix, build it end to end and put it live.

AI engineer at Revalgo AI, where I do this for 13 industrial distributors. I'm taking on freelance projects.

[mandalmanish.com](https://mandalmanish.com) · [manishmandal192@gmail.com](mailto:manishmandal192@gmail.com) ·
[LinkedIn](https://www.linkedin.com/in/manishmandal192) · [Book a call](https://cal.com/manish-mandal-ofbw27)

---

#### My products

Each one started as one question, has its own eval, and is live. The code is public.
Every number says where it came from: *measured*, *simulated* or *synthetic data*.

| Product | What it does | Result |
|---|---|---|
| [**Earshot**](https://github.com/Manish3451/earshot) · [live](https://earshot.mandalmanish.com) | Voice agents for small businesses in Hindi, Hinglish and English. It hears when you stop, answers in a Hindi voice made on a GPU, books through real tools and stops when you talk over it. | 0.33–0.73 s from the caller going quiet to the answer starting, down from 2.13 s *(measured, small samples)* |
| [**Continuity**](https://github.com/Manish3451/continuity) · [live](https://continuity.mandalmanish.com) | A back-office desk for small US freight brokers. It reads a load's papers, checks them against 8 money rules, holds the lines with a problem and chases the carrier. AI reads the papers; plain code decides the money. | 10 / 10 loads fully right from clean PDFs, office scans and phone photos *(synthetic data)* |
| [**Relay**](https://github.com/Manish3451/relay) · [live](https://relay.mandalmanish.com) | A platform for phone agents that do the work: answer, book, reschedule, call back, hand over to a person. Every action goes through a checked tool layer; Postgres itself refuses a double booking. | 148 / 150 scripted calls passed on a holdout set, 0 double bookings *(simulated)* |
| [**Folio**](https://github.com/Manish3451/folio) · [live](https://folio.mandalmanish.com) | Document intelligence with proof for every value. PDFs, scans and photos become schema JSON, with the page, box and quote behind each field. Anything doubtful goes to a person. | 98.0% field accuracy on 150 invoices, 22 / 22 planted errors caught *(synthetic data)* |
| [**Plate**](https://github.com/Manish3451/plate) · [live](https://manishmandal192--plate.us-east.modal.run) | A voice-first food log for Android. Say what you ate in Hinglish, English or Telugu, or show it your plate. The LLM decides; the server does the arithmetic. | 11 / 12 scripted talks, 11 / 12 foods right on public food photos *(measured)* |

#### In production at Revalgo AI

- **Cut RAG latency from about 45 s to about 5 s**, with no loss in retrieval quality: a learning-to-rank stage, a
  fine-tuned BGE re-ranker and a Qwen 0.6B model.
- **Multi-agent purchase order automation** (LangGraph on Azure Functions): 95% accuracy on extraction and financial checks.
- **Hybrid search** (embeddings + BM25) product recommendations at 90%+ retrieval accuracy.
- **Prompt-regression and RAG eval harness** that replaced about 2 hours of manual review per iteration.

#### Also built

- [**mdshrink**](https://github.com/Manish3451/mdshrink): an MCP server that turns PDFs and screenshots into compact
  Markdown before they reach Claude Code: 5–10× fewer tokens, fully local. On PyPI as `mdshrink-mcp`.
- [**CodeArena**](https://github.com/Manish3451/CoderArena): real-time 1v1 coding battles with a LangGraph commentary agent.
- [**GPT-2 from scratch**](https://github.com/Manish3451/LLM-From-Scratch): tokeniser, attention, pretraining, then
  fine-tuned for spam classification at 97%+ accuracy.

#### How I work

Eval first, then build. I write down what "done" means, build a small test set, measure, fix and measure again.
I aim for systems that show their evidence, say "I don't know" when they should, and are cheap enough to run.

#### Toolbox

`Python` `FastAPI` `PyTorch` `LangGraph` `RAG` `Hybrid search` `Rerankers` `Evals` `Voice (STT/TTS, VAD, WebSockets)`
`OCR` `Postgres` `pgvector` `React` `Modal` `Supabase` `Azure`

---
<sub>Hyderabad, India · Works across US, UK and EU time zones</sub>
