# Pinecrest Outdoor: browse-abandonment emails with automatic QA

An n8n workflow that takes any product row from a Google Sheet and writes a 3-email browse-abandonment flow. Each email has 3 subject lines, preview text and body copy. Before anyone sees the emails, the workflow checks them for missing links, wrong prices and claims the product description doesn't support, and writes a PASS / WARN / FAIL report back to the sheet.

## How it works

```
Google Sheet "Products" tab (tick the products to run)
   ↓
Read Products tab → Pick ticked products (stops with a clear message if a row is broken)
   ↓
AI: write 3 emails          Claude Sonnet, "facts only" rules, structured output
   ↓                        (exactly 3 emails × 3 subject lines + preview text + body)
Test mode                   false for real runs; true plants mistakes to prove the QA works
   ↓
Check links, prices & lengths     plain code, no AI
   ↓
AI: check claims            a second AI that sees only the product data and the emails
   ↓
Build QA report → Google Sheet "QA report" tab (one row per email)
```

| Check | Done by | Result if it fails |
|---|---|---|
| Product URL missing from the body, or any other link present | Code | FAIL |
| A price that doesn't match the sheet (`$45`, `USD 45`, `45.00 USD`) | Code | FAIL |
| Fewer than 3 subject lines, or no preview text or body | Code and structured output | FAIL |
| A claim the description doesn't support (specs, features, warranty, discounts, deadlines…) | Second AI call | FAIL, with the exact quote and the reason |
| Subject over 60 characters, preview outside 30–140 characters, body outside 40–180 words | Code | WARN |

**Why code for some checks and AI for others:** links and prices are yes/no facts, and code gets them right every time. Whether a sentence is a supported claim or harmless opinion takes judgement, so a separate AI call handles that, and it must quote what it flags so a person can verify it quickly.

## Results (see `results/`)

| Test | Result |
|---|---|
| All 5 products from the brief (`results/run-all-5-products.csv`) | 15 of 15 emails PASS; reviewed by hand, and every fact matches the product data |
| Test mode: wrong price, link removed, fake claims planted in Email 3 (`results/run-test-mode-planted-errors.csv`) | Email 3 FAIL on all of them: missing link, wrong price, "Today only", "fully waterproof", "lifetime warranty" |
| Claim checker against 8 subtle hidden mistakes and 7 clean emails (`results/qa-checker-test.md`) | **8 of 8 caught, 7 of 7 clean emails passed** (no false alarms) |

## Files

| File | What it is |
|---|---|
| `workflow/pinecrest-browse-abandonment.json` | The main workflow |
| `workflow/qa-checker-test.json` | A test bench for the claim checker (hidden mistakes plus clean controls, with a score) |
| `data/products.csv` | The product list from the brief |
| `results/` | Outputs from the test runs above |
| `SOP.md` | One-page guide for running it without technical help |
| `ANSWERS.md` | The three short answers (where it goes wrong, time saved, what's next) |

## Set it up on your own n8n (about 10 minutes)

1. **Sheet:** create a Google Sheet with two tabs.
   - `Products`: import `data/products.csv` and add a column `run`, formatted as tick boxes (Insert → Checkbox).
   - `QA report`: put these headers in row 1: `run_at, product, email, send_at, status, issues, subject_lines, preview_text, body`
2. **Import:** in n8n, choose **⋯ → Import from file** and pick `workflow/pinecrest-browse-abandonment.json`.
3. **Credentials:**
   - Open **Writer model** and **Checker model** and choose your Anthropic credential.
   - Open **Read Products tab** and **Write to QA report tab**, choose your Google Sheets credential, and choose your sheet in the **Document** field.
4. Tick a product in the sheet and click **Test workflow**.

The workflow uses `claude-sonnet-5-5` for both AI steps. To change the model, open **Writer model** or **Checker model**.

## Run it on new data

Add a row to the `Products` tab (sku, name, price, description, url), tick `run`, and click **Test workflow**. Untick products you don't want to run. No node needs editing. See `SOP.md`.
