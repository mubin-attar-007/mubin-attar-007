# Mubin Attar · Applied AI Engineer

**Generative AI**  ·  **Agentic AI**  ·  **Retrieval-Augmented Generation**  ·  **LLM Evaluation**

[Portfolio ↗](https://mubin-attar.vercel.app/)  ·  [Evaluations](https://mubin-attar.vercel.app/evals)  ·  [LinkedIn](https://www.linkedin.com/in/mubinattar)  ·  [Hugging Face](https://huggingface.co/mubin-attar)  ·  [Contact](https://mubin-attar.vercel.app/contact)

I build AI systems that people can check. A lawyer can open the passage behind a claim. An analyst can inspect the SQL behind a number. A caller hears “booked” only after the agent checks the saved order.

I'm an **AI/ML Engineer at Sevina Technologies**, based in Ahmedabad, India. I've been building software since 2022 and shipping AI products since 2024.

| **343 / 343** | **19 / 20** | **3 products** |
| :---: | :---: | :---: |
| Prohibited SQL queries blocked | Synthetic text scenarios passed | In production at Sevina |
| [DBWhisper](https://mubin-attar.vercel.app/evals#dbwhisper-adversarial-sql-policy-corpus) | [Hinglish Voice Agent](https://github.com/mubin-attar-007/hinglish-voice-agent/blob/main/docs/METHOD.md#real-model) | [Case studies](https://mubin-attar.vercel.app/work) |

## Selected work

### 🟢 01 · [DBWhisper](https://github.com/mubin-attar-007/dbwhisper) — Text-to-SQL agent

`Open source`  `Python`  `LangGraph`  `pgvector`

Ask a question in plain English. DBWhisper retrieves the relevant table definitions and writes SQL. A separate validator decides whether to allow the query, block it or request human approval. Editing an approved query triggers a fresh check.

| Blocked | Allowed | Sent for review | Total |
| ---: | ---: | ---: | ---: |
| **343** | **210** | **24** | **577** |

My first test could count an API outage as a successful block. I rebuilt the suite to test the validator directly. The August 2026 results cover SQL policy enforcement across four dialects. Query accuracy needs its own evaluation.

**[Try the demo ↗](https://dbwhisper.vercel.app/)**  ·  [Read the design notes](https://mubin-attar.vercel.app/writing/a-validator-is-not-a-better-prompt)

### 🟣 02 · [Hinglish Voice Agent](https://github.com/mubin-attar-007/hinglish-voice-agent) — Delivery scheduling

`In development`  `Gemini`  `FastAPI`  `Hindi + English`

> **“Nahi nahi, 6 baje ke baad.”**  
> “No, no, after six.”

Only one delivery slot matched. The agent booked it correctly, but my test expected the caller to name the exact slot. That's why I kept the score at **19/20**.

The November 2026 Gemini run used synthetic text conversations. It recorded **zero duplicate bookings and zero false confirmations**. Live audio needs a separate evaluation.

**[Explore the code ↗](https://github.com/mubin-attar-007/hinglish-voice-agent)**  ·  [Read the failure analysis](https://github.com/mubin-attar-007/hinglish-voice-agent/blob/main/docs/METHOD.md#real-model)

### 🔵 03 · [Bench Discovery](https://mubin-attar.vercel.app/work/bench-discovery) — Legal document review

`In production`  `Claude`  `Hybrid RAG`  `PostgreSQL`  `AWS`

As the sole engineer, I built the web platform and a Windows redaction app. The retrieval pipeline combines keyword and vector search. Reviewers can jump from an answer to the source passage and see which claims lack supporting evidence.

**[View the case study ↗](https://mubin-attar.vercel.app/work/bench-discovery)**

## More production work at Sevina

| Product | What I built |
| --- | --- |
| [**CareLTC**](https://mubin-attar.vercel.app/work/careltc) | I lead engineering for a care platform used by **200+ staff and administrators**. Staff log rounds with an NFC tap. Nurses get alerts for missed check-ins. |
| [**SignFlow**](https://mubin-attar.vercel.app/work/signflow) | I led development of an e-signature system for **50+ users** with single-use signing links and digitally signed, timestamped PDFs. |

The three Sevina products have private source code. Their case studies use sample data.

## Tools I use

- **AI and retrieval** · Python, LangGraph, Claude, GPT, Gemini, pgvector, LLM evaluation
- **Applications** · FastAPI, PostgreSQL, TypeScript, NestJS, Next.js, React Native, C# and .NET
- **Infrastructure** · AWS (ECS, RDS, S3, Lambda, KMS), Docker, GitHub Actions, Prometheus

**Earlier projects** · [TradePulse](https://github.com/mubin-attar-007/tradepulse) for event-driven backtesting and [LLM Studio](https://github.com/mubin-attar-007/llm_studio) for multi-user AI chat. Both are archived.

---

### Let's work together

I'm open to **Applied AI, Generative AI and Agentic AI engineering roles**. I can work remotely, join a hybrid or on-site team in India and travel to customer sites.

**[Get in touch ↗](https://mubin-attar.vercel.app/contact)**  ·  [Connect on LinkedIn](https://www.linkedin.com/in/mubinattar)
