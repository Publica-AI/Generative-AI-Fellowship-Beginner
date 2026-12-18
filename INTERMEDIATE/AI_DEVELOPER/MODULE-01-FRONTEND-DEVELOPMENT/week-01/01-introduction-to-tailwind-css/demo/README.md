# OjaAI - Finished Code: Week 1, Topic 1 (Introduction to Tailwind CSS)

Reference / checkpoint code, NOT a starter to copy-paste from. This is what the `ojaai` project looks like at the end of the Topic 1 demo. Use it to check your own project, or to catch up if you fell behind. Topic 2 starts from here.

## Open it

Open `index.html` with Live Server in VS Code, or double-click it. No installs needed: Tailwind loads from the Play CDN script tag in `<head>`.

## Working offline

The CDN script needs an internet connection. To work offline:

1. While online, open https://cdn.jsdelivr.net/npm/@tailwindcss/browser@4 in your browser
2. Save it (CTRL+S) into this folder as `tailwind.js`
3. In `index.html`, change the script tag to `<script src="tailwind.js"></script>`

If the page ever shows a big serif heading and a grey default button, Tailwind did not load: check your connection or switch to the local copy.

## What is in it

- `index.html`: the Tailwind CDN script, plus the OjaAI headline, tagline and Start Shopping button

The Play CDN is for learning only. From Week 2, OjaAI moves to a Vite project with React, where Tailwind is installed properly.

Tested with Tailwind CSS 4.3 (Play CDN), opened directly from disk and over a local server.
