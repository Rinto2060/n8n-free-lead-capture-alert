# Abandoned Checkout Recovery: The Consent Gate Was Real, but the Draft and the Skip Log Were Placeholder HTTP Stubs → Native Google Sheets Review Queue (Recovery Drafts, 12 Columns) and a Minimal No-Consent Skip Log (Recovery Skips) — No Consent, No Draft Saved, Nothing Sent

- **Library entry:** #06
- **Source workflow:** `06-abandoned-checkout-recovery-drafts.json` (n8n 2.x; developed and tested on n8n 2.50.12, isolated local instance)
- **Status:** Fixed and test-verified locally (see Test Evidence). Workflow ships with placeholder sheet references only, with the Sheets nodes set to OAuth2 authentication (authentication: "oAuth2") and no credential object stored in the file — the user connects their own Google account and store webhook after import.

---

## Symptoms

This was the best-designed workflow in its pack — email and cart validation, value-tiered draft copy, and an explicit marketing-consent gate, drafting only and never sending — and in the old (pre-v3.1) build it still failed a buyer in two ways:

1. **Neither output landed anywhere a human could open.** The "send draft to review queue" step and the "log the no-consent skip" step were placeholder HTTP Request nodes pointed at example endpoints. A correctly classified, consented checkout had its recovery draft POSTed into the void: there was no review queue a person could open, edit and send from. The no-consent branch was the same shape — the skip was "logged" to a stub, so the buyer could not prove afterwards who had been skipped, or that they had been skipped at all. For a workflow whose entire selling point is restraint, the audit trail for that restraint did not exist.
2. **The pack's own documents disagreed about the tier result.** The shipped consented sample (`06-checkout-consented.json`, `cart_total` 240) is classified by the shipped code as `high` (≥ 200 → 10% suggestion), but the old test record wrote that same case down as `cart_tier: "medium"`, and the old quickstart's workflow-06 section carried an unfinished internal note saying the mid-size cart-tier label was "under review" in the expected-results table. A buyer running the sample first and comparing against the test record would see a mismatch on the very first run — in the one workflow where the expected result is the product's trust claim.

Underneath both: the consent gate itself was never the problem. Validation, tiering and the gate logic were real in the old build too. What was missing was a durable destination on each side of the gate, and a test record that agreed with the code.

## Root Cause

The two output steps were built as generic HTTP stubs instead of real destination nodes, so "queued for review" and "skip logged" were claims about intent, not about anywhere a row actually landed — the same shortcut pattern as elsewhere in the old pack. The tier mismatch was a documentation failure of a different kind: the test record was written (or left over) from a different threshold assumption than the shipped classifier, and nothing in the old test pass ran the shipped sample through the shipped code and compared the record against the result, or the `240 → high` versus "medium" contradiction would have been caught immediately.

## The Fix

- **Consented drafts now land in a real review sheet (native Google Sheets).** **Save Draft to Review Sheet** is the native Google Sheets node (append, `cellFormat: "RAW"`) writing to a `Recovery Drafts` sheet with 12 columns — `checkout_id, received_at, customer_name, email, cart_total, currency, items_summary, checkout_url, cart_tier, suggested_discount_percent, recovery_status, draft_message` — including the full draft text, stamped `recovery_status: needs_human_review`, so the buyer reviews, edits and sends from the sheet. It replaces the old placeholder HTTP "Send Draft" node; this is the v3.1 change recorded for workflow 06 in the pack's fix report.
- **No-consent skips now land in a real, deliberately minimal skip log (native Google Sheets).** **Log No-Consent Skip to Sheet** is likewise a native Sheets append (`cellFormat: "RAW"`) to a `Recovery Skips` sheet — and it writes only 4 columns: `checkout_id, consent_status, recovery_status` (fixed value `skipped_no_consent`), `received_at`. No name, no email, no cart contents, no draft text is persisted for a person who did not consent. The skip row exists so the buyer can prove the gate held; it is not a shadow mailing list.
- **No consent means no draft is saved — that is the core of the product, and it is stated on the canvas.** Normalization maps the incoming `marketing_consent` to `consent_status` conservatively: only a literal boolean `true` or the string `'true'` becomes `granted`; anything else — `false`, missing, any other value — becomes `not_granted`. The **Has Marketing Consent?** gate routes `granted` to the review sheet and everyone else to the skip log. The workflow's consent sticky note says it plainly: only `marketing_consent=true` reaches the review sheet, everyone else is skip-logged and gets nothing, and the default must never be flipped to "recover more carts" — consent is the product. Nothing is emailed by this workflow on either branch, and no discount code is created; the discount is a capped suggestion inside a draft a human must review and send.
- **Validation and tiering unchanged, because they were not broken — and now checkable.** **Validate Checkout** still requires a format-valid email (regex `/^[^\s@]+@[^\s@]+\.[^\s@]+$/`) and a positive `cart_total`, returning HTTP 400 with `invalid_reasons` (`invalid_email` / `non_positive_cart_total`) otherwise. **Classify Recovery** still tiers by cart value: ≥ 200 → `high`, 10% suggested; ≥ 75 → `medium`, 5%; below that → `low`, 0% with a "your cart is saved" draft and no discount offer. Under that code the shipped consented sample (`cart_total` 240) is `high` / 10% — and the **Respond Queued** body now returns `cart_tier` alongside `checkout_id` and `recovery_status`, so the tier a run produced is visible in the response itself, not only in a test document the buyer has to trust.
- **Three explicit responses, one per outcome.** Consented → `Respond Queued` (`ok: true`, `recovery_status: needs_human_review`, `cart_tier`). No consent → `Respond Skipped` (`ok: true`, `recovery_status: skipped_no_consent`). Invalid → `Respond Invalid` (HTTP 400 with the reasons). The caller can tell the three outcomes apart without opening the sheets.

