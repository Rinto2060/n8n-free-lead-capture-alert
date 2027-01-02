# Invoice Reminders: First Run Silently Produced Nothing, Drafts and Logs Went Nowhere, and Escalation Would Have Nagged the Owner Every Day → Literal `RELATIVE:+3d` Sample Dates, Placeholder HTTP Queue/Log Endpoints and a `diff <= -30` Escalation Rule → Real Relative-Date Sample Generator, Native Sheets Draft Queue and Result Log, Escalation Only on the Exact 30- and 45-Day Marks

- **Library entry:** #04
- **Source workflow:** `05-invoice-payment-reminders.json` (n8n 2.x; developed and tested on n8n 2.50.12, isolated local instance)
- **Status:** Fixed and test-verified locally (see Test Evidence). Workflow ships with placeholder sheet references and placeholder URLs only, with the Sheets nodes set to OAuth2 authentication (authentication: "oAuth2") and no credential object stored in the file — the user connects their own Google account, invoicing endpoint and Slack webhook after import.

---

## Symptoms

This was the strongest workflow in its pack — five reminder stages with genuinely different email copy per stage — and it still failed a first-time buyer in three ways, all of them silent:

1. **The shipped sample produced zero output on the first run.** The sample payload file (`05-invoices-response.json`) carried the literal string `"RELATIVE:+3d"` as an invoice `due_date` instead of a calendar date. The classifier parses dates as `new Date(due_date + 'T00:00:00Z')`, so every sample invoice parsed to `Invalid Date`, failed the validity guard and was skipped. All three sample invoices were discarded, the run ended at the "nothing due" branch, and the buyer — following the quickstart exactly — saw nothing happen at all. The quickstart's own workflow-05 section admitted the buyer had to hand-edit the sample dates first, which breaks the pack's basic promise that the samples run as shipped.
2. **Reminder drafts and the result log went nowhere durable.** The "queue reminder draft" step and the "log result" step were placeholder HTTP Request nodes pointed at example endpoints. A correctly drafted reminder was POSTed into the void: there was no review queue a human could open, check and send from, and no log that proved what had been queued or escalated.
3. **Escalation, once reached, would have fired every day forever.** The original escalation condition was effectively "30 or more days overdue" (`diff <= -30`). An invoice that crossed the 30-day mark would alert the owner on Slack that day, the next day, and every day after — the exact daily-nagging behaviour the reminder stages themselves were carefully designed to avoid for clients (reminders fire only on fixed days). The owner got the spam the clients were spared.

Underneath all three: the workflow still depended on a placeholder HTTP endpoint as its invoice source, which most small businesses do not have — that dependency is real, is still there after the fix, and is stated plainly under Honest Boundaries rather than hidden.

## Root Cause

Three separate shortcuts, one per symptom. The sample data was written as a *relative-date notation for a human reader* ("this one is due in 3 days") in a field the code consumes as an absolute calendar date — documentation shorthand leaked into machine input, and nothing in the test pass ran the shipped sample as shipped, or the zero-output first run would have been caught immediately. The queue and log steps were built as generic HTTP stubs instead of a real destination node, so "queued" and "logged" were claims about intent, not about anywhere a row actually landed. And the escalation rule was written as a threshold state ("at least 30 days overdue") instead of an event ("the day it becomes exactly 30 days overdue"), which on a daily schedule turns a one-time escalation into a daily alert.

## The Fix

