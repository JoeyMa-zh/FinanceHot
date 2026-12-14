# FinanceHot

**A site that finds financial hot topics and writes its own daily briefing.**

Every day it collects material from a set of financial sources, screens it with a large model, scores it twice independently, and keeps what is actually worth reading, with Chinese headlines and summaries. Reports of the same story from different sources are clustered into one event and ranked by how many sources are talking about it. A daily briefing comes out every morning.

Built by adapting the [AIHot](https://github.com/KKKKhazix/AIHOT) engine (by Khazix, 数字生命卡兹克) from AI to finance, with a market-data layer added. The selection, clustering and heat algorithms come from upstream; the financial sources, scoring rubric and "Today's Market" are this repository's own.

## What it does

- **Sources**: RSS, web listing pages, JSON APIs, X accounts, WeChat Official Accounts, and script push — six kinds. Sources are tiered (official first-hand; official and semi-official accounts; media and individuals), each tier with its own selection threshold. Built-in Chinese-language international sources (BBC, DW, FT, NYT Chinese, etc.) plus financial sources.
- **Selection**: after pre-screening, the same rubric scores each item twice independently, then tier thresholds decide what gets in. Prompts and thresholds are fully public and editable — change the standard without changing code.
- **Clustering and heat**: one story gets an official post, ten media rewrites and a day of argument on X; readers only need to see it once. Heat is computed per event, not per article: within 48 hours, each independent source counts once.
- **Daily, weekly and monthly briefings**: a daily briefing every day, a weekly on Mondays, a monthly at the start of the month. On weekends with no market action, the briefing keeps the past 48 hours of published events instead of going blank.
- **Today's Market**: fear-and-greed index, global index sentiment with intraday sparklines, draggable bubble charts of A-share sectors and US sector leaders/laggards, and an economic calendar. Quotes come from the Tencent Finance API — Eastmoney's API is unfriendly to overseas IPs, so this adapts around it.
- **Impact analysis**: high-scoring articles automatically queue for market-impact analysis — which assets a story matters for, and in which direction.
- **For agents**: RSS (selected, all, full text, daily, weekly, monthly), a public API, MCP, Agent Markdown and `llms.txt` — the same content for people and for agents.
- **Admin**: source management and trial fetches, content diagnostics, selection evaluation, per-step model switching, budget breakers for paid services, run history and alerts.

## Run it

You need Docker, Node.js 24, and an API key for any OpenAI-compatible model (DeepSeek, Qwen, Zhipu GLM, etc.).

```bash
git clone https://github.com/JoeyMa-zh/FinanceHot.git
cd FinanceHot
node scripts/init-env.ts --llm-key <your model API key>
docker compose up -d --build
```

Open `http://localhost:3000`. The admin is at `/admin`; the admin password is `ADMIN_PASSWORD` in `.env`.

It can also deploy straight to Render — the repository ships a `render.yaml`.

## Make it your field

Nearly everything to change lives in `site/` and `industry/`; the code itself mostly stays as is:

| File | What to change |
| --- | --- |
| `site/site.ts` | Site name, field terms, publishing times, home page copy |
| `industry/taxonomy.ts`, `industry/topics.json` | Categories, tags, topics |
| `industry/sources.json` | Sources imported on first start |
| `industry/prompts/` | Selection rubric and writing requirements — your field's know-how goes here |
| `industry/selection.ts` | Selection thresholds |
| `modules/` | Features the framework doesn't have and only your site needs |

## Stack

Node.js 24 · TypeScript · React Router (server-side rendering) · Fastify · PostgreSQL · pg-boss · Tailwind CSS · Docker Compose

## Acknowledgements and license

The engine is based on [AIHot](https://github.com/KKKKhazix/AIHOT) — thanks to Khazix for handing over the spark. The code is MIT-licensed; the AIHot name and logo are not covered by the license and are not used by this site. Fonts carry their own licenses; see `NOTICE`.
