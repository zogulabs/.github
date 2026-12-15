# zogulabs/.github

Profili i organizatës (`profile/README.md`) dhe workflow-t e përbashkët të projekteve të Zogu Labs.

## Workflow-t e përbashkët

| Skedari | Çfarë bën |
|---|---|
| [`nextjs-ci.yml`](.github/workflows/nextjs-ci.yml) | `npm ci`, lint, tipet dhe testet (hapat që projekti nuk i ka kapërcehen); build-i me `build: true` |
| [`vercel-deploy.yml`](.github/workflows/vercel-deploy.yml) | Ngarkon kodin me Vercel CLI; Vercel-i e ndërton me variablat e veta (databaza, Blob…) dhe e publikon |

Kodi mbetet te organizata dhe Vercel-i nuk lexon GitHub-in: kështu projektet private të organizatës publikohen edhe me planin falas të Vercel-it.

### Projekt i ri

1. Te repo-ja: **Actions → New workflow → "Zogu Labs: Next.js CI dhe deploy në Vercel"**, ose kopjo [`workflow-templates/nextjs-vercel.yml`](workflow-templates/nextjs-vercel.yml) te `.github/workflows/ci.yml`.
2. Te Vercel-i: krijo projektin (pa e lidhur me Git) dhe lidh databazën, Blob-in dhe domain-in.
3. Te repo-ja, **Settings → Secrets and variables → Actions**:
   - **Secrets:** `VERCEL_TOKEN` (nga vercel.com/account/tokens)
   - **Variables:** `VERCEL_ORG_ID` dhe `VERCEL_PROJECT_ID` (te projekti në Vercel: **Settings → General**)

   Me planin falas të GitHub-it, repo-t private nuk lexojnë të fshehtat e organizatës, ndaj tokeni vendoset te çdo repo.
4. Hapat e build-it të projektit (p.sh. migrimet para `next build`) shkruhen te `vercel.json` i projektit, si `buildCommand`.

Deri sa të vendosen variablat, CI-ja punon dhe deploy-i thjesht kapërcehet.

### Rrjedha

```text
PR       → CI (lint, tipet, testet)
push main → CI → nëse kalon → deploy në Vercel → domain-i (CNAME te Cloudflare)
```

Projektet i thërrasin këto workflow me `@main`: një përmirësim këtu vlen menjëherë për të gjithë.
