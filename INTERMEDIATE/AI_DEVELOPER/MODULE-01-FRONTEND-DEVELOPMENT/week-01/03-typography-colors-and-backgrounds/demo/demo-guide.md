# Demo Guide - Typography, Colors & Backgrounds
**Module 1, Topic 3 | Estimated duration: 40-50 minutes**

---

## What This Demo Teaches

- Creating OjaAI's own brand colour classes with `@theme`, and **why `bg-oja-600` does nothing until the theme exists**
- Building text hierarchy with size, weight, line height, letter spacing and an eyebrow label
- Colouring a few words inside a headline with a `<span>`
- A gradient card with see-through chat bubbles (`bg-white/15`)
- Finishing product cards with rounded corners, shadows, hover effects, badges and brand-coloured prices
- **Why a badge stretches across the card until you add `self-start`**
- Taming long product names with `line-clamp-2`
- Checking text contrast

---

## Setup - Before the Demo Starts

1. Open the `ojaai` folder from Topic 2 in VS Code (or copy `02-utility-first-styling-layout-and-spacing/demo/index.html` into a new `ojaai` folder)
2. Open `index.html` with Live Server. If the classroom connection is unreliable, use the local `tailwind.js` copy from Topic 1
3. Have this topic's `demo/index.html` open in a second window. Part 5 involves six repetitive product cards you can paste from it
4. Have the six `oja` colour codes ready to paste (they are in Part 1 below)

> **Instructor note:** no layout classes change today. Every flex, grid and spacing class from Topic 2 stays; we only add typography, colour and decoration classes. Point this out as you go.

---

## Demo Steps

### Part 1 - OjaAI's Own Brand Colour (6 min)

> "Tailwind has a green, but OjaAI needs a green that belongs to us. Watch what happens if I use a colour that does not exist yet."

**On the Start Shopping button, change `bg-green-600` to `bg-oja-600` and `hover:bg-green-700` to `hover:bg-oja-700`. Save.**

**The button loses its background: white text on a white page.**

> "There is no colour called `oja` in Tailwind, so the class does nothing. Let's create it."

**Add inside `<head>`, below the Tailwind script tag:**
```html
<style type="text/tailwindcss">
  @theme {
    --color-oja-50: #ecfdf3;
    --color-oja-100: #d1fae1;
    --color-oja-500: #12a35a;
    --color-oja-600: #0f8a4b;
    --color-oja-700: #0c6e3c;
    --color-oja-900: #073d22;
  }
</style>
```

Save. **The button is green again, in OjaAI's own green.**

> "Each line created a full set of classes: `bg-oja-600`, `text-oja-600`, `border-oja-600`, and more. If the brand colour ever changes, we change one line here, not every class on the page. And `type="text/tailwindcss"` tells the Play CDN to read this block."

---

### Part 2 - Page Background and Navbar (5 min)

**Give the whole page a soft background and a default text colour:**
```html
<body class="bg-gray-50 text-gray-900">
```

**Header and navbar:**
```html
<header class="bg-white border-b border-gray-200">
  <nav class="max-w-6xl mx-auto flex items-center justify-between px-6 py-4">
    <a href="#" class="text-2xl font-extrabold tracking-tight text-oja-600">OjaAI</a>
    <ul class="flex gap-6 font-medium text-gray-600">
      <li><a href="#products" class="hover:text-oja-600">Products</a></li>
      <li><a href="#" class="hover:text-oja-600">Categories</a></li>
      <li><a href="#" class="hover:text-oja-600">Ask OjaAI</a></li>
    </ul>
    <button class="bg-oja-600 text-white font-semibold px-4 py-2 rounded-full hover:bg-oja-700">
      Cart (0)
    </button>
  </nav>
</header>
```

Save and hover over the links.

> "The white header now stands out from the grey page. `rounded-full` turns the cart button into a pill. And notice: we did not touch `flex`, `justify-between` or `gap-6`. Layout stays, style is added."

---

### Part 3 - Hero Typography (8 min)

**Add an eyebrow label above the headline, then upgrade the headline, paragraph and button:**
```html
<div class="flex-1">
  <p class="text-sm font-semibold uppercase tracking-wide text-oja-600">
    Lagos' AI-powered marketplace
  </p>
  <h1 class="mt-3 text-5xl font-extrabold tracking-tight leading-tight">
    Shop smarter, from <span class="text-oja-600">Balogun Market</span> to your doorstep.
  </h1>
  <p class="mt-4 text-lg leading-relaxed text-gray-600">
    Browse thousands of products from trusted Lagos sellers, and ask our AI assistant
    anything before you buy.
  </p>
  <button class="mt-8 bg-oja-600 text-white px-6 py-3 rounded-lg font-semibold shadow-md hover:bg-oja-700">
    Start Shopping
  </button>
</div>
```

Build this up live: add `text-5xl` first, then `font-extrabold`, then `tracking-tight leading-tight`, saving each time.

> "Big headlines look better tight: letters closer, lines closer. Small uppercase labels look better spaced out. And the `<span>` lets us colour just 'Balogun Market'. Utility classes work on a whole page or on two words."

**Ask the class:** "Look at the hero for two seconds. What did your eyes land on first?" (The headline, then the green button. That is hierarchy.)

---

### Part 4 - The Gradient AI Card (8 min)

> "The grey 'Hero image' box becomes a preview of the OjaAI assistant, the AI feature we build in Week 6."

