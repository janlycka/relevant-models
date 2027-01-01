<!-- generated from data/trends.db by scripts/render.py, do not edit by hand -->
# Relevant models

> This page is rendered from a SQLite database (`data/trends.db`) by GitHub Actions. See [How this repo works](#how-this-repo-works).

AI models worth knowing about if you build with AI, and why each one matters.

**Last updated:** 1 Jan 2027 (Prague)  
**How the ranking works:** what matters to a working AI developer: capability, whether you can call it through an API today, price for the performance, and how new it is. Vendor benchmark claims are the vendors' own.

## What changed lately

- **Grok 5 beta (31 Dec):** SpaceX Super Intelligence launched Grok 5 in beta at $2/$6 per M tokens (50% off during the beta; apply to join). Vendor benchmarks put it near Opus 5.6 and GPT-6.3 Astra at far lower cost per task. Enters at #5; GPT-6.1 Terra retires to keep the list tight. Also noted, not ranked: River AI's River-1-Base, an open-weight 2.66T base model (52.8B active, 1M context) with no post-trained version yet.
- **MiniCPM-o 5.5 open weights:** OpenBMB released MiniCPM-o 5.5 under Apache 2.0: a 35B-A3B MoE omni model that watches live video and audio while speaking and calling tools, with a hosted API on ModelBest. Notable for local real-time voice agents; not added to the ranking. No major new model from the big labs in the 29-30 Dec sweep.
- **Kimi K3.2 Flash on Moonshot's own API (28 Dec):** Kimi K3.2 Flash is now self-serve on the Kimi API Platform at the same price as OpenRouter: $0.30 input, $1.20 output and $0.006 cached input per M tokens, flat across the 1M context. Open weights are still pending. Rank unchanged at #14.
- **Kimi K3.2 Flash API on OpenRouter (25 Dec):** Kimi K3.2 Flash went live on OpenRouter, served by Moonshot AI, at $0.30/$1.20 per M tokens with a 1M context. Moonshot's own API platform still says contact sales, and open weights are still pending. Enters at #14 as a fast/cheap pick.
- **Open-weight flash models from Tencent and Ant (24-25 Dec):** Tencent released Hy4.1 flash (220B total incl. 64B Engram, 12B active, text+image, 1M context, Tencent Hy License) and Ant's inclusionAI released Ling-3.3-flash (560B MoE, 25B active, text/image/video, 1M context, MIT, AA Intelligence Index 41) on Hugging Face. Noted, not ranked for now.

## Ranked

| # | Model | Vendor | Released | Best for | Why you should care | Source |
|---|---|---|---|---|---|---|
| 1 | Claude Fable 5.2 | Anthropic | 9 Nov 2026 | Mathematicians, the hardest open-ended technical work | It's the model for heavy reasoning and math: 1,000 Fable agents formalized Fermat's Last Theorem in Lean in 30 h (Opus 5.5 managed 26% in 18 h), and it solved two open black-hole physics problems. Same model as Mythos 5.2 but with cyber/bio safeguards. Up to 30% faster than 5.1, $8/$40 per M tokens (fast mode $16/$80), `claude-fable-5-2`, also on AWS, Google Cloud and Azure. | [anthropic.com](https://www.anthropic.com/claude-fable-and-mythos-5-2) |
| 2 | Claude Opus 5.6 | Anthropic | 21 Dec 2026 | Agentic coding, front-end and vision-heavy work | Same price as Opus 5.5 ($4/$20 per MTok, 1M context); Anthropic reports 57.6% on FrontierCode 2.0 vs 44.1% for GPT-6.3 Astra. Thinking is always on, and safeguards may redirect some bio, cyber and crypto requests. | [anthropic.com](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6) |
| 3 | GPT-6.3 Astra | OpenAI | 11 Dec 2026 | OpenAI's flagship for the hardest coding and professional work, now with native audio and video | Replaces GPT-6.2 Astra at the same price ($8 in / $40 out per M tokens, $0.40 cached) and is served 25% faster; on the API as gpt-6.3-astra, GA in GitHub Copilot. | [openai.com](https://openai.com/index/introducing-gpt-6-3-astra/), [GitHub changelog](https://github.blog/changelog/2026-12-11-gpt-6-3-astra-in-github-copilot/) |
| 4 | Gemini 4 Neon | Google | 18 Nov 2026 | Fast frontier coding, agents and knowledge work | Google's new top generally available model: #3 overall at 61 on the AA Intelligence Index (xhigh) and #1 on the AA Coding Agent Index, at $3/$15 per M tokens ($0.15 cached) with a 1M context. In the Gemini API via AI Studio, Gemini for business, Antigravity and the Gemini app. | [blog.google](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-neon/) |
| 5 | Grok 5 | SpaceX Super Intelligence | 31 Dec 2026 (beta) | Cheap frontier-class coding, engineering and knowledge work | SpaceX Super Intelligence's new frontier model, in beta: a 1.8T looped transformer at  in /  out per M tokens (--.20 cached), half price during the beta, with 1M context coming at 3x the price after it. Its own table puts it at 60 on the AA Intelligence Index v5.1.1 (Opus 5.6 65, Astra 61, Neon 59) at a much lower cost per task. API access means applying to join the beta. | [spacexsi.com](https://spacexsi.com/news/grok-5) |
| 6 | GPT-6.2 Sol | OpenAI | 17 Nov 2026 | Coding, computer use, pro work at scale | Replaces GPT-6.1 Sol with better results on fewer output tokens at the same price: $2 in / $10 out per M tokens, $0.10 cached input. On the API as gpt-6.2-sol. | [openai.com](https://openai.com/index/introducing-gpt-6-2-astra-sol/), [OpenAI docs: discounted windows](https://developers.openai.com/api/docs/guides/background) |
| 7 | Claude Sonnet 5.6 | Anthropic | 21 Dec 2026 | High-volume coding and everyday work | The cheaper Claude ($2/$10 per MTok, same as 5.5), now the Free-plan default; Anthropic reports 52.1% on FrontierCode 2.0. | [anthropic.com](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6) |
| 8 | Gemini Helium | Google | 18 Dec 2026 | Fast everyday coding, parallel subagents and high-volume workloads | Replaces Gemini 4 Hydrogen at the same flat $1.50/$7.50 per M tokens ($0.075 implicit cache) with a 1M context and five thinking levels; scores 55 on the AA Intelligence Index v5.1 at xhigh (up from 50 for Hydrogen) while using over 40% fewer output tokens at default thinking. GA on the Gemini API (`gemini-helium`, free and paid tiers) and Google AI Studio. | [blog.google](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/), [Gemini API release notes](https://ai.google.dev/gemini-api/docs/changelog) |
| 9 | Gemini 4 Carbon | Google | 10 Nov 2026 (API GA) | Hardest reasoning, long agentic coding runs | Google's most capable reasoning model, generally available on the paid Gemini API as `gemini-4-carbon` at $4/$20 per M tokens with a 1M context and up to 1M output via long decode. It replaces Gemini 4 Argon, whose API calls reroute to Carbon from 15 Dec. | [blog.google](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-carbon/), [aistudio.google.com](https://aistudio.google.com/docs/models/gemini-4-carbon), [Gemini API release notes](https://ai.google.dev/gemini-api/docs/changelog) |
| 10 | Kimi K3.1 Pro | Moonshot AI | 2 Nov 2026 (weights) | Open-weight frontier agentic coding | The biggest open-weight model here: 2.8T MoE / 104B active, 1M context, text+image. API as kimi-k3.1-pro; custom license. GA in GitHub Copilot since 15 Dec (hosted on Fireworks, off by default for Business/Enterprise). | [huggingface.co](https://huggingface.co/moonshotai/Kimi-K3.1-Pro), [github.blog](https://github.blog/changelog/2026-12-15-kimi-k3-1-pro-is-now-available-in-github-copilot/) |
| 11 | Amazon Ergo | Amazon | 1 Dec 2026 | Fast, cheap open-weight agentic coding | Amazon's first open-weight frontier model: a 1.1T MoE with 55B active, 1M context and 128K output, text only. On Bedrock as `amazon.ergo-1.0` at $1 in / $3 out per M tokens ($0.03 cached) and over 400 tokens/s; Amazon's own table puts it at 74.2% on DeepSWE, behind Kimi K3.1 Pro's 77.9%, but at much lower cost per task. Weights on Hugging Face, vLLM/SGLang support from day one. | [docs.aws.amazon.com](https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-amazon-ergo-1-0.html), [huggingface.co](https://huggingface.co/Amazon-FMR/Ergo), [aws.amazon.com](https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-ergo-open-weight-foundation-model-amazon-bedrock/) |
| 12 | Qwen4-Max | Alibaba (Qwen) | 16 Nov 2026 | Alibaba's flagship for coding, agents and visual reasoning | Now generally available on the QwenCloud API: a 2.4T-parameter MoE with 71B active per token, native vision and a 1M-token context. Alibaba says it is #6 on Code Arena and cuts cost per task about 60% versus Qwen3.8-Max. | [alibabacloud.com](https://www.alibabacloud.com/en/press-room/alibaba-unveils-qwen4-max) |
| 13 | GLM-5.4 | Z.ai | 23 Nov 2026 (weights 23 Dec) | Open-weight agentic coding, long-context reasoning and video/game/CAD code | Z.ai's 754B Loop Transformer flagship (28 layers looped twice, 1M context, 128K output, text/image/video/file input), now open-weight on Hugging Face with day-one SGLang, vLLM, TokenSpeed and Transformers support. API at $1.40/$4.40 per M tokens ($0.26 cached) on Z.ai and Mistral Cloud (`zai-glm-5-4`), and GA on Amazon Bedrock. | [z.ai](https://z.ai/blog/glm-5.4), [mistral.ai](https://mistral.ai/news/glm-5-4/), [aws.amazon.com](https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-bedrock-glm-5-4/), [huggingface.co](https://huggingface.co/zai-org/GLM-5.4) |
| 14 | Kimi K3.2 Flash | Moonshot AI | 22 Dec 2026 (Kimi API 28 Dec) | Fast, cheap subagents for coding and agent workflows | Moonshot's first Flash model: 1M context, native image and video input, reasoning always on. Public API via OpenRouter (served by Moonshot) at $0.30 in / $1.20 out per M tokens; Moonshot's own API platform still says contact sales, and open weights are still pending. | [platform.kimi.ai](https://platform.kimi.ai/docs/guide/kimi-k3-2-flash-quickstart), [openrouter.ai](https://openrouter.ai/moonshotai/kimi-k3.2-flash) |
| 15 | Mistral 5 Flash | Mistral AI | 17 Dec 2026 (preview) | Cheap open model for coding agents and everyday workloads | Mistral's new open flagship, built with NVIDIA: a 422B MoE with 24B active that Mistral says matches DeepSeek V4.1 Flash on its own coding eval and scores 40.4 on the AA Intelligence Index. Preview on the Mistral API at $0.21 in / $0.60 out per M tokens, on OpenRouter, and as weights on Hugging Face. | [mistral.ai](https://mistral.ai/news/mistral-5/), [huggingface.co](https://huggingface.co/mistralai/NemoChonk-Flash-422B-A24B-Preview) |
| 16 | Muse Ember 1.1 | Meta | 8 Dec 2026 | Very cheap subagents: tool calls, extraction, routing | Meta's smallest model, updated: Meta says it is better at agents, coding and multimodal work at about half the cost per task of Ember 1.0. Free through 15 Dec, then $0.07/$0.35 per M tokens (30% cheaper, cached input 50% off, no long-prompt premium). muse-ember-1.1 on the Meta Model API and Muse Code, plus Google Cloud, Cloudflare, Oracle, OpenRouter, Vercel and others. | [research.meta.ai](https://research.meta.ai/blog/muse-ember-1-1) |
| 17 | DeepSeek-V4.1-Flash-1214 | DeepSeek | 14 Dec 2026 | Cheap strong open model for coding agents, self-hosting | DeepSeek's updated Flash: MIT-licensed 763B weights with a 1M context, better computer use and parallel tool calls, served as deepseek-flash at unchanged prices. | [api-docs.deepseek.com](https://api-docs.deepseek.com/updates), [huggingface.co](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214) |
| 18 | Mistral 5 Nano | Mistral AI | 17 Dec 2026 (preview) | Strong open model that fits on a single GPU | A 95B MoE with 7B active that runs on one NVIDIA Hopper GPU; Mistral says it beats Mistral Large 4 while running over 15x faster. Preview on the Mistral API at $0.105 in / $0.30 out per M tokens, plus weights on Hugging Face. | [mistral.ai](https://mistral.ai/news/mistral-5/), [huggingface.co](https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview) |
| 19 | Qwen4-35B-A3B | Alibaba (Qwen) | 4 Dec 2026 | Small open multimodal model you can run locally | A 35B MoE with only about 3B active, natively multimodal, with a 1M-token context, so it runs fast on modest hardware. Apache 2.0 weights on Hugging Face (BF16, FP8, GGUF) with day-one transformers, vLLM, SGLang, llama.cpp and MLX support; Qwen says it beats the dense Qwen3.8-27B. Also served on Qwen Cloud as qwen4-35b-a3b. | [huggingface.co](https://huggingface.co/Qwen/Qwen4-35B-A3B), [huggingface.co blog](https://huggingface.co/blog/qwen4) |
| 20 | Nano Banana 3 | Google | 8 Dec 2026 | Image generation and editing you can build on | Google DeepMind's new image model edits single objects while keeping the rest of the scene, splits images into layers with transparent backgrounds, and can return layered SVG with editable text via the API. Native 1K/2K with upscaling to 4K/8K. In the Gemini API paid tier and AI Studio with a paid key. | [blog.google](https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/) |
| 21 | Gemini Live 1 | Google | 16 Dec 2026 | Production voice and video agents that talk in real time | Google's new GA live model for real-time voice and video, on free and paid tiers, with better multi-step tool use and steadier voices in long sessions than Gemini 4 Live. Runs over WebRTC from browsers and apps or the existing Live API WebSocket, with 70+ languages and 2,000+ preset voices. | [ai.google.dev](https://ai.google.dev/gemini-api/docs/models/gemini-live-1), [ai.google.dev release notes](https://ai.google.dev/gemini-api/docs/changelog) |

Prices are USD per million input/output tokens at standard API rates unless noted.

## Open weights worth running

Downloadable weights; the note gives the license.

- **Kimi K3.1 Pro**: open now, custom license
- **Amazon Ergo**: open now, Amazon Ergo Open-Weights License (commercial use OK)
- **GLM-5.4**: open now, GLM-5.4 License (commercial use OK; >$1B-revenue MaaS hosts need Z.ai security review)
- **Mistral 5 Flash**: open now (preview), Mistral Ecosystem Open-Weight 5 license (modified MIT; big companies and model hosters need a deal)
- **DeepSeek-V4.1-Flash-1214**: open now, MIT
- **Mistral 5 Nano**: open now (preview), Mistral Ecosystem Open-Weight 5 license (modified MIT; big companies and model hosters need a deal)
- **Qwen4-35B-A3B**: open now, Apache 2.0

## Fast/cheap specialists

- **Kimi K3.2 Flash**: $0.30/$1.20 per M tokens, 1M context
- **Muse Ember 1.1**: $0.07/$0.35 per M tokens after 15 Dec
- **Mistral 5 Nano**: $0.105/$0.30 per M tokens, single-GPU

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
| Relevant models (`ai-models`) | 1 Jan 2027 | [Markdown](reports/ai-models.md) · [PDF](reports/ai-models.pdf) |

Schema: [`db/schema.sql`](db/schema.sql) · Architecture and how to add a domain: [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md)
