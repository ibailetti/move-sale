# MoveSale

**Your personal moving sale. Live in minutes.**

Moving to a new home? You're probably leaving behind a sofa, an appliance or two, a KitchenAid you barely touched. MoveSale is a free, downloadable website template that lets you list everything, share a link, and let buyers send you their picks directly on WhatsApp. No platform. No fees. No middleman.

---

## The idea

Most moving sale tools are marketplaces — someone else's platform, someone else's rules, someone else's cut. MoveSale is different: it's a single HTML file you own and run yourself.

Download it, fill in your name and phone number, list your items, and push it to GitHub Pages. You've got a fully functional, beautifully designed moving sale site live on the internet — for free — in under an hour.

---

## Who it's for

- **Anyone moving** — you need to sell fast, you want buyers to take you seriously, and you don't want to deal with a marketplace that buries your listings
- **Developers** — a clean single-file template to fork, extend, or use as a Claude Code starting point

---

## How it works

1. **Download** the `index.html` file from this repo
2. **Edit the config block** at the top of the `<script>` tag — your name, WhatsApp number, moving date, and pickup area
3. **Replace the product cards** with your actual items (name, price, condition, category)
4. **Push to GitHub Pages** — your sale is live and shareable

Buyers browse your items, add what they want to their cart, and hit "Send via WhatsApp." Your phone gets a single message with their full list and a total. You agree on a pickup time. Done.

---

## Configuration

Everything a seller needs to customize is in one block at the top of the JavaScript:

```js
const CONFIG = {
  sellerName:     'Your Name',            // displayed throughout the site
  initials:       'YN',                   // 2-letter avatar in the About section
  whatsapp:       '5491112345678',        // digits only, with country code
  movingDate:     'July 15, 2026',        // shown in hero + about section
  movingDeadline: 'Jul 15',              // short version for the info strip
  pickupArea:     'Palermo, Buenos Aires',// neighbourhood or city
  pickupShort:    'Palermo',             // short version for the info strip
};
```

Change those 7 values and the entire page updates — hero, info strip, about section, WhatsApp messages, all of it.

---

## Features

- Browse items by category: Furniture, Appliances, Kitchen & Dining, Decor & Plants
- Heart/save toggle to bookmark favorites
- Cart drawer — add items, see a running total, send the full list to the seller in one WhatsApp message
- Cart persists across page reloads (localStorage)
- "Start Selling for Free" CTA promotes the template to other movers visiting the site
- Fully responsive — works on desktop, tablet, and mobile

---

## Stack

Pure HTML, CSS, and vanilla JavaScript. No frameworks, no npm, no build step, no dependencies. One file, opens in any browser, deploys anywhere.

---

## Design

Vintage editorial aesthetic — cream, dark ink, and orange accents. Inspired by 90s product catalogs. Typography: Abril Fatface for display and prices, Merriweather for body text. Grid-based layout with border dividers instead of shadows or cards.

### Built with Claude Code

