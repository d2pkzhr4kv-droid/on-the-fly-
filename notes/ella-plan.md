# Ella's build plan: Account and Data page

**Page:** `account-and-data.html` (assigned to Ella in CLAUDE.md; it already loads `data.js` and `styles.css`)
**Feature it shows:** PRD feature 1, Upload & column mapping: upload orders and returns exports from any platform, match the columns automatically, skip bad rows, and get to results in under 5 minutes.
**Who uses it:** the owner of a small clothing or shoe brand, who uploads their store and returns-app exports before seeing which products cost the most in returns.
**PRD limits that apply here:** no logins or accounts, no direct Shopify or returns-app connections (file upload only). This is a clickable mockup with fake data; nothing is really uploaded.

---

## Sections, top to bottom

### 1. Navigation (shared)
- **Shows:** Home, Start, Catalog, Returns, Account and Data, in that order, with `aria-current="page"` on Account and Data.
- **Data from data.js:** none.
- **Buttons:** each link goes to its page (`index.html`, `landing.html`, `catalog.html`, `returns.html`, `account-and-data.html`). Must match every other page exactly.

### 2. Page title and intro
- **Shows:** "Account and Data" and one sentence: upload your orders and returns exports to see which products cost you the most.
- **Data from data.js:** none.
- **Buttons:** none.

### 3. Your store (account summary, display only)
- **Shows:** brand name, store platform, returns app, and date of last upload. No sign-in or settings (non-goal).
- **Data from data.js:** a new `account` object: `brandName`, `platform`, `returnsApp`, `lastUploadDate`. *(Does not exist yet; needs adding.)*
- **Buttons:** none.

### 4. Upload your files
- **Shows:** two upload boxes side by side, "Orders export (CSV)" and "Returns export (CSV)", each with the platforms it accepts (Shopify, WooCommerce, BigCommerce; Loop, AfterShip, ReturnGO) and the chosen file name once picked.
- **Data from data.js:** sample file names from a new `uploadSummary` object (`ordersFile`, `returnsFile`). *(Needs adding.)*
- **Buttons:**
  - **Choose orders file:** opens the file picker; stays on this page and shows the file name.
  - **Choose returns file:** same, for the returns file.
  - **Use sample data:** fills both boxes with the sample file names and scrolls down to section 5.

### 5. Match your columns
- **Shows:** a table of the columns found in the files, what each was matched to (order ID, SKU, product, size, price, refund, return reason, return date), and a status: Matched or Check this.
- **Data from data.js:** a new `columnMapping` array: `fileColumn`, `matchedTo`, `status`. *(Needs adding.)*
- **Buttons:**
  - **Confirm columns:** scrolls down to section 6.

### 6. Data check
- **Shows:** rows read, rows skipped and why (e.g. missing SKU, blank refund), date range covered, and totals: products found, units sold, units returned, total cost of returns.
- **Data from data.js:**
  - from `uploadSummary`: `rowsRead`, `rowsSkipped`, `skipReasons`, `dateFrom`, `dateTo` *(needs adding)*
  - from existing `sampleReturns`: count of products, sum of `unitsSold`, sum of `unitsReturned`, sum of `returnCostUsd`
- **Buttons:** none.

### 7. Preview
- **Shows:** the first 5 products as a table: SKU, product, units sold, units returned, cost of returns.
- **Data from data.js:** existing `sampleReturns` fields `sku`, `product`, `unitsSold`, `unitsReturned`, `returnCostUsd`.
- **Buttons:** none.

### 8. Next step
- **Buttons:**
  - **See my results:** goes to `returns.html`.
  - **Start over:** clears the file names and scrolls back to section 4; stays on this page.

---

## Build order

1. **Agree the data.js changes with Claire** (she owns `data.js` in CLAUDE.md): add `account`, `uploadSummary` and `columnMapping`, without renaming or changing `sampleReturns` or its fields.
2. **Sections 1–2:** copy the shared nav exactly from the other pages, then the title and intro.
3. **Sections 6–7:** data check and preview, since they use data that already exists, so the page shows real numbers early.
4. **Section 4:** the upload boxes and the "Use sample data" button.
5. **Section 5:** the column mapping table and "Confirm columns."
6. **Section 3:** the store summary.
7. **Section 8:** wire up "See my results" and "Start over."
8. **QA pass:** nav matches every page and `aria-current` is set; the page works when opened straight from the folder; no errors in the browser console; every button goes where this plan says; totals in section 6 match `sampleReturns`; only `account-and-data.html` was changed (plus agreed `data.js` additions).
