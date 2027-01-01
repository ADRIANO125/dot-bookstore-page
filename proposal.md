# Dot Bookstore: Website Overhaul Proposal

**Author:** Abdulrahman Kadri Ramadan · **Group 2** · **January 1, 2027**  
**Live Audited URL:** https://adriano125.github.io/dot-bookstore-page/

---

## 1. Today’s site

Today’s Dot Bookstore homepage (`index.html`) is a hand-edited static HTML and CSS page hosted on GitHub Pages. It displays a basic header, a short welcome section, and three hardcoded book cards laid out with Flexbox, with no search bar, no dynamic catalogue, and no "Notify me" form.

From auditing the live page, three clear issues stand out:
1. **Low text contrast (Accessibility):** The `.subtitle` paragraph in `index.html` uses light grey (`#999999`) on a white background (`#ffffff`), falling below the WCAG 4.5:1 contrast target and making it hard to read on mobile screens.
2. **Missing search metadata (SEO):** The `<head>` section of `index.html` has no `<meta name="description">`, so search engines cannot show a proper summary snippet.
3. **No dynamic features or interactivity:** Book availability is typed by hand in HTML, and out-of-stock books like *The Map of Quiet Streets* have no working "Notify me" form or catalogue search.

---

## 2. Lighthouse audit

| Category | Score | Top Finding | Fix |
| :--- | :---: | :--- | :--- |
| **Performance** | 100 | Currently fast (static text only), but lacks image optimization/lazy loading for upcoming book covers. | Keep CSS lightweight, serve compressed WebP book covers, and add `loading="lazy"` as the catalogue grows. |
| **Accessibility** | 87 | `.subtitle` in `index.html` (`#999999` on `#ffffff`) fails WCAG color-contrast ratios. | Darken `.subtitle` text color to `#555555` (and ensure future book covers include descriptive `alt` text). |
| **Best Practices** | 96 | Missing site icon (`favicon.ico` 404 in browser requests) and basic response polish. | Add an explicit `<link rel="icon">` in `index.html` and keep all assets served over HTTPS. |
| **SEO** | 90 | Document does not have a `<meta name="description">` in `index.html`. | Add `<meta name="description" content="Dot Bookstore — browse our curated catalogue and join restock alerts.">`. |

![Lighthouse scores](images/lighthouse-before.png)

---

## 3. Goals

1. **Reach Accessibility 95+ and SEO 100 on Mobile** in Lighthouse by fixing color contrast, semantic landmarks, and `<meta name="description">`.
2. **Maintain Performance 90+ on Mobile** (Largest Contentful Paint under 2.5 s) even after adding real book cover images and catalogue search.
3. **Capture 100% of out-of-stock leads reliably** with a working "Notify me" `POST` endpoint returning `201 Created` in under 300 ms.

---

## 4. Proposed site

We recommend a **hybrid architecture**: keep informational pages (Home and About) as fast static pages, while upgrading the **searchable book catalogue** and the **"Notify me" lead capture workflow** to a **full-stack web application**. Static HTML works great for content that rarely changes, whereas searching live inventory and saving visitor restock requests require a backend API and a database so staff no longer edit HTML by hand.

---

## 5. Tools

* **Front End:** Semantic HTML5, responsive CSS3 (Flexbox), and vanilla JavaScript (`fetch()`).
* **Back End API:** Node.js (Express) or Python (FastAPI) exposing REST endpoints (`GET /api/books`, `POST /api/leads`, `PATCH /api/leads/:id`).
* **Database:** PostgreSQL to store `books` (with stock status) and `leads` (visitor restock requests).
* **Hosting & Workflow:** GitHub Pages for the static front end, a cloud host for the API/database, and GitHub for version control.

---

## 6. Plan

* **Phase 1 — Static & Accessibility Fixes:** Fix Lighthouse issues in `index.html` (contrast, `<meta name="description">`, favicon, and semantic structure) and add a responsive About page.
* **Phase 2 — Searchable Book Catalogue:** Build the `books` database table and `GET /api/books` endpoint, then connect a live search/filter bar on the front end.
* **Phase 3 — "Notify me" Lead Capture:** Add the `POST /api/leads` endpoint and front-end form validation so visitors can subscribe to restock alerts and sales staff can track leads.

---

## 7. How we work

All changes happen on short-lived feature branches created from an up-to-date `main` (such as `docs/overhaul-proposal` or `feat/catalogue-search`), never directly on `main`. When a task is ready, the developer pushes the branch and opens a **Pull Request (PR)** on GitHub. A reviewer checks the diff, leaves inline comments for any fixes, and approves once checks pass before merging into `main` so no one’s work is overwritten.

---

## 8. Risks

1. **Performance drop from unoptimized book cover images:** Adding large images could push Mobile Performance below 90. *Mitigation:* Resize and compress covers to WebP, set explicit `width`/`height` attributes, and re-run Lighthouse before merging.
2. **Spam or invalid emails on the "Notify me" form:** Public `POST` forms can receive junk submissions. *Mitigation:* Enforce client-side and server-side email validation (`400 Bad Request` on invalid input) and add basic rate limiting on the API.

---

## Part A answers

### 1. Static site vs. Full-stack web app
A **static site** (HTML and CSS on GitHub Pages) fits Dot Bookstore’s **About page** because store hours, location, and story rarely change and load fastest as plain files. However, a **full-stack web app** (front end, API, and database) is required for both the **searchable catalogue** and the **"Notify me" form**. A static site has no database to query live book availability or filter titles dynamically, and it cannot securely receive and store visitor emails on a server. Splitting them—or serving static pages alongside a lightweight API—gives us speed where content is fixed and real data handling where users interact.

### 2. Three most important Lighthouse problems from the old site
First, **Performance 38 (LCP 7.8 s from a 2.4 MB hero photo)** hurts mobile shoppers on slower connections, causing them to leave before the page even finishes loading; I would compress and resize the hero image to WebP under 150 KB and preload it. Second, **Best Practices 75 (`http://` instead of `https://`)** puts every visitor’s connection at risk of interception and browser warnings, which we fix by enforcing HTTPS and HSTS. Third, **Accessibility 72 (light grey text on white and missing `alt` text)** excludes visually impaired users and screen-reader visitors; I would darken the text to meet WCAG 4.5:1 contrast and add descriptive `alt` attributes to every book cover.

### 3. Build order and Git/GitHub workflow
The team should build the **responsive static layout and accessibility/HTTPS fixes first** so every device gets a fast, readable foundation, **the searchable book catalogue API second** so customers can browse live inventory, and **the "Notify me" form and lead API third** because it depends on knowing which books are out of stock. To collaborate without losing work, each developer creates a separate branch from `main` (e.g., `feat/search-catalogue`), commits small logical changes, and opens a Pull Request on GitHub. Teammates review the PR line-by-line, request any needed fixes on the same branch, and only merge into `main` once the review passes.
