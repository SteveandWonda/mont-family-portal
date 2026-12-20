# mont.family home page

The family home page at https://mont.family (Plane DGT-725), in the mont.family style guide (DGT-722): the bird logo, the wordmark with the bird in the full stop, and a tile for each household app.

- Static files only: `index.html`, `favicon.svg`, `fonts/` (Bricolage Grotesque and Inter, self-hosted, OFL; Fontsource 5.2.8). Nothing loads from outside.
- Served by the Cloudflare Pages project `mont-family-portal`, behind Cloudflare Access ("Family Only").
- Deploy: upload this folder (as a zip) as a new production deployment of `mont-family-portal` in the Cloudflare dashboard. Wrangler does not run on Windows on ARM, and the old `.gitea/workflows/deploy.yml` on `main` builds the July React portal, not this page.
- To change a tile, edit `index.html` and redeploy.
