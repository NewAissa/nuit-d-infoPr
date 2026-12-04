# Le pingouin prend la page ! — défi KPS, Nuit de l'Info 2026

Ouvrez `index.html` dans Chrome ou Firefox. Pas de build, pas de dépendance, pas de canvas.

**Histoire.** Un *kernel panic* a volé les quatre sections de la page (elles apparaissent floues et « corrompues »).
Au clic sur **Jouer**, la page se replie en 3D et devient le niveau. Pingu, la mascotte de KPS, traverse
quatre niveaux ; chaque niveau gagné rend une section lisible. Le dernier niveau est un combat contre le noyau lui-même,
qu'on finit par redémarrer avec **Ctrl + Alt + Suppr**.

**Commandes.** ← → / A D bouger · Espace sauter (maintenir = plus haut, maintenir en tombant = planer) ·
↓ en courant = glissade sur le ventre, ↓ à l'arrêt = se baisser · ↑ échelles · X coup de bec · E interagir ·
Échap pause / rendre la main à Pingu. Boutons tactiles sur mobile. « Continuer » reprend au dernier niveau atteint.

## Quel élément HTML joue quel rôle

| Élément HTML | Rôle dans le jeu | Comportement natif utilisé |
|---|---|---|
| `<h1>`, `<h2>` | Le sol (les titres de la page sont la banquise) | — |
| `<button>` | Plateformes | `:active` : le bouton s'enfonce si on clique dessus |
| `<del>` | Plateforme qui **s'efface** sous les pattes, puis revient | sémantique « contenu supprimé » |
| `<sup>` | Ressort : envoie Pingu **en exposant** | — |
| `<ul>` / `<li>` | Échelle (chaque `<li>` est un barreau) | — |
| `<header>` | Plafond trop bas : il faut glisser dessous | — |
| `<p>` + `<span>` | Mur de mots à casser à coups de bec | chaque mot est un bloc solide indépendant |
| `<input type="radio">` | Points de sauvegarde | un seul radio coché à la fois = le checkpoint actif |
| `<abbr title>` | Panneaux d'aide | l'attribut `title` est le texte du conseil |
| `<details>` / `<summary>` | Trappe vers une salle secrète | `open` : la trappe bascule en 3D |
| `<label for>` + `<input type="checkbox">` | Bloc « ? » à cogner par en dessous = interrupteur | `label.click()` coche la case ; le CSS `:checked ~` affiche les blocs |
| `<input type="range">` | Ascenseur | sa `value` fixe la hauteur |
| `<kbd>` | Touche-caisse à pousser sur une plaque, lettres du mot de passe, combo Ctrl+Alt+Suppr | — |
| `<button>` rouge | Plaque de pression | ouverte seulement tant que quelque chose reste dessus |
| `<fieldset disabled>` | Porte blindée | `disabled = false` l'ouvre |
| `<mark>` | Plateforme mobile (le surligneur se déplace) | — |
| `<table>` | Falaise / bloc de données | — |
| `<select>` | Levier : choisit quel pont apparaît | `change` → les `<ol>` passent `hidden` ou non |
| `<ol>` / `<li>` | Ponts (une liste ordonnée de planches) | attribut `hidden` |
| `<input type="text">` | Pont qui **s'allonge à chaque lettre tapée** | `maxlength`, événement `input` |
| `<form>` + `<input required pattern>` | Terminal : mot de passe du pare-feu | validation HTML (`checkValidity`, `:valid`) |
| `<dialog open>` | Pare-feu qui bloque la sortie | `dialog.close()` le fait disparaître |
| `<pre>` | Le boss « KERNEL PANIC » en art ASCII, qui explose lettre par lettre | — |
| `<code>` | Bugs ennemis ; erreurs (`ERR`, `404`, `NULL`) tirées par le boss, renvoyées en `FIX` d'un coup de bec | — |
| `<hr>` | Eau glacée (danger) | — |
| `<data value="1">` | Poissons à collecter | — |
| `<a href="#section">` | Drapeau de sortie : « suivre le lien » termine le niveau | — |
| `<progress>` / `<meter>` / `<output>` | Vie, poissons, vie du boss, lettres du mot de passe | `value` |

## Technique

- **3D en CSS** : `perspective`, `transform-style: preserve-3d`, `translate3d`/`rotateX`/`rotateY`.
  Chaque élément solide reçoit une face supérieure (`::before` tourné de 90°). Pingu est fait de `<i>` empilés en profondeur,
  se tourne vers sa direction, s'écrase à l'atterrissage, bat des ailerons en planant.
- **Jouabilité** : pas fixe de 1/120 s, inertie, *coyote time*, saut mémorisé, saut à hauteur variable, plané, glissade,
  caméra qui anticipe dans le sens de la marche, tremblements d'écran, particules (pool de `<i>` recyclés).
- **Collisions** : AABB dans le repère du niveau, à partir de `offsetLeft/offsetTop` des vrais éléments
  (les offsets ignorent les transformations 3D, donc la physique ne se bat jamais avec la projection).
  C'est l'état natif de l'élément qui décide s'il est solide : `details.open`, `dialog.open`, `fieldset.disabled`,
  `checkbox.checked`, `hidden`. Les positions ne sont relues que quand un élément change d'état.
- **Accessibilité** : jouable entièrement au clavier (QWERTY et AZERTY), E donne le focus au vrai contrôle HTML,
  Échap le rend ; messages en `aria-live` ; bouton Pause / touche Échap ;
  `prefers-reduced-motion` respecté ; son coupé par défaut ; bouton « Passer le jeu ».

## Intégrer sur votre vraie page

Remplacez le contenu des quatre `<section id="accueil|defi|contact|noyau">` par le vôtre (gardez les `id` et la classe `corrupted`).
Chaque niveau indique sa section par `data-section`.

Pingu est un pingouin original dessiné en CSS (écharpe rouge KPS). Si KPS fournit son propre dessin de la mascotte,
remplacez le contenu de `#pingu` par une image ou un SVG.
