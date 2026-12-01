# WooEnterprise Ecommerce Marketer Skills

Claude skills for marketers who run a WooCommerce store on WordPress. Each skill does a job a marketer usually waits on a developer or agency for, using both halves of the store: WordPress for the content and WooCommerce for the products, prices and orders.

Fork this repo, fill in your store's reference files, and run the skills in Claude Code or Claude Desktop.

## Skills

| Skill | What it does | Command |
| --- | --- | --- |
| Design reference | Reads your live site and saves its colors, fonts, spacing, logo, voice and key products to `reference/`, so every page the other skills build matches your store. Run this first. | `/marketer:design-reference` |
| Sale landing page | Puts products on sale in WooCommerce for the dates you pick and builds a matching campaign page from WordPress blocks, with real products, prices and images. Saves it as a draft for you to review. Can also publish a standalone page to Spacefast. | `/marketer:sale-page` |
| Lead capture kiosk | Builds a full-screen sign-up page for an iPad at a trade show, pop-up or your own shop counter. Creates the form, a sign-up coupon in WooCommerce, and tags each lead with the event so you can follow up. | `/marketer:kiosk` |

## How it works

Every skill uses the same three parts:

1. **Reference.** What you supply once and rarely change: your design, your customer profile and your value prop. It lives in `reference/`.
2. **Input.** What changes each time: the hook, the products, the offer, the dates and any constraints.
3. **Output.** A draft page on your store, plus the copy and images to promote it.

Nothing goes live until you say so. Pages are saved as drafts, and price changes are scheduled and shown to you before they're made.

## Setup

1. **Fork this repo** and clone your fork.
2. **Connect Claude to your store.** Use one of:
   - The WordPress.com connector in Claude, if your store is on WordPress.com or connected through Jetpack.
   - The WooCommerce MCP server on your own host. It's built into recent versions of WooCommerce; the WooCommerce developer docs show how to turn it on and create an API key.
3. **Install the skills.** In Claude Code, from your fork:
   ```
   /plugin marketplace add ./
   /plugin install marketer@wooenterprise-ecommerce-marketer-skills
   ```
   In Claude Desktop or claude.ai, zip each folder under `skills/` and upload it under Settings > Capabilities > Skills.
4. **Fill in `reference/customer-profile.md` and `reference/value-prop.md`.** Ten minutes is enough. The skills will ask you for anything missing.
5. **Run `/marketer:design-reference`** with your store URL.

## Make them yours

Skills get better when you correct them. When a page comes out wrong, fix it in the editor, then tell Claude what you changed and ask it to update the skill or your reference files. Commit the change so it sticks.

Ideas for the next skills are in [ROADMAP.md](ROADMAP.md).
