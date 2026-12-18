# Demo Guide - Utility-First Styling: Layout & Spacing
**Module 1, Topic 2 | Estimated duration: 40-50 minutes**

---

## What This Demo Teaches

- The centred page pattern: `max-w-6xl mx-auto px-6`
- Building a navbar with `flex`, `justify-between` and `items-center`, including a flex container inside another
- Two equal columns with `flex-1`, and centring anything with `flex items-center justify-center`
- A product grid with `grid grid-cols-3 gap-6`
- Making a card stack its content with `flex flex-col`, and **why `mt-auto` lines up buttons across cards**
- Breaking the grid pattern on purpose with `col-span-3`
- Seeing padding and margin in DevTools

---

## Setup - Before the Demo Starts

1. Open the `ojaai` folder from Topic 1 in VS Code (or copy `01-introduction-to-tailwind-css/demo/index.html` into a new `ojaai` folder)
2. Open `index.html` with Live Server. If the classroom connection is unreliable, use the local `tailwind.js` copy from Topic 1
3. Have this topic's `demo/index.html` open in a second window. Parts 4 and 5 involve repetitive product cards you can paste from it
4. Browser DevTools ready (F12) for Part 6

> **Instructor note:** colours, fonts and rounded corners stay deliberately plain today. If students ask about styling, park it for Topic 3. The grid is a fixed 3 columns on every screen, which breaks on phones; that is left open on purpose for Topic 4.

---

## Demo Steps

### Part 1 - Clear the Stage (3 min)

In `index.html`, delete the whole `<main class="max-w-3xl mx-auto p-8">...</main>` block from Topic 1. Keep the Tailwind `<script>` tag in `<head>`.

> "Topic 1 gave us one headline. Today we build the real page structure: navbar, hero, products, footer. We will bring the headline and the Start Shopping button back inside the hero."

---

### Part 2 - The Navbar (8 min)

**Add at the top of `<body>`:**
```html
<header class="border-b border-gray-300">
  <nav class="max-w-6xl mx-auto px-6 py-4">
    <a href="#" class="text-2xl font-bold text-green-700">OjaAI</a>
    <ul>
      <li><a href="#products">Products</a></li>
      <li><a href="#">Categories</a></li>
      <li><a href="#">Ask OjaAI</a></li>
    </ul>
    <button class="border border-gray-300 px-4 py-2">Cart (0)</button>
  </nav>
</header>
```

Save. Everything is stacked vertically.

> "Each element sits on its own line. We want them in a row. One class does that."

Add `flex` to the `<nav>`: `class="max-w-6xl mx-auto flex px-6 py-4"`. Save: everything is in one row, but bunched to the left.

Add `justify-between`. Save: logo left, links middle, cart right.

> "`justify-between` pushes the first child to the start, the last to the end, and spreads the rest between."

Point out that the logo, links and button are not vertically aligned. Add `items-center`. Save: they line up through the middle.

Now the links are still stacked. Add `flex gap-6` to the `<ul>`:
```html
<ul class="flex gap-6">
```

> "Our `<ul>` is a child of a flex container, and it is a flex container too. Real layouts nest flex inside flex all the time."

**Show the outer and inner pattern:** resize the browser wider. The border line stretches the full width, but the logo and cart stay aligned with the centred content. "Full-width outside, centred inside. You will see this on almost every professional website."

---

### Part 3 - The Hero, Two Equal Columns (8 min)

**Add below `</header>`:**
```html
<main class="max-w-6xl mx-auto px-6">
  <section class="flex items-center gap-12 py-16">
    <div>
      <h1 class="text-4xl font-bold">Shop smarter, from Balogun Market to your doorstep.</h1>
      <p class="mt-4 text-lg text-gray-600">
        Browse thousands of products from trusted Lagos sellers, and ask our AI assistant
        anything before you buy.
      </p>
      <button class="mt-6 bg-green-600 text-white px-4 py-2 rounded-lg font-semibold hover:bg-green-700">
        Start Shopping
      </button>
    </div>
    <div class="h-72 bg-gray-200">Hero image</div>
  </section>
</main>
```

Save. The text takes most of the row, and the image box is squeezed to the width of its label.

**Ask students to predict:** "How do we make the two halves share the width equally?"

Add `flex-1` to **both** children:
```html
<div class="flex-1">
...
<div class="flex-1 h-72 bg-gray-200">Hero image</div>
```

Save: two equal halves with a 48px gap (`gap-12`).

> "`flex-1` means grow to fill the free space. Two children with `flex-1` share it equally."

**The centring trick.** The "Hero image" label sits in the top-left corner of its box. Add `flex items-center justify-center` to the image box:
```html
<div class="flex-1 h-72 bg-gray-200 flex items-center justify-center">Hero image</div>
```

> "Remember searching for 'how to centre a div' in Module 3? This is the answer. `flex items-center justify-center` centres anything inside any box."

---

### Part 4 - The Product Grid (10 min)

