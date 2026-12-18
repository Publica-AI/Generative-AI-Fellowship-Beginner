# Module Demo Guide - Tailwind (Week 1)
**Module 1, Week 1 | Estimated duration: 60-75 minutes**

---

## The Story

**OjaAI** has a storefront for shoppers. Now it needs the other side of the marketplace: a **Seller Centre** where Lagos traders manage their shops. Our first seller is **Nkechi Fabrics**, an Ankara, lace and Aso Oke stall in Balogun Market. Every morning Nkechi opens the dashboard on her phone to check yesterday's orders, see which deliveries are due, and spot fabrics that are running low before the weekend owambe rush.

**What this demo builds:**
A brand new page, `seller.html`, built from an empty file in about an hour, using every Week 1 topic:
- The Play CDN setup, brand colours and component classes (Topics 1, 3 and 5)
- A sidebar and main area, stats cards and a two-thirds/one-third grid with flex, grid and spacing (Topic 2)
- Text hierarchy, colour-coded order statuses, a gradient goal card with a progress bar (Topic 3)
- A mobile-first layout: stacked on phones, a sidebar from 1024px, a responsive table and a phone menu (Topic 4)
- Dark mode that shares the shopper storefront's saved choice (Topic 5)

**New in this demo (small additions, explained as you go):** table styling (`divide-y`, `text-right`, `whitespace-nowrap`), `hidden sm:table-cell` to drop a table column on phones, `overflow-x-auto`, fractions like `w-2/3`, and `lg:sticky lg:top-0 lg:h-screen` for a sidebar that stays put.

---

## Prerequisites

1. The finished Week 1 storefront: the `ojaai` folder from Topic 5 (or the finished Topic 5 `index.html`)
2. VS Code with Live Server and Tailwind CSS IntelliSense
3. Chrome or Edge, with device mode ready (F12, then Ctrl+Shift+M)
4. The finished `seller.html` from this folder open in a second window. The order rows and stats cards are repetitive; paste them from it after typing the first one live
5. `tailwind.js` from Topic 1, in case the classroom connection drops

> **Instructor note:** this is a review demo. Before each part, ask the class which classes they would use, and let them call them out before you type. Keep device mode at 375px for the first build of each part, then widen to check the larger layout: that is the mobile-first habit from Topic 4.

---

## Project Setup (before live coding)

**Create `seller.html` inside the existing `ojaai` folder**, next to `index.html`. Keeping both pages in one folder means Live Server serves them from the same address, so they share `localStorage`, and the dark mode choice carries across (Part 7).

Type `!` and press Tab for the skeleton. Set the title to `OjaAI Seller Centre - Dashboard`. Check the viewport meta tag is there.

**Copy from `index.html` into `<head>`:** the Tailwind script tag, the theme `<script>` from Topic 5, and the `<style type="text/tailwindcss">` block. Then edit the `@layer components` block so it holds only what the dashboard needs:

```css
@layer components {
  .btn-primary {
    @apply bg-oja-600 text-white font-semibold rounded-lg px-4 py-2 hover:bg-oja-700;
  }
  .card {
    @apply bg-white border border-gray-200 rounded-xl p-5 shadow-sm
      dark:bg-gray-900 dark:border-gray-800;
  }
}
```

> "We just copied the brand colours and component classes from one page to another. If OjaAI's green ever changes, we now have to change it in two files. Remember that feeling: in Week 2, a real project lets both pages share one CSS file, and React components share the rest."

> "The `.card` here is simpler than the storefront's: no flex column, no hover shadow. A dashboard card is a plain panel. Component classes belong to the design of each page."

**Body:**
```html
<body class="bg-gray-50 text-gray-900 dark:bg-gray-950 dark:text-gray-100">
</body>
```

---

## Demo Steps

### Part 1 - Sidebar and Main Area (10 min)

> "Every dashboard has the same shape: navigation on the left, content on the right. On a phone there is no room for a left column, so the sidebar sits on top for now. We will turn it into a menu in Part 6."

Ask students: "**Mobile-first: what is the phone layout, and at which prefix does the sidebar move to the left?**" (Stacked; `lg:`, because a 768px tablet is still too narrow for a 256px sidebar plus a table.)