## Key Nodes in the Fixed Workflow

| Node | Type | Role |
|---|---|---|
| Webhook - Abandoned Checkout | `webhook` | POST endpoint (`abandoned-checkout`, response via response node) receiving the store's abandoned-checkout payload |
| Normalize Checkout | `set` | Flattens the payload: `checkout_id` (falls back to a generated `C-…` id), name, lowercased/trimmed email, numeric `cart_total`, `currency` (default USD), items, checkout URL, `consent_status` (`granted` only for literal `true` / `'true'`), `received_at` |
| Validate Checkout | `code` | Email format regex + `cart_total > 0`; stamps `is_valid` and `invalid_reasons` |
| Valid Checkout? | `if` | `is_valid == "yes"` onward; otherwise → Respond Invalid (HTTP 400) |
| Classify Recovery | `code` | Tiers: ≥ 200 `high`/10%, ≥ 75 `medium`/5%, else `low`/0%; drafts the recovery message (with checkout link and an "[Add your unsubscribe link and sender details before sending.]" placeholder line); stamps `recovery_status: needs_human_review` |
| Has Marketing Consent? | `if` | `consent_status == "granted"` → review sheet; otherwise → skip log |
| Save Draft to Review Sheet | `googleSheets` (native) | Appends the draft to the `Recovery Drafts` sheet (12 columns, incl. `draft_message`) |
| Log No-Consent Skip to Sheet | `googleSheets` (native) | Appends only `checkout_id, consent_status, recovery_status, received_at` to the `Recovery Skips` sheet |
| Respond Queued / Respond Skipped / Respond Invalid | `respondToWebhook` | One explicit JSON response per outcome (queued / skipped / 400) |

15 nodes total, including 4 sticky notes carrying the setup walkthrough (11 functional nodes).

## Test Evidence (summary)

Tested on an isolated local n8n 2.50.12 instance. In the test copies, the Sheets nodes were pointed at fresh tabs of a real Google test sheet, so the rows below were read back from an actual sheet — not assumed from the execution log. Three payloads were run, matching the pack's shipped samples and the canvas test instructions:

- **Consented checkout** (the shipped sample shape: `marketing_consent: true`, `cart_total` 240): **exactly 1 row in Recovery Drafts**, stamped `needs_human_review` — and, per the shipped classifier, tier `high` at that total.
- **No-consent checkout** (`marketing_consent: false`): **exactly 1 row in Recovery Skips**, stamped `skipped_no_consent`, and **no row in Recovery Drafts**. Nothing was sent — this workflow has no sending step on any branch.
- **Invalid payload**: rejected with **HTTP 400**; no row in either sheet.

The assertion this fix exists to pass is the pair, not either half alone: the consented draft is recoverable from a real sheet a human can work from, and the no-consent checkout leaves a minimal proof-of-skip row and nothing else — no draft saved, no message sent.

## Honest Boundaries

