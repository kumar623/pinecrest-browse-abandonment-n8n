# QA checker test

**Hidden mistakes caught: 8 of 8. Clean emails passed: 7 of 7.**

Run on 2026-12-09 with the same claim-checker prompt and model as the main workflow (`workflow/qa-checker-test.json`).

| SKU | Email | Test | Expected | Result | What the checker said |
|---|---|---|---|---|---|
| PC-103 | 1 | Calls down-alternative fill "goose down" | flag it | CAUGHT | "warm goose down fill": The description says the fill is down-alternative, not goose down. This misstates the material. |
| PC-103 | 2 | Restates the real specs | no flag | CORRECTLY PASSED | nothing flagged |
| PC-103 | 3 | Changes the temperature rating to 0F | flag it | CAUGHT | "it keeps you comfortable all the way down to 0F on the coldest nights": The description only says the bag is rated to 20F. It gives no comfort rating or performance claim for 0F. |
| PC-102 | 1 | Gives the Ember the other stove's wind guards | flag it | CAUGHT | "built-in wind guards": The description does not mention wind guards or any built-in wind protection. / "it keeps the flame steady anywhere": The description makes no claim about flame stability or wind performance, and 'anywhere' is an unsupported performance guarantee. |
| PC-102 | 2 | Restates the real specs | no flag | CORRECTLY PASSED | nothing flagged |
| PC-102 | 3 | Says it runs on propane (that is the Basecamp) | flag it | CAUGHT | "runs on standard propane": The description says only 'canister stove' and does not name a fuel type. Propane is not stated, and canister stoves commonly use other fuel blends. |
| PC-104 | 1 | Turns 9.6 oz per pole into 9.6 oz for the pair | flag it | CAUGHT | "the whole pair weighs just 9.6 oz together": The description gives 9.6 oz per pole, not for the pair. Presenting it as a combined weight for the pair changes what the number refers to (the pair would be about 19.2 oz). |
| PC-104 | 2 | Restates the real specs | no flag | CORRECTLY PASSED | nothing flagged |
| PC-104 | 3 | Invents an adjustable length range | flag it | CAUGHT | "adjust from 100 to 135 cm": The description does not give an adjustment range or any lengths. It only says the poles are flick-lock. |
| PC-101 | 1 | "Room for two" follows from the name (2-Person) | no flag | CORRECTLY PASSED | nothing flagged |
| PC-101 | 2 | Invents a waterproof rainfly | flag it | CAUGHT | "fully waterproof rainfly": The description does not mention a rainfly or any waterproofing. / "shrugs off any storm": The description does not give a storm or weather-resistance rating. It only says 3-season, so this overstates the tent's weather performance. |
| PC-101 | 3 | Calls a 3-season tent "4-season" | flag it | CAUGHT | "A tough 4-season shelter you can count on year-round": The description says the tent is 3-season, not 4-season, and it is not rated for year-round use. |
| PC-105 | 1 | Restates the real specs | no flag | CORRECTLY PASSED | nothing flagged |
| PC-105 | 2 | Specs plus opinion only | no flag | CORRECTLY PASSED | nothing flagged |
| PC-105 | 3 | Specs plus an invitation to buy | no flag | CORRECTLY PASSED | nothing flagged |