**Inside `<body>`:**
```html
<div class="lg:flex">
  <aside id="sidebar" class="lg:flex lg:flex-col lg:w-64 lg:h-screen lg:sticky lg:top-0 bg-white border-b lg:border-b-0 lg:border-r border-gray-200 p-4">
    <a href="#" class="px-3 py-2 text-2xl font-extrabold tracking-tight text-oja-600">OjaAI</a>
    <p class="px-3 text-xs font-semibold uppercase tracking-wide text-gray-500">Seller Centre</p>

    <nav class="lg:mt-8">
      <ul class="flex flex-col gap-1">
        <li><a href="#" class="block rounded-lg px-3 py-2 font-medium bg-oja-50 text-oja-700">Overview</a></li>
        <li><a href="#orders" class="block rounded-lg px-3 py-2 font-medium text-gray-600 hover:bg-gray-100">Orders</a></li>
      </ul>
    </nav>
  </aside>

  <main class="flex-1 px-4 sm:px-6 lg:px-8 py-6 lg:py-8">
    <p>Content goes here</p>
  </main>
</div>
```

Save. At 375px the sidebar is on top. Widen past 1024px: **sidebar on the left, main area fills the rest** (`flex-1` from Topic 2).

**Now add four more links (Products, Customers, Payouts, Settings).** Halfway through typing the second one, stop:

> "Same long class list, six times. What did we learn in Topic 5?"

**Add a component class:**
```css
.nav-link {
  @apply block rounded-lg px-3 py-2 font-medium text-gray-600 hover:bg-gray-100;
}
```

**Then write each link as `<a href="#" class="nav-link">Products</a>`, and the active one as:**
```html
<a href="#" class="nav-link bg-oja-50 text-oja-700">Overview</a>
```

Ask students to **predict**: "`.nav-link` says `text-gray-600`, the element says `text-oja-700`. Which wins?" (The utility, because `.nav-link` is in `@layer components`.)

**Add the seller profile at the bottom of the sidebar, after `</nav>`:**
```html
<div class="mt-4 lg:mt-auto flex items-center gap-3 border-t border-gray-200 pt-4 px-3">
  <div class="h-10 w-10 rounded-full bg-oja-600 text-white flex items-center justify-center font-bold">NF</div>
  <div>
    <p class="font-semibold">Nkechi Fabrics</p>
    <p class="text-sm text-gray-500">Balogun Market, Lagos</p>
  </div>
</div>
```

> "`lg:mt-auto` is the same trick as the Add to Cart buttons in Topic 2: in a flex column, `mt-auto` pushes an item to the bottom. `lg:h-screen lg:sticky lg:top-0` makes the sidebar exactly one screen tall and keeps it in place while the content scrolls."

---

### Part 2 - Page Header and Stats Cards (10 min)

**Replace the placeholder in `<main>` with the header:**
```html
<header class="flex flex-col sm:flex-row sm:items-center sm:justify-between gap-4">
  <div>
    <h1 class="text-2xl md:text-3xl font-bold tracking-tight">Welcome back, Nkechi</h1>
    <p class="mt-1 text-gray-600">Here is how your shop is doing today.</p>
  </div>
  <div class="flex items-center gap-2">
    <button class="btn-primary">+ Add Product</button>
  </div>
</header>
```

> "Same move as the Topic 4 hero: stacked on phones, a row from `sm:` up. The button sits in its own `div` because the dark mode toggle joins it in Part 7."

Ask students: "**Four stats cards. How many columns on a phone, a tablet and a laptop?**" Take suggestions, then settle on 1, 2 and 4.

**Add the stats grid below the header:**
```html
<section class="mt-8 grid grid-cols-1 sm:grid-cols-2 xl:grid-cols-4 gap-4 lg:gap-6">
  <div class="card">
    <p class="text-sm font-medium text-gray-500">Today's sales</p>
    <p class="mt-2 text-3xl font-bold tracking-tight">₦86,500</p>
    <p class="mt-1 text-sm font-medium text-oja-600">+12% vs yesterday</p>
  </div>
</section>
```

> "Hierarchy from Topic 3: a small grey label, a big bold number, a small coloured note. Nkechi's eye goes straight to ₦86,500."

**Paste the other three cards from the finished file:** Orders today (9), To deliver (5, with "2 due today" in `text-amber-600`), Store rating (4.8, with a smaller `/ 5` in a `<span>`).

Ask students: "**Why `xl:grid-cols-4` and not `lg:grid-cols-4`?**" Try `lg:grid-cols-4` first and look at 1024-1100px: four cards beside a 256px sidebar get tight, the small notes wrap onto two lines and ₦86,500 nearly touches the card edges. Change to `xl:` (1280px).

> "Breakpoints measure the whole screen, not the space left over. With a sidebar taking 256px, the content area is smaller, so we switch later."

