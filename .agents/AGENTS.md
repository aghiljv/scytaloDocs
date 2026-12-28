# scytaloDocs — Agent Conventions

- Stack: Nuxt 4 (static SSG via `nuxt generate`), Tailwind CSS v4 (`@tailwindcss/vite`), ESLint (`@nuxt/eslint`), TypeScript.
- Privacy-first rule: **Never** add analytics, cookies, tracking pixels, external font CDNs, or third-party scripts.
- Custom domain: `public/CNAME` must stay `scytalo.aghiljose.com` and `public/.nojekyll` must remain present.
- Central config: Keep app ID, URLs, email, and `playStoreUrl` in `app/config/scytalo.ts`.
- Commands: `npm run lint`, `npm run typecheck`, `npm run generate`.
- Git hygiene: Never commit or force-push directly to `main`; use feature branches and PRs.
