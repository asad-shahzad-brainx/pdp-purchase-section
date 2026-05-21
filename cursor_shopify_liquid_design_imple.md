# Horizon theme product page implementation
_Exported on 21/05/2026 at 16:42:17 GMT+5 from Cursor (3.4.20)_

---

**User**

# Handoff: Figma product page → Horizon theme

**Workspace:** `/Users/brainxtechshopifydev/Desktop/workspace/stores/horizon--training`  
**Design source:** [Figma — 3D Fencing (Copy), Desktop node `2128:2356`](https://www.figma.com/design/kHyhHDvP6OtvnQsuDtWQTR/3D-Fencing--Copy-?node-id=2128-2356)  
**Delivered in chat** (Ask mode — no file written)

---

## Goal

Implement the Figma **product detail (Desktop)** layout in the Horizon Shopify theme: pricing with save badge, feature bullets, color swatches, quantity “offer” cards, upsell carousel, Figma-style ATC, and description/shipping accordions.

---

## What was done

### New blocks (validated with `shopify-liquid` skill)

| File | Role |
|------|------|
| `blocks/product-price-badge.liquid` | Compare-at, sale price, optional SAVE pill (`#006FCF`) |
| `blocks/product-feature-list.liquid` | Subheading + nested items |
| `blocks/_product-feature-item.liquid` | Single checkmark bullet |
| `blocks/product-offer-picker.liquid` | “Select Offer” radio cards; JS sets `input[name="quantity"]` |
| `blocks/_product-offer.liquid` | One offer card (qty, badge, prices in cents, image) |
| `blocks/product-upsells.liquid` | “Most people added these” horizontal cards + toggles |

### Modified files

| File | Change |
|------|--------|
| `blocks/_product-details.liquid` | Schema: allow new block types |
| `blocks/add-to-cart.liquid` | Style `button-figma-product` + CSS |
| `snippets/add-to-cart-button.liquid` | Optional inline compare/sale prices in button |
| `templates/product.json` | Wired Figma block order + media settings |
| `locales/en.default.json` | `save_amount`, `off`, `add_upsell`, `add_products_to_upsell` |
| `locales/en.default.schema.json` | Block/setting labels for editor |

### `templates/product.json` layout (product-details)

Order: **Title → Price badge → Feature list → Variant picker (swatches on) → Offer picker → Upsells → Buy buttons → Accordion** (Description + Shipping rows).

Media gallery settings (may differ slightly from original spec if edited in editor): thumbnails right, `thumbnail_width` **72**, `media_radius` **12**, `image_gap` **5**, `slideshow_controls_style` **thumbnails**.

ATC uses `style_class: "button-figma-product"` (navy `#172D9C`, pill radius).

---

## Design tokens (from Figma)

- Foreground text: `#444444`
- Brand blue: `#006FCF` (badges); selected offer border `#0270D0`
- Compare-at: `#8E8E8E` / `#636363`
- ATC: `#172D9C`

---

## Not implemented / gaps

1. **Header / announcement bar** — Figma frame includes store header and promo bar; only **product section** was built (Horizon already has `sections/header.liquid`, announcements).
2. **Reviews carousel** — Figma has a testimonial swiper below ATC; not built (existing `blocks/review.liquid` could be added).
3. **Upsell toggles** — UI only; checkboxes do **not** add line items to cart yet.
4. **Offer picker** — Updates **quantity** only, not variant ID; manual price overrides in block settings (cents), not live variant/bundle pricing.
5. **`product.json` is auto-generated** — Theme editor edits can overwrite JSON; treat as preset, not immutable source of truth.
6. **No git commit / PR** — User did not request commit.

---

## Merchant setup (next session)

1. Theme editor → product template → **Product upsells**: assign `product_list`.
2. **Offer cards**: per-product images, quantities, badges, `price_amount` / `compare_at_price_amount` (cents), default selection.
3. Variants: compare-at on variants for dynamic save badge + ATC inline prices.
4. Visual QA vs Figma (spacing, mobile, selected offer state).

---

## Suggested skills for next session

| Skill | When |
|--------|------|
| **`shopify-liquid`** | Any Liquid/block/schema changes (mandatory search + validate scripts) |
| **`shopify-liquid`** (plugin) | Same; use for docs lookup |
| **`triage-issue`** | If offer picker / upsells / ATC behave wrong on storefront |
| **`prototype`** | If exploring bundle-SKU or cart-add behavior for upsells |
| **`babysit`** | If this ships as a PR and needs CI/review follow-up |

Optional: **`grill-with-docs`** if bundle architecture needs an ADR before wiring variant IDs.

---

## Key technical notes

- Offer picker hides quantity UI via `.product-details:has(product-offer-picker) .quantity-selector-wrapper` (visually hidden, still in DOM).
- Custom elements: `product-offer-picker`, `product-upsells` (defined in block `{% javascript %}` tags).
- Figma MCP was used once for node `2128:2356` (product PDP, not full site).

---

## Open questions for product owner

- Should offers map to **separate variants** (e.g. bundle SKUs) or stay quantity-only?
- Should upsell toggles **add to cart** on submit or via separate API?
- Is **reviews carousel** in scope for a follow-up block/section?

---
/shopify-liquid 
lets now improve. parallelise isolated tasks.
1. in the @blocks/variant-picker.liquid currently, we are displaying the option names. we want to check when the option label is color and if so we want to render the variant image instead of the name. 
use the figma mcp to retrieve the ui for this block: https://www.figma.com/design/kHyhHDvP6OtvnQsuDtWQTR/3D-Fencing--Copy-?node-id=2130-2625&t=hPFQwW3LawHF1K9q-4 
2. in the @blocks/product-offer-picker.liquid , clicking shows the radio button on the left side. this is not intended. radio button should be hidden. @blocks/_product-offer.liquidshould not input price values from block settings. remove those block settings. block should have a  discount percentage setting, the price should be taken from the product object and calculated according to the discount percentage. it is a tiered discount block i.e. you buy one you get less discount, you buy two you get more. each offer in this represents each scenario i.e. block one is buying one and block two is buying two with a bigger discount and so forth. 
use the figma mcp to retrieve the ui for this block: https://www.figma.com/design/kHyhHDvP6OtvnQsuDtWQTR/3D-Fencing--Copy-?node-id=2130-2626&t=hPFQwW3LawHF1K9q-4 
3. in @blocks/product-feature-list.liquid , the tick svgs should have a black background instead of the current blue one. 
4. @blocks/product-upsells.liquid does not look like the figma design. here is the design for the upsells: https://www.figma.com/design/kHyhHDvP6OtvnQsuDtWQTR/3D-Fencing--Copy-?node-id=2131-2627&t=hPFQwW3LawHF1K9q-4 match with it as best as possible. it should fetch from shopify's recommendation api and show those products if no product selected in block settings.
5. there should be another review block just under the add to cart button. figma for the block: https://www.figma.com/design/kHyhHDvP6OtvnQsuDtWQTR/3D-Fencing--Copy-?node-id=2128-2485&t=hPFQwW3LawHF1K9q-4 


---

**Cursor**

I'll tackle these in parallel: read the existing blocks, pull the Figma specs for each component, and run the Liquid doc search the skill requires.


Implementing all five improvements: creating the review carousel block and applying the other updates.


All five improvements are implemented and validated. Summary:

### 1. Color variant picker (`snippets/variant-main-picker.liquid`)
- Detects options named **Color** / **Colour** and renders **variant images** instead of text labels
- Figma styling: 60×60px tiles, 2px radius, 9px gap, `#EDEDED` border (selected: `#000000`)
- Legend format: `Colors: Blue` with the selected value in `#828282`

### 2. Offer picker (`blocks/_product-offer.liquid`, `blocks/product-offer-picker.liquid`)
- Radio inputs fully hidden (no focus flash — uses `opacity: 0`, `tabindex="-1"`)
- Removed manual price settings (`price_amount`, `compare_at_price_amount`, overrides)
- Added **`discount_percentage`** (0–50%) — prices derived from `closest.product` variant:
  - Sale unit price = `unit_price × (100 − discount%) / 100`
  - Compare-at = variant compare-at or unit price
  - Save label auto-generated: `Save {{ percent }}%`

### 3. Feature list ticks (`blocks/_product-feature-item.liquid`)
- Checkmark circle background changed from blue `#006FCF` → **black** `#000000`

### 4. Upsells (`blocks/product-upsells.liquid`, `snippets/product-upsells-cards.liquid`)
- Restyled to match Figma: 80×80 image, `#EEEEEE` border, `#E5FFCA` discount pill, `#CCCCCC` toggle, pagination dots + chevrons
- **Recommendations fallback**: when no products are selected, loads complementary products via Shopify Recommendations API (same pattern as Horizon’s `product-recommendations` block)
- `product.json` upsells preset now has no manual product list (uses API by default)

### 5. Review carousel (new)
- `blocks/product-review-carousel.liquid` — `#F9F9F9` background, 8px radius, autoplay carousel
- `blocks/_product-review-slide.liquid` — author, orange `#FF5801` stars, quote text
- Wired in `product.json` **after buy buttons**, before accordion

### Also updated
- `blocks/_product-details.liquid` — allows `product-review-carousel` block type
- `locales/en.default.json` — `save_percent` translation
- `locales/en.default.schema.json` — new block/setting labels

**Merchant setup:** Set per-offer `discount_percentage` tiers (e.g. 15% for qty 1, 25% for qty 2). Optionally pick upsell products manually; otherwise complementary recommendations load automatically. Add/edit review slides in the theme editor under **Review carousel**.
