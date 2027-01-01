# RSS-to-Social Drafts: Same Post Re-Drafted Every Day, No Dedup Despite the README Claiming It → Static-Data Dedup Marked After a Successful Save, Native Google Sheets Review Queue, Raw HTTP LLM Call With Retry

- **Library entry:** #02
- **Source workflow:** `02-rss-to-social-drafts.json` (n8n 2.x; shipped file inspected against n8n 2.50.12)
- **Status:** Run as shipped and passed on local n8n 2.50.12 on 2027-01-01 (see Test Evidence) — using local stand-ins for the RSS feed, the LLM (a local OpenAI-compatible mock) and Google Sheets; a real Google Sheets write and real-LLM draft quality have not been tested. Workflow ships with a placeholder RSS URL, a placeholder sheet URL and no stored LLM key — the user adds their own Header Auth credential and Google account after import.

---

## Symptoms

An RSS-to-social-drafts workflow whose documentation promised deduplication that the workflow simply did not have:

1. **The same post was re-drafted every day.** A Schedule Trigger plus a plain RSS read fetched the feed daily, and the processing node only ever took `items[0]` — the newest post. With no record of what had already been drafted, the same article burned a fresh LLM call and produced a fresh set of drafts on every run.
2. **The README claimed dedup; the JSON had none.** The workflow's own notes admitted "there is no deduplication" while the README said the opposite — documentation written ahead of the implementation, never reconciled.
3. **Metadata vanished mid-flow.** The formatting step was a Set node that only wrote `drafts` and `status`; Set nodes don't pass other fields through by default, so `title`, `link` and `summary` were lost — the "drafts" arrived with no idea which post they belonged to.
4. **The output went nowhere.** The chain ended at a placeholder "scheduler webhook" URL on an example domain — there was no review queue at all, and a failed LLM call simply lost that run's draft.

## Root Cause

Several compounding causes: state (which posts are already drafted) was never given a home, so dedup was impossible no matter what the README said; the Format Drafts Set node does not pass upstream fields through by default, and the downstream write did not pull the title and link back from upstream nodes by expression, so the post's title and link were lost; the LLM HTTP call carried no retry, so a transient provider hiccup lost that run's draft; and the chain ended at a placeholder endpoint instead of a real destination a human could review.

## The Fix

