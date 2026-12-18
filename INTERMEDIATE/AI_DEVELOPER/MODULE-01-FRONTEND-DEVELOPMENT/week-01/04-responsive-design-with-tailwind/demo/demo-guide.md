# Demo Guide - Responsive Design with Tailwind
**Module 1, Topic 4 | Estimated duration: 40-50 minutes**

---

## What This Demo Teaches

- Testing a page at phone width with DevTools device mode, and seeing exactly how the Topic 3 page breaks
- The mobile-first habit: phone classes have no prefix; `sm:`, `md:` and `lg:` add changes from a width upward
- A responsive product grid: `grid-cols-1 sm:grid-cols-2 lg:grid-cols-3`
- **Why `col-span-3` breaks a 1-column grid, and why `col-span-full` fixes it**
- Stacking the hero on phones with `flex-col md:flex-row`
- Responsive text and spacing (`text-4xl md:text-5xl`, `py-10 md:py-16`, `px-4 sm:px-6`)
- Swapping navbar links for a Menu button with `hidden md:flex` and `md:hidden`
- A mobile menu toggled by one `classList.toggle("hidden")`

---

## Setup - Before the Demo Starts

1. Open the `ojaai` folder from Topic 3 in VS Code (or copy `03-typography-colors-and-backgrounds/demo/index.html` into a new `ojaai` folder)
2. Open `index.html` with Live Server. If the classroom connection is unreliable, use the local `tailwind.js` copy from Topic 1
3. Use Chrome or Edge. Practise turning on device mode (F12, then Ctrl+Shift+M) and typing a width of 375 before class
4. Have this topic's `demo/index.html` open in a second window for comparison
5. Optional: find your laptop's IP address (`ipconfig` in a terminal) so you can open the page on your phone in Part 7

> **Instructor note:** keep DevTools device mode open at 375px for most of the demo. After each change, drag the width up to about 1300px and back down so students see the layout switch at each breakpoint. The page must still look exactly like Topic 3 on a laptop at the end.

---

## Demo Steps

### Part 1 - See the Problem on a Phone (5 min)

> "OjaAI looks good on my laptop. But most of our shoppers are on a phone. Let's see what they see."

**Open DevTools (F12), turn on device mode (Ctrl+Shift+M), and set the width to 375.**

Ask students to **predict** before you switch: "Will the page shrink nicely, or break?"

**Walk through what is broken:**
- The navbar: the logo, three links and the Cart button are fighting for one line
- The hero: headline and gradient card squeezed side by side, the headline barely fits a word per line
- The grid: three columns, each too narrow to read a product name

> "Nothing is wrong with our classes. They are doing exactly what we asked: `grid-cols-3` means three columns on every screen, including this one. Classes with no prefix apply everywhere. Today we learn how to say 'three columns, but only on a laptop'."

**Drag the width slowly from 375 up to 1300.** Point out that the page never changes its layout: it just gets wider.

---

### Part 2 - The Responsive Product Grid (8 min)

> "Mobile-first: describe the phone first, then add what changes on bigger screens."

**On the grid `<div>`, change:**
```html
<div class="grid grid-cols-3 gap-6">
```
**to:**
```html
<div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-4 sm:gap-6">
```

Save. Ask students to **predict** what they will see at 375px: "One column, right?"

**The cards are NOT full width.** They sit in narrow columns pushed to one side.

> "We said one column. So why is the browser drawing extra columns? Look at the first thing in the grid."

**Point to the banner:** it still says `col-span-3`.

> "The banner asks for three columns. The grid only has one, so the browser invents two more to fit it, and every card gets squeezed. This class was fine when the grid always had three columns. Now the number of columns changes."

**Change `col-span-3` to `col-span-full` on the banner.** Save.

> "`col-span-full` means 'the whole row, however many columns there are'. One column, two or three, it always fits."

**Drag the width through the breakpoints:** 1 column below 640px, 2 columns from 640px, 3 columns from 1024px.

> "Read the class list like a sentence: on phones, one column, gap 4. From 640px, two columns, gap 6. From 1024px, three columns. Nothing replaces `gap-6` at 1024px, so it carries on."