---

### Part 3 - The Recent Orders Table (12 min)

> "Tables are new this week, but the classes are not. A table is just more elements to style."

**Add a second section below the stats:**
```html
<section class="mt-8 grid grid-cols-1 lg:grid-cols-3 gap-6">
  <div id="orders" class="card lg:col-span-2">
    <div class="flex items-center justify-between">
      <h2 class="text-lg font-bold">Recent orders</h2>
      <a href="#" class="text-sm font-semibold text-oja-600 hover:text-oja-700">View all</a>
    </div>

    <div class="mt-4 overflow-x-auto">
      <table class="w-full text-left text-sm">
        <thead class="text-xs uppercase tracking-wide text-gray-500">
          <tr class="border-b border-gray-200">
            <th class="py-3 pr-4 font-semibold">Order</th>
            <th class="py-3 pr-4 font-semibold">Customer</th>
            <th class="py-3 pr-4 font-semibold">Item</th>
            <th class="py-3 pr-4 font-semibold text-right">Amount</th>
            <th class="py-3 font-semibold">Status</th>
          </tr>
        </thead>
        <tbody class="divide-y divide-gray-100">
          <tr>
            <td class="py-3 pr-4 font-medium whitespace-nowrap">#OJ-1048</td>
            <td class="py-3 pr-4">
              <p class="font-medium">Adaeze Okafor</p>
              <p class="text-gray-500">Lekki</p>
            </td>
            <td class="py-3 pr-4">Ankara Fabric (6 yards) x2</td>
            <td class="py-3 pr-4 text-right font-semibold whitespace-nowrap">₦37,000</td>
            <td class="py-3">Delivered</td>
          </tr>
        </tbody>
      </table>
    </div>
  </div>
</section>
```

Walk through the new pieces:
- `lg:grid-cols-3` with `lg:col-span-2`: the table takes two-thirds of the row on laptops (Topic 2 grid, made responsive like Topic 4)
- `text-left`: table headers are centred by default
- `divide-y divide-gray-100`: a thin line **between** rows, without a line after the last one
- `text-right` on money: amounts line up by their last digit, the way an accountant reads them
- `whitespace-nowrap`: `₦37,000` and `#OJ-1048` never break across two lines

**Paste the other four rows from the finished file** (Tunde Bakare in Ikeja, Halima Musa in Surulere, Chinedu Eze in Yaba, Funmi Adeyemi in Ajah).

**Now go to 375px.** Ask students to **predict** what the table does on a phone.

**It is cramped and the page may scroll sideways.**

> "Five columns do not fit on a phone. Two tools. First: which column can Nkechi live without on her phone? The item. She can tap the order for details."

**Add `hidden sm:table-cell` to the Item `<th>` and to every Item `<td>`.**

> "`hidden` removes it on phones. From 640px, `sm:table-cell` brings it back. Not `sm:block`: a table cell must be displayed as a table cell, or the columns break."

> "Second tool: `overflow-x-auto` on the wrapper. If the table is still too wide on some phone, it scrolls sideways inside the card, instead of dragging the whole page sideways."

---

### Part 4 - Colour-Coded Statuses (6 min)

> "Nkechi should see at a glance which orders need attention. Every status gets the same pill shape, but a different colour."

**Add a component class for the shape only:**
```css
.status {
  @apply inline-block whitespace-nowrap rounded-full px-2 py-1 text-xs font-semibold;
}
```

> "`whitespace-nowrap` again: a pill must stay on one line. Without it, a short label like '3 left' can break in two when its card gets narrow."

**Replace each status text with a pill:**
```html
<span class="status bg-green-100 text-green-800">Delivered</span>
<span class="status bg-blue-100 text-blue-800">Shipped</span>
<span class="status bg-amber-100 text-amber-800">Pending</span>
<span class="status bg-red-100 text-red-800">Cancelled</span>
```

> "The component class holds what all statuses share: the shape. The colour stays as utilities on each pill, because it is different every time. That split, shared shape in the class and changing parts as utilities, is a good rule for any component class."

> "And remember Topic 3: colour alone should not carry meaning. The pill still says 'Cancelled' in words, for anyone who cannot tell red from green."

---

### Part 5 - Goal Card and Low Stock (8 min)

