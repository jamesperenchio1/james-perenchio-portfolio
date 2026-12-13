# James's portfolio site: agent guide

Next.js App Router, React 19, MDX, Tailwind. Pushing to `main` deploys to production.

| Change | Where |
|---|---|
| Case studies | `content/projects/<slug>.mdx`. Home cards and pages are generated from these |
| Bio, experience, certificates, contact | `content/site.ts` |
| Frontmatter types | `lib/mdx.ts` |
| Components usable in MDX | `mdx-components.tsx`, `components/mdx/` |
| Fonts | `app/layout.tsx`, as CSS variables |
| "Ask about my work" assistant | `app/api/assistant/`. Needs `GEMINI_API_KEY`, and the site works without it |

## Rules

- This is a public CV. Only state facts James has given or that the project's own repo shows. Never
  invent metrics, clients or results.
- Project pages use their own palette and ignore the light/dark toggle.
- Respect `prefers-reduced-motion` in anything animated.
- There are no tests. Check with `npm run lint` and `npm run build`, then look at the page.

Setup and the component list are in `README.md`.
