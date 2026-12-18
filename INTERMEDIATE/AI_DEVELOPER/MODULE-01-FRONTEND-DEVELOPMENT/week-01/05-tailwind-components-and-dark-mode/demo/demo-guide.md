# Demo Guide - Tailwind Components & Dark Mode
**Module 1, Topic 5 | Estimated duration: 45-55 minutes**

---

## What This Demo Teaches

- Spotting repeated class lists and turning them into component classes with `@apply`
- **Why the component classes must go inside `@layer components`, shown by breaking it on purpose**
- Keeping position and spacing (`mt-auto`, `mt-8`) on the element, and overriding a component with utilities (`btn-primary rounded-full`)
- Adding dark styles with the `dark:` variant, and switching it to a class on `<html>` with `@custom-variant`
- Choosing readable dark colours, including a new lighter brand shade
- A dark mode toggle button with DOM events, and remembering the choice with `localStorage`
- **Why the saved theme is applied in `<head>`, not at the end of `<body>`**

---

## Setup - Before the Demo Starts

1. Open the `ojaai` folder from Topic 4 in VS Code (or copy `04-responsive-design-with-tailwind/demo/index.html` into a new `ojaai` folder)
2. Open `index.html` with Live Server. If the classroom connection is unreliable, use the local `tailwind.js` copy from Topic 1
3. **Check your laptop's theme setting.** If Windows or macOS is set to dark mode, `dark:` classes will apply as soon as you type them in Part 4. Switch the system to light mode for the demo, or use it as a teaching moment (see Part 4)
4. Have this topic's `demo/index.html` open in a second window. Part 5 has many small colour edits you can paste from it
5. Open the finished Topic 4 `index.html` in another tab so students can compare: after Parts 1-3 the page must look identical

> **Instructor note:** the first half (Parts 1-3) changes the code but must not change how the page looks. Say "refactor" out loud and compare with the Topic 4 page after each part.

---

## Demo Steps

### Part 1 - Find the Repetition (5 min)

> "Our page works. Now imagine the marketing team calls: 'Make every OjaAI button fully round, today.'"

**Use Ctrl+F in VS Code to search for `bg-oja-600 text-white`.** Show the count: the same button classes appear 8 times (6 Add to Cart, Cart, Start Shopping).

**Then search for `self-start bg-oja-100`:** 6 identical badges. And `rounded-xl p-4 shadow-sm`: 6 identical cards.

Ask students: "**How would you make the change?**" Take answers. Find and replace is a common one.

> "Find and replace works until two copies are slightly different. Start Shopping has `px-6 py-3 shadow-md`, Cart has `rounded-full`. The real problem is that nothing in our code says 'these are all the same button'. Let's give the pattern a name."

---

### Part 2 - The btn-primary Class (10 min)

**Inside the existing `<style type="text/tailwindcss">` block, after the `@theme { ... }` block, add:**
```css
@layer components {
  .btn-primary {
    @apply bg-oja-600 text-white font-semibold rounded-lg px-4 py-2 hover:bg-oja-700;
  }
}
```

> "`@apply` copies the CSS of those utilities into a class called `btn-primary`. Even `hover:` works."

**Replace all six Add to Cart buttons with:**
```html
<button class="btn-primary mt-auto">Add to Cart</button>
```

Save. **The cards look exactly the same.** Hover a button: it still darkens.

> "Why did `mt-auto` stay on the element? Because it is about where this button sits inside a card, not about what a button looks like. Appearance goes in the class; position stays on the element."

**Now the two buttons that are a little different:**
```html
<button class="btn-primary rounded-full">Cart (0)</button>
...
<button class="btn-primary mt-8 px-6 py-3 shadow-md">Start Shopping</button>
```

Ask students to **predict**: "`btn-primary` says `px-4 py-2`, and the element says `px-6 py-3`. Which wins?" Save. **Start Shopping is still the big button.** Utilities win.

**Break it on purpose.** Remove the `@layer components {` line and its closing `}`, leaving `.btn-primary` on its own. Save.

**Start Shopping shrinks to the small size, and the Cart button loses its pill shape.**

> "Tailwind's CSS lives in layers: base, then components, then utilities, and later layers win. Plain CSS outside any layer beats all of them. Inside `@layer components`, our class is a default that utilities can change. Outside, it bullies everything."

Put the `@layer components { ... }` wrapper back. Save. Both buttons recover.

**Now the marketing request:** change `rounded-lg` to `rounded-full` inside `.btn-primary`. Save. **Every button on the page is round.** Change it back.

> "One edit instead of eight. That is the point."

---

### Part 3 - Card and Badge, and When to Stop (7 min)

**Add two more classes inside `@layer components`:**
```css
.card {
  @apply flex flex-col gap-2 bg-white border border-gray-200 rounded-xl p-4 shadow-sm hover:shadow-lg;
}
.badge {
  @apply self-start bg-oja-100 text-oja-700 text-xs font-semibold uppercase tracking-wide rounded-full px-2 py-1;
}
```