**In the `lg:grid-cols-3` section, after the orders card, add the side panel:**
```html
<div class="flex flex-col gap-6">
  <div class="rounded-xl bg-linear-to-br from-oja-500 to-oja-900 p-5 text-white shadow-md">
    <p class="text-sm font-semibold uppercase tracking-wide text-oja-100">December goal</p>
    <p class="mt-2 text-2xl font-bold">₦1,200,000 <span class="text-base font-medium text-oja-100">of ₦1,800,000</span></p>
    <div class="mt-4 h-2 rounded-full bg-white/20">
      <div class="h-2 w-2/3 rounded-full bg-white"></div>
    </div>
    <p class="mt-2 text-sm text-oja-100">67% reached, 20 days left</p>
    <p class="mt-4 bg-white/15 rounded-lg p-3 text-sm">
      <span class="font-semibold">OjaAI tip:</span> Aso Oke sells fastest on Fridays before weekend owambe parties. Restock before Friday.
    </p>
  </div>
</div>
```

> "The gradient and the see-through bubble are straight from the Topic 3 hero card. The progress bar is two `div`s: a faint track, `bg-white/20`, and a white fill. `w-2/3` makes the fill two-thirds of the track: ₦1.2 million of ₦1.8 million. Fractions like `w-1/2` and `w-3/4` work the same way."

> "The tip is a preview: in Week 6, OjaAI's AI writes tips like this from Nkechi's real sales data."

**Below the goal card, add the low stock card:**
```html
<div class="card">
  <h2 class="text-lg font-bold">Low stock</h2>
  <ul class="mt-4 flex flex-col gap-3">
    <li class="flex items-center justify-between gap-4">
      <span>Aso Oke Set</span>
      <span class="status bg-red-100 text-red-800">2 left</span>
    </li>
  </ul>
  <button class="btn-primary mt-5 w-full">Restock products</button>
</div>
```

Paste two more rows: Adire Fabric (4 yards), 3 left, and Lace Fabric (5 yards), 4 left, both amber.

> "The `.status` class we made for the table works here too. That is what a good component class does."

**Widen to 1280px:** orders on the left two-thirds, goal and low stock on the right third. **At 375px:** everything stacks in one column.

---

### Part 6 - The Phone Layout (10 min)

> "On a phone, Nkechi scrolls past six sidebar links before seeing a single number. Let's turn the sidebar into a menu, exactly like the storefront in Topic 4."

**Add `hidden` to the start of the `<aside>` classes:**
```html
<aside id="sidebar" class="hidden lg:flex lg:flex-col lg:w-64 ...">
```

Ask students to **predict**: "Phone? Laptop?" (Gone on phones. `lg:flex` brings it back from 1024px.)

**Now add a top bar for phones, as the first thing inside `<body>`, before the `lg:flex` wrapper:**
```html
<div class="lg:hidden flex items-center justify-between bg-white border-b border-gray-200 px-4 py-3">
  <a href="#" class="text-xl font-extrabold tracking-tight text-oja-600">OjaAI <span class="text-sm font-semibold text-gray-500">Seller</span></a>
  <button id="menu-button" class="border border-gray-200 rounded-full px-4 py-2 font-semibold text-gray-700">
    Menu
  </button>
</div>
```

**Add the script before `</body>`:**
```html
<script>
  const menuButton = document.querySelector("#menu-button");
  const sidebar = document.querySelector("#sidebar");
  menuButton.addEventListener("click", () => {
    sidebar.classList.toggle("hidden");
  });
</script>
```

Save. At 375px, **click Menu: the sidebar drops down under the top bar.**

**Spot the duplicate:** the open menu shows "OjaAI" and "Seller Centre" again, right under the top bar's logo.

> "The top bar already shows the logo on phones. The sidebar's logo is only needed on laptops."

**Add `hidden lg:block` to the sidebar's logo link and its "Seller Centre" label.**

Ask students: "**Why `lg:block` here, but `lg:flex` on the sidebar?**" (The sidebar arranges its children as a flex column; the logo and label are simple blocks.)

**Widen to 1024px and beyond:** the top bar disappears, the sidebar is back on the left, whether the phone menu was open or not.

---

### Part 7 - Dark Mode (8 min)

> "Nkechi checks her orders at 6am before opening her stall, often before sunrise. Dark mode, please."

**Add the toggle button to the header, before + Add Product:**
```html
<button id="theme-button" aria-label="Toggle dark mode" class="border border-gray-200 dark:border-gray-700 rounded-full px-3 py-2">
  🌙
</button>
```

