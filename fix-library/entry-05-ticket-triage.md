# Support Ticket Triage: Fake Addresses Passed Validation and the Ticket Log Was a Placeholder HTTP Post → A Bare "@" Check and a Log Step That Landed Nowhere Durable → A Dedicated Regex Validation Node (the Same Regex as Workflows 01/07) and a Native Google Sheets Ticket Log

- **Library entry:** #05
- **Source workflow:** `04-support-ticket-triage.json` (n8n 2.x; developed and tested on n8n 2.50.12, isolated local instance)
- **Status:** Fixed and test-verified locally (see Test Evidence). Workflow ships with placeholder URLs and a placeholder sheet reference only, with the Sheets node set to OAuth2 authentication (authentication: "oAuth2") and no credential object stored in the file — the user connects their own Google account and Slack webhook after import.

---

## Symptoms

This was the second most substantial logic in its pack — a transparent keyword classifier, not a one-line prompt — and it still failed a first-time buyer in two ways, one at the front door and one at the back:

1. **The email validation only checked for "@".** The original validation accepted any address containing an `@` character. An address like `a@b` — no domain suffix, nothing a reply could ever reach — passed as valid, was classified, alerted and "logged" like a real ticket. The pack's own standards were not even consistent on this point: workflow 07 in the same pack used a proper format regex, while 04 (like the original 01) settled for the substring check. A support workflow whose first job is "can we reply to this person?" was not actually checking that.
2. **The ticket log was a placeholder HTTP Request node.** Both outputs of the original chain — the urgent Slack alert and the ticket log — were HTTP nodes. For the log that meant a correctly triaged ticket was POSTed to a placeholder endpoint the buyer was expected to replace with "their own receiver": there was no sheet, no table, no durable record a small business could open and work from. If the Slack alert was missed, the ticket existed nowhere else. "Logged" was a claim about intent, not about anywhere a row actually landed.

Underneath both: the classifier itself was not broken. Its keyword lists, priorities and SLA targets were real, readable logic, and they were left alone in this fix — stated plainly here so the fix is not credited with rebuilding the part that already worked.

## Root Cause

Two separate shortcuts, one per symptom. The validation was written as the cheapest possible guard — "does the string contain an `@`?" — instead of a format check, and no test in the original pass submitted a malformed-but-`@`-bearing address, or the `a@b` pass-through would have been caught immediately. And the log step was built as a generic HTTP stub instead of a real destination node, the same pattern the pack used everywhere in its first edition (14 placeholder endpoints across the seven original workflows, zero native integration nodes): every workflow described its outputs in terms of what the *buyer* would wire up, so no output had to actually land anywhere during development.

## The Fix

- **A dedicated regex validation node, using the pack's one shared regex.** A new Code node, **Validate Email (regex)**, now sits between Normalize Ticket and the Valid Ticket? gate. It trims and lowercases the address and tests it against `/^[^\s@]+@[^\s@]+\.[^\s@]+$/` — the same regex workflows 01 and 07 use, so the pack's validation standard is finally one standard. It emits a boolean `email_valid`, and **Valid Ticket?** now requires `email_valid == true` **and** a non-empty `message`. Anything else routes to **Respond Invalid**: HTTP 400 with `{"ok":false,"error":"valid email and message required"}`, and the ticket is neither alerted nor logged. Under the old check, `a@b` passed; under the new one it is rejected before classification ever runs.
- **The log is now a native Google Sheets node.** **Log Ticket to Google Sheet** is the native Google Sheets node (append, `cellFormat: "RAW"`, so values land exactly as sent) writing to a `Ticket Log` sheet with 11 columns — `ticket_id, received_at, customer_name, email, channel, subject, priority, category, sla_target_hours, matched_keywords, summary` — with every value read back from the Classify Urgency output (`matched_keywords` joined as a comma-separated list). Both branches converge on it: a P1 ticket goes Slack alert first, then log; every other valid ticket goes straight to log. Only after the row lands does **Respond OK** answer the form with `{ok: true, ticket_id, priority, category}`. The node ships with a placeholder sheet reference (`REPLACE-WITH-YOUR-SHEET-ID`) and is set to OAuth2 authentication (authentication: "oAuth2") with no credential object stored in the file, for the buyer to connect their own Google account.
- **The classifier is unchanged, because it was not broken.** Classify Urgency is still plain keyword scoring, no AI model and no API key: a 16-entry URGENT list (payment failed, card declined, locked out, outage, chargeback, refund, fraud, security breach, and similar), an ATTENTION list (broken, error, not working, invoice, billing, delayed, and similar), and four category word lists checked in order — billing, account, technical, order — falling back to `general`. Any urgent hit makes the ticket `P1` with a 1-hour SLA target; any attention hit makes it `P2` at 4 hours; otherwise it is `P3` at 24 hours. The node also emits the matched keywords and a 140-character summary, both of which are now preserved in the log row instead of vanishing after the alert.
- **The urgent alert kept its shape, with one hardening.** Alert Urgent on Slack is still an HTTP POST to the user's own Slack incoming webhook (placeholder URL shipped), carrying the ticket ID, category, SLA target, sender, subject and summary. It now also carries `retryOnFail` with 3 tries at 5-second intervals — one of the few retry settings in the fixed pack — but it remains an incoming-webhook POST, not the native Slack app node (see Honest Boundaries).

