# How to run the browse-abandonment email workflow

**What it does:** you pick a product and get 3 ready-to-review emails for shoppers who looked at it but didn't buy. Each email has 3 subject lines, preview text and body copy. Every email is checked automatically and marked PASS, WARN or FAIL.

**Time needed:** about 1 minute to run, plus about 5–10 minutes to review each product.

---

## You need
- Access to the Google Sheet **"Pinecrest Outdoor - Browse Abandonment Emails"**
- An n8n login, and the workflow **"Pinecrest - Browse abandonment emails + QA"**

## Steps

**1. Choose the product(s)**
Open the sheet and go to the **Products** tab. Tick the **run** box for each product you want emails for, and untick the others.

**2. Adding a new product?**
Add a new row and fill in all five columns: **sku, name, price** (a number, such as 59.00), **description** and **url** (the full web address). Then tick **run**.

> ⚠️ The emails can only be as accurate as this row. The checker treats the description as the truth, so if the description is wrong, the emails will be wrong too.

**3. Run it**
Open the workflow in n8n and click **Test workflow**. Wait until every box has a green tick (about 1 minute per product).

**4. Read the results**
Go back to the sheet and open the **QA report** tab. There is one row per email, with the newest rows at the bottom.

| Status | What it means | What you do |
|---|---|---|
| 🟩 **PASS** | No problems found | Read it once, then use it |
| 🟨 **WARN** | Only a length note (for example, a long subject line) | Shorten it if you want, then use it |
| 🟥 **FAIL** | Missing or wrong link, wrong price, or a claim the product data doesn't support | **Don't use it as is.** Read the **issues** column, then fix the email by hand or run the product again |

**5. Use the emails**
Copy the subject lines, preview text and body into the email tool. Send Email 1 **after 1 hour**, Email 2 **after 1 day**, and Email 3 **after 3 days**. Stop the emails for anyone who buys.

---

## Always
- **Skim every email before it's sent, even a PASS.** The checks are strong but not perfect.
- **Never turn on "Test mode"** for real work. It plants mistakes on purpose, to demonstrate the checks. If the run_at column says **(TEST MODE)**, ignore that row.

## If something goes wrong

| You see | Do this |
|---|---|
| "No product is ticked" | Tick at least one **run** box and run again |
| "Row … can't be used: price … is not a number" | Fix that row in the Products tab: price must be a number, url must start with https:// |
| A red error on an **AI** box | Wait a minute and run again. If it keeps failing, contact the workflow owner |
| A red error on a **Google Sheets** box | Check you still have access to the sheet, and contact the workflow owner |
