---
name: add-portfolio-project
description: Use when adding, updating, reordering or featuring a project or case study on James's portfolio site, or when a project card or page is missing, unstyled or in the wrong position.
---

# Add a portfolio project

One file, `content/projects/<slug>.mdx`, creates the home card and the page.

1. **Get the facts.** Read the project's own repo: README, guide, code. If it is in the AI_Coding
   workspace, `Scripts/project-info.py <name>` finds it. Ask James for anything about their role or
   results that the repo doesn't show.
2. **Read two existing files** in `content/projects/` for tone and structure.
3. **Frontmatter.** Types are in `lib/mdx.ts`. `slug` must equal the filename. `order` sets the
   position, and duplicates sort unpredictably, so check the others. Leave out links that don't exist.
   `contribution` says what James personally did.
4. **Theme.** All nine keys, with a palette no other project uses. `accentText` must be readable on
   `accent`, and `muted` on `bg`. `display` and `mono` must use font variables that already exist in
   `app/layout.tsx`.
5. **Body.** Use `Highlights`, `Diagram`, `Figure`, `Callout`, `VideoEmbed`. Images go in
   `public/projects/<slug>/`. Caption an illustration as an illustration, not a screenshot.
6. **Check.** `npm run lint && npm run build`, then look at the home card and the page on desktop and
   mobile widths.

If the project belongs in the bio or experience too, update `content/site.ts`.
