# Development

## Stack

- Next.js 12 (pages router), React 17, TypeScript, built as a static site with `next export` (output in `out/`).
- three.js 0.184 for the home page's 3D scene: the `<office-scene>` web component in `lib/office-scene.js`, client-side only. The painting on its wall comes from `lib/shan-shui.js`. See [office-scene.md](office-scene.md).
- CSS design system in `styles/globals.css`: color tokens per theme on `:root` and `[data-theme="dark"]`, keyframes, and responsive breakpoints at 1020px and 860px.
- Firebase Hosting (project `ghweb-f209d`) and Firebase Analytics.

## Commands

```bash
npm install
npm run dev        # dev server on localhost:3000
npm run typecheck  # tsc --noEmit
npm run build      # production build + static export to out/
```

## Content

All copy lives in [`data/content.ts`](../data/content.ts): intro, nav, door cards, jobs, projects, awards, papers, coursework, skills and footer links.

- **Interests photos**: images go in `public/photos/` and are listed in `INTEREST_PHOTOS`. `INTERESTS` chips render below the album when the list isn't empty.
- **Resume**: the Google Drive link is in `components/Header.tsx`.
- **`/writing`** redirects to `/projects`, so old links keep working.

## Analytics

The Firebase web config in `config/firebase.ts` is committed; it identifies the app and grants no access. Each value can be overridden with a `NEXT_PUBLIC_FIREBASE_*` environment variable at build time. The deploy workflow passes these from repo secrets.

## Deploy

- Pushing to `main` builds and deploys to the live site through GitHub Actions ([`.github/workflows/deploy.yml`](../.github/workflows/deploy.yml)).
- Pull requests get a Firebase preview channel ([`.github/workflows/firebase-hosting-pull-request.yml`](../.github/workflows/firebase-hosting-pull-request.yml)).
- Both need the `FIREBASE_SERVICE_ACCOUNT_GHWEB_F209D` repo secret, provisioned with `firebase init hosting:github`.
- `firebase.json` serves `out/` and sends `X-Robots-Tag: noindex, nofollow` on every path.
