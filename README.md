<!-- GitHub profile for mubin-attar-007 -->

<h1 align="center">Hi, I'm Mubin Attar 👋</h1>

<p align="center">
  <strong>Applied AI Engineer</strong> &nbsp;·&nbsp; Generative AI &amp; Agentic AI
</p>

<p align="center">
  <a href="https://mubin-attar.vercel.app/">Portfolio</a> &nbsp;·&nbsp;
  <a href="https://mubin-attar.vercel.app/evals">Evaluations</a> &nbsp;·&nbsp;
  <a href="https://www.linkedin.com/in/mubinattar">LinkedIn</a> &nbsp;·&nbsp;
  <a href="https://huggingface.co/mubin-attar">Hugging Face</a>
</p>

I build AI systems people can verify. In **Bench Discovery**, legal reviewers can jump from a claim to the source passage. In **DBWhisper**, users can inspect the SQL behind a number.

I'm based in Ahmedabad, India. I've built software since 2022 and worked on production AI at **Sevina Technologies** since 2024.

## Public projects

### [DBWhisper](https://github.com/mubin-attar-007/dbwhisper) · Text-to-SQL agent

My **LangGraph** agent retrieves table definitions and turns questions into SQL. A validator can block a query or request human approval. Editing approved SQL triggers a fresh check.

In August 2026, I ran **577 policy checks** across four SQL dialects. The validator blocked **343/343** prohibited queries, allowed 210 and flagged 24 for approval. These tests ran without a model or database.

[Try the demo](https://dbwhisper.vercel.app/) · [Test method](https://mubin-attar.vercel.app/evals#dbwhisper-adversarial-sql-policy-corpus) · [Design notes](https://mubin-attar.vercel.app/writing/a-validator-is-not-a-better-prompt)

<details>
<summary><strong>Why I rewrote the first safety test</strong></summary>

My first test could count an API outage as a successful block. A model refusal could also earn a pass before the validator saw any SQL. I retired the score and started feeding SQL directly to the validator.

To reproduce the policy checks from the DBWhisper repository, run `uv run pytest tests/sqlpolicy`.

</details>

### [Hinglish Voice Agent](https://github.com/mubin-attar-007/hinglish-voice-agent) · In development

I'm building a delivery scheduling agent for callers who switch between Hindi and English. If the service saves a booking but the reply times out, the agent rechecks the order before confirming. Retries reuse the same idempotency key to prevent double-booking.

In a **text-only** Gemini evaluation in November 2026, **19 of 20** synthetic scenarios passed. That run had no duplicate bookings or false confirmations. [Why one scenario failed](https://github.com/mubin-attar-007/hinglish-voice-agent/blob/main/docs/METHOD.md#real-model).

## Production work

These case studies use sample data to show my work at Sevina Technologies. The source code is private.

| Product | My work |
| --- | --- |
| [**Bench Discovery**](https://mubin-attar.vercel.app/work/bench-discovery) | As the sole engineer, I built the legal review platform on AWS and the Windows redaction app. The RAG pipeline combines keyword and vector search and flags unsupported claims in Claude’s answers. |
| [**CareLTC**](https://mubin-attar.vercel.app/work/careltc) | I lead engineering for a care platform used by **200+ staff and administrators**. Staff log rounds with an NFC tap. Nurses get alerts for missed check-ins. |
| [**SignFlow**](https://mubin-attar.vercel.app/work/signflow) | I led development of an e-signature system for **50+ users** with single-use signing links and digitally signed, timestamped PDFs. |

## Tools I use

- **AI and retrieval** · Python, LangGraph, Claude, GPT, Gemini, pgvector, LLM evaluation
- **Applications** · FastAPI, PostgreSQL, TypeScript, NestJS, Next.js, React Native, C# and .NET
- **Infrastructure** · AWS (ECS, RDS, S3, Lambda, KMS), Docker, GitHub Actions, Prometheus

<details>
<summary>Archived projects</summary>

- [TradePulse](https://github.com/mubin-attar-007/tradepulse) — An event-driven backtester with a test for look-ahead bias.
- [LLM Studio](https://github.com/mubin-attar-007/llm_studio) — A multi-user chat app that keeps each user's conversations separate.

Both repositories are public for reference and no longer maintained.

</details>

---

**Open to Applied AI Engineer roles.** I can work remotely, join a hybrid or on-site team in India, and travel to customer sites. [Get in touch](https://mubin-attar.vercel.app/contact).