**Replace the grey hero box with:**
```html
<div class="flex-1 h-72 rounded-2xl bg-linear-to-br from-oja-500 to-oja-900 p-8 text-white shadow-xl flex flex-col justify-center gap-4">
  <p class="text-sm font-semibold uppercase tracking-wide text-oja-100">Ask OjaAI</p>
  <p class="bg-white/15 rounded-xl p-4">"Which power bank lasts longest during a power outage?"</p>
  <p class="bg-white text-gray-800 rounded-xl p-4">The 20000mAh power bank charges a phone about 4 times. ₦15,000, delivered in Lagos tomorrow.</p>
</div>
```

Save.

> "`bg-linear-to-br from-oja-500 to-oja-900` fades from a bright green to a deep green towards the bottom-right. The shopper's question uses `bg-white/15`: white at 15% strength, so the green shows through. The answer is solid white so it stands out."

**Quick experiment:** change `bg-white/15` to `bg-white/50`, then `bg-white/5`, then back to `bg-white/15`.

> "If you see `bg-gradient-to-br` in an older tutorial or an AI answer, that is the Tailwind v3 name. It still works, but write `bg-linear-to-br` in new code."

---

### Part 5 - Finished Product Cards (10 min)

**Section heading:**
```html
<h2 class="text-3xl font-bold tracking-tight mb-6">Popular in Lagos this week</h2>
```

**Transform the Tecno smartphone card first** (it has the longest name):
```html
<article class="flex flex-col gap-2 bg-white border border-gray-200 rounded-xl p-4 shadow-sm hover:shadow-lg">
  <div class="h-40 bg-oja-50 rounded-lg"></div>
  <span class="bg-oja-100 text-oja-700 text-xs font-semibold uppercase tracking-wide rounded-full px-2 py-1">Phones</span>
  <h3 class="font-semibold">Tecno Smartphone, 128GB, Dual SIM with Fast Charging</h3>
  <p class="text-lg font-bold text-oja-700">₦145,000</p>
  <button class="mt-auto bg-oja-600 text-white rounded-lg px-4 py-2 font-semibold hover:bg-oja-700">Add to Cart</button>
</article>
```

Save. **The Phones badge stretches across the whole card like a green bar.**

**Ask students:** "We wanted a small pill. Why is it full width?"

> "The card is a flex column, and children of a flex column stretch to the full width by default. `self-start` tells this one child: stay at your natural size, at the start."

Add `self-start` to the badge. Save: a neat pill.

**Long names.** Add `line-clamp-1` to the `<h3>`. Save: the name is cut to one line with "...". Change it to `line-clamp-2`. Save: two lines maximum.

> "Sellers write very long titles. `line-clamp-2` guarantees no name ever takes more than two lines, whatever a seller types."

**Apply the same classes to the other five cards** (paste from the finished file), with these badges:

| Product | Badge |
|---------|-------|
| Ankara Fabric (6 yards) | Fashion |
| Shea Butter (500g) | Beauty |
| Ijebu Garri (5kg) | Groceries |
| Power Bank 20000mAh | Electronics |
| Indomie Noodles (Carton of 40) | Groceries |

Hover over a few cards to show the shadow lift.

---

### Part 6 - Promo Banner and Footer (3 min)

**Promo banner:**
```html
<div class="col-span-3 bg-amber-100 text-amber-900 border border-amber-300 rounded-lg p-4 text-center font-medium">
  Free delivery within Lagos on orders above ₦20,000
</div>
```

**Footer:**
```html
<footer class="mt-12 bg-gray-900 text-gray-400 py-8 text-center text-sm">
  © 2026 OjaAI, Lagos
</footer>
```

> "Light amber background with dark amber text: a recipe that always looks good and is always readable. One brand colour, one accent colour, and greys. That is the whole palette, and it is why the page looks calm."

---

### Part 7 - Contrast Check (4 min)

**Break readability on purpose:** change the hero paragraph from `text-gray-600` to `text-gray-300`. Save.

> "Imagine reading this on a budget phone outdoors in Lagos sunlight. If you have to squint, it is too light. On a white or light background, keep text at shade 600 or darker."

Change it back to `text-gray-600`.

**Then** put `text-white` on the promo banner temporarily: white on light amber disappears. Remove it.

> "Text needs contrast with whatever is behind it. Pretty is not enough."

---

## Common Student Issues to Watch For

| Issue | What to say |
|-------|-------------|
| `bg-oja-600` (or any `oja` class) does nothing | "Check the `<style type="text/tailwindcss">` block is inside `<head>`, below the Tailwind script, and each line starts with `--color-oja-`. Without the `--color-` prefix, no colour classes are created." |
| The `@theme` block shows up as text on the page | "The `<style>` tag is in the wrong place or not closed. It must be inside `<head>` with a closing `</style>`." |
| Gradient does not appear | "A gradient needs all three parts: `bg-linear-to-br` plus `from-*` and `to-*`. Check the colour names exist, like `from-oja-500`." |
| Badge is a full-width bar | "Add `self-start`. Children of a flex column stretch by default." |
| Border looks black | "Add a colour: `border border-gray-200`. In v4 a plain `border` uses the text colour." |
| The whole bubble fades, including its text | "Use the slash on the background colour only (`bg-white/15`), not the `opacity-*` class, which fades everything inside." |
| Hover effect does not work on a phone | "Phones have no mouse, so there is no hover. Hover is a bonus on laptops; never rely on it to show something is clickable." |

---

## Up Next

Topic 4 - Responsive Design with Tailwind. OjaAI looks great on a laptop and is still broken on a phone. Next, we fix it with mobile-first breakpoints.
