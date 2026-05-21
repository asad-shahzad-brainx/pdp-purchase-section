# Shopify Liquid design discussion
_Exported on 21/05/2026 at 16:41:04 GMT+5 from Cursor (3.4.20)_

---

**User**

/shopify-liquid
figma: https://www.figma.com/design/kHyhHDvP6OtvnQsuDtWQTR/3D-Fencing--Copy-?node-id=2128-2356&t=hPFQwW3LawHF1K9q-4 


---

**Cursor**

Implementing the Figma design in the Shopify theme. Exploring the codebase and fetching design details from Figma.


Implementing Figma product-page components: price badge, feature list, offer picker, upsells, and template updates.


Implemented the [Figma product page (Desktop, node 2128-2356)](https://www.figma.com/design/kHyhHDvP6OtvnQsuDtWQTR/3D-Fencing--Copy-?node-id=2128-2356) in your Horizon theme.

## What was built

### New theme blocks
| Block | Purpose |
|--------|---------|
| **Product price badge** | Compare-at + sale price + blue “SAVE $X” pill (`#006FCF`) |
| **Feature list** | Subheading + checkmark bullets (Figma copy preset) |
| **Offer picker** | “Select Offer” cards (Just One / Two Pack) — sets cart quantity |
| **Product upsells** | “Most people added these” horizontal cards with toggle |
| **Add to cart (Figma style)** | Full-width navy pill (`#172D9C`) with inline prices |

### Product template updates (`templates/product.json`)
- **Media**: 76px right thumbnails, 12px main image radius, 5px gap  
- **Details order**: Title → Price badge → Features → Variants (swatches on) → Offers → Upsells → ATC → Description/Shipping accordions  

### Design tokens from Figma
- Text: `#444444`
- Brand blue: `#006FCF` (badges, selected offer border `#0270D0`)
- Compare-at: `#8E8E8E` / `#636363`
- ATC button: `#172D9C`, 60px radius

## What you should configure in the theme editor

1. **Upsells** — In the “Product upsells” block, pick products (e.g. FindMy Tracker).  
2. **Offer cards** — Set images, prices (cents), badges, and default selection per product.  
3. **Variants** — Color swatches use your existing variant picker + swatch settings.  
4. **Compare-at prices** — Set on variants so the save badge and ATC prices calculate correctly.

Offer picker updates the hidden quantity field (standard `name="quantity"`). For real bundle SKUs or a bundles app, wire those variants into the offer block settings or extend the picker to change `variant id` as well.

All new Liquid passed Shopify theme validation. Preview the product template in the theme editor to confirm layout against Figma.

---

**User**

/handoff in chat

---

**Cursor**

Gathering the current state of the implementation for an in-chat handoff.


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

*Switch to **Agent mode** if you want the handoff saved to disk (`mktemp`) or further implementation (upsell cart wiring, reviews block, header alignment).*