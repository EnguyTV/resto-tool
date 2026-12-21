# Resto Tool — skills à utiliser (et ceux à ignorer)

Objectif : charger **uniquement** ce qui sert à la tâche en cours. Par défaut, **aucun skill** : la plupart des changements (bug, sync, logique, stock, tâches) se font avec le code seul.

## Règle d'or

1. Lire d'abord la demande, identifier son type dans le tableau ci-dessous.
2. Ne charger que le skill de la ligne correspondante, et seulement s'il est listé.
3. Ne jamais charger un skill « au cas où ».

## Quel skill pour quelle tâche

| Type de tâche | Skill à charger | Remarque |
|---|---|---|
| Bug, logique, sync GitHub, stock, tâches, inventaire, données | **Aucun** | Lire le code, patch, `node --check`, test Playwright |
| Nouvelle page ou nouvel écran, refonte visuelle | `frontend-design` | Seulement quand on crée ou redessine de l'UI |
| Petit ajustement de style (marges, tailles, couleurs) | **Aucun** | Modifier le CSS existant, garder les variables du thème |
| Audit d'accessibilité (contrastes, zones tactiles, clavier) | `design:accessibility-review` | Sur demande d'audit uniquement |
| Avis sur une interface (hiérarchie, lisibilité) | `design:design-critique` | Sur demande uniquement |
| Textes de boutons, messages, confirmations, états vides | `design:ux-copy` | Seulement si le texte est le sujet |
| Cohérence des tokens, composants, thèmes | `design:design-system` | Rare |
| Fichier joint par l'utilisateur (photo, PDF, export) | `file-reading` | Seulement si le contenu n'est pas déjà visible |
| Lire un PDF reçu | `pdf-reading` | Seulement si un PDF est fourni |

## Skills à ne PAS charger pour cette app

`docx`, `pptx`, `xlsx`, `pdf`, `deep-research`, `google-workspace`, `video-making`, `morning`, `skill-creator`, `docs`, `artifact-*`, `dataviz`, widgets iPhone/Android, `computer-use`, `chrome-browser`, `built-in-browser`, `claude-in-chrome`.
L'app est un seul fichier `index.html` (HTML/CSS/JS sans framework) : aucun de ces skills n'apporte quoi que ce soit.

## Outils qui ne sont pas des skills (déjà suffisants)

- **Test** : Playwright (Python) en mode headless, viewport 390×844, clé localStorage `restoTool_v3`.
- **Syntaxe** : extraire le `<script>` puis `node --check`.
- **Polices** : Bebas Neue et Oswald (`@fontsource`) pour que les captures montrent le vrai rendu.
- **Déploiement** : `git push` sur `EnguyTV/resto-tool` (branche `main`). L'API Contents est bloquée en écriture dans certaines sessions.

## Méthode de travail (à respecter à chaque modification)

1. Partir de la version fraîche de `index.html` sur GitHub (le CDN peut avoir du retard : vérifier via l'API blobs).
2. Modifier par remplacement exact, en vérifiant que chaque cible apparaît **une seule fois**.
3. `node --check` sur le script extrait.
4. Tester avec Playwright (pas d'erreur JS, parcours concerné, rendu mobile).
5. Pousser, puis comparer le fichier en ligne au fichier testé.
6. Ne jamais dire « c'est déployé » sans avoir fait les étapes 5 et la comparaison.
7. Dire clairement ce qui n'a pas été testé.

## Repères techniques de l'app

- Fichier unique `index.html` (~9 300 lignes) : routeur par hash (`navigate`, `parseRoute`, `render`).
- Sauvegarde : `persist()` en local, `persistNow()` en local + envoi immédiat. Toute suppression doit utiliser `persistNow()`.
- Données : dépôt `EnguyTV/resto-data` (`resto-data.json`, `resto-shared.json`, `resto-tenants.json`). Les fichiers de plus de 1 Mo passent par l'API Git Blobs.
- Fusion entre appareils : `mergeStock`, `mergeById`, `mergeTaxonomy`, `mergeTaskLog`, avec des « tombstones » pour les suppressions.
- Tâches : jour logique qui commence à **5 h** (`taskDayKey`), mémoire dans `state.taskLog` (qui, quand), nom de l'appareil via `getDeviceName()`.
- Stock : deux emplacements par produit, `location` (Restaurant) et `locationMagasin` (Magasin). Courses limitées au magasin choisi.
- Réglages « zone utilisateurs » : code 5254.
- Deux restaurants (tenants) : Fugazi (1593) et Resto guichet (1111).

## Où mettre ce fichier

Pour que je le lise automatiquement à chaque session de travail sur l'app, place-le **à la racine du dépôt `resto-tool`** sous le nom `CLAUDE.md`. Il sera alors chargé au démarrage, sans que tu aies à me le rappeler.
