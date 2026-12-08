# État du projet — Resugo

Dernière vérification : **2026-12-08** (revue d'alignement ; `./test-all.sh` du 2026-12-07 15:44, 46 verts / 4 rouges ; faits Git relevés le 2026-12-08). Décisions : `../lowtech-dev-method/DECISIONS.md` (D13 : registre unique). Cap : `../lowtech-dev-method/plans/drafts/P-cap-decembre-2026.md`.

Rôle : couche 5 : module de CV et profils.

## Faits vérifiés

- Branche `master`, dernier commit `19466d5` (2026-12-07 14:18), 1 commit non poussé, arbre propre.
- Tags : `pre-nettoyage`, `v0.1.0` à `v0.4.0`. `data/lowdit/modules/resugo.yaml` présent. Ni `README.md` ni `AGENTS.md` ; pas de `contract/api.json`.

## Contrôles exécutés (2026-12-07, `./test-all.sh`)

- Verts : build `exampleSite` développement et production ; `check-coque` (10 pages avec coque, 6 sans : `resume/*`).
- Budget CSS : 63 Ko pour un plafond de 64 (marge de 1 Ko).
- Banc de cascade : 27 écarts sur 14 pages. Frontières : 0.
- Rouge : `check-palette-use` : 123 lectures hors rôles (`print/cv.css` 97, `components/resume-diagram-ia.css` 15, `print/atelier.css` 11).

## Non exécuté ou non vérifié

- `./test-all.sh --render` (ui-check, rendu servi) ; lecteur d'écran et utilisateurs ; CI distante (GitHub Actions).

## Écarts connus

- Palette : D22, exemption documentée de l'impression, le reste en R3.

## Prochaine étape (cap)

R3 : couleurs aux rôles de la marque, sauf l'impression exemptée.
