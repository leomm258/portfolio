# Portfolio leorizoto — notes pour Claude

Site portfolio de Leo (leorizoto), développeur Roblox / scripteur Luau.
Publié sur **https://leorizoto.fr** via GitHub Pages depuis la branche `main` (fichier `CNAME`).
Leo parle français : réponds-lui en français. Le contenu du site, lui, est en anglais.

## Règles de travail

- **Pousser sur `main` = mettre en ligne immédiatement.** Demande toujours à Leo avant de pousser.
- Change les choses proprement : aucun texte, style ou élément obsolète ne doit rester après un changement.
  Quand tu supprimes un élément HTML, supprime aussi son CSS et son JS, et vérifie toutes les pages concernées.
- Vérifie visuellement avant de proposer un push : ordi (1440 px) **et** mobile (390 px), sur toutes les pages touchées.
- Pas de contenu « bidon » qui se fait passer pour du vrai (faux extrait de code, faux témoignage, faux chiffres).
  Leo a fait retirer un exemple de code Luau inventé pour cette raison.
- Garde l'identité visuelle existante (voir plus bas) : on l'affine, on ne la remplace pas.
- Images : WebP pour les visuels (les captures des jeux sont en `.webp`), avec `width`/`height` égaux à la taille réelle du fichier.

## Structure

Site statique sans build ni framework : HTML, CSS et JS à plat à la racine.

| Fichier | Rôle |
|---|---|
| `index.html` | Accueil : écran d'entrée animé, hero, projets sélectionnés, « Behind the code », bandeau contact |
| `projects.html` | Liste des projets avec filtres (All work / Games / Showcases) |
| `about.html`, `contact.html` | À propos, contact (Discord `leorizoto`, email `contact@leorizoto.fr`, clic pour copier) |
| `keyboard-escape.html`, `read-my-mind.html` | Pages des jeux (Leo est scripteur sur +1 Speed Keyboard Escape, créateur de Read My Mind!) |
| `cooking-game.html`, `modern-menu.html` | Pages des showcases jouables |
| `styles.css` | Styles de base (ancienne couche) |
| `heritage.css` | Couche principale de styles, chargée après `styles.css`, qui la surcharge. La fin du fichier contient le bloc `2026-11 refresh` (dernière refonte), puis le bloc `2026-12 cleanup` (correctifs) |
| `script.js` | Écran d'entrée, navigation, interactions |
| `game-stats.js` | Stats live de Keyboard Escape (accueil + page du jeu) |
| `analytics.js` | Umami (cloud UE). Désactivé sur localhost et les aperçus. Raccourci admin caché : 5 clics rapides sur le logo de la nav, sur l'accueil |
| `update-game-stats.mjs` + `.github/workflows/game-stats.yml` | Collecte des stats Roblox |
| `404.html` | Page d'erreur GitHub Pages. Utilise `<base href="/">` pour que ses liens marchent à n'importe quelle profondeur d'URL |
| `robots.txt`, `sitemap.xml` | Référencement. Ajoute toute nouvelle page au sitemap |
| `og-image.jpg` | Image d'aperçu (1200×630) utilisée par les balises `og:` de chaque page quand on partage un lien |
| `favicon.png`, `apple-touch-icon.png` | Icônes (tirées de `avatar.jpg`) |

### Cache des fichiers

Chaque page charge ses assets avec un paramètre de version : `styles.css?v=pages-2`, `heritage.css?v=8`, `script.js?v=heritage-1`, `game-stats.js?v=3`, `analytics.js?v=pages-1`.
**Quand tu modifies un de ces fichiers, augmente sa version dans toutes les pages qui le chargent** (les 8 pages HTML, plus `404.html` pour les CSS ; `game-stats.js` seulement dans `index.html` et `keyboard-escape.html`), sinon les visiteurs gardent l'ancienne version en cache.

### Stats des jeux

- Le workflow `game-stats.yml` interroge l'API Roblox (universeId `9584852943`) et le pic de joueurs sur Rolimons, puis publie `game-stats.json` sur la branche **`game-stats`** (pas sur `main`).
- `game-stats.js` lit `https://raw.githubusercontent.com/leomm258/portfolio/game-stats/game-stats.json`. Au-delà de 20 minutes, le libellé passe de « PLAYING NOW » à « LAST SNAPSHOT ».
- Le fichier `game-stats.json` sur `main` sert seulement de valeur de départ ou de secours.
- Le cron est réglé toutes les 5 minutes, mais GitHub ne lance en pratique ce workflow qu'environ 2 fois par jour. Le site affiche donc presque toujours « LAST SNAPSHOT ». Piste possible : un service externe qui déclenche `workflow_dispatch`, ou une petite fonction serverless.
- Le HTML démarre en état « snapshot » (classe `stats-stale`, libellé « LAST SNAPSHOT ») avec les chiffres du dernier relevé écrits en dur : le libellé ne passe à « PLAYING NOW » que si le script reçoit un relevé de moins de 20 minutes. Ne jamais remettre un libellé « live » par défaut. Les libellés viennent des attributs `data-live` / `data-stale`.
- Le HTML des stats peut prendre deux formes. Le bandeau compact de l'accueil (`.hero-proof`) n'a ni ligne de statut ni détail du pic : `game-stats.js` gère ces éléments comme optionnels, garde ça intact.

## Identité visuelle

- Rose et pêche, « glossy » : objets 3D brillants (`star.webp`, `heart.webp`, `bow.webp`, `dreamscape.webp`), icônes rose glossy (`rose-arrow.svg`, `rose-play.svg`).
- Polices Google : **Fraunces** (titres), **Outfit** (texte), **Bodoni Moda** italique (logo).
- Variables utiles : `--ink`, `--rose`, `--muted`, `--label` (#7d2f4c, pour les étiquettes).
- Règles issues de la refonte de novembre 2026 :
  - aucune étiquette sous 11 px sur ordi (10 px minimum sur mobile), en `--label` pour rester lisible sur le rose ;
  - les sections ne sont plus enfermées dans de grands panneaux : les cartes sont posées directement sur la page, séparées par un fin trait ;
  - dans le hero, des stickers glossy flottent autour de l'avatar (masqués sur mobile, animation coupée avec `prefers-reduced-motion`) ;
  - sous les boutons du hero, un bandeau montre les stats de Keyboard Escape ;
  - « Behind the code » : titre à gauche, trois compétences à droite, **sans carte de code** ;
  - la page se termine par un bandeau contact rose foncé avec le Discord et l'email.

## Vérifier en local

```bash
python3 -m http.server 8765   # puis ouvrir http://localhost:8765
```

Dans un environnement sans accès à Google Fonts, les titres s'affichent dans une police de secours : installe Fraunces, Outfit et Bodoni Moda en local (par exemple via les paquets npm `@fontsource/*`) pour que les captures soient fidèles.

## Pistes ouvertes

1. **Le plus gros gain :** remplacer les visuels du Cooking game et du Modern menu (cœur, nœud) par de vraies captures ou de courts clips en boucle, fournis par Leo.
2. Rendre les stats vraiment « live » (voir la section Stats des jeux).
