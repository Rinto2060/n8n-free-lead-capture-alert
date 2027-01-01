# Repo 1 — Test Evidence (local n8n 2.50.12, 2027-01-01)

Instance: isolated n8n home `github-repos-fix-20270101/n8n-home`, port 5690.
Destinations: real Google Sheet tab "Repo1 Leads" (service-account credential),
native Slack node with a dummy bot-token credential.

| # | Test | Result |
|---|---|---|
| T1 | Valid lead `{"name":"Jane Sample","email":" Jane@Example.com ",...}` → POST /webhook/new-lead | HTTP 200 `{"ok":true}`. Sheet row appended (read back via Sheets API): `2027-01-01T09:43:54.916Z, Jane Sample, jane@example.com, website, Need a quote for 50 units` — email trimmed + lowercased by Normalize. |
| T2 | Invalid email `not-an-email` | HTTP 400 `{"ok":false,"error":"valid email required"}`. Execution shows only Webhook → Normalize → Validate → IF → Respond Invalid; no save, no alert, no new sheet row. |
| T3 | Typeform-shaped payload (`form_response` + definition/answers) | HTTP 200. Row appended: `Tom Nested, tom@nested.io, website, Sent via Typeform shape` — nested payload unwrapped by Normalize Lead. |
| T4 | Tally-shaped payload (`data.fields[]` label/value) | HTTP 200. Row appended: `Tally Tam, tam@tally.dev, website, Sent via Tally shape`. |
| T5 | Broken-sheet copy (Sheets tab gid 999999999), valid lead | Sheets node errored `Sheet with ID 999999999 not found` (after retries, continued by design); **Slack node still executed**; Merge + Respond OK ran; webhook answered HTTP 200 `{"ok":true}`. Execution 33. |

Slack caveat: no real Slack workspace was available. The native Slack node executed
with the lead payload and Slack's API answered `invalid_auth` (dummy token) — node
wiring, channel/text expressions and the parallel-branch behavior are proven;
end-to-end message delivery into a real workspace is not.

Canvas check: exported workflow inspected — Overview sticky at [-240,-920],
section stickies at y=-480, all functional nodes at y ∈ [-140, 340]; no sticky
overlaps any node.
