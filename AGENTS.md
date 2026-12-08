# Brainy — guide produit et logique métier

Lire ce fichier avant de modifier Brainy. Il décrit le produit tel qu'il existe aujourd'hui et son objectif. Les idées de la dernière section sont des pistes de conception, pas des fonctions déjà livrées. En cas d'écart, vérifier le code et demander une décision produit avant de changer une règle métier.

## Objectif

Brainy aide une personne à noter, organiser et retrouver des informations personnelles sur mobile, ordinateur et web. L'utilisateur choisit lui-même la structure de ses données : il crée des collections, définit des **formats de données** avec leurs champs, puis écrit des entrées. L'expérience doit rester simple pour une personne débutante tout en laissant de la souplesse à une personne expérimentée.

Le terme visible dans l'interface est **« data format »** en anglais et **« format de données »** en français. Éviter « format » seul pour désigner cette entité. Les noms et contenus saisis par les utilisateurs sont conservés tels quels.

## Plateformes et architecture actuelle

- `brainy_web_app/` : application web Next.js, utilisable sur écran mobile ou ordinateur dans un navigateur.
- `brainy/` : application Flutter pour mobile et ordinateur. Flutter n'est pas la plateforme web de Brainy.
- `api/` : API GraphQL NestJS et base MongoDB. Les deux clients utilisent le même compte et les mêmes données.
- Toute fonction livrée aux utilisateurs doit être cohérente entre le web, le mobile et l'ordinateur, avec des textes d'interface en anglais et en français.

## Règles métier : l'essentiel

Le détail fait foi dans [docs/REGLES_METIER.md](docs/REGLES_METIER.md). **Avant de modifier un domaine ci-dessous, y lire sa règle** (chercher par mot-clé ou numéro, sans lire tout le fichier).

**Compte et accès**
- Connexion par e-mail ou Google ; session de 30 jours renouvelée à l'usage. Le profil est privé : ne jamais le présenter comme public (T33 reportée à la version 2).
- L'API contrôle tout accès. Accepter un lien de collaboration ne donne accès à aucune donnée ; seul le propriétaire partage une collection, avec des permissions précises (T52, T59). Nom, partage, vues et réglages avancés restent au propriétaire.
- `/admin` est réservé aux adresses de `BRAINY_ADMIN_EMAILS` ; chaque effacement demande de retaper l'e-mail.
- Contenus générés : suggestions de profil dans `scripts/profile-suggestions/`, guide dans `scripts/guide/content.mjs` ; modifier la source, puis lancer le `generate.mjs` voisin.

**Collections, formats de données et entrées** (numéros des règles détaillées)
- 1-2, 7. Une collection contient de 1 à 24 formats de données, chacun avec une couleur pastel unique dans la collection ou sans couleur (T60). La supprimer retire ses entrées. Les anciennes collections ont un format de données général.
- 3. Un format de données a de 1 à 30 champs aux noms uniques (sans casse). Durées stockées en secondes ; pièces jointes : 2 MiB par fichier, 8 MiB par entrée ; champs obligatoires contrôlés par l'API.
- 4-5. Une entrée suit un seul format de données, qui ne change plus, et remplit au moins un champ. Elle reprend sa couleur, montre ses dates et se copie en texte lisible.
- 6. Lignes d'entrée fines, 3 valeurs au plus, pagination par l'API ; le contenu complet reste accessible.
- 8. Un champ qui contient des valeurs ne peut être ni supprimé, ni changer de type ou d'unité (sauf l'unité d'une durée) ; un choix utilisé reste. Une version de format refuse les modifications périmées.
- 9-10. Objets, références (valeur actuelle ou instantané), stock dérivé de mouvements idempotents, prévisions toujours séparées des observations.
- 11-15. Nombre maximal d'entrées et parents autorisés ; modèles Livre (T47), Liens conservés (T48), Liste de tâches (T49), Cartes à deux faces (T56, T57), vie quotidienne (T58). Les vues propres à un modèle n'existent que dans les collections prévues (`templateId`, `PLANNER_TEMPLATES`).
- Calculs et statistiques : choix par collection (`calculations`) ; désactivé, aucun calcul n'apparaît, sauf « Mes progrès » des cartes.

## Expérience et langage

- Sur les deux clients, suivre la direction [visuelle et linguistique](docs/EXPERIENCE_BRAINY.md) : sobriété Fedora sans copie, hiérarchie claire, thèmes clair et sombre soignés, fonds pastel, lisibilité et accessibilité sur tout écran.
- Pour toute tâche UI/UX, lire et appliquer `.agents/skills/brainy-ui-ux/SKILL.md` ; vérifier le rendu clair/sombre et le parcours principal, puis signaler les vérifications non exécutées.
- Permettre aux novices de commencer avec un champ ; garder les choix avancés progressifs et masquer le jargon technique (ex. « objet-variable ») derrière des libellés naturels. Fournir interface, erreurs et dates en anglais et français ; accepter la virgule décimale française et normaliser le stockage.
- Séparer **format de données** (structure et couleur), **entrée** (valeurs) et vue, règle ou action (exploitation).

## Direction et état de livraison (T01 à T32 et T34 à T60 livrés ; T33 reportée à la version 2)

