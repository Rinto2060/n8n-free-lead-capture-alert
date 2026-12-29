# n8n-free-lead-capture-alert

> **Want all 7 tested workflows instead of just this one?** The full pack — special price $19 (regular $39) — is here: https://ko-fi.com/s/58430429ca

A small, boring, reliable n8n workflow: when someone submits the contact form on your
website, the lead gets checked, saved, and your team gets a Slack ping within seconds —
instead of the message sitting in an inbox nobody opens until Tuesday.

I built this after missing two quote requests over a long weekend because the form emails went to spam and
figuring the fix didn't need a CRM with a sales pitch attached.

## What it does

```
Website form → Webhook → tidy up the fields → is the email valid?
                                                  ├─ yes → save lead → Slack alert → 200 OK
                                                  └─ no  → 400 response, nothing saved
```

- **Webhook** listens on `/webhook/new-lead` (POST).
- **Normalize Lead** trims whitespace and lowercases the email, so ` Jane@Example.com `
  and `jane@example.com` don't become two different people.
- **Has Valid Email?** is a plain IF check on the email format. Bad email → the workflow
  responds with HTTP 400 and saves nothing. No garbage rows in your sheet.
- **Save to CRM** is an HTTP POST to *your* endpoint (a Google Sheets receiver, Airtable,
  your CRM's webhook — anything that accepts JSON).
- **Alert Team on Slack** posts to *your* Slack incoming webhook.

No AI, no paid add-ons, no credentials stored in the file. It's a skeleton you point at
your own tools, which is exactly why it doesn't break every time a SaaS changes its API.

## Requirements

- n8n 2.x, self-hosted or n8n Cloud (developed and tested on 2.50.12).
- Somewhere for leads to land that accepts an HTTP POST (sheet webhook, CRM endpoint, …).
- A Slack incoming webhook URL if you want the team alert (optional — delete that node
  if you don't use Slack).

## Import steps

1. Download `01-lead-capture-crm-alert.json` from this repo.
2. In n8n: **Workflows → Import from File**, pick the JSON.
3. Open the workflow. The sticky notes walk you through the two placeholders:
   - `Save to CRM (replace URL)` — currently points at
     `https://REPLACE-WITH-YOUR-CRM-OR-SHEET-WEBHOOK.example.com/leads`. Replace it.
   - `Alert Team on Slack (replace URL)` — currently `https://hooks.slack.com/services/REPLACE/ME/PLEASE`.
     Replace it with your incoming webhook URL (or delete the node).
4. Leave the workflow **inactive** and hit **Execute Workflow** (Listen for test event).
5. Send a test POST to the *test* URL (it ends in `-test`) with the sample payload below.
6. If both branches behave, toggle the workflow **Active** and switch your form to the
   production URL (`/webhook/new-lead`).

## Example input / output

Test it with curl:

```bash
curl -X POST https://your-n8n-instance/webhook-test/new-lead \
  -H "Content-Type: application/json" \
  -d '{"name":"Jane Sample","email":"jane@example.com","message":"Need a quote for 50 units","source":"website"}'
```

Happy path → `200` and a body confirming the lead was saved; the lead row appears in your
sheet/CRM and a message lands in Slack.

Sad path (this is the part people skip, and then wonder where the spam rows came from):

```bash
curl -X POST https://your-n8n-instance/webhook-test/new-lead \
  -H "Content-Type: application/json" \
  -d '{"name":"No Mail","email":"not-an-email","message":"hi","source":"website"}'
```

→ `400`, nothing saved, no Slack ping.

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
purpose: "When a website contact form is submitted, validate the lead's email format, save the lead to the owner's own CRM/sheet endpoint, and send the team an instant Slack alert. Invalid email: nothing is saved."
inputs:
  - "HTTP POST JSON to /webhook/new-lead with fields: name, email, message, source"
  - "Owner-supplied endpoint that accepts an HTTP POST (CRM webhook, sheet receiver, etc.)"
  - "Optional: Slack incoming webhook URL for the team alert"
outputs:
  - "Normalized lead JSON POSTed to the owner's CRM/sheet endpoint (valid email only)"
  - "Slack alert POSTed to the owner's incoming webhook (optional node)"
  - "HTTP 200 response to the webhook caller on a valid email; HTTP 400 on an invalid email"
nodes_functional:
  - "Webhook - New Lead (n8n-nodes-base.webhook)"
  - "Normalize Lead (n8n-nodes-base.set)"
  - "Has Valid Email? (n8n-nodes-base.if)"
  - "Save to CRM (replace URL) (n8n-nodes-base.httpRequest)"
  - "Alert Team on Slack (replace URL) (n8n-nodes-base.httpRequest)"
  - "Respond OK (n8n-nodes-base.respondToWebhook)"
  - "Respond Invalid (n8n-nodes-base.respondToWebhook)"
nodes_note: "11 nodes total in the JSON, including 4 sticky notes that carry the setup walkthrough."
n8n_version: "n8n 2.x, self-hosted or n8n Cloud; developed and tested on 2.50.12"
credentials: "None stored in the workflow file. No AI model and no API key; the owner points the two HTTP Request nodes at their own endpoints."
license: "MIT"
```