## Key Nodes in the Fixed Workflow

| Node | Type | Role |
|---|---|---|
| Webhook - New Ticket | `webhook` | POST entry point (`support-ticket` path); response is delegated to the Respond nodes |
| Normalize Ticket | `set` | Standardises `ticket_id` (falls back to a generated `T-…` ID), `customer_name`, `email` (trimmed, lowercased), `subject`, `message`, `channel` (falls back to `website`) and `received_at` |
| Validate Email (regex) | `code` | **New.** Tests the address against `/^[^\s@]+@[^\s@]+\.[^\s@]+$/` (same regex as 01/07) and emits boolean `email_valid` |
| Valid Ticket? | `if` | Requires `email_valid == true` and a non-empty `message`; otherwise routes to Respond Invalid |
| Classify Urgency | `code` | Keyword triage: URGENT / ATTENTION lists plus 4 category lists; outputs `priority` (P1/P2/P3), `category`, `sla_target_hours` (1/4/24), `matched_keywords` and a 140-character `summary` |
| Is Urgent (P1)? | `if` | `priority == "P1"` → Slack alert first; otherwise → straight to the log |
| Alert Urgent on Slack (replace URL) | `httpRequest` | Posts the P1 alert to the user's Slack incoming webhook (placeholder URL); `retryOnFail`, 3 tries, 5 s between tries |
| Log Ticket to Google Sheet | `googleSheets` (native) | **Replaces the placeholder Log HTTP node.** Appends the 11-column row to the `Ticket Log` sheet (`cellFormat: "RAW"`); both the P1 and non-P1 branches converge here |
| Respond OK | `respondToWebhook` | After the log row lands, answers `{ok: true, ticket_id, priority, category}` |
| Respond Invalid | `respondToWebhook` | HTTP 400, `{"ok":false,"error":"valid email and message required"}`; invalid tickets are neither alerted nor logged |

14 nodes total, including 4 sticky notes carrying the setup walkthrough (10 functional nodes).

## Test Evidence (summary)

Tested on an isolated local n8n 2.50.12 instance, driven through the **production webhook** (activated mode, real webhook calls — not manual test-mode executions). In the test copy, the Sheets node was pointed at a fresh tab of a real Google test sheet, while Slack was a local mock. Three tickets were submitted:

- **Urgent sample:** returned priority `P1` with category `account`, fired the Slack alert, and then landed as **one row in the Ticket Log** sheet.
- **Normal sample:** landed as **one Ticket Log row at `P3`**, with no Slack alert.
- **Invalid-email sample (`a@b`):** rejected by the new regex — **HTTP 400, and no row in the Ticket Log**. This is the exact address shape the old bare-"@" check would have let through, classified and logged.

The shipped test notes record the same three outcomes in summary form: urgent ticket returned P1/account and fired the Slack alert, then landed as a row in the Ticket Log sheet; normal ticket logged as P3 with no alert; invalid email rejected with HTTP 400 and logged nowhere.

## Honest Boundaries

