# The Oil Change — posts convention

This folder holds the site's blog posts ("The Oil Change"). Each post is a
**standalone HTML page** in this folder, and every published post is teased on
the blog index **`oil-change.html`**. Automation (the weekly blog-draft GitHub
Action, or an on-demand `@claude` request) follows the rules below and opens a
**pull request** — nothing publishes until you merge it.

## How to add a new post

1. **Create the page** `posts/<slug>.html`, where `<slug>` is short and
   hyphenated (e.g. `deload-weeks.html`). Copy **`posts/horsepower-101.html`** as
   the template and keep its structure:
   - Same `<head>` (stylesheet at `../assets/styles.css`, the SVG favicon).
   - Same `.site-header` nav and `.site-footer` — do not restyle them. Note the
     `../` prefix on every link because posts live one level down.
   - `<title>` ends with `| The Autobody Shop`.
   - A `<meta name="description">` of ~150 characters.
   - `.article-head` with a `← Back to The Oil Change` link, a `.tag-row`
     (one or two `.badge` topic chips — `badge-red`/`badge-amber`/`badge-cyan`/
     `badge-steel`), an `<h1>`, and `.article-meta` (byline + `N min read`).
   - Body copy inside `<article class="prose">`; use `.callout` and a closing
     `.refs` sources list.
   - Close with the `.cta-strip` and the standard footer.
   - Script tag `../assets/app.js` at the end.

2. **Add one teaser to the index.** In `oil-change.html`, insert a single
   `<article class="post">…</article>` block **immediately after the
   `<!-- POSTS:START -->` marker** (newest first). Match the existing entries: a
   `.date`, a `.badge` chip, an `<h3>` whose text links to the new page, a
   one-sentence `<p>`, and a `Read the full entry →` link. Do **not** remove or
   reorder the `POSTS:START` / `POSTS:END` markers.

3. **Open a PR** — never commit straight to `main`. Title it
   `Post: <human title>` and summarize the topic and sources.

## Voice & content rules (non-negotiable)

- **Keep the shop metaphor.** Frame training in automotive terms (engine =
  strength, fuel tank = endurance, horsepower = power, exterior/prehab =
  maintenance, tune-up = training block) the way `horsepower-101.html` does — but
  don't let the metaphor bury the science.
- **Educational, not medical advice.** No diagnosis, prescriptions, or "cure"
  claims. Keep the footer disclaimer intact.
- **Evidence-based.** Ground claims in established exercise science and include a
  `.refs` sources list. Don't invent citations — reference well-known, real work;
  if unsure, say the summary is simplified.
- **Audience:** climbers with no sports-science background. Plain language.
- **No pricing, product, or checkout changes** from a blog PR. Those are
  separate, review-gated changes (see repo `GUMROAD-SETUP.md`); leave the
  `GUMROAD_*` block in `assets/app.js` and the `legal/` pages untouched.
- Self-contained: no external scripts, fonts, or trackers; images (if any) go in
  `assets/` and are referenced relatively.

## Topic ideas (safe wheelhouse)

Antagonist/prehab for elbows and shoulders · deload weeks · grip types and pulley
load · hangboard basics · warming up the fingers · sleep and recovery · training
age vs. chronological age · max hangs vs. endless pull-ups · nutrition for
strength-to-weight · mobility for high-steps. Four of the current index teasers
(Building the engine, Reading your fuel gauge, Keep the exterior on, Manual vs
automatic) are still placeholders without pages — turning one of those into a
real `posts/` page is a good task, matching its existing title and badge.
