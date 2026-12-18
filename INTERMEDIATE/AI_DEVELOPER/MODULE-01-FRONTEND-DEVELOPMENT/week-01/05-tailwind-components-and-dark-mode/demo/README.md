# OjaAI - Finished Code: Week 1, Topic 5 (Tailwind Components & Dark Mode)

Reference / checkpoint code, NOT a starter to copy-paste from. This is what the `ojaai` project looks like at the end of the Topic 5 demo: the finished Week 1 storefront. Use it to check your own project, or to catch up if you fell behind. Week 2, Topic 1 rebuilds this page as a React + Vite project.

## Open it

Open `index.html` with Live Server in VS Code, or double-click it. No installs needed: Tailwind loads from the Play CDN script tag in `<head>`.

Click the moon button in the navbar to switch to dark mode. Refresh the page: it stays dark. Click the sun to go back to light.

## Working offline

The CDN script needs an internet connection. If you saved `tailwind.js` in Topic 1, copy it into this folder and change the script tag to `<script src="tailwind.js"></script>`. If the page shows a big serif heading and grey default buttons, Tailwind did not load.

## What is in it

- `index.html`: the Topic 4 storefront, refactored and with dark mode
  - In the `<style type="text/tailwindcss">` block:
    - `@custom-variant dark`, so `dark:` classes apply when `<html>` has the class `dark`
    - `@theme` brand colours, now including a lighter `oja-400` for green text in dark mode
    - `@layer components` with three reusable classes built with `@apply`: `btn-primary`, `card` and `badge`
  - A small `<script>` in `<head>` that applies the saved theme before the page is drawn (no white flash)
  - `dark:` classes on the page background, navbar, text, banner, image placeholders, footer and menus
  - A moon/sun toggle button and a `<script>` at the end of `<body>` for the mobile menu (Topic 4) and the theme toggle, which saves the choice in `localStorage`

In light mode the page looks the same as Topic 4, apart from the new moon button in the navbar.

Tested with Tailwind CSS 4.3 (Play CDN) in light and dark mode at 375px and 1280px. Toggling, saving to `localStorage` and restoring after a reload were checked.
