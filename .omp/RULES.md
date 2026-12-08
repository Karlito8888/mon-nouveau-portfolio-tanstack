# Mon-Portfolio (Grimoire): hard requirements

- Every piece of copy lives in `src/site.ts`: edit copy there, never in a page.
- The concept footer ("Grimoire is a fictional studio", "Built with Astro by" `BUILDER`, link to
  `/credits`) and the `/credits` page stay: the models are CC BY 4.0 and the backgrounds and
  concept are MIT, both require attribution. Copy is English only.
- No backend, no cookies, no analytics; the one `localStorage` key is `musicConsent`.
- `prefers-reduced-motion: reduce` means no scene, no menu rotation, no fireflies, no reveal.
- `DOT_PX` in `firefly-scene.ts` is the only point-size knob. Mobile (< 768 px) draws 60 % of
  the points at pixel ratio 1; desktop caps the ratio at 1.5.
- Never add `@types/bun` (it breaks `astro check`); TypeScript stays on 6 (`@astrojs/check`
  refuses 7). `bun.lock` is the one lockfile; dev and preview run on port 4340.
- The gate is `vp run gate` (`astro check && vp check && astro build`); `.astro` files are
  covered by `astro check` only. `astro preview` serves `dist/`: rebuild before re-testing.
- Two deploy targets, each with its own Cloudflare account, token and account id: Worker
  `grimoire` (`charmaweb11@gmail.com`, `CLOUDFLARE_API_TOKEN`) and `grimoire-charlesbourgault`
  (`cb.dweb49@gmail.com`, `CHARLESBOURGAULT_CLOUDFLARE_API_TOKEN`). Never cross them.
