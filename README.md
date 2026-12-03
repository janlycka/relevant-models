<!-- generated from data/trends.db by scripts/render.py, do not edit by hand -->
# Relevant models

> This page is rendered from a SQLite database (`data/trends.db`) by GitHub Actions. See [How this repo works](#how-this-repo-works).

AI models worth knowing about if you build with AI, and why each one matters.

**Last updated:** 3 Dec 2026 (Prague)  
**How the ranking works:** what matters to a working AI developer: capability, whether you can call it through an API today, price for the performance, and how new it is. Vendor benchmark claims are the vendors' own.

## What changed lately

- **Gemini 4 Live (2 Dec):** Google released Gemini 4 Live, a real-time voice model with about 0.39 s to first audio and 79.6% on Tau Voice v2, rolling out in AI Studio and the Gemini Live API. Added at #14. GLM-5.4 now has an API through Mistral Cloud (EU endpoints, $1.40/$4.40 per M tokens). Hy4 flash dropped to keep the list near 20.
- **Amazon Ergo (1 Dec):** Amazon released Ergo at re:Invent, an open-weight 1.1T MoE (55B active) for coding agents, on Bedrock at $1/$3 per M tokens and over 400 tokens/s, with weights on Hugging Face. Added at #10 and to open weights. Gemini 4 Argon's intro price ended, so it is now $4/$20. Muse Ember dropped to keep the list near 20.
- **Step 5 (1 Dec):** StepFun released Step 5, its flagship for agentic work, on the StepFun API (model ID step-5): 1M-token context, text/image/video input, five reasoning-effort levels, $1 in / $2.70 out per M tokens, same price as the September preview. StepFun reports 40 on the Artificial Analysis Intelligence Index, up from 29 for the preview. Added at #17; no weights released.
- **d1.3-ultra (27 Nov):** Liquid AI released d1.3-ultra, its strongest hosted decision model, in the Liquid console (OpenRouter and Vercel 'soon'). It ties for #1 on the Artificial Analysis Decision Index v2.1 at 76.4 and adds ranking, number/date extraction from images and audio, and audio time spans. Added at #16; Gemini Decision 1 dropped to keep the list at 20, since d1.3-ultra and Jev now cover that slot at lower input prices.
- **GigaChat 4 (26 Nov):** Sber released GigaChat 4 as open weights under MIT: 708B MoE with 41B active, 1M-token context, Reasoning and Instant modes in one checkpoint; Sber reports 71.26% on Terminal-Bench 2.0 in Reasoning mode. Added at #15; Inkling 2 Small retired to keep the list at 20.

## Ranked

| # | Model | Vendor | Released | Best for | Why you should care | Source |
|---|---|---|---|---|---|---|
| 1 | Claude Fable 5.2 | Anthropic | 9 Nov 2026 | Mathematicians, the hardest open-ended technical work | It's the model for heavy reasoning and math: 1,000 Fable agents formalized Fermat's Last Theorem in Lean in 30 h (Opus 5.5 managed 26% in 18 h), and it solved two open black-hole physics problems. Same model as Mythos 5.2 but with cyber/bio safeguards. Up to 30% faster than 5.1, $8/$40 per M tokens (fast mode $16/$80), `claude-fable-5-2`, also on AWS, Google Cloud and Azure. | [anthropic.com](https://www.anthropic.com/claude-fable-and-mythos-5-2) |
| 2 | GPT-6.2 Astra | OpenAI | 17 Nov 2026 | Maximum capability for the hardest professional and coding work | OpenAI's new frontier model replaces GPT-6 Astra at 20% lower prices: $8 in / $40 out per M tokens, $0.40 cached input. On the API as gpt-6.2-astra, with Ultrafast at launch. | [openai.com](https://openai.com/index/introducing-gpt-6-2-astra-sol/), [OpenAI docs: discounted windows](https://developers.openai.com/api/docs/guides/background) |
| 3 | Gemini 4 Neon | Google | 18 Nov 2026 | Fast frontier coding, agents and knowledge work | Google's new top generally available model: #3 overall at 61 on the AA Intelligence Index (xhigh) and #1 on the AA Coding Agent Index, at $3/$15 per M tokens ($0.15 cached) with a 1M context. In the Gemini API via AI Studio, Gemini for business, Antigravity and the Gemini app. | [blog.google](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-neon/) |
| 4 | GPT-6.2 Sol | OpenAI | 17 Nov 2026 | Coding, computer use, pro work at scale | Replaces GPT-6.1 Sol with better results on fewer output tokens at the same price: $2 in / $10 out per M tokens, $0.10 cached input. On the API as gpt-6.2-sol. | [openai.com](https://openai.com/index/introducing-gpt-6-2-astra-sol/), [OpenAI docs: discounted windows](https://developers.openai.com/api/docs/guides/background) |
| 5 | Claude Opus 5.5 | Anthropic | 22 Sep 2026 | Everyday coding and agent work | Anthropic's recommended daily driver: about Fable 5.1 level at $4/$20 with $0.20 cache reads, and 40% cheaper to run than Opus 5. | [anthropic.com](https://www.anthropic.com/claude-opus-5-5) |
| 6 | Gemini 4 Hydrogen | Google | 12 Nov 2026 | Fast everyday coding and agent execution | Google's fast workhorse that edges out Argon on the AA Intelligence Index (51 vs 50 at default, 54 at xhigh) at a flat $1.50/$7.50 across its 1M context, with up to 1M output and four thinking levels. `gemini-4-hydrogen` on the Gemini API and AI Studio. | [blog.google](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-hydrogen/) |
| 7 | Gemini 4 Argon | Google | 13 Oct 2026 | Long-horizon engineering, multimodal input | Google's GA frontier model: 1M unified input/output window with long decode. The $2/$10 intro price ended 30 Nov; it now costs $4/$20 per M tokens, the same as Gemini 4 Carbon, so Neon or Hydrogen are usually the better buy. | [aistudio.google.com](https://aistudio.google.com/learn/gemini-4-argon-developer-guide), [ai.google.dev](https://ai.google.dev/gemini-api/docs/pricing) |
| 8 | GPT-6.1 Terra | OpenAI | Oct 2026 | High-volume computer use and office automation | Fast and cheap at $1/$5; on par with Astra on Agents' Last Exam at a tenth of Astra's per-token price. | [openai.com](https://openai.com/index/introducing-gpt-6-1-terra/) |
| 9 | Kimi K3.1 Pro | Moonshot AI | 2 Nov 2026 (weights) | Open-weight frontier agentic coding | The biggest open-weight model here: 2.8T MoE / 104B active, 1M context, text+image. API as `kimi-k3.1-pro`; custom license. | [huggingface.co](https://huggingface.co/moonshotai/Kimi-K3.1-Pro) |
| 10 | Amazon Ergo | Amazon | 1 Dec 2026 | Fast, cheap open-weight agentic coding | Amazon's first open-weight frontier model: a 1.1T MoE with 55B active, 1M context and 128K output, text only. On Bedrock as `amazon.ergo-1.0` at $1 in / $3 out per M tokens ($0.03 cached) and over 400 tokens/s; Amazon's own table puts it at 74.2% on DeepSWE, behind Kimi K3.1 Pro's 77.9%, but at much lower cost per task. Weights on Hugging Face, vLLM/SGLang support from day one. | [docs.aws.amazon.com](https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-amazon-ergo-1-0.html), [huggingface.co](https://huggingface.co/Amazon-FMR/Ergo), [aws.amazon.com](https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-ergo-open-weight-foundation-model-amazon-bedrock/) |
| 11 | Qwen4-Max | Alibaba (Qwen) | 16 Nov 2026 | Alibaba's flagship for coding, agents and visual reasoning | Now generally available on the QwenCloud API: a 2.4T-parameter MoE with 71B active per token, native vision and a 1M-token context. Alibaba says it is #6 on Code Arena and cuts cost per task about 60% versus Qwen3.8-Max. | [alibabacloud.com](https://www.alibabacloud.com/en/press-room/alibaba-unveils-qwen4-max) |
| 12 | DeepSeek-V4.1-Flash-1017 | DeepSeek | 17 Oct 2026 | Cheap strong open model, self-hosting | MIT-licensed 763B weights with a 1M context; it posts strong DeepSWE/Terminal-Bench scores on DeepSeek's own tables. | [huggingface.co](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1017) |
| 13 | LongCat-2.5 | Meituan | Nov 2026 (weights) | Open-weight agentic coding under MIT | 1.6T MoE / ~48B active with native image and video input; MIT license. Meituan's own scores put it near Claude Opus 5 on coding-agent benchmarks. | [huggingface.co](https://huggingface.co/meituan-longcat/LongCat-2.5) |
| 14 | Gemini 4 Live | Google | 2 Dec 2026 | Real-time voice agents that talk, think and watch a screen | Google's new live audio model answers in about 0.39 s (over 3x faster than Gemini 3.8 Live), scores 79.6% on Tau Voice v2 at high thinking, and can speak up on its own when a camera or screen feed changes. Rolling out in Google AI Studio and the Gemini Live API with 2,000+ preset voices. | [blog.google](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-4-live-gemini-4-live-translate/) |
| 15 | MAI Code 2 | Microsoft | 17 Nov 2026 | Everyday enterprise coding at a low price | Microsoft's coding model, with a high-volume Code 2 Flash sibling. Microsoft claims 98% of GPT-6.1 Sol's coding performance at 40% of the cost (at a promotional price). Available in GitHub Copilot now; Code 2 Flash is in limited preview on Microsoft Foundry. | [microsoft.ai](https://microsoft.ai/news/introducing-mai-code-2-and-mai-code-2-flash/) |
| 16 | GLM-5.4 | Z.ai | 23 Nov 2026 | Long agentic coding, and code that builds video, games and CAD | Z.ai's first Loop Transformer: 28 layers of its 750B GLM-5 base run twice, which Z.ai says puts it on par with 2T-3T parameter models. Now on an API: Mistral Cloud serves it on EU endpoints as `zai-glm-5-4` (1M context, up to 128K output, image input, thinking mode) at $1.40 in / $4.40 out per M tokens. Also in the GLM Coding Plan, ZCode and Z.ai Chat; open weights are promised later. | [z.ai](https://z.ai/blog/glm-5.4), [mistral.ai](https://mistral.ai/news/glm-5-4/) |
| 17 | GigaChat 4 | Sber | 26 Nov 2026 | Self-hosted long-context agents | GigaChat 4: an MIT-licensed open-weight 708B MoE (41B active) with a 1M-token context and Reasoning/Instant modes in one checkpoint. | [giga.chat](https://giga.chat/blog/en/posts/gigachat-4-tech-report), [huggingface.co](https://huggingface.co/ai-sage/GigaChat4-708B-A41B) |
| 18 | d1.3-ultra | Liquid AI | 27 Nov 2026 | Calibrated classify, rank and extract decisions | Liquid's new top decision model: like Jev, it returns probabilities instead of generated text, and adds ranking/top-k plus reading numbers and dates from pictures and audio. #1 (tied) on the Artificial Analysis Decision Index v2.1 at 76.4, about 191 ms per task, $0.042 per M input tokens, in the Liquid console now. | [x.com/liquidai](https://x.com/liquidai/status/2126374995399975380), [artificialanalysis.ai](https://artificialanalysis.ai/decision-models/d1-3-ultra) |
| 19 | Step 5 | StepFun | 1 Dec 2026 | Cheap long-running agentic coding | StepFun's new API flagship for agentic work: 1M context, text/image/video input, five reasoning-effort levels, at $1 in / $2.70 out per M tokens. StepFun says it scores 40 on the Artificial Analysis Intelligence Index (up from 29 for Step 5 Preview) with 53% fewer output tokens per task. Weights not released. | [stepfun.com](https://www.stepfun.com/step-5), [platform.stepfun.ai (pricing)](https://platform.stepfun.ai/docs/en/pricing/details) |
| 20 | Jev 1.14 | TypeSafe AI | 14 Oct 2026 | Classifying, routing and scoring stuff in under a second | It's not a chatbot but a fast classifier: send it a state plus typed questions (Choice, Score, yes/no "Noul", Box) and get calibrated probabilities back in 70–500 ms instead of generated text. It never returns a type error, costs $0.042 per M input tokens, and output is free. | [docs.typesafe.ai](https://docs.typesafe.ai/models) |
| 21 | Inkling 2 Mini | Thinking Machines Lab | 20 Nov 2026 | Local agentic coding on a laptop | 26.4B/3.4B-active looped MoE that fits in about 20GB, so it runs offline on a laptop; Thinking Machines says it leads open models under 100B on DeepSWE v1.1 (48.2%). Apache 2.0 weights on Hugging Face, also on Tinker. | [thinkingmachines.ai](https://thinkingmachines.ai/news/inkling-2-mini/), [huggingface.co](https://huggingface.co/thinkingmachines/Inkling-2-Mini) |

Prices are USD per million input/output tokens at standard API rates unless noted.

## Open weights worth running

Downloadable weights; the note gives the license.

- **Kimi K3.1 Pro**: open now, custom license
- **Amazon Ergo**: open now, Amazon Ergo Open-Weights License (commercial use OK)
- **DeepSeek-V4.1-Flash-1017**: open now, MIT
- **LongCat-2.5**: MIT license, weights on Hugging Face
- **GigaChat 4**: open now, MIT (708B); 37B-A4B sibling is noncommercial
- **Inkling 2 Mini**: open now, Apache 2.0

## Fast/cheap specialists

- **d1.3-ultra**: top-scoring decision model, ~190 ms
- **Jev 1.14**: classify and route in under a second

---

Refreshed on weekday mornings (Prague). Models are re-ranked by developer relevance (capability, API availability, price/performance, novelty), and every entry links a primary source checked at refresh time.

## How this repo works

A small, domain-agnostic trend-tracking pipeline. AI models are the first domain.

```
research (today: a scheduled assistant; planned: LangChain agents on a private VPS)
   │  scripts/upsert.py  (add / update / retire items, sources, change notes)
   ▼
data/trends.db  (SQLite, committed: the single source of truth)
   │  push to main → .github/workflows/render.yml → scripts/render.py
   ▼
README.md · reports/<domain>.md · reports/<domain>.pdf  (generated, never hand-edited)
```

| Domain | Last updated | Reports |
|---|---|---|
| Relevant models (`ai-models`) | 3 Dec 2026 | [Markdown](reports/ai-models.md) · [PDF](reports/ai-models.pdf) |

Schema: [`db/schema.sql`](db/schema.sql) · Architecture and how to add a domain: [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md)
