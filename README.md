# MoveSale

**The marketplace built for moving day.**

Most people moving to a new home are sitting on hundreds of dollars of furniture, appliances, and decor they simply can't take with them. MoveSale is where they turn that dead weight into cash — before the moving truck arrives.

---

## The idea

Moving is stressful enough. Figuring out what to do with a perfectly good sofa, a KitchenAid mixer you barely used, or a Moroccan rug that won't fit the new place shouldn't add to that stress.

MoveSale connects people who are moving out with buyers who are nearby and ready to pick up. No shipping. No fees. No friction.

List an item in under 2 minutes. Agree on a pickup time. Get paid. Move lighter.

---

## Who it's for

- **Sellers** — people with a moving date on the calendar and a house full of stuff they won't need
- **Buyers** — anyone looking for quality secondhand items at honest prices from motivated sellers

---

## What it does

- Browse listings by category: Furniture, Appliances, Kitchen & Dining, Decor & Plants
- Save items with the heart toggle to revisit later
- Add items to a cart and send a single WhatsApp message to the seller with your full list, prices, and total — no back-and-forth, no copy-pasting
- Cart state persists across page reloads so buyers never lose their picks

---

## Stack

Pure HTML, CSS, and vanilla JavaScript. No frameworks, no build step, no dependencies. One file, opens in any browser.

---

## Design

Vintage editorial aesthetic — cream, dark ink, and orange accents. Inspired by 90s product catalogs. Typography: Abril Fatface for display and prices, Merriweather for body text. Grid-based layout with border dividers instead of shadows or cards.

### Built with Claude Code

This website was designed and built entirely through conversation with **[Claude Code](https://claude.ai/code)**, Anthropic's AI coding tool. The design system — color palette, typography, layout logic, component structure, responsive breakpoints, and interactive cart feature — was developed iteratively through a series of prompts, reference images, and feedback loops. No design tool was opened. No code was written by hand.

The process started with a concept, moved through visual references (90s product catalogs, editorial grids, analog print aesthetics), and converged on a design system before a single line of HTML was produced. Claude Code ran a design research script (`/ui-ux-pro-max`), synthesized the output into a cohesive visual language, then implemented the full single-page site — including mobile responsiveness and the WhatsApp checkout flow — all within a single `index.html` file.

### Generation prompt

To regenerate or iterate on this site, use the following prompt with Claude Code:

```
Build a single-page scrolling marketplace website called MoveSale — for people who are moving homes to sell the household items they won't need in their new place.

Design system (do not deviate):
- Colors: --cream: #EDE0C8 | --dark: #1C1209 | --orange: #E8550A | --sand: #A89880 | --muted: #6B5B4E
- Border: 1.5px solid #1C1209 (used as the only visual separator — no shadows, no gradients, no border-radius)
- Fonts: Abril Fatface (display, prices, logo) + Merriweather (body, labels, buttons) via Google Fonts
- Icons: Tabler Icons webfont via jsDelivr CDN (outline only, no -filled suffix)
- Aesthetic: vintage editorial / 90s product catalog — think ink on cream paper, bold type, structured grid

Page sections (in order):
1. Sticky navbar — logo left, category links + cart icon with badge + "Post item" button right
2. Hero — large Abril Fatface headline ("Move Sale."), search bar, short description
3. Orange marquee strip with category names
4. Stats row — items sold, avg earned, avg time to sell
5. Category filter pills — All / Furniture / Appliances / Kitchen / Decor & Plants
6. Section header — "Nearby listings"
7. Product grid — 3 columns desktop, 2 tablet/mobile; 9 product cards with: placeholder image area with icon, condition badge, heart/save toggle, product name, description, Abril Fatface price (format: 890<sup>.00</sup>), distance, tag pills, "Add to cart" button
8. How it works — dark background section, 3-step layout
9. Active movers near you — 3 seller profile cards
10. Seller CTA — orange background, headline + "Start selling for free" button
11. Testimonials — 2-column quote grid
12. Footer — dark background, logo, links, copyright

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

Cart feature:
- Each product-cell has data-id, data-name, data-price attributes
- "Add to cart" button toggles to "Remove" when item is in cart
- Cart icon in navbar shows item count badge (orange circle)
- Clicking cart icon opens a slide-in drawer from the right (dark background)
- Drawer lists all cart items with name + price, running total, "Clear cart" button, "Send via WhatsApp" button
- WhatsApp button opens https://wa.me/5493512345678?text=<url-encoded message> in new tab
- Message format: friendly greeting + "I found these items on MoveSale" + bulleted list with prices + total
- Cart persisted in localStorage under key "movesale-cart"
- Drawer closes on overlay click or Escape key

Responsive:
- Tablet (max 1023px): 2-col grid, hide most nav links, reduce padding
- Mobile (max 639px): 2-col grid, hide tags, reduce font sizes, full-width cart drawer

Deliver everything in a single index.html file. No frameworks, no npm, no build step.
```

---

## Live preview

[ibailetti.github.io/move-sale](https://ibailetti.github.io/move-sale/)

---

> *Turn what you leave behind into cash.*
