Annie — landing page owner — owns `landing.html`

## What I built

`landing.html` (the "Start" page), following the plan in `notes/annie-plan.md`:

- **Hero:** "Turn returns into better size guides", a short pitch, and three actions: **Get started** → `account-and-data.html`, **How it works** → scrolls to the journey section, **See an example** → `returns.html`.
- **How it works:** five numbered scenes (returned → reason → pattern → fix → fit tip) that follow one product from `data.js`. They fade in as you scroll.
- **Example insight card:** the product with the highest `returnCostUsd` (currently the Harbor Linen Shirt: 15% returned, $1,080, "Runs small"), with its suggested fix and fit tip, plus a summary line ("Across 3 sample products: $2,640 in return costs"). Links: **See all returns** → `returns.html`, **Browse the catalog** → `catalog.html`.
- **Closing:** "Made for small brands" with a second **Get started** button.
- The product is picked by code, so the page updates when `data.js` changes. If `fitTip` is `null`, the fit-tip row is hidden and scene 5 says "Shoppers see the updated size guide." If `data.js` doesn't load, the card is hidden and a fallback sentence is shown.
- Page-only styles live in a `<style>` block in `landing.html`. Colours use the `styles.css` variables, with `var(--button, var(--accent))` so the page stays green until the teal/orange variables are added.
- The shared nav is unchanged, with `aria-current="page"` on Start. Only my files changed: `landing.html`, `notes/annie.md`, `notes/annie-plan.md`.

## How I tested it

Opened `landing.html` in headless Chromium (Playwright) and checked:

- **Data:** the card, the five scenes and the summary show the correct values from `data.js`. There are no console or script errors.
- **Links:** all six page buttons go to the destinations above, and every linked file exists. **How it works** scrolls down to the journey.
- **Nav:** same labels, order and destinations as the other four pages. Start has `aria-current="page"`.
- **Keyboard:** Tab goes through the nav, then every button in page order.
- **Phone width (375px):** no sideways scrolling.
- **Animation:** all five scenes are fully visible after scrolling. With "reduce motion" turned on, they show straight away without animating.
- **Edge cases:** with `data.js` blocked, the fallback sentence shows and the card is hidden. With a product whose `fitTip` is `null`, the fit-tip row is hidden and scene 5 uses the fallback text.

## Unfinished / waiting on others

- **Site colours:** waiting on Claire to add `--accent: #0E7C7B`, `--accent-hover: #0A5E5D`, `--text: #16302F`, `--border: #D5E3E2`, `--button: #C2410C` and `--button-hover: #9A3412` to `styles.css`. After that, check how the orange buttons look next to the teal.
- **Pitch line:** the hero uses the proposed wording. My final wording is still to come (Question 7).
- **Story product:** decide whether the journey should always use a shoe (Parkside Sneaker) instead of the highest-cost product.
- **Not tested yet:** a real phone, Safari/Firefox, and a screen reader.
- **Plan file:** `notes/annie-plan.md` still says "Status: plan only, no code yet" and needs updating.
- **Pull request:** not opened yet. The Claude GitHub App doesn't have access to open PRs on the team repo, so the PR needs to be opened from my fork on GitHub.
