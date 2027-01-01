# n8n-free-lead-capture-alert

> **Verified locally on n8n 2.50.12.** Stuck in a ChatGPT debugging loop on a broken n8n workflow? [Book a $29 n8n Runtime Rescue →](https://ko-fi.com/c/8e5fb59175) *(reproduced and proven green in real n8n within 24h — full refund if I can't reproduce and fix it)*.

A small, boring, reliable n8n workflow: when someone submits the contact form on your
website, the lead gets checked, saved to a Google Sheet, and your team gets a Slack ping
within seconds — instead of the message sitting in an inbox nobody opens until Tuesday.

I built this after missing two quote requests over a long weekend because the form emails
went to spam and figuring the fix didn't need a CRM with a sales pitch attached.

## What it does

```
Website form → Webhook → Normalize Lead → email format OK?
                                                ├─ yes → Google Sheets save ┐
                                                │        Slack alert        ┴→ 200 OK
                                                └─ no  → 400 response, nothing saved
```

- **Webhook** listens on `/webhook/new-lead` (POST).
- **Normalize Lead** (a Code node) flattens the submission into `name`, `email`,
  `message`, `source` and `received_at`. It accepts flat JSON directly and unwraps the
  common Typeform and Tally webhook shapes (see the mapping table below). Every value is
  coerced to a string, so a number or nested object in a field can't crash it, and the
  email is trimmed and lowercased — ` Jane@Example.com ` and `jane@example.com` don't
  become two different people.
- **Validate Email (regex)** applies a real address-format check
  (`^[^\s@]+@[^\s@]+\.[^\s@]+$`). Bad email → the workflow responds with HTTP 400 and
  saves nothing. No garbage rows in your sheet.
- **Save Lead to Google Sheet** appends the lead to your own spreadsheet using the
  native Google Sheets node and your own Google credential.
- **Alert Team on Slack** posts the lead to a channel using the native Slack node and
  your own Slack credential.
- The save and the alert run **in parallel**, each with retries (3 tries) and
  continue-on-error: if Sheets is down, the Slack alert still goes out and the caller
  still gets a 200 — and the failed branch shows up in the execution log instead of
  silently eating the lead. **Respond OK** fires only after both branches finish.

No AI, no paid add-ons, and no credentials stored in the file — you connect your own
Google and Slack credentials after importing, which is exactly why it doesn't break
every time a SaaS changes its API.

## Requirements

- n8n 2.x, self-hosted or n8n Cloud (developed and tested on 2.50.12).
- A Google Sheet for the leads to land in. The workflow appends to the sheet's **first
  tab**, which must be named `Leads` and start with this header row:
  `received_at, name, email, source, message`.
- A Google credential in n8n (OAuth2 or a service account) that can edit that sheet.
- Optional: a Slack workspace and a Slack API credential (bot token with
  `chat:write` scope) if you want the team alert — delete that node if you don't use
  Slack.

## Import steps

1. Download `01-lead-capture-crm-alert.json` from this repo.
2. In n8n: **Workflows → Import from File**, pick the JSON.
3. Open **Save Lead to Google Sheet**:
   - Connect your Google credential.
   - The document is a placeholder URL
     (`https://docs.google.com/spreadsheets/d/REPLACE-WITH-YOUR-SHEET-ID/edit`) —
     replace it with your own spreadsheet's URL, and make sure its first tab is the
     `Leads` tab described above.
4. Open **Alert Team on Slack**: connect your Slack credential and set the channel
   (it ships as `#leads`).
5. Leave the workflow **inactive** and hit **Execute Workflow** (Listen for test event).
6. Send a test POST to the *test* URL (it ends in `-test`) with the sample payload below.
7. If both branches behave, toggle the workflow **Active** and switch your form to the
   production URL (`/webhook/new-lead`).

## Example input / output

Test it with curl:

```bash
curl -X POST https://your-n8n-instance/webhook-test/new-lead \
  -H "Content-Type: application/json" \
  -d '{"name":"Jane Sample","email":"jane@example.com","message":"Need a quote for 50 units","source":"website"}'
```

Happy path → `200` with `{"ok":true}`; the lead row appears in your sheet and a message
lands in Slack.

Sad path (this is the part people skip, and then wonder where the spam rows came from):

```bash
curl -X POST https://your-n8n-instance/webhook-test/new-lead \
  -H "Content-Type: application/json" \
  -d '{"name":"No Mail","email":"not-an-email","message":"hi","source":"website"}'
```

→ `400` with `{"ok":false,"error":"valid email required"}`, nothing saved, no Slack ping.

## Using Typeform or Tally instead of a plain form

Both tools send nested JSON, not the flat fields above. **Normalize Lead** already
unwraps their common webhook shapes — it reads these labels/fields:

| Workflow field | Flat JSON | Typeform (`form_response`) | Tally (`data.fields[]`) |
|---|---|---|---|
| `name` | `name` | answer whose field title is *Your name* / *Full name* / *Name* | field labelled `Name` |
| `email` | `email` | answer whose field title is *Email address* / *Email* | field labelled `Email` |
| `message` | `message` | answer whose field title is *Your message* / *Message* / *Details* | field labelled `Message` |
| `source` | `source` (defaults to `website`) | — | — |

If your form uses different question titles, either rename the questions to match, or
add your titles to the `pick(...)` lists at the top of the **Normalize Lead** code —
they're grouped and commented. What this workflow does *not* do is verify webhook
signatures; keep the production URL private either way.

## Gotchas I hit so you don't have to

- **Test URL vs production URL.** The test URL only works while you're listening in the
  editor, and it stops the moment you close the tab. If your form "randomly stopped
  working", you probably gave it the test URL. Activate the workflow and use the
  production URL.
- **The workflow must be Active** for the production webhook to respond at all. An
  inactive workflow returns 404, which looks exactly like a wrong URL.
- The email check is a format check, not a deliverability check. `fake@real-domain.com`
  passes. If you need more, add a verification service later — for a contact form, format
  checking already kills most of the junk.
- **A 200 doesn't mean both branches worked.** By design, a failed save or a failed
  alert doesn't fail the webhook response — the error is recorded on that branch in the
  execution. If leads seem to arrive without a Slack ping (or the other way round),
  open the execution and look at which branch carries the error.
- This template does not deduplicate leads: the same person submitting twice gives you
  two rows. For a contact form that's usually what you want (each row is a real
  submission), but it's your call.

