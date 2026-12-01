---
name: sale-landing-page
description: Run a sale on a WooCommerce store and build its campaign page. Schedules the sale prices (or a coupon) in WooCommerce for the chosen dates, then builds a landing page from WordPress blocks with the real products, prices, images and add-ons, matched to the store's design reference, and saves it as a draft. Can also publish a standalone page to Spacefast that links to the store's cart. Writes ad copy, a social post and an email blurb to promote it. Triggers on 'sale page', 'landing page for [product]', 'Black Friday page', 'campaign page', 'put [product] on sale', 'build a promo page', 'launch page for [product]'.
---

# Sale landing page

A sale needs two things done in two places: the price changes in WooCommerce and a page in WordPress that sells it. Doing both in one pass keeps the page and the prices in sync, which is the point of running content and commerce on one platform.

## What you need

- A connection to the store (WordPress.com connector or WooCommerce MCP server).
- `reference/design.md`. If it's empty, run the design-reference skill first.
- `reference/customer-profile.md` and `reference/value-prop.md`. If they still have bracketed prompts, ask the two or three questions that matter for this page and carry on.

## 1. Get the brief

Ask only for what's missing:

- **Products**: which ones are on sale, and any add-ons to sell with them.
- **Offer**: a sale price, a percentage off, a bundle, free shipping, or a coupon code.
- **Dates**: start and end, with the time zone.
- **Hook**: the one reason to buy now. Offer a draft from the positioning statement in `reference/value-prop.md`.
- **Constraints**: lowest allowed price or margin, words legal won't allow, products to leave out.
- **Where it lives**: on the store as a WordPress page (the default), or as a standalone Spacefast page (for a microsite, a partner or an ad test that shouldn't touch the store's menus).

## 2. Check the products in WooCommerce

For each product, get the ID, regular price, current sale price and dates, stock status and quantity, variations, and main image.

Flag before going further:

- Products out of stock or low on stock for the expected demand.
- Products already in a scheduled sale or covered by an active coupon.
- A sale price below the floor the marketer gave you.
- Variable products, where the sale has to be set on each variation.

## 3. Propose the price changes

Show a table: product, regular price, sale price, discount, start, end. For a coupon, show the code, amount, products it applies to, usage limits and expiry.

Make no changes until the marketer approves the table. Then:

- Set each sale price with its scheduled start and end dates, so WooCommerce starts and stops the sale on its own.
- Or create the coupon, restricted to the products and dates.

Read the products back and confirm the saved values match the table.

## 4. Build the page

Plan the sections and show the outline first. A good default:

1. **Hero**: headline from the hook, the offer and end date in one line, the main product image, and a button to buy.
2. **Products**: the sale products with live prices and add-to-cart buttons. Use the WooCommerce product blocks (Product Collection set to hand-picked products, or single product blocks) so prices and stock stay current.
3. **Why this product**: three short points from the value prop and product description, in the store's voice.
4. **Add-ons or bundle**: what to buy with it and why.
5. **Proof**: reviews or ratings already on the store.
6. **Answers**: shipping, returns, fit or sizing, and when the sale ends. Take the facts from the store policies in `reference/design.md`.
7. **Last call to action**.

Build it from core WordPress blocks and the store's own patterns from `reference/design.md`. Use the theme's color and font slugs, not hard-coded hex values, so the page follows the theme if it changes. No page builders and no custom CSS unless the marketer asks.

Save the page as a **draft** with a clear slug (for example `black-friday-light-bar`), and share the preview link.

### Spacefast option

If the page should live off the store, build a single responsive HTML page using the colors, fonts and logo from `reference/design.md`. Link each product with the store's add-to-cart URL (`https://store.example/?add-to-cart=<product ID>`, plus `&quantity=` if needed) or the product page URL, and add UTM tags so the visits show up in analytics. Publish it to Spacefast as a private draft and share the link. Prices on a static page don't update, so print the sale end date and check prices before the page goes live.

## 5. Write the promotion

In the store's voice:

- Three ad headlines (30 characters or less) and two primary text options.
- One social post.
- An email subject line, preview text and a short body that links to the page.
- If the marketer wants an image, describe it from the main product image and the brand colors, or create it if an image tool is connected.

## 6. Check before handing over

- Every price on the page matches WooCommerce.
- Every button goes to the right product or cart.
- The page reads well at phone width.
- The end date is right everywhere it appears.
- Nothing on the page claims something the store's policies don't back up.

Report what changed on the store, the draft link, and how to undo it: delete the draft page, and clear the sale dates or delete the coupon.

## Rules

- Draft pages only. The marketer publishes.
- No price or coupon changes without the approved table.
- Never change regular prices, only sale prices and coupons.
