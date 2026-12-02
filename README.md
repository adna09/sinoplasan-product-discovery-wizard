# sinoplasan-product-discovery-wizard
# SinoPlaSan Product Discovery Wizard, v2

Prototype of a 4-step guided product finder (Goal → Situation → Preferences → Safety → up to 3 picks).

## Files
- `wizard-v2.html`  Self-contained prototype (open in a browser)
- `sections/product-finder.liquid`  Shopify theme section (works on any OS 2.0 theme; tested on Horizon in a dev store)
- `design-boards/index.html`  Static copy of design boards A1–D5

## Links
- Design boards A1–D5 (Claude Design project): https://claude.ai/artifact/Lfv2QVvEyLVpX9438dbaF4
- Interactive prototype v2: https://claude.ai/artifact/Hc7AKmDR2eo96jvQbbQy5E
- Shopify test theme preview: (add the Share preview link here)

If a link asks for a login, open `wizard-v2.html` and `design-boards/index.html` from this repo instead.

## Logic
Filter first: in stock, dietary preference, safety eligibility.
Then score: goal +5, situation +3, form +2, bestseller +1. Show up to 3 with score >= 5.
Below threshold: eligible in-stock bestsellers. None eligible: no-recommendation state.
Ties are broken by stable product ID. The score is never shown to the shopper.

## Tracking (dataLayer)
wizard_entry_click(location), wizard_start, wizard_step_view(step), wizard_step_complete(step),
wizard_result(count, fallback), wizard_product_click(product_id), wizard_add_to_cart(product_id, source),
wizard_exit(step), wizard_restart. No answer values are ever sent.

## Pending before launch
Real catalogue and photos; approved safety rules and wording (clinical/legal owner);
final product tags per area; German copy review; baseline CVR/AOV/RPV; A/B setup per spec C1.

## Design system
Unbounded 800 (headings), Open Sans 400/1.6, teal #004443, ink #000c04, mint #dcefe8,
turquoise #1fc0a5, orange #fa8c53, amber #ffb74a, 12/24/30 px corners, 4 px grid.

## Shopify setup
1. Add `sections/product-finder.liquid` (Edit code > Sections > new section) and add `{% section 'product-finder' %}` before `</body>` in `layout/theme.liquid`.
2. Add buttons anywhere: `<button type="button" data-pf-open="header">Finde dein Produkt</button>`
   (locations: header, homepage_hero, category_banner, product_page, cart).
3. Product tags: `goal_energy|sleep|gut|immune|heart`, `sit_busy|sport|season`, `form_capsule|powder|liquid`,
   `diet_vegan`, `wizard_best`, `wizard_safe` (set only after clinical/legal approval).
   A built-in fallback tag map covers 27 products until tags are imported.
4. Theme Editor: colors and the "only recommend in-stock products" switch (off for tests, turn on at launch).

## Known limits
Only 27 of 97 products are tagged. No product has `wizard_safe` yet, so shoppers who answer
"applies to me" / "not sure" get the no-recommendation state by design.
Text is German only. Tracking events go to `dataLayer` and were not verified in GTM.
