# n8n-free-lead-capture-alert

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

## More like this

This is the free one. I keep a small pack of sibling workflows (review alerts, ticket
triage, invoice reminders, that kind of unglamorous stuff) in my Ko-fi shop, and there's a
free sample of the other bits here if you want to poke around first:
https://ko-fi.com/s/c28ea767a9

## License

MIT — see `LICENSE`. Use it, fork it, ship it in client work, whatever. A star is plenty
of thanks.