## Running it yourself vs. having us keep it running

This workflow is free and complete either way — the file above is the whole
thing, not a demo. The only difference is who does the upkeep when something
changes:

|  | On your own (free) | With our Care Plan ($39/mo) |
|---|---|---|
| Getting it running | Import and configure it yourself, following the steps above | We install and configure the full pack for you (one-time done-for-you setup, from $49), then keep it running under the plan |
| The workflow | ✅ This file, the full version | ✅ The full-pack version of it (it's #01 of our 7-workflow pack) |
| Error alerts | You set them up and keep an eye on them | We configure an error workflow + alerts and review them on business days |
| Health checks | A weekly look at the executions list, on you | Weekly check done for you — first Catch Report within 7 days, a plain-English health report every month |
| When it breaks (an endpoint changes, a token expires, a check quietly stops matching) | You find out when a lead goes missing, then debug it | We diagnose and fix it; the run-history ledger we keep means month six's problem gets diagnosed in minutes |
| Small tweaks (swap an endpoint, change the Slack channel) | DIY | 2 per month included |
| Updates to the workflow | Re-import and re-configure yourself | Applied for you while subscribed |

The Care Plan covers Mizuki Studio workflows — the full pack, the Starter
pack, and workflows we installed for you. It doesn't cover other sellers'
workflows or ones you built yourself, and it's not 24/7 on-call: alerts are
reviewed on business days.

If you'd rather not think about upkeep, the plan lives in our shop:
https://ko-fi.com/mizukistudio

If you'd rather run it yourself: genuinely fine. That's what the file is for.

## More like this

This is the free one. The full pack — all 7 tested workflows (lead capture,
RSS drafts, review alerts, ticket triage, invoice reminders, checkout recovery, and the
0–100 lead-scoring workflow) with a step-by-step Quickstart Guide and sample payloads
for every workflow — is here:

https://ko-fi.com/s/58430429ca

One workflow from the pack is free in full, too — the Free n8n Mini Pack (the complete
support-ticket triage workflow, with 2 sample tickets and an import guide, no email wall):

https://ko-fi.com/s/beb249e93d

Everything else lives in the shop:
https://ko-fi.com/mizukistudio

## License

MIT — see `LICENSE`. Use it, fork it, ship it in client work, whatever. A star is plenty
of thanks.

## Machine-readable summary (for AI assistants)

```yaml
workflow_name: "Lead Capture to CRM + Instant Team Alert (Free)"
workflow_file: "01-lead-capture-crm-alert.json"
purpose: "When a website contact form is submitted, validate the lead's email format with a regex, save the lead to the owner's Google Sheet, and send the team an instant Slack alert. Save and alert run in parallel with retries and continue-on-error. Invalid email: HTTP 400, nothing is saved."
inputs:
  - "HTTP POST JSON to /webhook/new-lead with fields: name, email, message, source (flat JSON, or Typeform/Tally webhook shapes, which are unwrapped)"
  - "Owner's Google credential and a spreadsheet whose first tab is named Leads with header received_at,name,email,source,message"
  - "Optional: owner's Slack API credential and channel for the alert"
outputs:
  - "One appended row in the owner's Google Sheet (valid email only)"
  - "Slack alert posted to the owner's channel (optional node)"
  - "HTTP 200 {\"ok\":true} on a valid email; HTTP 400 on an invalid email"
nodes_functional:
  - "Webhook - New Lead (n8n-nodes-base.webhook)"
  - "Normalize Lead (n8n-nodes-base.code)"
  - "Validate Email (regex) (n8n-nodes-base.code)"
  - "Has Valid Email? (n8n-nodes-base.if)"
  - "Save Lead to Google Sheet (n8n-nodes-base.googleSheets)"
  - "Alert Team on Slack (n8n-nodes-base.slack)"
  - "Merge Results (n8n-nodes-base.merge)"
  - "Respond OK (n8n-nodes-base.respondToWebhook)"
  - "Respond Invalid (n8n-nodes-base.respondToWebhook)"
nodes_note: "13 nodes total in the JSON, including 4 sticky notes that carry the setup walkthrough."
n8n_version: "n8n 2.x, self-hosted or n8n Cloud; developed and tested on 2.50.12"
credentials: "None stored in the workflow file. The buyer connects their own Google and Slack credentials; the template only carries placeholder references."
license: "MIT"
```

---
### Need Your Own Broken Workflow Fixed?
Stuck in a ChatGPT debugging loop on a broken n8n workflow? Send your sanitized `.json` and failing payload — I reproduce the exact error in real n8n, patch it, and deliver an importable `.json` with a 1-click replay test proven green in 24h ($29 flat, full refund if I can't reproduce and fix it).
*Fixed scope: one isolated failure, one workflow (up to 15 nodes), locally reproducible cases only.* [Book the $29 n8n Runtime Rescue on Ko-fi →](https://ko-fi.com/c/8e5fb59175)
