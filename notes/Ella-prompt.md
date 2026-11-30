We're building On the Fly, which helps small online clothing and shoe brands see which products cost them the most in returns and why, so they can fix the top few and show the owner what it saves.

I'm Ella, the Data and QA person, and I own data.js: the fake data every page loads. After the pages are merged I'll also test the app and report bugs.

My data.js is used by my teammates' pages, not by a person directly: Start (landing.html), Catalog (catalog.html), Returns (returns.html) and Account and Data (account-and-data.html). They read it to show products ranked by return cost, why each product comes back, and the suggested fix and fit tip for each.

data.js should provide:
1. 10–12 products for one made-up brand, mixing clothing and shoes, using the fields that already exist: sku, product, unitsSold, unitsReturned, returnCostUsd, topReason, suggestedFix, fitTip.
2. Return reasons grouped into the themes from our PRD: runs small, runs large, color differs, quality, damaged, late, changed mind.
3. Return rate by size for the top products.
4. A total cost of returns, plus a few written customer return comments that the theme sorting would group.

There are no buttons in data.js. Keep the variable name sampleReturns and the existing fields exactly as they are, so my teammates' pages don't break, and only add new fields or new variables. Make the numbers realistic and consistent: prices of $25–$250, return rates of 5–30%, and totals that add up.

Design references and wireframe: not applicable to a data file. Match the tone of the existing sample records.

Follow CLAUDE.md: plain JavaScript, no frameworks, no build step, and only change data.js.

Don't build yet. Ask me clarifying questions first, one at a time.