Garder la collection comme conteneur unique. Les objets et objets-variables appartiennent d'abord à une collection ; leur copie, partage ou déplacement vers une autre collection, comme celui d'un format de données, exige un choix explicite de la cible. Ne pas créer de « types de collection » permanents ni promettre de conformité légale, médicale, fiscale ou industrielle.

Le socle **T01 à T27** (unités, objets, références, transferts, vues, tâches, agenda, rappels, formules, analyses, graphiques, modèles, liens entre entrées, mouvements de stock locaux et premières prévisions) est livré avec les limites décrites dans [l'état d'implémentation](docs/ETAT_IMPLEMENTATION.md). Les tâches **T28 à T32** (droits, sauvegarde/hors-ligne, traitements asynchrones, charge, connecteurs) et les **primitives Brainy 1.1 de T34 à T45** (capture rapide, opérations d'analyse extensibles, champ mesure, relations/composition, géographie, classifications, flux d'états, collecte tierce en quarantaine, registre non modifiable, sensibilité/seuils d'agrégat, données lourdes S3 et paquets de domaine) sont livrées avec les limites de leur fiche `docs/tasks/Txx.md`. **T33** (mise en relation) est reportée à la version 2 ; restent les sous-tâches ouvertes de [l'audit](docs/AUDIT_LACUNES_ET_CORRECTIFS_BRAINY.md) ; l'état de chaque tâche est dans [l'index](ROADMAP_BRAINY.md). Ne jamais présenter une tâche prévue comme déjà disponible.

Lire [la direction produit](COLLECTIONS_DIRECTION.md) pour la philosophie 1.0/1.1 et les décisions ouvertes. Pour exécuter une tâche `Txx`, lire uniquement `docs/tasks/Txx.md` et `docs/tasks/_PRINCIPES.md`.

## Carte du dépôt et règle de modularité

- `api/` (dépôt Git propre) : GraphQL `src/collections/*resolver.ts`, `*.input.ts` et `src/auth/` ; MongoDB `*.schema.ts` ; logique `collections.service.ts`, `unit_math.ts`, `time_math.ts` ; fumées `scripts/`.
- `brainy_web_app/` (dépôt Git propre) : GraphQL `lib/api.ts`, modèles/traductions `lib/brainy.ts`, écran `app/brainy-app.tsx` et dialogues `app/*-dialog.tsx` ; fumée `api/scripts/web-smoke.mjs`.
- `brainy/` (dépôt Git propre) : API/modèles `lib/collections_api.dart`, traductions `lib/app_strings.dart`, écran `lib/workspace_screen.dart` et vues dédiées `lib/*.dart`, tests `test/`.
- **Anti-monolithe obligatoire :** ne pas alourdir `workspace_screen.dart` (> 4 400 lignes), `brainy-app.tsx` ni `collections.service.ts`. Isoler toute nouvelle capacité (T34–T45, T28–T33) dans un fichier dédié par domaine ou composant et le brancher par une interface minimale.

## Terminer une tâche

Avant d'annoncer une tâche finie ou de commiter, lire et appliquer `.agents/skills/brainy-livraison/SKILL.md` (contrôles par dépôt, documentation, journal, commits). Contrôles ciblés sur les seuls fichiers touchés ; suite complète en fin de palier. Répondre en 10 lignes au plus.

## Travailler économe et à plusieurs IA (sans conflit)

- **Une tâche par session :** lancer d'abord `node scripts/etat-reprise.mjs` (1 seul appel inspecte le journal et les 4 dépôts Git). Lire ensuite uniquement ce guide, `docs/tasks/Txx.md`, `docs/tasks/_PRINCIPES.md` et les plages de lignes utiles des fichiers concernés.
- **Économie de jetons :** chercher par chemin et motif précis ; ne jamais lire de gros fichiers en entier (`StartLine`/`EndLine` obligatoires sur les gros fichiers) ; exclure `node_modules`, `.next`, `.dart_tool`, `build` ; grouper les éditions ; ne pas relire un fichier qui vient d'être écrit ; ne toucher ni aux dépendances ni aux verrous sans accord.
- **Raisonnement adapté :** bas pour textes EN/FR et retouches UI ; moyen par défaut ; élevé uniquement pour architecture, migrations ou sécurité (T28, T29, T35–T37, T42, T43).
- **Coordination Multi-IA et reprise (`docs/REPRISE_CODEX.md`) :**
  1. Garder `docs/REPRISE_CODEX.md` **sous 2 Kio** en le réécrivant sur place (l'historique détaillé vit dans Git et `docs/tasks/`).
  2. Au début d'une intervention, y inscrire l'`Agent actif`, la `Tâche verrouillée`, les `Fichiers réservés` et l'intention. Deux IA travaillant en parallèle doivent réserver des fichiers disjoints ; à tour de rôle, la seconde IA reprend exactement à la ligne `Prochaine action :` sans refaire les étapes validées.
  3. Mettre à jour le journal après chaque sous-étape et **avant** tout build long, migration ou action irréversible. Commiter dans le sous-dépôt concerné (`api/`, `brainy_web_app/`, `brainy/`) et à la racine (`wip:` permis, jamais de secrets).
  4. En fin de tâche : suivre `brainy-livraison` et remettre le journal à `Aucune tâche en cours`.
