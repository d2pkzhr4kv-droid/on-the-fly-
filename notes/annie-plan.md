# Landing page build plan (`landing.html`)

Owner: Annie · Status: plan only, no code yet

## Goal

A first-time visitor (the owner of a small online clothing or shoe brand) sees what On the Fly does and decides whether to set it up. The layout is inspired by the Happy Returns landing page: a big hero, a "How it works" button, and a step-by-step journey. All text, colours and visuals are our own.

## Rules this plan follows

- Plain HTML, CSS and JavaScript, with no frameworks.
- Only `landing.html` changes. `styles.css` and `data.js` belong to Claire.
- The shared nav stays exactly as it is (Home, Start, Catalog, Returns, Account and Data), with `aria-current="page"` on Start.
- Colours come from CSS variables in `styles.css`. Claire has been asked to switch the site to teal (`--accent`) and orange (`--button`). Until she does, the page falls back to the current green by using `var(--button, var(--accent))`.

## Sections, top to bottom

### 1. Shared navigation (no change)
- **Data:** none.
- **Buttons:** Home → `index.html`, Start → `landing.html` (current page), Catalog → `catalog.html`, Returns → `returns.html`, Account and Data → `account-and-data.html`.

### 2. Hero
- **Headline:** "Turn returns into better size guides"
- **Pitch (proposed, waiting on Annie's wording):** "See which products come back most, learn why from your customers' own words, and fix the fit before the next order."
- **Data:** none. The hero text is fixed, so it shows even if `data.js` fails to load.
- **Buttons:**
  - **Get started** (orange, primary) → `account-and-data.html`
  - **How it works** (outlined, secondary) → `#how-it-works` (scrolls down to section 3 on this page)
  - **See an example** (text link) → `returns.html`

### 3. How it works: a returned product's journey (`id="how-it-works"`)
Five scenes that fade or slide in one after another as you scroll. Each one is an icon or simple SVG illustration with a short caption. This stands in for Happy Returns' videos, since we have no footage of our own.

| Scene | Caption | Data from `data.js` |
| --- | --- | --- |
| 1. 📦 Box going back | "A customer returns the {product}" | `product` |
| 2. 💬 Speech bubble | "They say: {topReason}" | `topReason` |
| 3. 📊 Chart | "{unitsReturned} of {unitsSold} came back ({rate}%), costing ${returnCostUsd}" | `unitsReturned`, `unitsSold`, `returnCostUsd` |
| 4. 📏 Size guide | "Fix: {suggestedFix}" | `suggestedFix` |
| 5. ✅ Happy shopper | "Fit tip shown before buying: {fitTip}" | `fitTip` |

- **Which product:** the record in `sampleReturns` with the highest `returnCostUsd`. Today that's the Harbor Linen Shirt (27 of 180 returned, 15%, $1,080, "Runs small"). The page picks it with code, so it updates whenever Claire changes the data.
- **No data:** if `fitTip` is `null`, scene 5 says "Shoppers see the updated size guide" instead.
- **Buttons:** none.

### 4. Example insight card
One card that shows what On the Fly finds, laid out the way it would appear in the product.
- **Data (same product as section 3):** `product`, `sku`, return rate (`unitsReturned ÷ unitsSold`), `returnCostUsd`, `topReason`, `suggestedFix`, `fitTip` (that row is hidden if `null`).
- **Small summary line under the card:** "Across {count} sample products: ${total} in return costs." This is the sum of `returnCostUsd` (currently $2,640 across 3 products).
- **Buttons:**
  - **See all returns** → `returns.html`
  - **Browse the catalog** (text link) → `catalog.html`

### 5. Who it's for + closing call to action
- **Text:** "Built for small online clothing and shoe brands that want fewer returns, without hiring an analyst."
- **Data:** none.
- **Buttons:**
  - **Get started** (orange) → `account-and-data.html`

## Every button, all in one place

| Button | Section | Goes to |
| --- | --- | --- |
| Nav: Home / Start / Catalog / Returns / Account and Data | 1 | shared pages |
| Get started | 2 | `account-and-data.html` |
| How it works | 2 | `#how-it-works` (same page) |
| See an example | 2 | `returns.html` |
| See all returns | 4 | `returns.html` |
| Browse the catalog | 4 | `catalog.html` |
| Get started | 5 | `account-and-data.html` |

## Build order

1. **Page structure:** replace the placeholder `<main>` with empty `<section>`s for sections 2–5, keeping the nav exactly as it is.
2. **Hero:** headline, pitch and the three buttons. Check that every link works.
3. **Who it's for + closing call to action:** fixed text with no data. This finishes every link on the page early.
4. **Read the data:** a small script that runs after `data.js` loads, finds the highest-cost product, and works out the return rate, the total cost and money formatting. If `sampleReturns` is missing, it shows a fallback sentence instead of empty boxes.
5. **Example insight card:** fill it from that product.
6. **Journey scenes:** five static scenes filled from the same product, first without animation.
7. **Animation:** the scenes fade in as you scroll (using `IntersectionObserver`). Everything stays visible with no animation if JavaScript is off or the visitor has turned on "reduce motion".
8. **Colours:** apply `var(--accent)` and `var(--button, var(--accent))`, then check how the orange buttons look next to the teal once Claire updates `styles.css`.
9. **Check:** phone width, keyboard tabbing through every button, and that no other file changed.

## Open questions

- **Pitch line:** waiting on Annie's final wording (Question 7).
- **Story product:** the plan uses the highest-cost product, which is currently a shirt. Should it always use a shoe instead (the Parkside Sneaker, "Runs narrow")?
- **Site colours:** waiting on Claire to update `styles.css`.
