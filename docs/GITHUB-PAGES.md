# GitHub Pages — Resugo

- **Démo publiée (cible org)** : `https://lowdit.github.io/resugo/`
- **Source Hugo** : `exampleSite/` (`.github/hugo-site-dir`)
- **Build** : `../lowdit-kit/scripts/ci/hugo-pages-build.sh "https://lowdit.github.io/resugo/"` (CI : `.github/workflows/gh-pages.yml`, Hugo **0.167.0** extended)
- **Activation** : Settings → Pages → GitHub Actions

Config prod : `exampleSite/config/production/hugo.toml` (modules Resugo + Minigo).
