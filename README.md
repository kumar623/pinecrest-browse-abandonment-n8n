# Pinecrest Outdoor: browse-abandonment emails with automatic QA

An n8n workflow that takes a product and writes a 3-email "you looked at this but didn't buy" flow. Each email gets 3 subject lines, preview text and body copy. The workflow then checks its own output before anyone sends it.

## How it works

```
Run workflow / Webhook → Products → AI: write 3 emails → Parse emails
→ Check links & prices (code) → AI: check claims → QA report (PASS / FAIL per email)
```

| Check | How | Catches |
|---|---|---|
| Missing link | Code | Body without the exact product URL, or any other URL |
| Wrong price | Code | Any `$` amount that doesn't match the product price |
| Structure | Code | Not exactly 3 subject lines, subject over 60 characters, missing preview text or body |
| Unsupported claims | Second AI call, which sees only the product data and the emails | Specs, features, warranties or offers the product description doesn't back up |

## Setup (about 5 minutes)

1. In n8n, click **⋯ → Import from URL** and paste:
   `https://raw.githubusercontent.com/kumar623/pinecrest-browse-abandonment-n8n/main/workflow/pinecrest-browse-abandonment.json`
   (Or download that file and drag it onto the n8n canvas.)
2. Open **AI: write 3 emails** → Credential → **Create new** → *Anthropic* → paste your API key → Save.
   Pick the same credential in **AI: check claims**.
3. Click **Test workflow**.

## Run it on new data

**Option A (in n8n):** open the **Products** node and edit the `products` list.

**Option B (webhook):** switch the workflow on, then POST a new product list. The response is the QA report.

```bash
curl -X POST https://YOUR-N8N/webhook/pinecrest-browse-abandonment \
  -H "Content-Type: application/json" \
  -d '{"products":[{"name":"...","price":49.00,"url":"https://...","description":"..."}]}'
```

Either way, Each product needs `name`, `price`, `url` and `description`. Each product you add gets its own 3 emails and QA report.

To prove the checks work, set `INJECT_TEST_ERRORS = true` in **Products**. Email 3 then gets a wrong price, loses its link and gains a made-up claim, and the report marks it **FAIL**.

## Output

**QA report** returns one row per email with these fields: `status`, `subject_1..3`, `preview_text`, `body`, `issue_count`, `issues`.
