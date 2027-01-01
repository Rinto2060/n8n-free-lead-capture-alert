# Lead Capture: Leads Silently Lost, Garbage Emails Saved → Native Google Sheets Node, Regex Validation (HTTP 400), Slack Webhook Alert With Retry

- **Library entry:** #01
- **Source workflow:** `01-lead-capture-google-sheets-alert.json` (n8n 2.x; shipped file inspected against n8n 2.50.12)
- **Status:** Run as shipped and passed on local n8n 2.50.12 on 2027-01-01 (see Test Evidence) — using local stand-ins for Google Sheets and Slack; a real Google Sheets write and real Slack delivery have not been tested. Workflow ships with a placeholder sheet URL and a placeholder Slack webhook URL only — the user connects their own Google account and Slack webhook after import.

---

## Symptoms

A website contact-form workflow that looked fine on the canvas but failed in three ways that only show up in production:

1. **Leads disappeared without a trace.** The "save to CRM" step and the "alert the team" step were placeholder HTTP Request nodes pointed at example endpoints. Nothing was actually written anywhere durable, and nothing alerted anyone.
2. **Spam rows got in.** The only email check was `email contains "@"`. Strings like `a@b` or `@@@` passed and were saved as leads.
3. **The outbound Slack alert had no retry.** The Slack alert was wired with no retry, so if the alert call hit a transient failure, the alert was silently dropped and the response after it never ran — the alert was lost and the form submitter got no response.

## Root Cause

The workflow was assembled from generic HTTP stubs instead of the platform's native integration nodes, validation was treated as a cosmetic step (a substring check instead of a format check), and the outbound Slack alert carried no retry, so a transient alert failure silently dropped the alert and interrupted the response after it.

## The Fix

- **Native Sheets save; Slack by webhook HTTP.** The save step is the native **Google Sheets** node (append), replacing the placeholder save stub. The alert is an **HTTP Request** node (v4.2) POSTing to a placeholder Slack incoming-webhook URL (`https://hooks.slack.com/services/REPLACE/ME/PLEASE`). No node in the shipped file carries a `credentials` object — the Sheets node carries a placeholder sheet URL (`REPLACE-WITH-YOUR-SHEET-ID`) and the user creates their own Google credential on first use.
- **Real validation, real rejection.** A dedicated **Validate Email (regex)** Code node applies `^[^\s@]+@[^\s@]+\.[^\s@]+$`. An invalid email short-circuits to **Respond Invalid**: HTTP `400` with `{"ok":false,"error":"valid email required"}` — nothing is saved, no alert is sent.
- **Flat-payload normalisation.** The **Normalize Lead** node is a **Set** node (v3.4). It reads flat fields — `$json.body.name`/`Name`, `email`, `message`, `source` — sets `received_at`, and trims and lowercases the email, so ` Jane@Example.com ` and `jane@example.com` don't become two different people.
- **Retry on the Slack alert.** The Slack HTTP node carries `retryOnFail: true, maxTries: 3, waitBetweenTries: 5000`, so a transient webhook failure is retried instead of silently dropping the alert.
- **Canvas hygiene.** All sticky notes were moved out of the node area (overview note above, section notes in a separate band, functional nodes in their own band) — verified zero overlap after export, so no note hides a node again.

## Key Nodes in the Fixed Workflow

| Node | Type | Role |
|---|---|---|
| Webhook — New Lead | `webhook` | Listens on POST `/webhook/new-lead` |
| Normalize Lead | `set` (v3.4) | Reads flat body fields (name/email/message/source); sets `received_at`; email trim + lowercase |
| Validate Email (regex) | `code` | Full format regex check |
| Has Valid Email? | `if` | Routes valid leads onward; invalid to the 400 response |
| Save Lead to Google Sheet | `googleSheets` (native) | Appends the lead row (sheetName `gid=0`, cached tab name `Sheet1`; columns `received_at, name, email, source, message`); no retry, no onError |
| Alert Team on Slack (replace URL) | `httpRequest` (v4.2) | POSTs the lead alert as JSON `{"text": …}` to a placeholder Slack incoming-webhook URL; `retryOnFail` 3 tries, 5 s between tries |
| Respond OK / Respond Invalid | `respondToWebhook` | HTTP 200 `{"ok":true}` / HTTP 400 with error body |

12 nodes total in the shipped file, including 4 sticky notes carrying the setup walkthrough (8 functional nodes).

## Honest Boundaries