Ask students: "**Does `sm:grid-cols-2` mean two columns on small screens?**" (No. It means two columns from 640px up. Small phones get no prefix.)

---

### Part 3 - Stack the Hero (7 min)

> "Grid solved. Now the hero. On a phone we want the text on top and the card underneath. In Topic 2, flex was a row. Let's make it a column on phones."

**On the hero `<section>`, change:**
```html
<section class="flex items-center gap-12 py-16">
```
**to:**
```html
<section class="flex flex-col md:flex-row md:items-center gap-8 md:gap-12 py-16">
```

> "Notice the gap: `gap-8` on phones, `md:gap-12` from 768px. If I had left plain `gap-12` next to `gap-8`, the two would fight and I could not be sure which wins. Only one unprefixed class of each kind."

Save. At 375px, **the text is on top and the card is below it.** Drag past 768px: **side by side again.**

> "`flex-col` is the phone layout. `md:flex-row` switches back to a row from 768px. `items-center` only makes sense in the row, so it gets the `md:` prefix too."

**Now tidy the two children.** Change `flex-1` on the text `<div>` to `md:flex-1`, and on the gradient card change `flex-1 h-72` to `md:flex-1 md:h-72`:

```html
<div class="md:flex-1">
...
<div class="md:flex-1 md:h-72 rounded-2xl bg-linear-to-br from-oja-500 to-oja-900 p-8 text-white shadow-xl flex flex-col justify-center gap-4">
```

> "`flex-1` was there to split the row in half, and `h-72` gave the card a fixed height beside the text. On a phone neither job exists: each child is already full width, and the card should be exactly as tall as its content, so it never cuts off text on a smaller phone. Sometimes going responsive means adding a prefix to a class you already have."

---

### Part 4 - Responsive Text and Spacing (5 min)

> "The headline is 48px. On a 375px screen that is about two words per line. Phones need smaller type and less padding."

**Make these changes:**

| Element | Before | After |
|---------|--------|-------|
| Hero `<section>` padding | `py-16` | `py-10 md:py-16` |
| `<h1>` | `text-5xl` | `text-4xl md:text-5xl` |
| `<h2>` | `text-3xl` | `text-2xl md:text-3xl` |
| `<nav>` padding | `px-6` | `px-4 sm:px-6` |
| `<main>` padding | `px-6` | `px-4 sm:px-6` |

Save and compare at 375px and at 1300px.

> "Same pattern every time: the phone value first, no prefix; the bigger value with a prefix. We did not touch the weight, colour or spacing classes from Topic 3, only the sizes."

Ask students to **predict**: "If I wrote `md:text-4xl text-5xl`, what would a phone get?" (48px. The unprefixed class is for phones; order inside the attribute does not matter.)

---

### Part 5 - Swap the Navbar Links for a Menu Button (6 min)

> "The navbar is still crowded. On phones, we will hide the three links and show a Menu button instead."

**On the links `<ul>`, change `flex` to `hidden md:flex`:**
```html
<ul class="hidden md:flex gap-6 font-medium text-gray-600">
```

Save. At 375px the links disappear; drag past 768px and they come back.

> "`hidden` is `display: none` on every screen. `md:flex` switches it back on, as a flex row, from 768px."

**Now wrap the Cart button in a group and add a Menu button:**
```html
<div class="flex items-center gap-2">
  <button class="bg-oja-600 text-white font-semibold px-4 py-2 rounded-full hover:bg-oja-700">
    Cart (0)
  </button>
  <button id="menu-button" class="md:hidden border border-gray-200 rounded-full px-4 py-2 font-semibold text-gray-700">
    Menu
  </button>
</div>
```

Ask students to **predict** what `md:hidden` does before you save. (Visible on phones, gone from 768px.)

> "Why wrap the buttons in a `div`? The navbar uses `justify-between`. With the links hidden, three loose items would spread out. The wrapper keeps Cart and Menu together on the right."

---

### Part 6 - Make the Menu Work (7 min)

> "The button does nothing yet. We need the menu itself, and a few lines of JavaScript from Beginner Module 3."