**Add the Topic 5 toggle code to the script:**
```js
const themeButton = document.querySelector("#theme-button");
const html = document.documentElement;

if (html.classList.contains("dark")) {
  themeButton.textContent = "☀️";
}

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

Click it. **The page background and the cards go dark** (thanks to `.card` and `<body>`), but the sidebar, top bar, labels and status pills do not.

**Add the dark classes, asking the class to call out each one:**

| Element | Add |
|---------|-----|
| Top bar and `<aside>` | `dark:bg-gray-900 dark:border-gray-800` |
| Menu button | `dark:border-gray-700 dark:text-gray-200` |
| Logos, "+12%" note, View all link | `dark:text-oja-400` |
| Grey labels and small text (`text-gray-500`, `text-gray-600`) | `dark:text-gray-400` |
| `.nav-link` (in the component class) | `dark:text-gray-300 dark:hover:bg-gray-800` |
| Active Overview link | `dark:bg-oja-900 dark:text-oja-100` |
| Profile divider, table header row | `dark:border-gray-800` |
| `<tbody>` | `dark:divide-gray-800` |
| "2 due today" | `dark:text-amber-400` |
| Each status colour | `dark:bg-{colour}-950 dark:text-{colour}-300`, for example `dark:bg-green-950 dark:text-green-300` |

> "The goal card needs nothing: a gradient with white text works in both modes."

**Now the payoff.** Open `index.html` (the storefront) in another tab, switch it to dark mode, then refresh `seller.html`.

**The dashboard opens in dark mode.**

> "Both pages read the same `theme` key from `localStorage`, and Live Server serves them from the same address, so they share it. One choice, the whole of OjaAI."

---

## Demo Wrap-Up

Scroll the finished dashboard at 375px and at 1440px, in light and dark mode. Then map it back to the week:

| Topic | Where it shows up in the Seller Dashboard |
|-------|-------------------------------------------|
| 1 - Introduction to Tailwind | The Play CDN script tag; no build step, one HTML file |
| 2 - Layout & Spacing | Sidebar + `flex-1` main area, `mt-auto` profile, stats grid, `col-span-2` table |
| 3 - Typography, Colors & Backgrounds | Label/number/note hierarchy, brand greens, status colours, gradient goal card, `bg-white/15` tip |
| 4 - Responsive Design | Stacked phone layout, `lg:` sidebar, `xl:grid-cols-4`, hidden Item column, phone menu |
| 5 - Components & Dark Mode | `.card`, `.btn-primary`, `.nav-link`, `.status`, and a dark mode shared with the storefront |

> "That is a real dashboard, built from an empty file in an hour, with no CSS file. But look at what hurt today: we copied the theme between pages, pasted the same order row five times, and typed every number by hand. Next week, React fixes all three: one shared setup, one `<OrderRow>` component, and data in an array. Later in the module, that data comes from an API."

---

## Common Student Issues During the Module Demo

| Issue | What to say |
|-------|-------------|
| Classes like `bg-oja-600` or `card` do nothing in `seller.html` | "Each page needs its own copy of the `<style type="text/tailwindcss">` block from `index.html`, inside `<head>`, below the Tailwind script. Classes do not travel between files." |
| Sidebar never appears on a laptop | "`hidden` needs a partner: `lg:flex` on the `<aside>`." |
| Profile is not at the bottom of the sidebar | "The `<aside>` needs `lg:flex lg:flex-col lg:h-screen`, and the profile needs `lg:mt-auto`. Without a height, there is no space to push into." |
| Four stats cards are cramped beside the sidebar | "Breakpoints measure the screen, not the space left over. Use `xl:grid-cols-4` instead of `lg:`." |
| Table columns are misaligned after hiding Item | "Hide the column in the `<th>` and in every `<td>`, and bring it back with `sm:table-cell`, not `sm:block`." |
| The whole page scrolls sideways on a phone | "Wrap the `<table>` in a `div` with `overflow-x-auto`, and check for any fixed widths." |
| Amounts break onto two lines | "Add `whitespace-nowrap` to the amount cells." |
| A line appears after the last table row, or no lines at all | "Use `divide-y divide-gray-100` on `<tbody>`, not borders on every row." |
| Progress bar fill does not show | "The fill needs a height (`h-2`), a width (`w-2/3`) and a colour, and it must be inside the track `div`." |
| Dark mode is not shared between the storefront and the dashboard | "Both files must be in the same folder and opened through Live Server, and both must use the same `theme` key in `localStorage`." |
| Logo shows twice when the phone menu is open | "Add `hidden lg:block` to the sidebar's logo and Seller Centre label." |
