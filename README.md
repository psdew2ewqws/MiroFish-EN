<div align="center">

<img src="./static/image/MiroFish_logo_compressed.jpeg" alt="MiroFish Logo" width="75%"/>

A Simple and Universal Swarm Intelligence Engine, Predicting Anything

[![GitHub Stars](https://img.shields.io/github/stars/psdew2ewqws/MiroFish-EN?style=flat-square&color=DAA520)](https://github.com/psdew2ewqws/MiroFish-EN/stargazers)
[![GitHub Forks](https://img.shields.io/github/forks/psdew2ewqws/MiroFish-EN?style=flat-square)](https://github.com/psdew2ewqws/MiroFish-EN/network)
[![Docker](https://img.shields.io/badge/Docker-Build-2496ED?style=flat-square&logo=docker&logoColor=white)](https://hub.docker.com/)

</div>

## Overview

**MiroFish-EN** is the English fork of [MiroFish](https://github.com/666ghj/MiroFish) — a next-generation AI prediction engine powered by multi-agent technology.

Upload any document (news, reports, business plans, stories) and describe what you want to predict. MiroFish builds a parallel digital world with thousands of AI agents that interact, debate, and evolve — then generates a detailed prediction report.

**What makes this fork different:**
- Fully translated UI, prompts, and reports (English)
- Multi-provider LLM support (OpenAI, Groq, Together, OpenRouter, any OpenAI-compatible API)
- Automatic rate limit retry
- Lower barrier to entry for English-speaking users

## Quick Start

### Prerequisites

| Tool | Version | Install Check |
|------|---------|---------------|
| **Node.js** | 18+ | `node -v` |
| **Python** | 3.11 - 3.12 | `python --version` |
| **uv** | Latest | `uv --version` |

### 1. Clone & Configure

```bash
git clone https://github.com/psdew2ewqws/MiroFish-EN.git
cd MiroFish-EN

# Create your config
cp .env.example .env
```

Edit `.env` with your API keys:

```env
# LLM Configuration — any OpenAI-compatible API works
# Option 1: OpenAI
LLM_API_KEY=sk-your-openai-key
LLM_BASE_URL=https://api.openai.com/v1
LLM_MODEL_NAME=gpt-4o-mini

# Option 2: Groq (free tier available)
# LLM_API_KEY=gsk_your-groq-key
# LLM_BASE_URL=https://api.groq.com/openai/v1
# LLM_MODEL_NAME=llama-3.3-70b-versatile

# Option 3: OpenRouter (access to Claude, Gemini, etc.)
# LLM_API_KEY=sk-or-your-key
# LLM_BASE_URL=https://openrouter.ai/api/v1
# LLM_MODEL_NAME=anthropic/claude-sonnet-4-20250514

# Option 4: Together AI
# LLM_API_KEY=your-together-key
# LLM_BASE_URL=https://api.together.xyz/v1
# LLM_MODEL_NAME=meta-llama/Llama-3.3-70B-Instruct-Turbo

# Zep Cloud — free tier at https://app.getzep.com/
ZEP_API_KEY=your_zep_api_key
```

### 2. Install Dependencies

```bash
# Install everything (Node + Python)
npm run setup:all
```

> **Note:** If you have Python 3.13+, install Python 3.12 first: `uv python install 3.12`
> Then in `backend/`: `uv sync --python 3.12`

### 3. Start

```bash
npm run dev
```

- **Frontend:** http://localhost:3000
- **Backend API:** http://localhost:5001

## How It Works

1. **Upload** — Drop in a PDF, markdown, or text file as "seed material"
2. **Describe** — Tell MiroFish what you want to predict in plain English
3. **Graph Building** — Extracts entities, relationships, and builds a knowledge graph
4. **Simulation** — Thousands of AI agents interact across two social platforms
5. **Report** — An AI analyst generates a detailed prediction report
6. **Interact** — Chat with any agent in the simulated world

## Use Cases

- **Business Strategy** — "Will my product succeed if I launch in this market?"
- **Market Prediction** — "How will competitors react to our pricing change?"
- **Crisis Simulation** — "What happens if this news leaks? How does public opinion shift?"
- **Content & Stories** — "How would this novel's plot unfold?"
- **Policy Testing** — "If we implement this policy, what are the social consequences?"

## LLM Provider Comparison

| Provider | Model | Cost (per 1M tokens) | Best For |
|----------|-------|---------------------|----------|
| **OpenAI** | gpt-4o-mini | $0.15 in / $0.60 out | Best balance of cost & quality |
| **OpenAI** | gpt-4o | $2.50 in / $10.00 out | Highest quality |
| **Groq** | llama-3.3-70b | Free tier available | Testing & experimentation |
| **OpenRouter** | Any model | Varies | Access to Claude, Gemini, etc. |
| **Together** | Llama-3.3-70B | ~$0.60 in / $0.60 out | Good open-source option |

**Tip:** Start with `gpt-4o-mini` — it's cheap (~$0.30 per simulation) and good enough for most use cases.

## Docker Deployment

```bash
cp .env.example .env
# Edit .env with your keys
docker compose up -d
```

## Tips

- **Rate limits?** The built-in retry handler will auto-wait and retry (up to 5 times)
- **Zep quota?** Free tier supports basic simulations. Create a new account at https://app.getzep.com/ if you hit limits
- **Cost control?** Use fewer agents (10-15) and fewer rounds (10-20) to reduce API costs
- **Python 3.13?** Use `uv python install 3.12` and `uv sync --python 3.12` in the backend directory

## Credits

- Original project: [MiroFish](https://github.com/666ghj/MiroFish) by the MiroFish team
- Simulation engine powered by [OASIS](https://github.com/camel-ai/oasis) (CAMEL-AI)
- Strategic support from Shanda Group

## License

AGPL-3.0 — Same as the original MiroFish project.
