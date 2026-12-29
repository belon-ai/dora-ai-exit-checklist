# DORA Cloud AI Exit Plan & On-Premise LLM Sizing Checklist

Practical YAML templates and engineering checklists for European financial entities (banks, insurers, regulated institutions) preparing a **DORA Art. 28(8)** exit strategy for cloud LLM APIs and sizing an on-premise open-weight fallback.

Maintained by [belon.ai](https://belon.ai/en/). Full regulatory breakdown and worked examples:
- [DORA exit strategy for a cloud AI provider](https://belon.ai/en/blog/dora-exit-strategy-cloud-ai-provider/)
- [LLM sizing checklist: what to send an engineer](https://belon.ai/en/blog/on-premise-llm-sizing-checklist/)
- [Replace cloud AI APIs with open-weight LLMs](https://belon.ai/en/solutions/replace-cloud-ai-apis/)

## What Is Inside

- [`templates/dora-exit-plan.yaml`](templates/dora-exit-plan.yaml) - fill-in-the-blanks DORA Art. 28(8) / RTS Art. 10 exit plan for an LLM API, mapped to Implementing Regulation (EU) 2024/2956 register fields (`B_06.01.0060`, `B_07.01.0080`).
- [`templates/llm-sizing-intake.yaml`](templates/llm-sizing-intake.yaml) - 9-item engineering intake form to size on-premise GPU hardware in a single pass.

## DORA Art. 28(8) Four Required Parts for an LLM API

| Part | Regulatory Basis | LLM-Specific Requirement |
| --- | --- | --- |
| **Triggers** | Regulation (EU) 2022/2554 Art. 28(8), Art. 28(7); Delegated Regulation (EU) 2024/1773 (RTS) Art. 10 | Include model version deprecation by the provider and quality regression on your evaluation set after a provider model update. |
| **Alternative solutions** | DORA Art. 28(8) ("alternative providers or reincorporate them in-house") | Name a concrete second provider, an open-weight model behind an OpenAI-compatible inference server (e.g. vLLM), or both. |
| **Transition plan** | DORA Art. 28(8), Art. 30(3)(f); Data Act Regulation (EU) 2023/2854 Art. 25(2) & Art. 29(1) (no switching charges from 12 Jan 2027 where applicable) | Steps, owners, and days to repoint the gateway, export prompts/eval sets, re-embed RAG vector indices, and re-run acceptance tests. |
| **Testing** | DORA Art. 28(8); RTS Art. 10 | Periodic shadow run sending anonymised production traffic to the alternative and logging pass/fail quality and latency next to the plan. |

## Why Leaving an LLM API Is Harder Than Leaving a Database

1. **Prompts and eval sets are model-tuned:** switching models is a re-tuning and acceptance-testing project, not a URL swap.
2. **Providers retire models on their own schedule:** deprecation notices force migrations even without a contract dispute.
3. **Embeddings are locked to the embedding model:** moving RAG systems requires storing raw source text and re-embedding the full index.

## 9-Item On-Premise LLM Sizing Checklist

1. **Task profile:** interactive chat, coding, RAG search, document extraction, or overnight batch.
2. **Concurrent users & peak hour:** peak concurrent requests drive KV-cache memory.
3. **Data types, volumes, languages, classification:** determines storage, ingestion pipeline, and network isolation.
4. **Current cloud models & monthly token invoice:** invoice token counts replace headcount guesses.
5. **Latency (TTFT) & prompt context length:** moving from 8K to 32K prompt context quadruples KV-cache memory per request.
6. **Existing racks, power, cooling:** e.g. eight 600 W GPUs require 4.8 kW for GPUs alone.
7. **Network & air-gap constraints:** proxy vs full air-gap staging procedure for weights and driver updates.
8. **Security & compliance owners:** CISO, DPO (GDPR Art. 35(1) DPIA), Risk (DORA Art. 28(3) register), Procurement.
9. **Timeline & fiscal approval window:** hardware lead time vs interim pilot on rented EU GPU capacity.

## Licence

Released under [CC-BY-4.0](LICENSE).