- **Serial chain.** Save Lead → Alert Team → Respond OK run in series. There is no parallel branching and no error isolation: if the Sheets node fails, the alert and the OK response do not run — the failure is visible in the execution log, but it does eat the alert. (Pack entry #08 is the opt-in safety net for this failure mode.)
- **Flat payloads only — no Typeform/Tally nested unwrapping.** Normalize Lead reads flat `$json.body.*` fields only; it contains no `form_response` (Typeform) or `data.fields[]` (Tally) handling and no `String()` coercion table. Nested form payloads must be mapped to the flat field names first — the workflow's own Input sticky note tells users to do exactly that.
- **Sheets node carries no retry.** The Google Sheets node has no `retryOnFail` and no `onError`/`continueOnFail` settings; only the Slack HTTP node retries.
- **No lead deduplication, by design.** The same person submitting twice produces two rows. For a contact form each row is a real submission, and the README states this limit openly.
- **Real-workspace Slack delivery not proven.** The alert is a webhook POST; delivery into a real Slack workspace has not been demonstrated for the shipped file.
- **Real Google Sheets write not proven.** The 2027-01-01 re-run appended to a local stand-in that receives exactly the row values the shipped Sheets node is configured to append; an append into a real Google account's sheet has not been demonstrated for the shipped file.

## Test Evidence (summary)

**Shipped file: run as shipped, passed — local n8n 2.50.12, 2027-01-01, with local stand-ins for Google Sheets and Slack.** The shipped workflow JSON was first verified by direct inspection — node types, connections, the validation regex and the HTTP 400 response, the Sheets append configuration, and the Slack node's retry settings all match this entry — and was then run as shipped in a local n8n 2.50.12 instance. In the test copy, the Google Sheets node was replaced by a local stand-in that receives exactly the row values the shipped node is configured to append, and the placeholder Slack webhook URL pointed at a local stand-in; all other nodes, connections, code, expressions and retry settings are the shipped file's own.

- **Valid email case — passed.** Input `{"name":"Jane Sample","email":" Jane@Example.com ","message":"Need a quote for 50 units","source":"website"}` returned HTTP 200 `{"ok":true}`; the stand-in row read back with all 5 columns present and the email trimmed and lowercased (`jane@example.com`); the local Slack stand-in received the alert (`New lead: Jane Sample <jane@example.com> via website`).
- **Invalid email case — passed.** Input with email `not-an-email` returned HTTP 400 `{"ok":false,"error":"valid email required"}`; the stand-in read-back still held only the one valid row (nothing was appended), and the Slack stand-in received no new hit.

**Stand-in scope.** Google Sheets and Slack in this run were local stand-ins, not the real services: a real Google Sheets write and real Slack delivery into a workspace have not been tested by this run — see Honest Boundaries.

### Appendix — earlier build records (not shipped-file run evidence)

The two records below come from an earlier build of this workflow. They are kept as build history only and are **not** run evidence for the shipped file:

- **T1 — Valid lead (earlier build record):** `{"name":"Jane Sample","email":" Jane@Example.com ",...}` → HTTP 200 `{"ok":true}`; the appended row read back with the email trimmed and lowercased (`jane@example.com`).
- **T2 — Invalid email (earlier build record):** `not-an-email` → HTTP 400 `{"ok":false,"error":"valid email required"}`; execution showed only Webhook → Normalize → Validate → IF → Respond Invalid; no save, no alert, no new sheet row.

## 中文小结

症状：线索静默丢失、垃圾邮箱照单全收、出站 Slack 提醒无重试、瞬时故障丢提醒并中断后续响应。根因：用占位 HTTP 桩代替原生集成节点、邮箱只查是否含「@」、出站 Slack 提醒无重试、瞬时故障会丢提醒并中断后续响应。修法（以盘上 v3.1 发货 JSON 实读为准）：落表换成原生 Google Sheets 节点；提醒是 HTTP Request 节点 POST 到占位 Slack incoming-webhook URL，并补上 retryOnFail 3 次／间隔 5 秒的重试；独立正则校验节点属实，无效邮箱直接回 HTTP 400 且不落表不提醒；Normalize 是 Set 节点（v3.4）、只读扁平 body 字段并做邮箱去空格转小写。诚实边界：全链仍为串行 Save→Alert→Respond OK、无并行容错，Sheets 节点无重试、挂掉时提醒与 200 响应都不会执行；不解包 Typeform（form_response）／Tally（data.fields[]）嵌套 payload，嵌套表单须先按发货文件自带 Input 便签映射成扁平字段；按设计不做线索去重；Slack 为 webhook 投递、真实工作区投递未证。测试证据口径：发货版已于 2027-01-01 在本地 n8n 2.50.12 按发货 JSON 实跑通过（有效邮箱回 HTTP 200、落表替身回读 5 列齐且邮箱已去空格转小写、Slack 替身收到提醒；无效邮箱回 HTTP 400、不落表、Slack 替身无新增）；其中 Sheets 与 Slack 均为本地替身，真实 Google Sheets 写入与真实 Slack 投递未测；文末附注的 T1/T2 是旧构建记录，不是发货版实跑证据。

Verified locally on n8n 2.50.12. Need this pattern adapted and tested against your live payload within 24h? Book a $29 Fixed-Scope Workflow Rescue → https://ko-fi.com/c/8e5fb59175
