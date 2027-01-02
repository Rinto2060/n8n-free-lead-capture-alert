# Google Reviews Monitor: Low-Rating Alerts That Never Fired, a Reply-Draft Branch That Crashed, and a "Cheapest Tier" Price Claim That Was Wrong → Native Sheets Read/Append Dedup Log, Corrected `lte` Rating Gate and Draft Output Shape, CONFIG Contact Email, Enterprise + Atmosphere Billing Stated Plainly

- **Library entry:** #03
- **Source workflow:** `03-review-monitor-alerts.json` (n8n 2.x; developed and tested on n8n 2.50.12, isolated local instance)
- **Status:** Fixed and test-verified locally (see Test Evidence). Workflow ships with placeholder sheet references, a placeholder Places API key and Place ID, and a placeholder Slack webhook URL only, with the Sheets nodes set to OAuth2 authentication (authentication: "oAuth2") and no credential object stored in the file — the user connects their own Google account, supplies their own Places API key and Place ID, and pastes their own Slack incoming-webhook URL after import.

---

## Symptoms

An hourly Google-reviews monitor for a local business that looked complete on the canvas but failed in ways that only show up when you actually run it twice:

1. **Low-rating alerts never fired.** The rating comparison in the **Low Rating?** IF node used an operator the tested n8n version does not accept, which would have silently disabled the low-rating branch — the one branch the whole workflow exists for. Nothing errored loudly; unhappy customers simply never surfaced.
2. **The low-rating branch crashed on its own draft node.** An earlier build's reply-draft node returned the wrong output shape, and the branch that builds the suggested reply — the branch a ≤3-star review takes — crashed on it. Found by running the workflow, not by reading it.
3. **The contact email was buried in a template string.** The reply draft hard-coded a `REPLACE-WITH-YOUR-CONTACT-EMAIL` placeholder inside the message text. A user who missed that one string shipped drafts telling unhappy customers to write to a placeholder.
4. **The pricing note understated the API cost.** The fetch note claimed the Places call sat on the "cheapest pricing tier". Because the request asks for the `reviews` field, it is actually billed on the Place Details **Enterprise + Atmosphere** SKU — a materially different price, stated wrong in the setup docs.
5. **Setup docs did not name the Sheets wiring.** The log is read and written by three separate Google Sheets nodes, but the overview note did not list them individually, so a first-time user could connect one or two, leave the third pointing at the placeholder sheet, and lose either the dedup read or one of the two log branches.

## Root Cause

Three compounding shortcuts: the rating gate was never executed against the real n8n version's operator set, so an invalid operator survived as a silent no-op; the reply-draft node's output shape was written to what the author imagined the next node wanted, not to what it actually consumes, and the mismatch only appears at runtime; and the documentation — pricing tier, setup steps — was written from intention rather than from the shipped JSON and the provider's actual SKU table, then never reconciled with either.

## The Fix

- **A rating gate that fires.** **Low Rating?** compares `rating` with the numeric `lte` operator against 3: a new review rated 3 or lower takes the alert branch, 4–5 takes the silent-log branch.
- **Draft node output fixed, contact email promoted to CONFIG.** **Build Reply Draft** returns the review fields plus `reply_draft` in the shape the alert and log nodes consume. The contact email and the business-name fallback now live in a commented `CONFIG` block at the top of the node (`contactEmail`, `businessNameFallback`); the draft text references `CONFIG.contactEmail`, and the setup notes point at that block by name (QUICKSTART Step 3, workflow 03).
- **Dedup against a log the workflow itself owns — three native Sheets nodes.** **Read Review Log (Google Sheet)** (native `googleSheets`, read) loads the `review_id`s already logged; **Log Alerted Review to Sheet** and **Log Positive Review to Sheet** (native `googleSheets`, append, `cellFormat: "RAW"`) write the two outcomes with `action` set to `alerted_low_rating` or `logged_positive`. The sheet's header is `review_id, author, rating, text, url, created_at, action`. The overview sticky note now names all three nodes individually.
- **Read the log exactly once per run.** Fetched reviews are normalised by **Normalize Reviews** (`review_id`, `author`, `rating`, `text`, `url`, `created_at`, `place_name`), then **Bundle Reviews** packs them into a single item so the Sheets read happens once, and **Keep Only New Reviews** drops any review whose `review_id` is already in the log. A review is therefore alerted at most once and logged exactly once — provided the log row survives (see Honest Limits).
- **Billing stated as it actually is.** The fetch sticky note, README and QUICKSTART now say the same thing: the `reviews` field puts the call on the Place Details Enterprise + Atmosphere SKU at $25 per 1,000 requests, with the first 1,000 requests each month free; at one call per hour (≈730 requests/month) a single place stays inside that free tier. The false "cheapest pricing tier" wording is gone everywhere.
- **Slack stays an honest placeholder.** The alert is an HTTP POST to a Slack **incoming webhook** URL (`Urgent Slack Alert (replace URL)`) — not the native Slack app node — and the docs say so. The webhook URL is the credential; the shipped file carries only a placeholder.

## Key Nodes in the Fixed Workflow

