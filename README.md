# scytaloDocs

Official static documentation, Privacy Policy, and Child Safety Standards (CSAE) site for **Scytalo** (`com.aghiljose.scytalo`), hosted at **`https://scytalo.aghiljose.com`** via GitHub Pages.

## Routes
- `/` — Product landing page & Google Play link slot (`app/config/scytalo.ts`)
- `/docs` — User Guide & FAQ
- `/privacy` — Privacy Policy (Google Play Console URL)
- `/child-safety` — Child Safety Standards / CSAE Policy (Google Play Console URL)

## Local Development
```bash
npm install
npm run dev
```

## Verification & Static Build
```bash
npm run lint
npm run typecheck
npm run generate
```

Output is generated in `.output/public/` (includes `CNAME` and `.nojekyll`).

## Enabling the Google Play Link Later
Set `playStoreUrl` in `app/config/scytalo.ts`:
```ts
playStoreUrl: 'https://play.google.com/store/apps/details?id=com.aghiljose.scytalo'
```

## DNS & GitHub Pages Setup
1. Add a DNS record for `aghiljose.com`:
   - **Type:** `CNAME`
   - **Host / Name:** `scytalo`
   - **Value / Target:** `aghiljv.github.io`
   - **TTL:** `4 hrs` (or default)
2. Push this repository to `https://github.com/aghiljv/scytaloDocs` (public repo).
3. In GitHub **Settings → Pages**:
   - **Source:** `GitHub Actions`
   - **Custom domain:** `scytalo.aghiljose.com`
   - Enable **Enforce HTTPS** once DNS verification finishes.
