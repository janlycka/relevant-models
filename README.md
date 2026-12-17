<!-- generated from data/trends.db by scripts/render.py, do not edit by hand -->
# Relevant models

> This page is rendered from a SQLite database (`data/trends.db`) by GitHub Actions. See [How this repo works](#how-this-repo-works).

AI models worth knowing about if you build with AI, and why each one matters.

**Last updated:** 17 Dec 2026 (Prague)  
**How the ranking works:** what matters to a working AI developer: capability, whether you can call it through an API today, price for the performance, and how new it is. Vendor benchmark claims are the vendors' own.

## What changed lately

- **Gemini Live 1 GA (16 Dec):** Google made Gemini Live 1 generally available on the Gemini API's free and paid tiers: its production real-time voice and video model, with better multi-step tool completion and voice stability than Gemini 4 Live, plus a new Live Interactions API over WebRTC and WebSocket. It takes #17 and Gemini 4 Live is retired from the list (it stays active for existing integrations). Also new but not ranked: Gemini Live Duplex 1 (v1beta, full-duplex), Gemini Titanium (cyber-defense model for approved partners only) and Meta's Muse Video 2 and Muse Image 2 media models.
- **Gemini Decision 2 and Kimi K3.1 Pro in Copilot (15 Dec):** Google released Gemini Decision 2 on the Decisions API: more accurate and lower latency than Decision 1 at the same $0.10 per M input tokens, zero output tokens, over text, images, video, audio and PDFs. Added at #20 and to fast/cheap; LongCat-2.5 retired to keep the list at 20. Kimi K3.1 Pro is now GA in GitHub Copilot on usage-based plans. Google also made Lyria 4 music generation GA ($0.10 per song), not ranked.
- **DeepSeek-V4.1-Flash-1214 and MiniMax M4-Highspeed (14 Dec):** DeepSeek updated V4.1 Flash to the 1214 version: same deepseek-flash API name and prices, MIT weights on Hugging Face, and vendor-reported gains in agentic coding, computer use and parallel tool calls. It replaces the 1017 version at #14. MiniMax opened M4-Highspeed, a faster M4 tier at $1.60 in / $6.20 out per M tokens.
- **GPT-6.3 Astra (11 Dec):** OpenAI released GPT-6.3 Astra, its new flagship for coding and professional work. It is the first Astra that understands audio and video natively, is served 25% faster in the API, and keeps GPT-6.2 Astra's prices ($8 in / $40 out per M tokens). It takes #2 and GPT-6.2 Astra is retired. Also: from 12 Jan 2027, Gemini 4 cache writes cost 1.25x the base input rate, with a default 5-minute minimum TTL for the 95% read discount.
- **Gemini 4 Argon deprecated, Carbon takes its slot (1 Dec):** Google deprecated Gemini 4 Argon: from 15 Dec it can no longer be picked in AI Studio and API calls to gemini-4-argon reroute to Gemini 4 Carbon at the same /0 per M tokens. Carbon, Google's most capable reasoning model, is generally available on the paid Gemini API, so it returns to the list at #7 and Argon is retired. Carbon can spend more thinking tokens, so check thinking_level, max output and timeouts before 15 Dec.

## Ranked

| # | Model | Vendor | Released | Best for | Why you should care | Source |
|---|---|---|---|---|---|---|
| 1 | Claude Fable 5.2 | Anthropic | 9 Nov 2026 | Mathematicians, the hardest open-ended technical work | It's the model for heavy reasoning and math: 1,000 Fable agents formalized Fermat's Last Theorem in Lean in 30 h (Opus 5.5 managed 26% in 18 h), and it solved two open black-hole physics problems. Same model as Mythos 5.2 but with cyber/bio safeguards. Up to 30% faster than 5.1, $8/$40 per M tokens (fast mode $16/$80), `claude-fable-5-2`, also on AWS, Google Cloud and Azure. | [anthropic.com](https://www.anthropic.com/claude-fable-and-mythos-5-2) |
| 2 | GPT-6.3 Astra | OpenAI | 11 Dec 2026 | OpenAI's flagship for the hardest coding and professional work, now with native audio and video | Replaces GPT-6.2 Astra at the same price ($8 in / $40 out per M tokens, $0.40 cached) and is served 25% faster; on the API as gpt-6.3-astra, GA in GitHub Copilot. | [openai.com](https://openai.com/index/introducing-gpt-6-3-astra/), [GitHub changelog](https://github.blog/changelog/2026-12-11-gpt-6-3-astra-in-github-copilot/) |
| 3 | Gemini 4 Neon | Google | 18 Nov 2026 | Fast frontier coding, agents and knowledge work | Google's new top generally available model: #3 overall at 61 on the AA Intelligence Index (xhigh) and #1 on the AA Coding Agent Index, at $3/$15 per M tokens ($0.15 cached) with a 1M context. In the Gemini API via AI Studio, Gemini for business, Antigravity and the Gemini app. | [blog.google](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-neon/) |
| 4 | GPT-6.2 Sol | OpenAI | 17 Nov 2026 | Coding, computer use, pro work at scale | Replaces GPT-6.1 Sol with better results on fewer output tokens at the same price: $2 in / $10 out per M tokens, $0.10 cached input. On the API as gpt-6.2-sol. | [openai.com](https://openai.com/index/introducing-gpt-6-2-astra-sol/), [OpenAI docs: discounted windows](https://developers.openai.com/api/docs/guides/background) |
| 5 | Claude Opus 5.5 | Anthropic | 22 Sep 2026 | Everyday coding and agent work | Anthropic's recommended daily driver: about Fable 5.1 level at $4/$20 with $0.20 cache reads, and 40% cheaper to run than Opus 5. | [anthropic.com](https://www.anthropic.com/claude-opus-5-5) |
| 6 | Gemini 4 Hydrogen | Google | 12 Nov 2026 | Fast everyday coding and agent execution | Google's fast workhorse that edges out Argon on the AA Intelligence Index (51 vs 50 at default, 54 at xhigh) at a flat $1.50/$7.50 across its 1M context, with up to 1M output and four thinking levels. `gemini-4-hydrogen` on the Gemini API and AI Studio. | [blog.google](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-hydrogen/) |
| 7 | Gemini 4 Carbon | Google | 10 Nov 2026 (API GA) | Hardest reasoning, long agentic coding runs | Google's most capable reasoning model, generally available on the paid Gemini API as `gemini-4-carbon` at $4/$20 per M tokens with a 1M context and up to 1M output via long decode. It replaces Gemini 4 Argon, whose API calls reroute to Carbon from 15 Dec. | [blog.google](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-carbon/), [aistudio.google.com](https://aistudio.google.com/docs/models/gemini-4-carbon), [Gemini API release notes](https://ai.google.dev/gemini-api/docs/changelog) |
| 8 | GPT-6.1 Terra | OpenAI | Oct 2026 | High-volume computer use and office automation | Fast and cheap at $1/$5; on par with Astra on Agents' Last Exam at a tenth of Astra's per-token price. | [openai.com](https://openai.com/index/introducing-gpt-6-1-terra/) |
| 9 | Kimi K3.1 Pro | Moonshot AI | 2 Nov 2026 (weights) | Open-weight frontier agentic coding | The biggest open-weight model here: 2.8T MoE / 104B active, 1M context, text+image. API as kimi-k3.1-pro; custom license. GA in GitHub Copilot since 15 Dec (hosted on Fireworks, off by default for Business/Enterprise). | [huggingface.co](https://huggingface.co/moonshotai/Kimi-K3.1-Pro), [github.blog](https://github.blog/changelog/2026-12-15-kimi-k3-1-pro-is-now-available-in-github-copilot/) |
| 10 | Amazon Ergo | Amazon | 1 Dec 2026 | Fast, cheap open-weight agentic coding | Amazon's first open-weight frontier model: a 1.1T MoE with 55B active, 1M context and 128K output, text only. On Bedrock as `amazon.ergo-1.0` at $1 in / $3 out per M tokens ($0.03 cached) and over 400 tokens/s; Amazon's own table puts it at 74.2% on DeepSWE, behind Kimi K3.1 Pro's 77.9%, but at much lower cost per task. Weights on Hugging Face, vLLM/SGLang support from day one. | [docs.aws.amazon.com](https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-amazon-ergo-1-0.html), [huggingface.co](https://huggingface.co/Amazon-FMR/Ergo), [aws.amazon.com](https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-ergo-open-weight-foundation-model-amazon-bedrock/) |
| 11 | Qwen4-Max | Alibaba (Qwen) | 16 Nov 2026 | Alibaba's flagship for coding, agents and visual reasoning | Now generally available on the QwenCloud API: a 2.4T-parameter MoE with 71B active per token, native vision and a 1M-token context. Alibaba says it is #6 on Code Arena and cuts cost per task about 60% versus Qwen3.8-Max. | [alibabacloud.com](https://www.alibabacloud.com/en/press-room/alibaba-unveils-qwen4-max) |
| 12 | MiniMax M4 | MiniMax | 3 Dec 2026 | Cheap frontier-scale API model with a 1M context | MiniMax's new flagship: a 2.74T MoE with 66B active and a 1M-token context, on the MiniMax API at $0.80 in / $3.10 out per M tokens ($0.05 cached). A faster M4-Highspeed tier costs $1.60 in / $6.20 out. MiniMax says open weights will follow; they are not out yet. | [platform.minimax.io](https://platform.minimax.io/docs/pricing/overview), [x.com/MiniMax_AI](https://x.com/MiniMax_AI/status/2128508504067436763), [x.com/MiniMax_AI](https://x.com/MiniMax_AI/status/2132492682094133596) |
| 13 | Muse Ember 1.1 | Meta | 8 Dec 2026 | Very cheap subagents: tool calls, extraction, routing | Meta's smallest model, updated: Meta says it is better at agents, coding and multimodal work at about half the cost per task of Ember 1.0. Free through 15 Dec, then $0.07/$0.35 per M tokens (30% cheaper, cached input 50% off, no long-prompt premium). muse-ember-1.1 on the Meta Model API and Muse Code, plus Google Cloud, Cloudflare, Oracle, OpenRouter, Vercel and others. | [research.meta.ai](https://research.meta.ai/blog/muse-ember-1-1) |
| 14 | DeepSeek-V4.1-Flash-1214 | DeepSeek | 14 Dec 2026 | Cheap strong open model for coding agents, self-hosting | DeepSeek's updated Flash: MIT-licensed 763B weights with a 1M context, better computer use and parallel tool calls, served as deepseek-flash at unchanged prices. | [api-docs.deepseek.com](https://api-docs.deepseek.com/updates), [huggingface.co](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214) |
| 15 | Qwen4-35B-A3B | Alibaba (Qwen) | 4 Dec 2026 | Small open multimodal model you can run locally | A 35B MoE with only about 3B active, natively multimodal, with a 1M-token context, so it runs fast on modest hardware. Apache 2.0 weights on Hugging Face (BF16, FP8, GGUF) with day-one transformers, vLLM, SGLang, llama.cpp and MLX support; Qwen says it beats the dense Qwen3.8-27B. Also served on Qwen Cloud as qwen4-35b-a3b. | [huggingface.co](https://huggingface.co/Qwen/Qwen4-35B-A3B), [huggingface.co blog](https://huggingface.co/blog/qwen4) |
| 16 | Nano Banana 3 | Google | 8 Dec 2026 | Image generation and editing you can build on | Google DeepMind's new image model edits single objects while keeping the rest of the scene, splits images into layers with transparent backgrounds, and can return layered SVG with editable text via the API. Native 1K/2K with upscaling to 4K/8K. In the Gemini API paid tier and AI Studio with a paid key. | [blog.google](https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/) |
| 17 | Gemini Live 1 | Google | 16 Dec 2026 | Production voice and video agents that talk in real time | Google's new GA live model for real-time voice and video, on free and paid tiers, with better multi-step tool use and steadier voices in long sessions than Gemini 4 Live. Runs over WebRTC from browsers and apps or the existing Live API WebSocket, with 70+ languages and 2,000+ preset voices. | [ai.google.dev](https://ai.google.dev/gemini-api/docs/models/gemini-live-1), [ai.google.dev release notes](https://ai.google.dev/gemini-api/docs/changelog) |
| 18 | GLM-5.4 | Z.ai | 23 Nov 2026 | Long agentic coding, and code that builds video, games and CAD | Z.ai's first Loop Transformer: 28 layers of its 750B GLM-5 base run twice, which Z.ai says puts it on par with 2T-3T parameter models. Now on two clouds: Mistral Cloud serves it on EU endpoints as `zai-glm-5-4` (1M context, up to 128K output, image input, thinking mode) at $1.40 in / $4.40 out per M tokens, and since 4 Dec it is GA on Amazon Bedrock for eligible enterprise customers via US and Global cross-Region inference profiles. Also in the GLM Coding Plan, ZCode and Z.ai Chat; open weights are promised later. | [z.ai](https://z.ai/blog/glm-5.4), [mistral.ai](https://mistral.ai/news/glm-5-4/), [aws.amazon.com](https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-bedrock-glm-5-4/) |
| 19 | d1.3-ultra | Liquid AI | 27 Nov 2026 | Calibrated classify, rank and extract decisions | Liquid's new top decision model: like Jev, it returns probabilities instead of generated text, and adds ranking/top-k plus reading numbers and dates from pictures and audio. #1 (tied) on the Artificial Analysis Decision Index v2.1 at 76.4, about 191 ms per task, $0.042 per M input tokens, in the Liquid console now. | [x.com/liquidai](https://x.com/liquidai/status/2126374995399975380), [artificialanalysis.ai](https://artificialanalysis.ai/decision-models/d1-3-ultra) |
| 20 | Gemini Decision 2 | Google | 15 Dec 2026 | Fast yes/no, choice and rubric decisions over any media | Google's second decision model: more accurate and faster than Decision 1 at the same $0.10 per M input tokens with free output. One pass answers up to 1,000 typed questions over text, images, video, audio or PDFs (up to 262K tokens), good for routing, policy checks and live-media classification. On the Gemini Decisions API (v1beta) as gemini-decision-2. | [ai.google.dev](https://ai.google.dev/gemini-api/docs/models/gemini-decision-2), [ai.google.dev pricing](https://ai.google.dev/gemini-api/docs/pricing) |

Prices are USD per million input/output tokens at standard API rates unless noted.

## Open weights worth running

Downloadable weights; the note gives the license.

- **Kimi K3.1 Pro**: open now, custom license
- **Amazon Ergo**: open now, Amazon Ergo Open-Weights License (commercial use OK)
- **DeepSeek-V4.1-Flash-1214**: open now, MIT
- **Qwen4-35B-A3B**: open now, Apache 2.0

## Fast/cheap specialists

- **Muse Ember 1.1**: $0.07/$0.35 per M tokens after 15 Dec
- **d1.3-ultra**: top-scoring decision model, ~190 ms
- **Gemini Decision 2**: Google decision model, same price as Decision 1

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
| Relevant models (`ai-models`) | 17 Dec 2026 | [Markdown](reports/ai-models.md) · [PDF](reports/ai-models.pdf) |

Schema: [`db/schema.sql`](db/schema.sql) · Architecture and how to add a domain: [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md)
