---
name: lead-capture-kiosk
description: Build a full-screen lead capture page on a WooCommerce store for a tablet at a trade show, pop-up, event or shop counter. Creates a short sign-up form with consent, a sign-up coupon in WooCommerce, an event tag on every lead, and a thank-you screen that shows the code and resets for the next person. Routes leads to the store's email tool and writes the setup checklist for the tablet. Triggers on 'kiosk page', 'lead capture', 'trade show sign-up', 'event sign-up page', 'iPad sign-up form', 'collect emails at the booth', 'pop-up shop sign-up'.
---

# Lead capture kiosk

Events and shop counters bring in people who are interested right now, and most of them leave without a way to follow up. A tablet with a sign-up page fixes that. Because it runs on the store, the same page can hand out a coupon that works at checkout and tag each lead with where it came from.

## What you need

- A connection to the store (WordPress.com connector or WooCommerce MCP server).
- `reference/design.md`. If it's empty, run the design-reference skill first.
- A form tool on the site. Check `reference/design.md` under Marketing tools, or check installed plugins. Jetpack Forms works on most stores; use Gravity Forms or WPForms if the store already has one.

## 1. Get the brief

Ask only for what's missing:

- **Event**: name, dates, place, and a short tag for the leads (for example `sema-2026`).
- **Offer**: why someone should sign up. A coupon, entry into a draw, a free sample, a guide, or early access.
- **Questions**: one or two that tell you who to follow up with first (for example "What do you drive?" or "Shopping for yourself or for a business?"). Every extra field costs sign-ups.
- **Follow-up**: where leads should go (MailPoet list, Klaviyo list, AutomateWoo, HubSpot, or just the form entries) and who follows up.

## 2. Propose the setup

Show the plan before creating anything:

- **Form fields**: first name, email, the one or two questions, and a consent checkbox for marketing email that is not pre-checked. Add a hidden field with the event tag.
- **Coupon**: one event code (for example `SEMA15`), the amount, the products or categories it covers, an expiry date about two weeks after the event, and a limit of one use per customer. WooCommerce can't make a unique code per lead on its own, so a single event code is the default. If the store has AutomateWoo or Klaviyo, offer unique codes sent by email instead, which also proves the email address is real.
- **Page**: the layout from step 3.
- **Routing**: which list or tool each lead goes to, with the event tag.

Wait for approval.

## 3. Build it

1. **Coupon.** Create it in WooCommerce with the approved settings and read it back.
2. **Form.** Create it with the approved fields. Connect it to the email tool if the form plugin supports that; otherwise note that leads stay in the form entries and need exporting after the event.
3. **Page.** Create a page that fills the screen and has nothing to tap away to:
   - Use a template with no header, footer or menu. If the theme has none, create a blank page template from the theme's styles.
   - Logo, a headline with the offer in large type, the form, and nothing else.
   - Large text and tap targets (fields at least 48 pixels tall), high contrast from the brand colors, and no hover effects.
   - The theme's color and font slugs from `reference/design.md`.
4. **Thank-you screen.** After submitting, show the person's coupon code in large type, a QR code to the shop (with UTM tags for the event) so they can buy from their phone, and a "Next person" button. Add a short script that returns to the empty form after 20 seconds. Some sites strip scripts from pages; if so, rely on the button and say so.
5. **Keep it out of search.** Exclude the page from search engines and leave it off the menus. Save it as a draft or private until the event.

## 4. Test it

Submit a test entry and check it arrives with the event tag in the right place, the coupon applies at checkout to the right products, the thank-you screen resets, and the page fits a tablet in both orientations. Delete the test entry.

## 5. Give the marketer the tablet checklist

- Publish the page the morning of the event and open it on the tablet.
- iPad: turn on Guided Access (Settings > Accessibility > Guided Access) to lock the tablet to the browser. Android: use screen pinning.
- Turn off auto-lock, plug in the charger, and turn the brightness up.
- Venue Wi-Fi is often bad. Bring a hotspot, and print a QR code to the same page so people can sign up on their own phones.
- Print the coupon code on a card for anyone who doesn't want to sign up.

## 6. After the event

When asked, count the sign-ups, export them with their answers, unpublish the page, and check how many orders used the coupon. Suggest a follow-up email within two days, split by the answers to the qualifying questions.

## Rules

- Consent is opt-in and never pre-checked. Record what people agreed to.
- Collect only the fields the marketer approved.
- No coupon, form or page is created without the approved plan.
