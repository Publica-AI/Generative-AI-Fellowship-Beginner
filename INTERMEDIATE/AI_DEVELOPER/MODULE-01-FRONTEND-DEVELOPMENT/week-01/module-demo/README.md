# OjaAI Seller Dashboard - Week 1 Demo (Finished Code)

Reference / checkpoint code, NOT a starter to copy-paste from. This is `seller.html` at the end of the Week 1 demo (see `demo-guide.md`): the OjaAI Seller Centre dashboard for Nkechi Fabrics, Balogun Market, built with every Week 1 Tailwind topic.

## Open it

Open `seller.html` with Live Server in VS Code, or double-click it. No installs needed: Tailwind loads from the Play CDN script tag in `<head>`.

In class, students create `seller.html` inside their own `ojaai` folder, next to the storefront's `index.html`. Opened through Live Server, both pages share the same `localStorage`, so the dark mode choice made on one page applies to the other.

## Working offline

The CDN script needs an internet connection. If you saved `tailwind.js` in Topic 1, copy it into this folder and change the script tag to `<script src="tailwind.js"></script>`.

## What is in it

- Sidebar navigation (fixed on the left from 1024px, a dropdown menu on phones) with the seller profile pinned to the bottom
- Page header with the dark mode toggle and an Add Product button
- Four stats cards: today's sales, orders, deliveries and store rating (1, 2 or 4 columns)
- A recent orders table with colour-coded status pills; the Item column is hidden on phones
- A December goal card with a gradient, a progress bar and an OjaAI tip, and a low stock list
- Component classes in `@layer components`: `btn-primary`, `card`, `nav-link` and `status`
- Dark mode with the `theme` key in `localStorage`, applied in `<head>` to avoid a light flash

What it should look like:

| Width | Sidebar | Stats cards | Orders and side panel |
|-------|---------|-------------|-----------------------|
| 375px | Behind the Menu button | 1 column | Stacked, Item column hidden |
| 800px | Behind the Menu button | 2 columns | Stacked, Item column shown |
| 1440px | Fixed on the left | 4 columns | Table two-thirds, panel one-third |

Tested with Tailwind CSS 4.3 (Play CDN) at 375px, 800px, 1100px and 1440px, in light and dark mode. The phone menu, the dark mode toggle, and the saved theme carrying over between the storefront and this page (served from one address) were also tested.
