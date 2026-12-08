---
name: brainy-livraison
description: Terminer et livrer une tâche Brainy. Utiliser avant d'annoncer une tâche finie ou de la commiter - choix des contrôles par dépôt (API, web, Flutter), textes EN/FR, parité des clients, mise à jour des fiches, de la roadmap et du journal, commits dans les bons dépôts.
---

# Livrer une tâche Brainy

Suivre les étapes dans l'ordre, en ne gardant que celles qui concernent les fichiers touchés.

## 1. Relire le changement

- `git status --short` et `git diff --stat` dans chaque dépôt touché (racine, `api/`, `brainy_web_app/`, `brainy/`). Laisser de côté les modifications d'une autre session.
- Toute fonction visible existe sur le web et sur Flutter (mobile et ordinateur), avec ses textes EN et FR. Sinon, noter l'écart dans la fiche de la tâche.
- Pour une interface, appliquer aussi la recette de livraison de `.agents/skills/brainy-ui-ux/SKILL.md`.

## 2. Contrôler

- API : `npm run typecheck` dans `api/` ; fumées `npm run smoke:collections`, `smoke:auth` ou `smoke:stock-forecast` dans `api/`, API démarrée (`node scripts/dev-local.mjs` à la racine ; MongoDB est un service local).
- Web : `npm run lint`, `npx tsc --noEmit`, `npm run build` dans `brainy_web_app/` ; proxy : `npm run smoke:web` dans `api/`.
- Flutter : `dart analyze <fichiers_modifiés>` (ou `flutter analyze`), puis `flutter test test/<fichier>.dart` dans `brainy/` ; `flutter test` complet au palier.
- Documentation : `node scripts/verifier-docs.mjs` ; roadmap : `node scripts/verifier-contenu-roadmap.mjs` à la racine.
- Fin de tâche : contrôles ciblés sur les seuls fichiers touchés ; fin de palier : suite complète. Voir aussi les « Checks » du [README](../../../README.md).
- Fumée du domaine touché : la trouver avec `grep '"smoke' api/package.json` et ne lancer que celle-là. Si le watch de l'API ne voit pas les changements, redémarrer l'API avant.
- Un contrôle en échec ou non exécuté se signale tel quel ; ne jamais l'annoncer comme réussi.

## 3. Documenter

- Règle métier nouvelle ou changée : `docs/REGLES_METIER.md`. Ne toucher `AGENTS.md` que si son résumé devient faux.
- Nouvelle tâche `Txx` : ajouter sa ligne dans `ROADMAP_BRAINY.md`, sa fiche, et relever le nombre attendu dans `scripts/verifier-docs.mjs`.
- Fonction visible importante : vérifier si le guide (`scripts/guide/content.mjs`, puis `node scripts/guide/generate.mjs`) doit changer.

## 4. Clore

- En fin de tâche : actualiser `docs/tasks/Txx.md` et `ROADMAP_BRAINY.md`, remettre le journal à `Aucune tâche en cours`, commiter et répondre en 10 lignes au plus.
- Commiter d'abord les sous-dépôts touchés, puis la racine, en ajoutant les fichiers par leur nom. Jamais de secrets. Ne pas pousser ni déployer sans demande de l'utilisateur.