This website was designed and built entirely through conversation with **[Claude Code](https://claude.ai/code)**, Anthropic's AI coding tool. The design system — color palette, typography, layout logic, component structure, responsive breakpoints, and interactive cart feature — was developed iteratively through a series of prompts, reference images, and feedback loops. No design tool was opened. No code was written by hand.

The process started with a concept, moved through visual references (90s product catalogs, editorial grids, analog print aesthetics), and converged on a design system before a single line of HTML was produced. Claude Code ran a design research script (`/ui-ux-pro-max`), synthesized the output into a cohesive visual language, then implemented the full single-page site — including mobile responsiveness, the WhatsApp checkout flow, and the single-seller template architecture — all within a single `index.html` file.

### Generation prompt

To regenerate or iterate on this site, use the following prompt with Claude Code:

```
Build a single-page personal moving sale website called MoveSale — a free template for people who are moving homes to sell the household items they won't need in their new place.

This is NOT a marketplace. It is a single-seller site. One person lists their items. Buyers browse, add to a cart, and send a WhatsApp message directly to the seller.

Design system (do not deviate):
- Colors: --cream: #EDE0C8 | --dark: #1C1209 | --orange: #E8550A | --sand: #A89880 | --muted: #6B5B4E
- Border: 1.5px solid #1C1209 (used as the only visual separator — no shadows, no gradients, no border-radius)
- Fonts: Abril Fatface (display, prices, logo) + Merriweather (body, labels, buttons) via Google Fonts
- Icons: Tabler Icons webfont via jsDelivr CDN (outline only, no -filled suffix)
- Aesthetic: vintage editorial / 90s product catalog — think ink on cream paper, bold type, structured grid

Page sections (in order):
1. Sticky navbar — logo left, scroll anchors (Browse / How it works / About) + cart icon with badge right
2. Hero — large Abril Fatface headline ("Moving Sale."), personal intro with moving date + pickup area, "Start Selling for Free" CTA button linking to GitHub repo
3. Orange marquee strip with category names
4. Info strip — items for sale count, pickup area, moving deadline
5. Category filter pills — All / Furniture / Appliances / Kitchen / Decor & Plants
6. Section header — "Everything for sale"
7. Product grid — 3 columns desktop, 2 tablet/mobile; 9 product cards with: placeholder image area with icon, condition badge, heart/save toggle, product name, description, Abril Fatface price (format: 890<sup>.00</sup>), tag pills, "Add to cart" button
8. How it works — dark background section, 3-step buyer flow (Browse → Add to cart → Send WhatsApp)
9. About the seller — avatar with initials, name, personal story, moving date, pickup area, availability
10. "Start Selling for Free" CTA — orange background, headline + button linking to GitHub repo
11. Footer — dark background, logo, scroll anchor links, copyright

Product cards (all 9):
- West Elm Sectional Sofa, $890, Like New
- IKEA KALLAX 4×4 Shelf, $65, Good
- LG Front-Load Washer (2022), $340, Excellent
- KitchenAid Stand Mixer 5qt, $240, Good
- Round Dining Table + 4 Chairs, $380, Like New
- Moroccan Wool Rug 8×10 ft, $420, Good
- Fiddle Leaf Fig 5 ft Tall, $75, Excellent
- Nespresso Vertuo + Frother, $85, Like New
- King Platform Bed Frame, $280, Excellent

Configuration block at top of <script>:
const CONFIG = {
  sellerName, initials, whatsapp, movingDate, movingDeadline, pickupArea, pickupShort
};
All page text that varies by seller (hero, info strip, about section, WhatsApp messages) must read from this CONFIG object so the template is customizable by editing 7 values only.

Cart feature:
- Each product-cell has data-id, data-name, data-price attributes
- "Add to cart" button toggles to "Remove" when item is in cart
- Cart icon in navbar shows item count badge (orange circle)
- Clicking cart icon opens a slide-in drawer from the right (dark background)
- Drawer lists all cart items with name + price, running total, "Clear list" button, "Send via WhatsApp" button
- WhatsApp message: friendly greeting using CONFIG.sellerName + item list with prices + total
- Cart persisted in localStorage under key "movesale-cart"
- Drawer closes on overlay click or Escape key

Responsive:
- Tablet (max 1023px): 2-col grid, hide most nav links, reduce padding
- Mobile (max 639px): 2-col grid, hide tags, reduce font sizes, full-width cart drawer

Deliver everything in a single index.html file. No frameworks, no npm, no build step.
```

---

## Live preview

[ibailetti.github.io/move-sale-ecommerce](https://ibailetti.github.io/move-sale-ecommerce/)

---

## TODO

A prioritized list of what could make MoveSale an even better template.

### Customization
- [ ] Add real product photography (replace colored placeholder boxes and icons)
- [ ] Make category filter pills actually filter product cards (currently UI-only toggle)
- [ ] Add a "mark as sold" state to product cards so sold items grey out without being removed

### Features
- [ ] Animate the marquee strip (currently static text)
- [ ] Add a product detail expand/modal on card click with full description and larger image
- [ ] Add empty state when a category filter returns no visible items
- [ ] Let the heart/save toggle persist across reloads (currently resets on refresh)

### Distribution
- [ ] Add a one-click "Deploy to GitHub Pages" button to the README
- [ ] Write a setup guide for non-developers (step-by-step with screenshots)
- [ ] Create a CLI or web form that generates a pre-filled `index.html` from seller inputs

### Infrastructure
- [ ] Connect a custom domain to the GitHub Pages deployment
- [ ] Add basic analytics (page views, cart opens, WhatsApp button taps) via a privacy-friendly script
- [ ] Add SEO meta tags and Open Graph image for sharing on WhatsApp / social

---

> *Turn what you leave behind into cash.*
