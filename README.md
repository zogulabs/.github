# zogulabs/.github

Profili i organizatës (`profile/README.md`) dhe workflow-t e përbashkët të projekteve të Zogu Labs.

## Workflow-t e përbashkët

| Skedari | Çfarë bën |
|---|---|
| [`nextjs-ci.yml`](.github/workflows/nextjs-ci.yml) | `npm ci`, lint, tipet dhe testet (hapat që projekti nuk i ka kapërcehen); build-i me `build: true` |
| [`vercel-deploy.yml`](.github/workflows/vercel-deploy.yml) | Ngarkon kodin me Vercel CLI; Vercel-i e ndërton me variablat e veta (databaza, Blob…) dhe e publikon |

Kodi mbetet te organizata dhe Vercel-i nuk lexon GitHub-in: kështu projektet private të organizatës publikohen edhe me planin falas të Vercel-it.

### Projekt i ri (gjithçka nga web-i)

1. Te repo-ja: **Actions → New workflow → "Zogu Labs: Next.js CI dhe deploy në Vercel"**, ose kopjo [`workflow-templates/nextjs-vercel.yml`](workflow-templates/nextjs-vercel.yml) te `.github/workflows/ci.yml`.
2. Krijo një token te **vercel.com/account/tokens** dhe vendose te repo-ja: **Settings → Secrets and variables → Actions → New repository secret**, me emrin `VERCEL_TOKEN`. Është i vetmi cilësim.
   Me planin falas të GitHub-it, repo-t private nuk lexojnë të fshehtat e organizatës, ndaj tokeni vendoset te çdo repo.
3. Push-i i parë te `main` krijon projektin në Vercel, me emrin e repo-s.
4. Te Vercel-i lidh databazën, Blob-in, variablat dhe domain-in, pastaj **Redeploy**.
5. Hapat e build-it të projektit (p.sh. migrimet para `next build`) shkruhen te `vercel.json` i projektit, si `buildCommand`.

Pa tokenin, CI-ja punon dhe deploy-i thjesht kapërcehet.

### Rrjedha

```text
PR       → CI (lint, tipet, testet)
push main → CI → nëse kalon → deploy në Vercel → domain-i (CNAME te Cloudflare)
```

Projektet i thërrasin këto workflow me `@main`: një përmirësim këtu vlen menjëherë për të gjithë.
