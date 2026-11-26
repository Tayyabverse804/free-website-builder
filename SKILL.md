---
name: free-website-builder
description: Build and publish complete, real websites for free — intake, stack and free-hosting choice, build, SEO, deploy and live verification. Use when a user asks to create a website, landing page, portfolio, business site or blog without paid hosting, a paid domain, or paid tools.
license: MIT
---

# Free Website Builder

Build a complete, working website for **zero cost** and prove it is live.
This skill covers the whole job: understanding what the user needs, picking
a free stack, building the site, deploying it on free hosting, and verifying
the live result.

## Ground rules

1. **Free first.** Never use a paid service, paid tier, or paid domain
   unless the user explicitly agrees after you state the price.
2. **Real content, real site.** No placeholder pages presented as finished.
   If the user has not given content yet, use clearly-marked draft content
   and say so.
3. **Mobile-first.** Most visitors are on phones. Every layout must work at
   360px width before it is tuned for desktop.
4. **Verify live.** A site is not "done" until its public URL has been
   opened and checked. Report the exact URL.
5. **Fast and light.** Plain HTML/CSS/JS beats a heavy framework for most
   small sites. No build step unless the project truly needs one.
6. **The user owns everything.** Accounts, repos and sites are created in
   the user's name, with their credentials entered by them — never ask for
   passwords in chat.

## Step 1 — Intake (ask only what is missing)

Collect these six things; skip any the user already answered:

1. **Purpose** — business, portfolio, blog, event, product, personal?
2. **Pages/sections** — Home, About, Services, Gallery, Contact…?
3. **Content** — business name, text, logo, photos (theirs, or free stock?)
4. **Style** — a site they like, colors, modern/classic/playful?
5. **Actions** — what should visitors do? Call, WhatsApp, fill a form,
   book, buy, just read?
6. **Name/address** — happy with a free subdomain (e.g. `name.netlify.app`)
   or do they already own a domain?

If the user says "just make something", pick sensible defaults (one-page
business site, their name, contact via WhatsApp/form) and state them.

## Step 2 — Choose the free stack

| Need | Free choice | Notes |
|---|---|---|
| Static site / landing page | **Netlify** or **Vercel** or **GitHub Pages** | Free HTTPS, free subdomain, drag-and-drop or git deploy |
| Blog / news site | **WordPress.com (free)** or **Blogger** | Free themes; Blogger allows full custom HTML themes |
| Site with a contact form | Static host + **FormSubmit** or **Google Forms** embed | No backend needed; submissions go to email |
| Portfolio | Static host + free stock images | Pexels/Unsplash (check license, no attribution needed) |
| Online store | Static catalog + WhatsApp ordering, or a free-tier platform | Full card checkout usually needs a paid processor account — say so honestly |
| Needs a database / logins | Free tiers: **Supabase** / **Firebase** | Only when the user really needs accounts or stored data |

Default recommendation for a first site: **single static site on Netlify**
(fastest deploy, free HTTPS, easy custom domain later).

Details: see `references/hosting-options.md`.

## Step 3 — Build

- Structure: semantic HTML (`header`, `main`, `section`, `footer`), one
  clear H1 per page, logical heading order.
- One CSS file (or inline for a single-file site), CSS variables for the
  color palette, no unused frameworks.
- Fonts: Google Fonts (free). Pick one display + one body font, max.
- Images: user's own first; otherwise free stock (Pexels/Unsplash).
  Compress, use descriptive `alt` text, lazy-load below-the-fold images.
- Every page must have: working navigation, a visible contact action,
  footer with business name and contact details.
- Contact actions that work for free: `tel:` links, WhatsApp `wa.me`
  links, FormSubmit/Google Forms, Google Maps embed.
- Accessibility basics: readable contrast, focus styles, labels on form
  fields, buttons that say what they do.

A ready one-page business template lives in
`templates/one-page-business/` — adapt it instead of starting from blank.

## Step 4 — SEO basics (always)

- Unique `<title>` per page: `Business Name – Service in City`.
- Meta description (150–160 chars, honest, with the main keyword).
- Open Graph tags so links look right when shared.
- Keywords in the H1, first paragraph, image alt text and file names.
- `sitemap.xml` and `robots.txt` for multi-page sites.
- Full checklist: `references/seo-checklist.md`.

## Step 5 — Deploy (free hosting)

- **Netlify:** drag the site folder onto netlify.com/drop, or connect the
  git repo. Site is live in under a minute on `*.netlify.app`.
- **Vercel:** import the repo/folder at vercel.com — live on `*.vercel.app`.
- **GitHub Pages:** push to a repo named `<user>.github.io` (or enable
  Pages on any repo) — live on `*.github.io`.
- **WordPress.com / Blogger:** build inside the platform; for Blogger a
  custom HTML theme can be pasted in Theme → Customize → Edit HTML.

The account sign-up and any verification steps belong to the user; guide
them click-by-click and never take their password.

## Step 6 — Verify before saying "done"

Run the full list in `references/pre-launch-checklist.md`. Minimum:

- [ ] Public URL opens and shows the real site (not a login/error page)
- [ ] Every page/section loads; no broken links
- [ ] Phone view looks right (narrow the browser or use device toolbar)
- [ ] Contact action tested (form submits, WhatsApp/call link opens)
- [ ] Title and description show correctly
- [ ] No lorem ipsum or TODO text left visible

## Step 7 — Handoff

Give the user, in one short message:

1. The live URL
2. What was built (pages/sections, in one line each)
3. Where it is hosted and under which account
4. How to get changes made ("tell me what to change") and what is still
   draft (content/photos they should replace)
5. Honest next steps: custom domain (~price/year), more pages, analytics

## Common pitfalls

- Presenting a local file or editor preview as if it were a live website.
- Choosing a stack that needs a credit card "for verification" without
  warning the user first.
- A beautiful desktop layout that breaks on phones.
- Forms that look fine but send nowhere — always test the submit path.
- Copying another site's text, photos or design assets. Match a *style*,
  write original content.
- Forgetting the favicon, footer and 404 basics on multi-page sites.