- **Real deduplication with a safe write order.** **Already Drafted? (dedup)** (Code node) hashes the item's `guid` (falling back to its link, then its title) with FNV-1a into a `post_key` (`post-` plus 8 hex digits) and checks that key against the `seenPosts` map in the workflow's **static data**; an already-seen post returns zero items and stops the run. **Remember Post as Drafted** (Code node) runs **last** and records the key **only after the row has been successfully appended to the review queue** (it reads the key back from the upstream dedup item, because a Sheets append doesn't echo non-column fields). If the model call or the sheet append fails, the workflow stops before marking, and the post is retried on the next run instead of being lost.
- **A real review queue replaces the fake scheduler endpoint.** The placeholder scheduler webhook is replaced by the native **Google Sheets** node appending one row per drafted post to a review queue (sheetName `gid=0`, cached tab name `Social Drafts`), with exactly six columns: `post_title, post_link, post_key, drafts, status, drafted_at`. The workflow only drafts — nothing is auto-posted, by design.
- **Queue rows keep their post metadata.** **Format Drafts** (`set` v3.4) writes only `drafts` (from `choices[0].message.content`) and stamps `status: "needs_human_review"`, but the queue row still receives the post's title and link because the Sheets node pulls them by expression from upstream nodes (`$('Pick Latest Post')…` for title/link, `$('Already Drafted? (dedup)')…` for `post_key`) — not because Format Drafts passes them through.
- **Retry on the LLM call.** Drafting is an **HTTP Request** node (v4.2) POSTing to `https://api.openai.com/v1/chat/completions`, and it carries `retryOnFail: true, maxTries: 3, waitBetweenTries: 5000`, so a transient provider failure is retried instead of losing the run. The prompt asks for three drafts in HOOK/POST/TAGS format, drafting from title and summary only, forbidding invented claims, and keeping the original link in every draft.

## Key Nodes in the Fixed Workflow

| Node | Type | Role |
|---|---|---|
| Daily Schedule | `scheduleTrigger` (v1.2) | Fires daily at 09:00 |
| Read RSS Feed | `rssFeedRead` | Loads the configured feed URL |
| Pick Latest Post | `code` | Emits `items[0]` only: `title`, `link`, `guid`, truncated `summary` |
| Already Drafted? (dedup) | `code` | FNV `post_key` checked against static-data `seenPosts`; already-seen → zero items out |
| Draft Social Posts (your LLM key) | `httpRequest` (v4.2) | POSTs to `api.openai.com/v1/chat/completions`, model `gpt-4o-mini`, Header Auth credential; `retryOnFail` 3 tries / 5 s |
| Format Drafts | `set` (v3.4) | Writes only `drafts` + `status: needs_human_review` |
| Save Drafts to Google Sheet | `googleSheets` (native) | Appends the 6-column queue row; title/link/post_key pulled from upstream nodes by expression |
| Remember Post as Drafted | `code` | Records the `post_key` in static data — only after the append succeeded |

12 nodes total, including 4 sticky notes carrying the setup walkthrough.

## Honest Boundaries

- **Schedule-based, newest item only.** Fetching is a Daily Schedule trigger (09:00) plus a plain Read RSS Feed node, and Pick Latest Post takes `items[0]` only — the workflow drafts at most one post per day, and the existing backlog is not drafted (by construction). Dedup therefore covers that newest item.
- **Raw HTTP LLM call.** There is no native LLM chain and no structured output parser in the shipped file: the endpoint is `api.openai.com/v1/chat/completions` with model `gpt-4o-mini` set in the node (any OpenAI-compatible endpoint can be substituted by editing the node's URL and model), authenticated with a generic Header Auth credential.
- **Single combined text output.** The model reply is stored as one combined `drafts` text (HOOK/POST/TAGS inside the one blob), not as separate per-platform fields; a non-compliant model reply is passed through as the `drafts` text rather than failing loudly, and human review is enforced by the `needs_human_review` status.
- **Dedup key limits.** The key is built from `guid` (falling back to link, then title), so a post whose guid changes — or, in a guid-less feed, whose link changes — will be drafted again.
- **Draft quality not proven.** Real-model draft quality depends on the user's model; no claim about it is made here.
- **Real Google Sheets write not proven.** The 2027-01-01 re-run appended the queue row to a local stand-in that receives exactly the row values the shipped Sheets node is configured to append; an append into a real Google account's sheet has not been demonstrated for the shipped file.

## Test Evidence (summary)

**Shipped file: run as shipped, passed — local n8n 2.50.12, 2027-01-01, with local stand-ins for the RSS feed, the LLM and Google Sheets.** The shipped workflow JSON was first verified by direct inspection — node types and connections, the FNV `post_key` dedup code and its mark-after-append position, the LLM node's retry settings, and the review queue's six-column mapping all match this entry — and was then run as shipped in a local n8n 2.50.12 instance (production mode, so static data persists). In the test copy, the RSS URL pointed at a local feed serving the pack's own sample item, the LLM URL pointed at a local OpenAI-compatible mock, and the Google Sheets node was replaced by a local stand-in that receives exactly the row values the shipped node is configured to append; all other nodes, connections, code, expressions and retry settings are the shipped file's own.

- **First run — passed.** The feed was read, the mock LLM was called once, and the queue stand-in read back exactly one row with all 6 columns (`post_title, post_link, post_key, drafts, status, drafted_at`); the row's `post_key` (`post-1eb48dde`) matches an independent FNV-1a calculation over the sample item's guid (`https://example.com/post`) character for character.
- **Second run, same feed — passed.** The run stopped at **Already Drafted? (dedup)**: the mock LLM was not called again, no new queue row was appended, and the read-back still held exactly one row — the `seenPosts` dedup works as shipped.
- **Failed append leaves the post unmarked — confirmed.** In an earlier round of this same re-run, a stand-in construction fault made the save step fail after the LLM had been called, and the post was not marked as drafted; the corrected run then drafted and saved it in full. This confirms the shipped write order: a post is marked only after its queue append succeeds, so a failed run is retried instead of losing the draft.

**Stand-in scope.** The RSS feed, the LLM and Google Sheets in this run were local stand-ins or mocks, not the real services: a real Google Sheets write and real-LLM draft quality have not been tested by this run — see Honest Boundaries.

### Appendix — code inference (not shipped-file run evidence)

The note below is an inference from reading the shipped code. It is kept as an inspection note only and is **not** run evidence for the shipped file:

- **R2 — Repeat-run behaviour (code inference):** with the same latest post, **Already Drafted? (dedup)** returns zero items, so the LLM, format and queue nodes never run and the queue gains no new row — this follows from the shipped dedup code and its mark-after-append write order. It does not depend on any trigger cursor: the shipped file uses a Schedule Trigger, not a feed trigger.

## 中文小结

症状：同一篇文章每天被重复起草烧钱、README 声称有去重而工作流根本没有、草稿丢标题和原文链接、末端是个假调度端点没有复核队列、LLM 调用失败即丢稿。根因：已处理状态无处存放导致去重无从谈起、Format Drafts（Set）默认不透传上游字段且下游写入未用表达式回引上游致标题／链接丢失、LLM HTTP 调用缺重试且瞬时抖动即丢稿、链条终点是占位端点而非真目的地。修法（以盘上 v3.1 发货 JSON 逐节点实读为准）：去重是真修好的部分——Already Drafted? (dedup) 用 FNV-1a 把 guid（缺失时退 link、再退 title）哈希成 post_key 查静态数据 seenPosts，命中输出 0 条停跑，队列 append 成功后才由 Remember Post as Drafted 标记（失败则下轮重试不丢稿）；假调度端点换成原生 Google Sheets 复核队列，实为 6 列（post_title, post_link, post_key, drafts, status, drafted_at），队列行里的标题/链接是 Sheets 节点用表达式回上游节点取的；LLM 调用补上 retryOnFail 3 次／间隔 5 秒的重试。诚实边界：仍是定时（Daily Schedule 09:00）＋RSS 读取、每天只处理最新 1 条、不处理存量 backlog；LLM 仍是裸 HTTP 调用（httpRequest 写死 POST api.openai.com/v1/chat/completions、模型 gpt-4o-mini、Header Auth 凭据，改 URL／model 可接任意 OpenAI 兼容接口），无原生 LLM Chain、无结构化解析；输出是单个 drafts 文本块（内含 HOOK/POST/TAGS 三稿格式）、不分平台字段、不自动发帖；去重键以 guid 为主，guid 变更（无 guid 时 link 变更）会重复起草；真实模型草稿质量未在本条证明范围。测试证据口径：发货版已于 2027-01-01 在本地 n8n 2.50.12 按发货 JSON 实跑通过（首跑落表替身回读 6 列齐、post_key 与独立 FNV-1a 计算逐字一致；同 feed 二跑去重命中停跑、LLM 零调用、队列零新增；落表失败的那轮文章未被标记、修正后首跑仍完整起草落表，反证「落表成功后才标记」的写序）；其中 RSS、LLM 与 Sheets 均为本地替身／mock，真实 Google Sheets 写入与真实 LLM 草稿质量未测；文末附注的 R2 是对发货代码的推论记录，不是发货版实跑证据。

Verified locally on n8n 2.50.12. Need this pattern adapted and tested against your live payload within 24h? Book a $29 Fixed-Scope Workflow Rescue → https://ko-fi.com/c/8e5fb59175
