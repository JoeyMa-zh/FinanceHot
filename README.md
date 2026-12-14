# FinanceHot

**一个自己找金融热点、自己写日报的网站。**

每天从一批金融信源里收资料，用大模型筛一遍、独立打两次分，挑出真正值得看的，写成中文标题和摘要；不同来源说的同一件事聚成一个事件，按有多少人在说排出热点；每天早上出一份日报。

基于 [AIHot](https://github.com/KKKKhazix/AIHOT)（数字生命卡兹克）的引擎改造，把行业从 AI 换成了金融，并加了市场数据层。引擎的精选、聚簇、热度算法来自上游，金融信源、评分标准和「今日市场」是这个仓库自己的。

## 它能干什么

- **信源**：RSS、网页列表、JSON 接口、X 账号、微信公众号、脚本推送，六种都能接。信源分三级（官方一手、官方账号与准官方、媒体与个人），各级入选门槛不同。内置中文国际信源（BBC、DW、FT、NYT 中文版等）和金融信源。
- **精选**：预筛之后，同一份评分标准独立打两次分，再按信源分级的门槛决定入选。提示词和门槛全部公开、全部可以改，改标准不用改代码。
- **聚簇与热点**：同一件事官网发一篇、媒体转十篇、X 上吵一天，读者只需要看到一次。热度按事件算不按文章算，48 小时内每个独立来源只算一次。
- **日报、周报、月报**：每天出日报，周一出周报，月初出月报。周末没行情时简报保留过去 48 小时的已发布事件，不开天窗。
- **今日市场**：贪婪恐惧指数、全球指数情绪与当日走势小图、A 股行业与美股板块的领涨领跌泡泡图（可拖拽）、经济事件日历。行情走腾讯财经接口——东方财富的接口对海外 IP 不友好，这里做了适配。
- **影响分析**：高分文章自动排队做市场影响分析，判断这条消息对哪些资产、方向意味着什么。
- **给 Agent 用**：RSS（精选、全部、全文、日报、周报、月报）、公开 API、MCP、Agent Markdown、`llms.txt`，同一份内容给人看也给 Agent 用。
- **后台**：信源管理与试抓、内容诊断、精选评测、每一步单独换模型、付费服务的预算熔断、运行记录与告警。

## 跑起来

需要 Docker、Node.js 24，和一个 OpenAI 兼容的模型 API Key（DeepSeek、千问、智谱都可以）。

```bash
git clone https://github.com/JoeyMa-zh/FinanceHot.git
cd FinanceHot
node scripts/init-env.ts --llm-key <你的模型 API Key>
docker compose up -d --build
```

打开 `http://localhost:3000`。后台在 `/admin`，管理员密码在 `.env` 的 `ADMIN_PASSWORD` 里。

也可以直接部署到 Render，仓库里带了 `render.yaml`。

## 改成你的行业

要改的东西几乎都在 `site/` 和 `industry/` 两个文件夹里，代码基本不用动：

| 文件 | 改什么 |
| --- | --- |
| `site/site.ts` | 站名、行业词、出刊时间、首页文案 |
| `industry/taxonomy.ts`、`industry/topics.json` | 分类、标签、主题 |
| `industry/sources.json` | 首次启动时导入的信源 |
| `industry/prompts/` | 精选标准和写作要求——你的行业 KnowHow 写在这里 |
| `industry/selection.ts` | 入选门槛 |
| `modules/` | 框架里没有、只有你的站要的功能 |

## 技术栈

Node.js 24 · TypeScript · React Router（服务端渲染）· Fastify · PostgreSQL · pg-boss · Tailwind CSS · Docker Compose

## 致谢与许可

引擎基于 [AIHot](https://github.com/KKKKhazix/AIHOT)，感谢数字生命卡兹克把火种交出来。代码使用 MIT 许可证；AIHot 的名字和 Logo 不在许可范围内，本站也不使用。字体有自己的许可，见 `NOTICE`。
