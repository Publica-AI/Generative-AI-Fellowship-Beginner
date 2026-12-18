# OjaAI - Finished Code: Week 1, Topic 3 (Typography, Colors & Backgrounds)

Reference / checkpoint code, NOT a starter to copy-paste from. This is what the `ojaai` project looks like at the end of the Topic 3 demo. Use it to check your own project, or to catch up if you fell behind. Topic 4 starts from here.

## Open it

Open `index.html` with Live Server in VS Code, or double-click it. No installs needed: Tailwind loads from the Play CDN script tag in `<head>`.

## Working offline

The CDN script needs an internet connection. If you saved `tailwind.js` in Topic 1, copy it into this folder and change the script tag to `<script src="tailwind.js"></script>`. If the page shows a big serif heading and grey default buttons, Tailwind did not load.

## What is in it

- `index.html`: the OjaAI brand colours (`@theme` block in `<head>`), styled navbar, hero with eyebrow label and gradient AI assistant card, amber promo banner, finished product cards with badges, ₦ prices and hover shadows, and a dark footer

The grid is still a fixed 3 columns on every screen; Topic 4 makes it responsive.

Tested with Tailwind CSS 4.3 (Play CDN).
