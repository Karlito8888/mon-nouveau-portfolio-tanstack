# Grimoire

The folder and the GitHub repository keep their historical names (`Mon-Portfolio`).

## Commands

- `vp run gate` runs `astro check && vp check && astro build`; run it before every commit. `vp check` formats with Oxfmt and lints with Oxlint from `vite.config.ts`; `.astro` files are covered by `astro check` only.
- `vp run dev` and `vp run preview` serve on port 4340.
- `astro preview` daemonizes (`astro preview stop` ends it) and serves `dist/`: rebuild before re-testing.
- Deploy: a push to `main` runs `.github/workflows/deploy.yml`: the gate, `wrangler deploy` (Worker `grimoire`, `grimoire.charmaweb.com`), then the charlesbourgault build.
  - First deploy: secret `CLOUDFLARE_API_TOKEN` (the same token as CharmaWeb, `charmaweb-setup-deploy`), variable `CLOUDFLARE_ACCOUNT_ID`.
  - Then `SITE_DOMAIN=charlesbourgault.com vp run build` and `wrangler deploy --env charlesbourgault`.
  - That deploy uses secret `CHARLESBOURGAULT_CLOUDFLARE_API_TOKEN` and variable `CHARLESBOURGAULT_CLOUDFLARE_ACCOUNT_ID`.

## Gotchas

- `site` in `astro.config.mjs` follows `SITE_DOMAIN` and feeds `SITE.url` and `BUILDER` (`src/site.ts`): the canonical, `robots.txt` and every "built by" credit follow the host.
- `build.format: "file"` leaves `.html` in `Astro.url.pathname`: `Base.astro` strips it (`path`) before the home test and the canonical.
- `<ClientRouter>` keeps the ambient sound alive across navigation: `src/scripts/main.ts` starts one scene per `astro:page-load`, disposes it on `astro:before-swap` and wires the sound toggle once.
- The circular menu is pure CSS: `--n` items, `--i` index, `--r` radius per breakpoint, counter-rotated links.
- The point clouds in `src/assets/points/*.bin` are area-weighted surface samples of the CC BY models kept in git at `d13cf53:public/models/*.glb`.
  - Format: int16 xyz in [-1, 1]; wizard 10,000 points, hat 3,000, staff 3,000.
  - Method: read the models with `@gltf-transform/cli`'s core; drop triangles with max y ≤ 0.5 for the wizard (removes its pedestal); centre and scale the points to a half-extent of 1.
  - To regenerate, restore that commit's `node_modules` and follow this method.
- `src/site.ts` also holds the verbatim CodeBucks MIT licence shown on `/credits`.
