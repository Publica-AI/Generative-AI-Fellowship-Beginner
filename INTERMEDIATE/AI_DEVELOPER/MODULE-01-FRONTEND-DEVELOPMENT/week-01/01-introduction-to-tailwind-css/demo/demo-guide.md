# Demo Guide - Introduction to Tailwind CSS
**Module 1, Topic 1 | Estimated duration: 35-45 minutes**

---

## What This Demo Teaches

- Creating the OjaAI project as a plain HTML file with the Tailwind v4 Play CDN
- **Why headings lose their default size the moment Tailwind loads** (Preflight)
- Styling the first OjaAI elements with utility classes, one class at a time
- Comparing the same button written in plain CSS and in Tailwind
- Saving a local copy of Tailwind so the page works without internet
- Looking up classes with the Tailwind docs and DevTools

---

## Setup - Before the Demo Starts

1. VS Code open on an empty course folder (e.g. `ai-developer/`), with the Live Server extension installed (students have it from Beginner Module 3)
2. A browser with DevTools available (F12)
3. A working internet connection for Part 2, and the CDN address saved somewhere easy to copy: `https://cdn.jsdelivr.net/npm/@tailwindcss/browser@4`
4. This topic's `demo/index.html` open in a second window, so you can compare if something goes wrong

> **Instructor note:** no Node.js, npm or Vite this week. The Play CDN keeps Week 1 focused on styling only. OjaAI moves to a Vite project in Week 2, Topic 1, together with React.

---

## Demo Steps

### Part 1 - Create the Project and See the Browser Defaults (5 min)

1. Create a folder `ojaai` inside the course folder and open it in VS Code
2. Create `index.html`, type `!` and press Tab to generate the HTML skeleton
3. Change the title, and add plain, unstyled content inside `<body>`:

```html
<title>OjaAI - Shop Smarter in Lagos</title>
```
```html
<main>
  <h1>OjaAI</h1>
  <p>Shop smarter, from Balogun Market to your doorstep.</p>
</main>
```

4. Right-click the file and choose **Open with Live Server**

**The browser shows a big, bold, serif heading and a normal paragraph.**

> "No CSS at all, yet the heading is big and bold. Why? The browser has its own default styles. Remember this, because in a minute something surprising happens to that heading."

---

### Part 2 - Switch On Tailwind With One Line (5 min)

**Add this line inside `<head>`, below the title:**
```html
<script src="https://cdn.jsdelivr.net/npm/@tailwindcss/browser@4"></script>
```

**Before saving, ask students to predict:** "We have not added a single class yet. What will the page look like when Tailwind loads?"

**Save. The heading is now the same size as the paragraph, not bold, and the font has changed.**

> "Tailwind starts by removing the browser's default styles. This reset is called Preflight. Headings are no longer big, lists lose their bullets, and buttons lose their borders. Why? So that nothing on the page has a style you did not choose. From now on, every style is one you added on purpose."

> "That one script tag is the whole setup. No installs, no config file. The `@4` in the address means Tailwind version 4. Many older tutorials teach version 3, so if something you find online looks different, check the version."

---

### Part 3 - Style the Headline, One Class at a Time (8 min)

Add classes **one at a time**, saving after each one, so students see every change:

1. `<h1 class="text-4xl">`: big again
2. `<h1 class="text-4xl font-bold">`: bold
3. `<h1 class="text-4xl font-bold text-green-700">`: OjaAI green

> "Read it out loud: text 4xl, font bold, text green 700. You can guess what each class does without opening a CSS file. That is the whole idea."

Now the tagline and the wrapper:
```html
<main class="max-w-3xl mx-auto p-8">
  <h1 class="text-4xl font-bold text-green-700">OjaAI</h1>
  <p class="mt-2 text-lg text-gray-600">
    Shop smarter, from Balogun Market to your doorstep.
  </p>
</main>
```

> "`max-w-3xl` limits the width, `mx-auto` centres it, and `p-8` adds padding. 8 units of 4 pixels is 32 pixels. We cover layout properly in Topic 2."

**Quick check:** ask the class, "What does `mt-2` add, and how big is it?" (Margin on top, 8px.)

---