**Add a second section inside `<main>`, below the hero:**
```html
<section id="products" class="py-12">
  <h2 class="text-2xl font-bold mb-6">Popular in Lagos this week</h2>

  <div class="grid grid-cols-3 gap-6">
    <article class="flex flex-col gap-2 border border-gray-300 p-4">
      <div class="h-40 bg-gray-200"></div>
      <h3 class="font-semibold">Ankara Fabric (6 yards)</h3>
      <p>₦18,500</p>
      <button class="border border-gray-300 px-4 py-2">Add to Cart</button>
    </article>
  </div>
</section>
```

Save: one card in the first column.

> "The card is a flex column: image, name, price and button stacked, with `gap-2` between them. One gap class on the parent instead of a margin on every child."

**Add five more cards** (paste from the finished file to save time, then explain):

| Product | Price |
|---------|-------|
| Tecno Smartphone, 128GB, Dual SIM with Fast Charging | ₦145,000 |
| Shea Butter (500g) | ₦3,500 |
| Ijebu Garri (5kg) | ₦6,000 |
| Power Bank 20000mAh | ₦15,000 |
| Indomie Noodles (Carton of 40) | ₦9,800 |

Save: six cards flow into two rows of three automatically.

> "We never said 'row one' or 'row two'. We said three columns, and the grid wrapped the cards for us. Add a seventh product and it starts row three on its own."

**The misaligned buttons.** Point at the first row: the Tecno smartphone has a long name that wraps onto two lines, so its button sits lower than its neighbours.

**Ask students:** "Grid already made the three cards the same height. Why are the buttons not lined up?"

> "The cards are the same height, but the content inside each one just stacks from the top. We need to push each button to the bottom of its card."

Add `mt-auto` to all six buttons:
```html
<button class="mt-auto border border-gray-300 px-4 py-2">Add to Cart</button>
```

Save: every button in the row lines up.

> "In a flex column, `mt-auto` takes all the spare space above the button. The button drops to the bottom, whatever the length of the product name."

---

### Part 5 - The Promo Banner with col-span (4 min)

**Add as the FIRST child of the grid**, above the Ankara card:
```html
<div class="bg-gray-100 p-4 text-center">
  Free delivery within Lagos on orders above ₦20,000
</div>
```

Save. The banner squeezes into one cell and pushes every card along by one.

> "A grid child takes one cell by default. We want this one to take the whole row."

Add `col-span-3`:
```html
<div class="col-span-3 bg-gray-100 p-4 text-center">
```

Save: the banner stretches across all three columns, and the products are back in neat rows.

---

### Part 6 - Footer and a Look at Padding vs Margin (4 min)

**Add after `</main>`, at the end of `<body>`:**
```html
<footer class="border-t border-gray-300 py-8 text-center">
  © 2026 OjaAI, Lagos
</footer>
```

**Open DevTools**, select a product card, and show the box model diagram in the Computed tab: the `p-4` padding inside the border. Then select the hero button and show the `mt-6` margin outside it.

> "Padding is the foam inside the delivery box. Margin is the space between boxes on the van."

---

### Part 7 - Experiments and an Open Problem (5 min)

Change values live and let students call out predictions before each save:

1. `grid-cols-3` to `grid-cols-2`, then `grid-cols-4`, then back to `grid-cols-3`
2. `gap-6` on the grid to `gap-1`, then `gap-12`, then back
3. On the `<nav>`, `justify-between` to `justify-center`, then back

**Finally, open browser device mode (CTRL+SHIFT+M in Chrome) and choose a phone width (375px).** The three columns are crushed and the hero halves are squeezed.

> "Most OjaAI shoppers will be on their phones, and right now the page is broken for them. Hold that thought. Topic 4 fixes it properly."

---

## Common Student Issues to Watch For

| Issue | What to say |
|-------|-------------|
| Nav items still stacked after adding `flex` | "Check that `flex` is on the `<nav>` itself, the PARENT of the logo, links and button, not on the children." |
| Links still stacked vertically | "The `<ul>` needs its own `flex gap-6`. Flex only affects direct children, not grandchildren." |
| `justify-center` and `items-center` mixed up | "`justify-*` works along the row; `items-*` works up and down across it. In a column (`flex-col`) they swap." |
| Hero halves are not equal | "Both children need `flex-1`. If only one has it, the other shrinks to fit its content." |
| `mt-auto` does nothing | "The card must be `flex flex-col`. `mt-auto` only pushes in a flex container." |
| Promo banner still in one cell | "Check for `col-span-3` on the banner, and that the banner is a direct child of the `grid` div." |
| Borders look black instead of grey | "In Tailwind v4, a plain `border` uses the text colour. Add a colour class like `border-gray-300`." |
| Page is completely unstyled (big serif text, grey default buttons) | "Tailwind did not load. Check the script tag in `<head>` and your connection, or switch to your local `tailwind.js` copy from Topic 1." |

---

## Up Next

Topic 3 - Typography, Colors & Backgrounds. Starting from this layout, OjaAI gets its own brand colour with `@theme`, a gradient hero, and finished product cards with category badges and shadows.
