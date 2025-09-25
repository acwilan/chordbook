# Repository Guidelines

ChordBook is an Astro-powered static site. Source assets live in `src`, compiled files publish to `dist`, and shared scripts sit under `scripts`. Treat generated artifacts (`dist`, fetched song bundles) as disposable.

## Project Structure & Module Organization
- `src/pages` holds Astro routes; language-specific routes live in `src/pages/en` while shared layouts sit in `src/layouts`.
- UI primitives and interactive islands belong in `src/components`; scoped styles live beside components or in `src/styles`.
- Song metadata is authored in `src/content/songs/*.lang.md`; matching PDF charts live in `public/charts`.
- Utility logic and helpers are under `src/utils`; Vitest specs sit next to them as `*.test.ts`.
- Release helpers (`fetch-content.sh`, `postbuild-sitemap.cjs`) live in `scripts/` and assume execution from the repo root.

## Build, Test, and Development Commands
- `npm install` resolves Node 20-compatible dependencies.
- `npm run dev` starts the Astro dev server at http://localhost:4321.
- `npm run build` performs a production build and triggers sitemap post-processing.
- `npm run preview` serves the built output for final checks.
- `npm test` runs the Vitest suite once; `npm run test:watch` keeps the runner active during development.
- `npm run content:fetch` downloads the external song bundle; pair with `npm run content:clean` before committing.

## Coding Style & Naming Conventions
- Use TypeScript and Astro components with explicit named exports; prefer `const` and arrow functions for utilities.
- Follow the repository’s two-space indentation and keep imports ordered by module path.
- Name Astro components in `PascalCase.astro`; Markdown content uses kebab-case slugs plus locale suffix (e.g. `mi-cancion.es.md`).
- Apply Tailwind utility classes for styling; keep bespoke CSS in `src/styles/*.css`.

## Testing Guidelines
- Write Vitest specs alongside the code in the same directory using the `*.test.ts` pattern.
- Target user-visible logic (i18n resolution, SEO helpers, PDF path builder); mock DOM APIs with the provided `vitest.setup.ts`.
- Run `npm test` before pushing; add focused `describe` blocks with descriptive titles.

## Commit & Pull Request Guidelines
- Use Conventional Commits (`feat:`, `fix:`, `chore:`) to align with automated release tooling.
- Keep commits scoped and narrative; reference issue numbers in the commit body when helpful.
- Pull requests should summarize intent, list testing evidence (commands run, screenshots for UI), and call out content bundle changes.
- Ensure CI passes and regenerate the changelog via `npm run release` when preparing tagged releases.
