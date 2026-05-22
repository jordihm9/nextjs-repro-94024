# Next.js reproduction — issue #94024

Minimal reproduction for:
**[Route handler (route.ts) with static folder name next to [slug] inside nested route groups is matched as slug — regression 16.1.7 → 16.2.0](https://github.com/vercel/next.js/issues/94024)**

## Route structure

```
app/
├── layout.tsx
└── (store-lang)/
    └── [store]/
        └── [lang]/
            └── (listing)/
                └── c/
                    ├── [slug]/
                    │   └── page.tsx        ← export const dynamic = "force-static"
                    └── sitemap.xml/
                        └── route.ts        ← export const dynamic = "force-static"
```

## Expected behavior

`GET /en/en/c/sitemap.xml` is handled by `sitemap.xml/route.ts` and returns:

```
store=en lang=en
```

## Actual behavior (Next.js 16.2.0 → 16.2.6)

**With `dynamic = "force-static"` (this repo):** build fails on Vercel with:

```
Error: Invariant: failed to find source route /[store]/[lang]/c/sitemap.xml for prerender /[store]/[lang]/c/sitemap.xml
```

**With `dynamic = "auto"`:** build succeeds locally but `sitemap.xml` is not registered in the app output map. At runtime the request is matched against `[store]/[lang]/c/[slug]` instead, and params arrive URL-encoded:

```
[ '%5Bstore%5D', '%5Blang%5D', '%5Bslug%5D' ]
```

## Workaround

Renaming `sitemap.xml/` to any other name (e.g. `sitemap-collections.xml/`) fixes both symptoms, suggesting `sitemap.xml` triggers a special path resolution case when nested under dynamic segments with a sibling `[slug]` route.

## Environment

- **Next.js:** `16.2.6` (regression introduced in `16.2.0`; `16.1.7` works correctly)
- **React:** `19.2.6`
- **Node:** `>=22`
- **Package manager:** `pnpm 11.1.3`
- **Deployed on Vercel** with Turbopack — does **not** reproduce with local `next build` (race condition in parallel prerendering)

## Steps to reproduce

### Local (does NOT reproduce — included for reference)

```bash
pnpm install
pnpm build
```

### Vercel (reproduces consistently)

1. Fork / push this repo to a public GitHub repository
2. Import the project in Vercel
3. Deploy — the build will fail with the invariant error above

## Notes

- The bug only appears consistently on Vercel's build infrastructure (3 parallel workers). Local `next build` is single-threaded / fewer workers and succeeds.
- Downgrading to `next@16.1.7` resolves the issue.
- The `next.config.ts` mirrors the relevant settings from the private production project (`staticGenerationRetryCount: 10`, `reactCompiler: true`, `staticPageGenerationTimeout: 600`, etc.) without internal dependencies.