**Replace each card's `<article class="...">` with `<article class="card">`, and each badge `<span class="...">` with `<span class="badge">`.** Do one card live, then paste the other five from the finished file to save time.

Save and compare with the Topic 4 page: **identical.**

**Read one card out loud:**
```html
<article class="card">
  <div class="h-40 bg-oja-50 rounded-lg"></div>
  <span class="badge">Phones</span>
  <h3 class="font-semibold line-clamp-2">Tecno Smartphone, 128GB, Dual SIM with Fast Charging</h3>
  <p class="text-lg font-bold text-oja-700">₦145,000</p>
  <button class="btn-primary mt-auto">Add to Cart</button>
</article>
```

Ask students: "**Should we also make `.price`, `.product-name` and `.hero-title`?**"

> "Stop here. Those appear once per card, or once on the page. If we turn everything into a named class, we are back to inventing names and jumping between files, which is exactly what Tailwind saved us from in Topic 1. Use `@apply` for real repeated patterns. And next week, React components take over most of this job."

---

### Part 4 - Turn On dark: (6 min)

> "Lots of you use dark mode on your phones. Late at night, a bright white page is hard on the eyes. Tailwind has a variant for it: `dark:`, used like `hover:` or `md:`."

**On `<body>`, add dark classes:**
```html
<body class="bg-gray-50 text-gray-900 dark:bg-gray-950 dark:text-gray-100">
```

Save. Ask students to **predict**: "Will the page go dark?"

**Nothing changes** (if your system is in light mode).

> "By default, `dark:` follows the phone or laptop setting. My laptop is in light mode, so nothing happens. If any of your pages just went dark, your system is set to dark mode, and that proves the point."

> "For OjaAI, we want the shopper to choose with a button. So we tell Tailwind: dark mode means 'a class called `dark` on the `<html>` tag'."

**Add as the first line inside `<style type="text/tailwindcss">`:**
```css
@custom-variant dark (&:where(.dark, .dark *));
```

Save. **Now test without any JavaScript:** open DevTools, Elements panel, double-click the `<html lang="en">` tag and add `class="dark"`.

**The page background goes almost black and the text goes light.** But the navbar and cards are still white.

> "Only the `<body>` has dark classes so far. Every surface needs its own. Remove the class and let's add them."

Leave DevTools open; you will toggle `class="dark"` on and off there during Part 5.

---

### Part 5 - Dark Colours for the Whole Page (8 min)

**Keep `class="dark"` on `<html>` in DevTools while you work.** Add these classes:

| Element | Add |
|---------|-----|
| `<header>` | `dark:bg-gray-900 dark:border-gray-800` |
| Desktop links `<ul>` | `dark:text-gray-300` |
| Hero paragraph | `dark:text-gray-400` |
| Promo banner | `dark:bg-amber-950 dark:text-amber-200 dark:border-amber-800` |
| Image placeholders (`h-40 bg-oja-50`) | `dark:bg-gray-800` |
| Footer | `dark:bg-black` |
| Menu button | `dark:border-gray-700 dark:text-gray-200` |
| Mobile menu `<ul>` | `dark:border-gray-800 dark:text-gray-200` |

**Now the cards.** Ask students: "**How many places do we edit to darken all six cards?**"

**Add `dark:` classes once, inside the component classes:**
```css
.card {
  @apply flex flex-col gap-2 bg-white border border-gray-200 rounded-xl p-4 shadow-sm hover:shadow-lg
    dark:bg-gray-900 dark:border-gray-800;
}
.badge {
  @apply self-start bg-oja-100 text-oja-700 text-xs font-semibold uppercase tracking-wide rounded-full px-2 py-1
    dark:bg-oja-900 dark:text-oja-100;
}
```

Save. **All six cards and badges go dark at once.**

> "That is the Part 3 work paying off. One edit, six cards."

**Point to the prices and the green logo:** dark green on a near-black page is hard to read.

> "Our darkest greens are made for white backgrounds. Dark mode needs a lighter green. Let's add one to the brand."

**Add to `@theme`:**
```css
--color-oja-400: #3ccf80;
```

**Then add `dark:text-oja-400` to:** the OjaAI logo, the eyebrow label, the "Balogun Market" `<span>`, and the six prices (`text-lg font-bold text-oja-700 dark:text-oja-400`).

Save. Remove and re-add `class="dark"` in DevTools a few times so students see both versions.

> "Notice what we did not change: the green buttons and the gradient card look good on both. Dark mode is not 'swap black and white'; it is darker surfaces, lighter text, and checking everything is still readable."

**Drag to 375px in device mode** with dark mode on and open the mobile menu. It should be dark too.

---

### Part 6 - The Toggle Button (6 min)

**Remove `class="dark"` from `<html>` in DevTools.** Now let the shopper do it.

**In the navbar, inside the `div` with the Cart and Menu buttons, add before the Cart button:**
```html
<button id="theme-button" aria-label="Toggle dark mode" class="border border-gray-200 dark:border-gray-700 rounded-full px-3 py-2">
  🌙
</button>
```

> "`aria-label` gives screen readers a real name. They cannot read 'moon emoji' as 'switch to dark mode'."