- **A format regex is not a deliverability check.** `/^[^\s@]+@[^\s@]+\.[^\s@]+$/` proves the address is *shaped* like an email address. It does not prove the mailbox exists, accepts mail, or belongs to the person who submitted the ticket. A well-formed fake address passes, by design — this fix closes the `a@b` hole, not the "plausible but wrong address" one.
- **Classification is keyword-based, and keywords have edges.** The triage is transparent and editable, but it can miss or misjudge any phrasing the buyer's keyword lists do not cover — a furious customer who avoids every urgent word lands at P3, and a routine message quoting the word "refund" lands at P1. The lists are the product's tuning surface; the workflow ships with English lists, and other languages need the buyer's own words added.
- **Slack is an incoming webhook, not the native Slack app node.** The P1 alert POSTs to the user's own Slack webhook URL (placeholder shipped). In testing, Slack was a local mock: the alert payload, count and routing are proven; delivery into a real Slack workspace is not.
- **Sheets in the test copy is not Sheets in the shipped file.** The shipped node carries a placeholder sheet reference and an OAuth2 authentication setting (authentication: "oAuth2"), with no credential object stored in the file; the test copy was re-pointed at a real test sheet, and the rows quoted above were read back from that sheet. The buyer's first run still includes connecting their own Google account and picking their Ticket Log sheet.
- **No deduplication, no signature verification, no auto-reply.** The workflow's own overview note says this openly: it does not deduplicate tickets (the same ticket submitted twice logs two rows and, if P1, alerts twice), it does not verify webhook signatures (keep the production webhook URL private — anyone who has it can submit tickets), and it never replies to the customer. A human always answers.
- **Only the log was native-ised in this workflow.** Of 04's two original HTTP outputs, the log is now a native Sheets node; the Slack alert deliberately stayed a webhook POST because that is how Slack incoming webhooks work. Counting placeholders honestly: 04 ships with the Slack webhook URL and the Sheets reference still to be replaced by the buyer — two setup points, both named in the overview note.

## 中文小结

症状：全包第二实在的分类逻辑，进门与落点各有一处硬伤——旧版邮箱校验只查字符串里有没有「@」，`a@b` 这种没有域名后缀、根本回不了信的假地址照样通过、被分类、被报警、被「记录」；而 Log 步骤是占位 HTTP 节点，工单只是被 POST 到一个等买家自己替换的端点，没有表、没有行，Slack 提醒一旦漏看，工单在任何地方都不存在。根因：校验写成了最便宜的子串判断且原测试从没投过「带 @ 的畸形地址」，日志用了通用 HTTP 桩冒充真实落点（这正是初版全包 14 处占位端点、零原生集成节点的通病）。修法：新增独立 Code 节点 Validate Email (regex)，用与 01/07 同一正则 `/^[^\s@]+@[^\s@]+\.[^\s@]+$/` 校验并输出布尔 `email_valid`，Valid Ticket? 改为 `email_valid` 为真且 message 非空才放行，否则 Respond Invalid 回 HTTP 400 且不报警、不落表；Log Ticket 改原生 Google Sheets 节点「Log Ticket to Google Sheet」，append 到 Ticket Log 表 11 列（ticket_id／received_at／customer_name／email／channel／subject／priority／category／sla_target_hours／matched_keywords／summary，值取自 Classify Urgency 输出，cellFormat RAW），P1 先 Slack 报警再落表、其余有效工单直接落表，落表后才 Respond OK。分类器本身没动：URGENT 16 词＋ATTENTION 词表＋billing/account/technical/order 四类词表，P1/P2/P3 对应 SLA 1/4/24 小时；Slack 报警仍是 incoming webhook POST（占位 URL），本轮加了 retryOnFail 3 次／间隔 5 秒。测试证据：本地 n8n 2.50.12 隔离实例、生产 webhook 实打——urgent 样例回 P1/account、触发 Slack 报警并落 Ticket Log 一行；normal 样例落 P3 一行、无报警；`a@b` 被新正则拒掉、HTTP 400、未落表（旧「@」校验会放行）。诚实边界：正则只验格式不验邮箱真实存在；关键词分类会漏判/误判词表外措辞、出厂为英文词表；Slack 是 incoming webhook 而非原生节点且测试走本地 mock；发货 Sheets 节点是占位引用、实测读回的是测试副本指向的真实测试表；不去重、不验 webhook 签名、不自动回复客户，生产 webhook URL 须保密。
