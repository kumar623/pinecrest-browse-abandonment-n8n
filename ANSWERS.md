# Three short answers

## 1. Where would the workflow give a wrong answer, and how would a teammate catch it?

The weakest point is the AI claim checker, because it makes judgement calls: in one run it flagged a sentence that only restated the 20F rating, even though its own reason said it was fine (I fixed this by making it mark each flag unsupported true or false and dropping the false ones in code). It can also miss things: it caught 8 of 8 hidden mistakes in my test set, but that is only 15 emails, the same model family writes and checks, and soft inferences like "two pans going at once" pass as explanation. The checks also trust the product sheet completely, so a wrong description produces wrong emails that still PASS. A teammate catches these by reading the quoted reason on every FAIL and skimming a sample of PASS emails before sending. After any prompt change, re-run the checker test (`workflow/qa-checker-test.json`) to confirm the score holds.

## 2. Roughly how much time would it save per week? Show your math.

By hand, one product's flow (3 emails, each with 3 subject lines, preview text and body) takes about 45 minutes to write and about 15 more to check specs, prices and links, so **about 60 minutes per product**. With the workflow it takes about 1 minute to run plus about 10 minutes to review the 3 emails and fix any FAIL, so **about 11 minutes per product**. That saves 60 − 11 = **about 49 minutes per product**. At 10 products a week that's 10 × 49 = 490 minutes, or **about 8 hours a week** (about 20 hours at 25 products), and the AI costs only a few cents per product. The real figure depends on how many products the team covers and how long its current writing and approval take.

## 3. What would you build next for this team, and why?

Next I would connect the workflow to the store, so the flow actually runs. A product-page view would start a timer, the emails would go out at 1 hour, 1 day and 3 days, and the store's orders would be checked before each send, so anyone who has bought stops getting emails. Only PASS emails would go to the email platform, for example as Klaviyo drafts, so nothing unchecked reaches a customer. I would then use the 3 subject lines per email as a real A/B test and feed open and click rates back into the sheet, so the team learns which angles work for each product. This turns the copy generator into a revenue channel that can be measured, which is the reason browse-abandonment emails exist.
