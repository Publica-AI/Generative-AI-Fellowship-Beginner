# OjaAI - Finished Code: Week 1, Topic 4 (Responsive Design with Tailwind)

Reference / checkpoint code, NOT a starter to copy-paste from. This is what the `ojaai` project looks like at the end of the Topic 4 demo. Use it to check your own project, or to catch up if you fell behind. Topic 5 starts from here.

## Open it

Open `index.html` with Live Server in VS Code, or double-click it. No installs needed: Tailwind loads from the Play CDN script tag in `<head>`.

To see the responsive layout, open DevTools (F12), turn on device mode (Ctrl+Shift+M) and set the width to 375. Then drag the width up past 640, 768 and 1024.

## Working offline

The CDN script needs an internet connection. If you saved `tailwind.js` in Topic 1, copy it into this folder and change the script tag to `<script src="tailwind.js"></script>`. If the page shows a big serif heading and grey default buttons, Tailwind did not load.

## What is in it

- `index.html`: the Topic 3 storefront made mobile-first
  - Product grid: 1 column on phones, 2 from 640px (`sm:`), 3 from 1024px (`lg:`), with a `col-span-full` promo banner
  - Hero: stacked on phones, side by side from 768px (`flex-col md:flex-row`)
  - Smaller headline, heading and padding on phones (`text-4xl md:text-5xl`, `py-10 md:py-16`, `px-4 sm:px-6`)
  - Navbar: desktop links from 768px (`hidden md:flex`), a Menu button on phones (`md:hidden`)
  - A mobile menu opened and closed by a short `<script>` at the end of `<body>` that toggles the `hidden` class

What it should look like:

| Width | Navbar | Hero | Product grid |
|-------|--------|------|--------------|
| 375px | Logo, Cart, Menu | Stacked | 1 column |
| 700px | Logo, Cart, Menu | Stacked | 2 columns |
| 1280px | Logo, 3 links, Cart | Side by side | 3 columns |

Tested with Tailwind CSS 4.3 (Play CDN) at 375px, 700px and 1280px.