**Add the menu inside `<header>`, after the closing `</nav>`:**
```html
<ul id="mobile-menu" class="hidden md:hidden border-t border-gray-200 px-4 py-2 font-medium text-gray-700">
  <li><a href="#products" class="block py-2 hover:text-oja-600">Products</a></li>
  <li><a href="#" class="block py-2 hover:text-oja-600">Categories</a></li>
  <li><a href="#" class="block py-2 hover:text-oja-600">Ask OjaAI</a></li>
</ul>
```

> "It starts `hidden`. `block py-2` turns each link into a full-width row with a big tap target: fingers are bigger than mouse pointers."

**Add before `</body>`:**
```html
<script>
  const menuButton = document.querySelector("#menu-button");
  const mobileMenu = document.querySelector("#mobile-menu");
  menuButton.addEventListener("click", () => {
    mobileMenu.classList.toggle("hidden");
  });
</script>
```

Save. At 375px, **click Menu: the links appear. Click again: they disappear.**

> "JavaScript does not set a single style here. It only adds or removes the `hidden` class, and Tailwind does the rest. That is how Tailwind and JavaScript work together."

**Now the edge case.** Open the menu at 375px, then drag the width past 768px.

Ask students to **predict**: "The script removed `hidden`. Will the phone menu stay on the laptop screen?" (No. `md:hidden` still hides it from 768px. That is why the menu has both classes.)

> "In Week 2, React state replaces this script. The idea stays the same: state decides which classes are on the page."

---

### Part 7 - Test It Properly (5 min)

**Drag the width slowly from 320 to 1300** and narrate each switch: 640px (2 columns, wider padding), 768px (hero row, desktop links, Menu button gone), 1024px (3 columns).

**Try a few device presets** from the device toolbar dropdown (a small Android phone, a tablet).

> "Making the browser window narrow is not a phone test: a laptop window usually stops shrinking around 500px. Use device mode."

**Point to the viewport meta tag in `<head>`:**
```html
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
```

> "The `!` shortcut gave us this line in Topic 1. Without it, a real phone pretends to be about 980px wide and shrinks the page, so `md:` layouts switch on even on a phone. If your breakpoints ever seem ignored on a real phone, check this line first."

**Optional:** if the network allows it, open `http://<your-laptop-IP>:5500/index.html` on your phone (same Wi-Fi as the laptop) and let the class see OjaAI running on a real phone.

**Finally, at 1300px**, compare with the Topic 3 page: the laptop view should look the same as before. Mobile-first did not cost the desktop anything.

---

## Common Student Issues to Watch For

| Issue | What to say |
|-------|-------------|
| Used `sm:grid-cols-1` for phones and the phone still shows 3 columns | "`sm:` starts at 640px. Phone styles have no prefix: `grid-cols-1 sm:grid-cols-2 lg:grid-cols-3`." |
| Cards narrow and pushed sideways on a phone | "Check the banner. `col-span-3` forces extra columns; change it to `col-span-full`." |
| Hero still side by side on a phone | "You need both `flex-col` (phones) and `md:flex-row` (768px up). Check there is no leftover plain `flex-row`." |
| Links never come back on a laptop | "`hidden` alone hides them everywhere. Add `md:flex` to bring them back from 768px." |
| Menu button visible on a laptop | "Add `md:hidden` to the Menu button." |
| Menu button does nothing | "Check the `id` in the HTML matches the `querySelector` exactly (`#menu-button`, `#mobile-menu`), the `<script>` is just before `</body>`, and the Console (F12) shows no errors." |
| Menu stays open after widening the screen | "Add `md:hidden` to the menu `<ul>` as well as `hidden`. The script only removes `hidden`." |
| "It looks fine when I make my window small" | "A laptop window stops shrinking at about 500px. Turn on device mode (Ctrl+Shift+M) and type 375." |
| Two classes of the same kind with no prefix, like `gap-8 gap-12` | "They fight, and you cannot rely on which wins. Prefix the larger one: `gap-8 md:gap-12`." |
| Breakpoints work in DevTools but not on their real phone | "Check the viewport meta tag is in `<head>`." |

---

## Up Next

Topic 5 - Tailwind Components & Dark Mode. The page now repeats the same long button and card classes over and over. Next, we turn them into reusable patterns and add a dark mode switch for late-night shoppers.
