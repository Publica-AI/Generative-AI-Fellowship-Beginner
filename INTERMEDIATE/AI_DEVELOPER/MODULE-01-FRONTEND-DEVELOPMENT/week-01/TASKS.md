# Week 1 - Tailwind: Task List
**Course:** Generative AI Fellowship - Intermediate AI Developer
**Module:** 1 of 4 - Frontend Development
**Week:** 1
**Focus:** Tailwind CSS (Topics 1-5)
**Total Tasks:** 11 (5 slide decks + 5 demos + 1 week demo)

---

## How to Use This File

Each topic has a slides task (`slides.md` + `slides-full.md`) and a demo task (`demo/demo-guide.md`, plus the finished `index.html` and a `README.md` directly in `demo/`). There are no notebooks.

**Setup this week: the Tailwind v4 Play CDN.** OjaAI is a plain `index.html` with one script tag, opened with Live Server like Beginner Module 3. No Node.js, npm or Vite: Week 1 is about styling only. Students keep a local `tailwind.js` copy for offline work. OjaAI moves to a Vite project in Week 2, Topic 1, together with React, which is also where the "always write complete class names" rule is taught (the CDN forgives string-joined class names; a real build does not).

Demos build one continuous project, the **OjaAI storefront** (landing page and product grid). Each topic starts from the previous topic's finished `index.html`, so a student who falls behind copies that file and carries on.

MCQs, micro-lessons, the module project and platform upload are handled at the Module 1 level, see MODULE-01-FRONTEND-DEVELOPMENT/TASKS.md.

Mark each task `[x]` when done.

---

## TOPIC TASKS

---

### [x] Task 1 - Create slides for *'Introduction to Tailwind CSS'* - Week 1, Topic 1

What utility-first CSS is and how it compares with the hand-written CSS from Beginner Module 3, why teams use Tailwind, switching it on with the Play CDN, keeping an offline copy, and why real projects use a build step. Scenario: starting the OjaAI storefront for a Lagos online marketplace.

---

### [x] Task 2 - Build demo for *'Introduction to Tailwind CSS'* - Week 1, Topic 1

Create `index.html` with the Play CDN, see Preflight remove browser defaults, style the first OjaAI headline and button one class at a time (comparing plain CSS with utilities), and save a local `tailwind.js` for offline use.

---

### [x] Task 3 - Create slides for *'Utility-First Styling - Layout & Spacing'* - Week 1, Topic 2

Flexbox and grid utilities, gap, padding, margin, width and max-width, and Tailwind's spacing scale. Scenario: laying out the OjaAI navbar, hero and product grid.

---

### [x] Task 4 - Build demo for *'Utility-First Styling - Layout & Spacing'* - Week 1, Topic 2

Build the OjaAI navbar, hero section and a product grid skeleton of six Nigerian products (Ankara fabric, Tecno phone, shea butter, garri, power bank, Indomie carton).

---

### [x] Task 5 - Create slides for *'Typography, Colors & Backgrounds'* - Week 1, Topic 3

Font size, weight and line height, the colour palette, a custom brand colour with `@theme`, gradients, borders, rounded corners and shadows. Scenario: giving OjaAI a recognisable brand.

---

### [x] Task 6 - Build demo for *'Typography, Colors & Backgrounds'* - Week 1, Topic 3

Add the OjaAI brand colour, style the hero with a gradient, and finish the product cards with names, ₦ prices, category badges and shadows.

---

### [x] Task 7 - Create slides for *'Responsive Design with Tailwind'* - Week 1, Topic 4

Mobile-first thinking, breakpoint prefixes (`sm:`, `md:`, `lg:`), responsive grids, and showing or hiding elements by screen size. Scenario: most Nigerian shoppers browse on phones, so OjaAI must work at 375px first.

---

### [x] Task 8 - Build demo for *'Responsive Design with Tailwind'* - Week 1, Topic 4

Make the product grid go from 1 to 2 to 4 columns, stack the hero on mobile, add a mobile menu button, and test in browser device mode at 375px.

---

### [x] Task 9 - Create slides for *'Tailwind Components & Dark Mode'* - Week 1, Topic 5

Reusable class patterns for buttons, cards and badges, when `@apply` helps and when it hurts, and the `dark:` variant with a class-based toggle. Scenario: a consistent OjaAI design that is easy on the eyes at night.

---

### [x] Task 10 - Build demo for *'Tailwind Components & Dark Mode'* - Week 1, Topic 5

Standardise OjaAI buttons and cards, add dark styles, and build a dark-mode toggle with DOM events and `localStorage` from Beginner Module 3 so the choice persists.

---

## WEEK-LEVEL TASKS

---

### [x] Task 11 - Build the Week 1 demo - *'Tailwind'*

A 60-75 minute combined demo that builds a new OjaAI page from scratch, the Seller Dashboard (stats cards, recent orders table, sidebar), using layout, , colour, responsiveness and dark mode together. Demo guide plus a typographyfinished code folder.

---

## Summary

| Task Type | Count | Status |
|-----------|-------|--------|
| Slide decks | 5 topics | 5 of 5 done (Topics 1-5, 2026-12-11) |
| Demo guides + finished code | 5 topics | 5 of 5 done (Topics 1-5, 2026-12-11; switched to Play CDN setup; finished pages rendered and screenshot-verified with Tailwind 4.3 from disk; demo before-states for Topics 2-4 verified by screenshot; Topic 4 checked at 375px, 700px and 1280px, mobile menu toggle tested; Topic 5 checked in light and dark mode, @layer override behaviour and localStorage persistence tested) |
| Week demo | 1 | Done (2026-12-11; OjaAI Seller Dashboard for Nkechi Fabrics; finished page screenshot-verified at 375px, 800px, 1100px and 1440px in light and dark mode; phone menu, dark mode toggle and shared theme with the storefront tested 2026-12-18) |

---

*Week 1 of Module 1, Generative AI Fellowship - Intermediate AI Developer*
