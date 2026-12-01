---
name: design-reference
description: Read a WooCommerce store's live WordPress site and save its design system, voice, key products and store policies to reference/design.md, so every page the other marketer skills build matches the store. Pulls colors, fonts, spacing, buttons and logo from the theme's global styles, reusable patterns and template parts from WordPress, and best sellers, categories, shipping and returns from WooCommerce. Run it first, and again after a redesign. Triggers on 'design reference', 'pull in our design', 'learn our brand', 'match our site', 'set up the reference files', 'what does our site look like'.
---

# Design reference

Pages built with AI look generic when the AI doesn't know the store. This skill reads the store once and writes down what it found, so the sale page, the kiosk and every other skill start from the store's real colors, fonts, words and products.

## What you need

- A connection to the store: the WordPress.com connector, or the WooCommerce MCP server. If neither is connected, say so and stop. Reading the public site alone gives colors and fonts but not patterns or products.
- The store URL.

## 1. Read the design from WordPress

Use the store connection first and the public site second.

1. **Active theme and global styles.** Get the active theme and its global styles (theme.json). Record the color palette with each color's slug and the role it plays (background, text, accent, button, sale badge), the font families with their slugs, the type scale, spacing scale, border radius, and button styles.
2. **Template parts.** Read the header and footer template parts. Note the logo (media URL and size), the navigation, and anything in the header bar such as a free shipping message.
3. **Patterns.** List synced patterns and the patterns the theme ships with. Note the ones that look like hero sections, product grids, testimonials, FAQs and calls to action, by name. The other skills reuse these instead of inventing layouts.
4. **Public site check.** Load the homepage and one product page. Confirm the colors and fonts you recorded are the ones actually showing, since themes and plugins can override global styles. Where they differ, record what shows and note the difference.

## 2. Read the voice from the content

Read the homepage, the about page, two or three top product descriptions and the latest few posts. Record:

- Three to five sentences that sound most like the brand, quoted exactly.
- How formal it is, how long the sentences run, and whether it uses "we" and "you".
- Words and phrases it uses often.
- Anything in `reference/value-prop.md` under "Words we avoid".

## 3. Read the store from WooCommerce

- **Categories**, with product counts.
- **Best sellers**: the top ten products by sales over the last 90 days, with product ID, price, stock status and main image URL. If sales data isn't available, use featured products and say so.
- **Store policies**: currency, free shipping threshold, shipping zones in one line, and the returns policy page URL and its main terms.
- **Active coupons and scheduled sales**, so new campaigns don't collide with them.
- **Marketing extensions in use**: email (MailPoet, Klaviyo, AutomateWoo, HubSpot), forms (Jetpack Forms, Gravity Forms, WPForms) and reviews. The kiosk and future skills use whichever is installed.

## 4. Show it, then save it

Show a short summary: palette swatches as hex codes with roles, fonts, the patterns you'll reuse, three voice samples, the top five products and the policies. Ask what's wrong or missing.

Then write `reference/design.md` with these sections: Colors, Typography, Spacing and buttons, Logo and images, Patterns to reuse, Voice, Products, Store policies, Marketing tools, Last read (date and URL).

If `reference/design.md` already has content, keep anything the marketer wrote by hand. Update the facts that changed and list the changes.

## 5. Fill gaps in the other reference files

If `reference/customer-profile.md` or `reference/value-prop.md` still has bracketed prompts, offer a first draft of each from what you read on the site. Mark every line you inferred so the marketer can confirm it. Don't overwrite answers they wrote.

## Rules

- Read only. This skill never changes the store.
- Record real values. If you can't find something, write "not found" rather than guessing a color or font.