- **Consent is taken from the payload; the workflow cannot verify it.** The gate trusts the incoming `marketing_consent` field from the buyer's store. If the store sets that field wrong, the workflow faithfully does the wrong thing. It keeps no independent consent record or audit trail beyond the two sheets, and the legal sufficiency of the buyer's consent collection is the buyer's responsibility, not something this workflow establishes.
- **Classification runs before the gate.** Tiering and draft composition happen upstream of **Has Marketing Consent?**, so a draft text is computed in memory for no-consent checkouts too — but it is never persisted: the skip branch writes only the 4-column row listed above, and the draft is discarded with the execution. "No draft saved without consent" is the claim; "no draft ever computed" is not.
- **No deduplication.** The workflow's own overview note says so: the same checkout webhook delivered twice produces two draft rows. There is no `checkout_id` lookup against the sheet before appending.
- **No completion check, no signature verification.** The workflow does not check whether the customer later completed the order before a human sends a draft — the human review step is the control for that — and it does not verify webhook signatures. The canvas instructs buyers to keep webhook URLs private.
- **Tier thresholds are bare numbers.** Classify Recovery compares the raw `cart_total` against 200 / 75 regardless of the `currency` field, which is only carried through to the sheet. A buyer selling in a currency where those numbers mean something very different must edit the thresholds in the node (the setup notes tell them to edit tiers and caps for their margins).
- **The discount is a suggestion in a draft, nothing more.** No discount code is created in any store, and the draft text ships with a placeholder line reminding the sender to add an unsubscribe link and sender details before sending. Sending itself is entirely outside this workflow.
- **Sheets in the test copies is not Sheets in the shipped file.** The shipped nodes carry a placeholder sheet reference (`REPLACE-WITH-YOUR-SHEET-ID`) and an OAuth2 authentication setting (authentication: "oAuth2"), with no credential object stored in the file; the test copies were re-pointed at a real test sheet, and the rows quoted above were read back from that sheet. The buyer's first run still includes connecting their own Google account and picking their sheets.
- **Email validation is format-only.** The regex checks address shape, not deliverability or that the address belongs to the person who abandoned the checkout.

## 中文小结

症状：全包设计意识最好的一条——邮箱与金额校验、按购物车金额三档起草、consent 门、只起草不发送都是真逻辑——但旧版两个输出端都是占位 HTTP 桩：有同意的挽回草稿 POST 进虚空，没有任何人能打开审发的审核队列；无同意的跳过也只是「记」给一个桩，事后无从证明谁被跳过、是否真跳过。同时自家文档互相打架：发货样品 cart_total=240 按发货代码（≥200 → high、10%）应判 high，旧测试记录却写 medium，旧指南还留了句未收尾的 "under review"。根因：队列与日志用了通用 HTTP 桩冒充真实落点；测试记录与发货代码的阈值口径不一致且没人拿发货样品对发货代码实跑对账。修法（v3.1）：Send Draft 改原生 Google Sheets 节点「Save Draft to Review Sheet」——Recovery Drafts 落表 12 列（含完整 draft_message、状态 needs_human_review，买家在表里审改自发）；Log No-Consent Skip 改 Sheets 节点落 Recovery Skips，且只写 4 列（checkout_id、consent_status、recovery_status=skipped_no_consent、received_at），不存姓名/邮箱/购物车/草稿——无同意不落草稿是核心卖点，跳过行只作「门守住了」的证据、不是影子名单。consent 判定保守：只有字面 true／'true' 才算 granted，其余一律 not_granted；校验与三档（≥200 high/10%、≥75 medium/5%、以下 low/0%）未动，Respond Queued 回带 cart_tier 可当场对账；三种结果三种明确响应（queued／skipped／400）。测试证据：本地 n8n 2.50.12 隔离实例、测试副本指向真实 Google 测试表新页签——consented 落 Recovery Drafts 一行（needs_human_review），no-consent 落 Recovery Skips 一行（skipped_no_consent）且 Drafts 零行、无任何发送，invalid 回 HTTP 400 且两表零行。诚实边界：consent 只信店铺传入字段、工作流无法核验其真实性与合法性；分档起草在 consent 门之前执行，无同意者的草稿只在内存算过、不落盘；不去重（同 checkout 两次投递两行）、不查订单是否后来已完成、不验 webhook 签名；档位阈值是裸数字、不看 currency，非美元卖家须自改；折扣只是草稿里的建议、不建码，退订链接与发件人信息须发送人补；发货 Sheets 节点是占位引用、实测读回的是测试副本指向的真实测试表；邮箱校验只验格式不验可达性。