| Node | Type | Role |
|---|---|---|
| Hourly Schedule | `scheduleTrigger` | Fires the monitor once per hour |
| Fetch Place Details (Places API) | `httpRequest` | GET Place Details with the user's API key in the `X-Goog-Api-Key` header and their Place ID in the URL; FieldMask includes `reviews` |
| Normalize Reviews | `code` | Maps the Places response to `review_id, author, rating, text, url, created_at, place_name` |
| Bundle Reviews | `code` | Packs all fetched reviews into one item so the log is read exactly once per run |
| Read Review Log (Google Sheet) | `googleSheets` (native, read) | Loads the already-logged `review_id`s from the Review Log tab — the dedup source |
| Keep Only New Reviews | `code` | Passes only reviews whose `review_id` is not already in the log |
| Low Rating? | `if` | `rating lte 3` → alert branch; otherwise → silent log branch |
| Build Reply Draft | `code` | Builds the ready-to-edit reply draft; `CONFIG.contactEmail` / `CONFIG.businessNameFallback` at the top of the node |
| Urgent Slack Alert (replace URL) | `httpRequest` | Posts the low-rating alert plus the reply draft to the user's Slack incoming webhook |
| Log Alerted Review to Sheet | `googleSheets` (native, append, RAW) | Appends the alerted review with `action=alerted_low_rating` |
| Log Positive Review to Sheet | `googleSheets` (native, append, RAW) | Appends the higher-rated review with `action=logged_positive` |

15 nodes total, including 4 sticky notes carrying the setup walkthrough.

## Test Evidence (summary)

Tested on an isolated local n8n 2.50.12 instance. The Sheets nodes ran against a real Google test spreadsheet (rows read back from the sheet, not just inferred from the execution log); the Places call was replaced by the recorded sample payload shipped in the pack (`sample-payloads/03-places-response.json` — fictional business, one 2-star and one 5-star review) and Slack by a local stand-in inbox:

- **Run 1 — Both branches land exactly once:** the Review Log gained **2 rows** — the 2-star review appended by the alerted branch with `action=alerted_low_rating`, the 5-star review appended by the positive branch with `action=logged_positive` — and exactly **1 Slack alert** fired, for the 2-star review only, its body carrying the reply draft built with the `CONFIG` contact email.
- **Run 2 — Dedup holds:** the identical sample run a second time produced **zero new rows and zero new alerts**. The read-back dedup dropped both reviews before either branch ran; the same review never alerts or logs twice.

**Honest limits:**

- **No live Places API call was made in testing.** The fetch was exercised against the recorded sample response, so request wiring, normalisation, dedup, branching and logging are proven; a live key against the real API is the buyer's first run. That first run requires the buyer's own **Google Cloud account with billing enabled** — without billing linked, the Places API (New) refuses every call with `403 PERMISSION_DENIED`, and there is no way to call it without billing enabled. Usage beyond the monthly free tier is billed by Google to the buyer, not included in the workflow.
- **No real Slack workspace was used.** The alert was delivered to a local stand-in for the incoming webhook; payload shape and branch behaviour are proven, delivery into a real workspace is not.
- **At most 5 reviews per call.** The Places API returns at most the 5 most relevant recent reviews per place. This is an early-warning monitor, not a complete review archive: a burst of more than 5 reviews between runs can age a review out of the returned set before it is ever seen.
- **Dedup is an exact `review_id` match against the log sheet.** Delete or edit rows in the Review Log and the corresponding reviews will be treated as new and alerted again. The log sheet is part of the mechanism, not just a report.
- **One place per workflow instance**, as shipped: a single Place ID sits in the fetch URL. Monitoring several locations means one copy of the workflow per place — and one Places call per place per hour against the same free-tier accounting.
- **Nothing is replied automatically.** The workflow drafts a suggested reply and alerts a human; posting the reply on Google stays a manual step, by design.

## 中文小结

症状：低星提醒因 IF 算子在实测 n8n 版本不被接受而静默失效；回复草稿节点输出形状不对、低星分支一跑就崩；联系邮箱以占位字符串埋在模板正文里；抓取便签把计费写成「最便宜档」，实际因请求 reviews 字段走 Place Details Enterprise + Atmosphere SKU；设置文档没逐个列名三个 Sheets 节点，容易漏接。根因：评分门没在真实版本上跑过、草稿节点输出按想象而非下游实际消费形状写、文档按意图写而未与发货 JSON 和官方 SKU 表对位。修法：Low Rating? 改数值 `lte` 3；Build Reply Draft 修正输出形状并把 contactEmail／businessNameFallback 提到节点顶部 CONFIG 块；去重落到工作流自有的日志表——原生 Sheets 读节点 Read Review Log 载入已记录 review_id、两个原生 append 节点（RAW 格式）分别以 alerted_low_rating／logged_positive 落行，Bundle Reviews 打包使每轮只读表一次，Keep Only New Reviews 按 review_id 精确去重；计费口径全包统一为 $25/1,000 次、每月前 1,000 次免费、每小时一次约 730 次/月在免费额度内；Slack 如实标注为 incoming webhook 占位、非原生 Slack 节点。测试证据：本地 n8n 2.50.12 隔离实例、真实 Google 测试表回读、录制 Places 样例（虚构商家，2 星＋5 星各一条）跑两轮——首轮 Review Log 落 2 行、Slack 提醒 1 条且正文含 CONFIG 联系邮箱，第二轮零新增行、零新增提醒，去重成立。诚实边界：测试未真调 Places API、未用真实 Slack 工作区；买家须自备已开计费的 Google Cloud 账号才能调用（未开计费回 403，超免费额度由 Google 向买家计费）；Places 每次最多返回 5 条最相关评论，本工作流是早期预警而非完整归档；去重是 review_id 对日志表的精确匹配，删改日志行会重复提醒；发货形态一实例只盯一个地点；回复只起草、由人编辑后手动发布，不自动回评。