- **Sample data that can actually run.** The shipped sample file now carries real calendar dates, and — more importantly — the workflow ships with a disconnected-by-default Code node, **OPTIONAL - Generate Sample Invoices (test only)**, that builds three invoices dated relative to *today* whenever the buyer runs it: one due in 3 days (reminder draft queued, stage `due_in_3`), one exactly 30 days overdue (Slack escalation, *not* queued as a draft), and one due in 10 days (skipped — not a reminder day). The buyer bypasses the fetch node, connects the generator, and can rehearse all three branches on any day, then disconnects it before activating the schedule. The generator's escalation sample was itself corrected during the fix, from 40 days overdue to exactly 30 — under the new exact-day rule, the old 40-day sample would never have triggered the branch it exists to demonstrate.
- **Escalation is an event, not a state.** The classifier now holds `ESCALATION_DAYS = [-30, -45]` and escalates only when `ESCALATION_DAYS.includes(diff)`, where `diff = due_date − today` in whole days (positive = not yet due, negative = overdue). An invoice escalates once at exactly 30 days overdue and once more at exactly 45 — and on day 29, 31 or 44 it produces nothing at all. Escalated invoices are never also queued as reminder drafts.
- **Reminder timing and copy unchanged, because they were not broken.** Reminders still fire only on the five fixed days — 3 days before the due date, on the due date, and 3, 7 and 14 days after it (`due_in_3`, `due_today`, `overdue_3`, `overdue_7`, `overdue_14`) — each with its own subject and tone, amounts formatted, paid/cancelled/void/refunded invoices skipped, and every output stamped `approval_mode: draft_for_review`. Nothing is emailed automatically.
- **A real queue and a real log (native Google Sheets).** **Queue Reminder Draft to Sheet** is the native Google Sheets node (append, `cellFormat: "RAW"`) writing to a `Reminder Drafts` sheet with 12 columns — `invoice_id, client_name, client_email, amount, currency, due_date, days_to_due, stage, subject, body, payment_link, queued_at` — including the full draft subject and body, so the buyer reviews and sends from the sheet. **Log Result to Sheet** is likewise a native Sheets append to a `Reminder Log` sheet (`invoice_id, stage, action, logged_at`, values read back from the classifier's output). Both the queue branch and the Slack-escalation branch converge on the log node, so escalations are recorded too, not just drafts. Both Sheets nodes ship with a placeholder sheet reference (`REPLACE-WITH-YOUR-SHEET-ID`) and are set to OAuth2 authentication (authentication: "oAuth2") with no credential object stored in the file, for the buyer to connect their own Google account.
- **Placeholder count told honestly.** After the native conversion, workflow 05 has exactly **two** placeholders left — the invoicing-source endpoint and the Slack webhook URL — and the workflow's overview note now says two and names them, replacing the old note that said three.

## Key Nodes in the Fixed Workflow

| Node | Type | Role |
|---|---|---|
| Daily 9am Schedule | `scheduleTrigger` | Runs the workflow once a day at 09:00 |
| Fetch Open Invoices (replace URL) | `httpRequest` | GETs open invoices from the user's own invoicing endpoint (placeholder URL) |
| Classify Invoices and Draft Reminders | `code` | Computes `diff = due − today`; fixed reminder days; escalation only at `diff` −30/−45; skips paid/cancelled/void and invalid rows; drafts per-stage subject/body |
| Needs Action? | `if` | Routes `action != "none"` onward; otherwise to Nothing Due Today |
| Is Escalation? | `if` | `action == "escalate"` → Slack alert; otherwise → draft queue |
| Queue Reminder Draft to Sheet | `googleSheets` (native) | Appends the draft to the `Reminder Drafts` sheet (12 columns, incl. subject/body) |
| Alert Owner on Slack (replace URL) | `httpRequest` | Posts the escalation to the user's Slack incoming webhook (placeholder URL) |
| Log Result to Sheet | `googleSheets` (native) | Appends `invoice_id, stage, action, logged_at` to the `Reminder Log` sheet; both branches converge here |
| Nothing Due Today | `set` | Records `no_reminders_today` with checked/skipped counts |
| OPTIONAL - Generate Sample Invoices (test only) | `code` | Disconnected by default; builds the +3 / −30 / +10-day rehearsal invoices relative to today |

14 nodes total, including 4 sticky notes carrying the setup walkthrough (10 functional nodes).

## Test Evidence (summary)

Tested on an isolated local n8n 2.50.12 instance. In the test copies, the Sheets nodes were pointed at fresh tabs of a real Google test sheet, while the invoicing source and Slack were local mocks. The mock invoicing source generated five invoices relative to that day's UTC date, chosen to probe the exact-day escalation rule at its edges:

- **Mock set:** invoices at 29, 30, 31 and 45 days overdue, plus one due in 3 days (the `due_in_3` reminder day).
- **Reminder Log read back: exactly 3 rows** — the 30-day invoice as `escalate`, the 45-day invoice as `escalate`, and the due-in-3-days invoice as `queue_reminder`.
- **Reminder Drafts read back: exactly 1 row** — only the due-in-3-days invoice. The two escalations were not queued as drafts.
- **Slack mock received exactly 2 messages** — one escalation per exact mark, nothing else.
- **The 29-day and 31-day invoices produced no trigger at all** — no draft, no escalation, no log row. Under the old `diff <= -30` rule the 31-day invoice would have escalated (and kept escalating daily); under a sloppy "around 30 days" rule the 29-day invoice might have. Both stayed silent, which is the assertion this fix exists to pass: escalation fires at −30 and −45, once each, and nowhere else.

## Honest Boundaries

- **Exact-day escalation cuts both ways.** Dates are computed in UTC, and escalation is a one-day event at each mark. An invoice that is *already more than 45 days overdue on the day the buyer installs the pack* will never escalate — it has already passed both marks. The shipped test notes state this openly: check those invoices manually.
- **The fixed-date sample file is day-exact too.** The shipped `05-invoices-response.json` now parses, but its invoices only trigger when their fixed dates happen to land exactly on a reminder or escalation day (one is deliberately far past both marks, one far in the future). The relative-date generator node — not the static file — is the rehearsal path that fires all three branches on any day, and the quickstart says so.
- **The invoice source is still the buyer's problem.** Fetch is still an HTTP GET to an endpoint the user controls (placeholder URL shipped); there is no native invoicing-platform integration. The classifier accepts a bare array or an `invoices` / `data` wrapper, but the user must have something that returns their open invoices in one of those shapes.
- **Slack is an incoming webhook, not the native Slack app node.** Escalations POST to the user's own Slack webhook URL (placeholder shipped). In testing, Slack was a local mock: the escalation payload, count and routing are proven; delivery into a real Slack workspace is not.
- **Sheets in the test copies is not Sheets in the shipped file.** The shipped nodes carry placeholder sheet references and an OAuth2 authentication setting (authentication: "oAuth2"), with no credential object stored in the file; the test copies were re-pointed at a real test sheet, and the rows quoted above were read back from that sheet. The buyer's first run still includes connecting their own Google account and picking their sheets.
- **The classifier's email guard is still a substring check.** Unlike workflows 01/04/07 in the same pack, workflow 05's classifier still treats an address containing `@` (plus a parseable due date) as usable. It was not upgraded to the full format regex in this fix, and this entry does not claim otherwise.
- **Drafts only, by design.** The workflow never sends a reminder email. It queues a draft with subject and body in a sheet; a human reviews and sends it. "Reminder sent" is not a state this workflow has.

## 中文小结

症状：全包最有产品感的一条首跑静默零输出——发货样品的 due_date 是字面字符串 `RELATIVE:+3d`，分类代码解析成 Invalid Date，三张样品发票全被当无效跳过，买家照指南跑首测「什么都没发生」；同时排队草稿与结果日志都是占位 HTTP 桩，草稿发出去无处可查；升级规则是 `diff <= -30` 的阈值状态，发票一旦逾期满 30 天就会每天 Slack 吵老板一次。根因：给人看的相对日期速记漏进了机器输入字段、队列/日志用了通用 HTTP 桩冒充真实落点、升级被写成状态而非事件。修法：样品改真日历日期，并随包附一个默认断开的相对日期生成器节点（到期前 3 天／恰逾期 30 天／到期后 10 天三张，任意一天可演练三分支，生成器的升级样品也从 −40 天改到 −30 天以对齐新规则）；升级改 `ESCALATION_DAYS = [-30, -45]` 精确日触发、各一次、升级不进草稿队列；Queue Reminder Draft 与 Log Result 换原生 Google Sheets 节点——Reminder Drafts 落表 12 列（含 subject/body，买家审后自发）、Reminder Log 落表，两分支汇合都记日志；全条只剩发票源端点与 Slack webhook 两个占位，画布说明同步改对。测试证据：本地 n8n 2.50.12 隔离实例，mock 发票源按当天 UTC 生成逾期 29/30/31/45 天＋到期前 3 天共 5 张——Reminder Log 只落 3 行（−30 与 −45 各一条 escalate、到期前 3 天一条 queue_reminder），Reminder Drafts 只落到期前 3 天那一行，Slack mock 只收到 2 条 escalation，29 天与 31 天零触发，精确日断言通过。诚实边界：日期按 UTC 算、已逾期超 45 天才装包的发票永远不会被升级（须人工查）；固定日期样品仍是日精确的、演练靠生成器节点；发票源仍须买家自备端点；Slack 是 incoming webhook 而非原生节点且测试走本地 mock；发货 Sheets 节点是占位引用、实测读回的是测试副本指向的真实测试表；05 的邮箱守卫仍只是含「@」子串检查，未升级为全包 01/04/07 的正则；工作流只起草不发送。