### Part 4 - The Same Button, Two Ways (8 min)

> "Let's add a Start Shopping button. First, the way you did it in Module 3."

**Add to `index.html`, below the tagline:**
```html
<button class="start-button">Start Shopping</button>
```

**Add a `<style>` block inside `<head>`, below the script tag:**
```html
<style>
  .start-button {
    margin-top: 1.5rem;
    background-color: #16a34a;
    color: white;
    padding: 0.5rem 1rem;
    border-radius: 0.5rem;
    font-weight: 600;
  }
  .start-button:hover {
    background-color: #15803d;
  }
</style>
```

Save and hover over the button. It works.

> "Count what that took: a class name we had to invent, and eleven lines of CSS somewhere else in the file. Now watch the Tailwind version."

**Delete the whole `<style>` block**, and change the button to:
```html
<button class="mt-6 bg-green-600 text-white px-4 py-2 rounded-lg font-semibold hover:bg-green-700">
  Start Shopping
</button>
```

Save and hover again. The button looks and behaves the same.

> "Same button. No CSS. No name to invent. And look at `hover:bg-green-700`: inline styles can never do hover effects, but Tailwind can."

---

### Part 5 - Work Offline With a Local Copy (5 min)

> "The CDN downloads Tailwind every time the page loads. What happens if the network drops?"

**Show the problem:** turn off Wi-Fi (or disconnect data), then hard-reload the page (CTRL+SHIFT+R). The styling disappears.

**Reconnect, then save a local copy:**
1. Open `https://cdn.jsdelivr.net/npm/@tailwindcss/browser@4` in a new browser tab. It shows a wall of code; that is expected
2. Press CTRL+S and save it into the `ojaai` folder as `tailwind.js`
3. Change the script tag in `index.html` to:
```html
<script src="tailwind.js"></script>
```

**Disconnect again and reload.** The page stays fully styled.

> "Same Tailwind, same classes, no data needed. Everyone should have `tailwind.js` in their folder before they leave today."

---

### Part 6 - Look Things Up (4 min)

1. Open tailwindcss.com/docs and search "letter spacing" to show the `tracking-*` classes
2. In the browser, inspect the button in DevTools: show its Tailwind classes and the CSS each one produces
3. Hover over a class in the Styles panel to connect it back to the CSS students already know

> "Nobody memorises every class. You learn the patterns, and you know where to look things up."

> "One last thing: this CDN builds your CSS live in the browser. It is perfect for learning, but real websites generate their CSS in advance with a build tool. That is exactly where we go in Week 2, with Vite and React."

---

## Common Student Issues to Watch For

| Issue | What to say |
|-------|-------------|
| Page shows a big serif heading and a grey default button after adding the script | "Tailwind did not load. Check the script tag is inside `<head>` and the address is typed exactly, or that your internet is on. The local `tailwind.js` copy fixes the internet problem for good." |
| `tailwind.js` copy does not work | "Check the file is in the same folder as `index.html`, is named exactly `tailwind.js` (not `tailwind.js.txt` or `index.global.js`), and the script tag says `src="tailwind.js"`." |
| "My heading lost its size, did I break something?" | "No, that is Preflight, Tailwind's reset. It removes browser defaults so you choose every style yourself. Add `text-4xl font-bold` and it comes back." |
| A class does nothing (e.g. `text-large`) | "That class does not exist. Search the docs or inspect the element in DevTools: a class with no CSS behind it is not a real class. The correct one here is `text-lg`." |
| A tutorial or AI answer says to run `npm install` or create `tailwind.config.js` | "That is a different setup (or the old Tailwind v3). This week we only use the script tag. We set up a proper project in Week 2." |
| Tailwind CSS IntelliSense gives no suggestions | "The extension may not detect Tailwind from a script tag. That is fine this week; use the docs. It works fully in the Week 2 Vite project." |
| Changes do not show in the browser | "Did you save? Live Server reloads on save. If you double-clicked the file instead, press F5 to refresh." |

---

## Up Next

Topic 2 - Utility-First Styling: Layout & Spacing. Starting from this exact file, we build the OjaAI navbar, hero section and product grid with flex, grid and spacing utilities.
