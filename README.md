# mqtt-insight.advenoh.pe.kr

Landing site and documentation for [mqtt-insight](https://github.com/kenshin579/mqtt-insight) — an open-source MQTT desktop client for IoT and embedded debugging.

**Live site:** https://mqtt-insight.advenoh.pe.kr

## Stack

- [Next.js](https://nextjs.org/) (App Router) with `output: 'export'` — fully static site
- TypeScript, Tailwind CSS (utilities only) + custom design tokens (`styles/`)
- [next-themes](https://github.com/pacocoursey/next-themes) for dark/light mode
- Markdown-driven docs pipeline (gray-matter + remark/rehype), tested with vitest
- Deployed as [Cloudflare Workers](https://developers.cloudflare.com/workers/static-assets/) static assets

## Development

```bash
npm install
npm run dev      # http://localhost:3000
npm run build    # next build → out/
npm run check    # tsc --noEmit
npm test         # vitest (markdown docs pipeline)
```

## Routes & i18n

| Route | Content |
|---|---|
| `/` | Landing page (English, default) |
| `/ko/` | Landing page (Korean) |
| `/docs/` | User manual (English) |
| `/ko/docs/` | User manual (Korean) |

- Visitors with a Korean OS locale are redirected to `/ko/` once; an explicit EN/KO toggle choice is remembered in `localStorage`.
- Landing UI copy lives in typed dictionaries (`lib/i18n/en.ts` is the source of truth; `lib/i18n/ko.ts` must match its shape — a mismatch is a compile error).

## Docs content

Manual pages are generated at build time from `content/docs/{en,ko}/NN-slug.md`:

- Frontmatter requires `title` (TOC label) and `slug` (anchor id, `[a-z0-9-]+`).
- The numeric filename prefix defines TOC order.
- The build **fails** if the en/ko file sets differ, if slugs are duplicated, or if frontmatter is incomplete — add/remove docs in both languages at once.
- Screenshots live in `public/screenshots/` and are referenced as `![...](/screenshots/xxx.png)`.
- Raw HTML in markdown is silently stripped during conversion — don't use it.

## Deployment

Every push to `main` runs `.github/workflows/deploy.yml`: it builds with Node 22 (`npm ci --legacy-peer-deps`, `npm run build`) and `cloudflare/wrangler-action` uploads `out/` as Workers static assets using `wrangler.jsonc` (unknown paths serve `out/404.html`).

- Host: the `routes` entry in `wrangler.jsonc` (`mqtt-insight.advenoh.pe.kr/*`). The DNS record is managed by external-dns in `kenshin579/charts` and must be proxied for the route to receive requests.
- GitHub secrets: `CLOUDFLARE_API_TOKEN`, `CLOUDFLARE_ACCOUNT_ID`.
- Google Analytics is enabled when `NEXT_PUBLIC_GA_ID` is set at build time. `deploy.yml` does not set it today, so GA is off in production.

## Related

- App repository: [kenshin579/mqtt-insight](https://github.com/kenshin579/mqtt-insight)

## License

[MIT](https://github.com/kenshin579/mqtt-insight/blob/main/LICENSE) — same as the mqtt-insight app.