**In the `<script>` at the end of `<body>`, below the menu code, add:**
```js
const themeButton = document.querySelector("#theme-button");
const html = document.documentElement;

themeButton.addEventListener("click", () => {
  html.classList.toggle("dark");
  if (html.classList.contains("dark")) {
    themeButton.textContent = "☀️";
  } else {
    themeButton.textContent = "🌙";
  }
});
```

Save. **Click the moon: the page goes dark and the button shows a sun. Click again: light.**

Ask students: "**What does this remind you of?**" (The Topic 4 menu: select, listen for a click, toggle a class. JavaScript changes a class; Tailwind does the styling.)

---

### Part 7 - Remember the Choice (6 min)

**Switch to dark mode, then refresh the page.** Ask students to **predict** first.

**It comes back light.**

> "The class lived in the page, and refreshing threw the page away. We need to save the choice somewhere that survives a refresh: `localStorage`, from Beginner Module 3."

**Update the click handler to save the choice:**
```js
themeButton.addEventListener("click", () => {
  html.classList.toggle("dark");
  if (html.classList.contains("dark")) {
    localStorage.setItem("theme", "dark");
    themeButton.textContent = "☀️";
  } else {
    localStorage.setItem("theme", "light");
    themeButton.textContent = "🌙";
  }
});
```

**First, put the check in the obvious place:** above the click handler, add:
```js
if (localStorage.getItem("theme") === "dark") {
  html.classList.add("dark");
  themeButton.textContent = "☀️";
}
```

Switch to dark and refresh a few times. Ask students to **watch closely**. You may see a **white flash** before the page turns dark. In DevTools, the Application tab shows `theme: dark` under Local Storage.

> **Instructor note:** the flash depends on the machine and may not show at all. Try it before class. To make it more likely, open the DevTools Performance tab and set CPU throttling to a slowdown. If it still does not show, explain it and move on: shoppers on slower phones are the ones most likely to see it.

> "The browser can draw the page first, then reach this script at the bottom and switch to dark. The flash is light mode showing for a moment. The fix: apply the class before the page is drawn."

**Move the class part into `<head>`, right after the Tailwind script tag:**
```html
<script>
  if (localStorage.getItem("theme") === "dark") {
    document.documentElement.classList.add("dark");
  }
</script>
```

**And at the bottom, keep only the icon part:**
```js
if (html.classList.contains("dark")) {
  themeButton.textContent = "☀️";
}
```

> "The `<head>` script runs before `<body>` exists, which is also why we put the class on `<html>`, not `<body>`. The bottom script only fixes the icon, because the button does not exist until the body is drawn."

Refresh in dark mode: **dark from the first moment, sun icon showing.**

**Wrap-up:** scroll the finished page in light and dark, at 375px and at full width.

> "That is the finished Week 1 OjaAI storefront: branded, responsive, reusable classes and dark mode, in one HTML file. Its weak spot is the six hand-typed product cards. Next week, React turns them into one component and an array of data."

---

## Common Student Issues to Watch For

| Issue | What to say |
|-------|-------------|
| `btn-primary` does nothing | "The class must be inside `<style type="text/tailwindcss">`, not a plain `<style>`. Check the spelling matches on the element and in the CSS, including the dot in `.btn-primary`." |
| `px-6` or `rounded-full` on the element is ignored | "Your component class is outside `@layer components`. Wrap it, and utilities will win again." |
| Every button now has `mt-auto` spacing in odd places | "Spacing and position stay on the element, not in the component class. Take `mt-auto` out of `.btn-primary`." |
| `dark:` classes apply immediately, before any toggle | "Your system is in dark mode and the `@custom-variant` line is missing or misspelt. Add it as the first line in the `<style type="text/tailwindcss">` block." |
| Page never goes dark when clicking the toggle | "Check in DevTools whether `<html>` gets `class="dark"` when you click. If it does, the CSS is the problem (check `@custom-variant`). If it does not, the script is (check the `id` and the Console)." |
| Cards stay white in dark mode | "Add `dark:bg-gray-900 dark:border-gray-800` inside `.card`, or check `.card` is actually on the `<article>`." |
| Green prices are hard to read in dark mode | "Add `--color-oja-400` to `@theme` and `dark:text-oja-400` to the price." |
| Dark mode is lost after a refresh | "Check `localStorage.setItem` runs in the click handler (DevTools, Application tab, Local Storage shows `theme`), and the `<head>` script reads it." |
| `Cannot read properties of null` in the Console from the `<head>` script | "The `<head>` script can only touch `document.documentElement`. The button does not exist yet, so set its icon in the script at the end of `<body>`." |
| White flash before dark mode on refresh | "The check is at the end of `<body>`. Move the `classList.add("dark")` part into `<head>`." |

---

## Up Next

The Week 1 demo: building a new OjaAI page from scratch, the Seller Dashboard, using layout, typography, colour, responsiveness and dark mode together. Then Week 2, Topic 1 - Introduction to React & JSX, where OjaAI moves to a Vite + React project.
