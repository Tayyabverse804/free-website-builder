# Free Website Builder — an open-source agent skill

A skill that teaches an AI agent to **build and publish complete websites
for free**: intake → free stack & hosting choice → build → SEO → deploy →
live verification → handoff.

No paid hosting, no paid domain, no paid tools — unless the user explicitly
agrees after being told the price.

## What's inside

```
SKILL.md                          the skill itself (workflow + rules)
references/
  hosting-options.md              free hosts & building blocks compared
  seo-checklist.md                titles, meta, local SEO, Search Console
  pre-launch-checklist.md         verify the LIVE site before saying "done"
templates/
  one-page-business/index.html    ready one-page business site template
```

## Install

Copy this folder into your agent's skills directory, for example:

- **Claude Code:** `~/.claude/skills/free-website-builder/`
- **Muse / other agents:** wherever your agent loads `SKILL.md` skills from

Then ask your agent things like:

- "Build a free website for my bakery in Lahore"
- "Make me a portfolio site, no paid hosting"
- "Put my coaching academy online for free"

The agent will follow the skill: ask the six intake questions (only the
missing ones), pick a free host (Netlify / Vercel / GitHub Pages /
WordPress.com / Blogger), build mobile-first, deploy, and **verify the
live URL** before reporting back.

## Principles

- **Free first** — paid options only with explicit, priced consent
- **Verify live** — a site is done when its public URL checks out
- **Mobile-first** — most visitors are on phones
- **User owns everything** — accounts and credentials stay with the user

## License

MIT — see `LICENSE`. Use it, fork it, improve it.

## Contributing

Issues and pull requests welcome: better free-host notes, more templates
(portfolio, blog, restaurant), and translations.
