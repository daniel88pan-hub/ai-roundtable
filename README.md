# AI圆桌 — AI Roundtable

A WeChat-style group chat where one question goes to several AI models in parallel, in the same thread.

Ask once, get several answers — then let the models debate, and let the deputy summarise.

## What it does

- **Parallel answers:** send one question to the selected models at the same time. Each model replies in the same chat, with per-model fault isolation — if one fails, the others still answer.
- **Debate mode:** 1–3 rounds. Round 1: each member states a position. Later rounds: members rebut the previous round. Muse closes with a summary / verdict.
- **Deputy summary:** Muse (deputy leader) summarises the latest round — consensus, disagreements, likely errors, and a recommendation.
- **@-to-address-one:** use @MemberName to call only that member; otherwise all enabled members join.
- **Pinned group rules:** editable rules, injected into every member system prompt. Current rules: conclusion first, speak plainly; say it directly when you disagree, with reasons; say clearly when you are unsure, do not invent.
- **Long-term memory:** the owner profile is prepended to every call, so answers fit the owner context.
- **Member management:** add any OpenAI-compatible model (name, base URL, model ID, paid flag), edit or switch members on/off, or set @-only reply.
- **Usage stats:** per member — calls today (local), total tokens, official remaining quota (always unknown, providers do not return it).
- **Persistent history:** sessions with create / delete, records persist across refresh and close.
- **Config export / import:** export downloads `ai-roundtable-config.json` with members, URLs, model IDs, switches, rules and memory — never API keys. Keys are stored server-side and must be re-entered after restore.
- **Cost safety:** paid models need a per-send checkbox confirmation before sending (with the debate-round multiplier shown). Paid models are never auto-retried; free models retry up to 3 times. An idempotency key prevents double-charging on a retried send.

## Members (7, all enabled)

| Member | Model | Endpoint | Paid |
| --- | --- | --- | --- |
| Muse | built-in, deputy leader | — | No |
| Gemini | gemini-3.5-flash-lite | generativelanguage.googleapis.com/v1beta/openai | No |
| 智谱 GLM | glm-4.7-flash | open.bigmodel.cn/api/paas/v4 | No |
| 豆包 | doubao-seed-2-1-lite-260915 | ark.cn-beijing.volces.com/api/v3 | Yes |
| DeepSeek | deepseek-chat | api.deepseek.com/v1 | Yes |
| Groq | llama-3.3-70b-versatile | api.groq.com/openai/v1 | No |
| Grok | grok-4.7 | api.x.ai/v1 | Yes |

Note: Grok (xAI) is a different provider from Groq — Grok is listed separately above.

## Roles (3 levels, no fixed jobs)

- **Owner (Daniel):** decides members, participation, fees, keys, group rules and long-term memory, and approves all paid calls.
- **Deputy leader (Muse):** answers, summarises consensus, flags contradictions / likely errors, and gives the debate verdict. Cannot change owner settings or authorise paid calls.
- **Ordinary members:** only answer.

Who answers depends on the question, the per-send roster and @-mentions — jobs are not fixed.

## Tech

TypeScript / React web app, with a server layer for model calls and persistent sessions.

## Security note

API keys are never committed to this repository, never shown back in the UI (only 已配置 / 未配置), and are excluded from config exports. To use a model, add your own key in Member Management.

## Status

Built and in daily use as a personal multi-model discussion tool. The live instance is currently set to 2 debate rounds (default 1).
