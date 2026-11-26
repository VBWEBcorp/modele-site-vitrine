# Site vitrine VBWEB (Template CMS)

Modèle de départ des sites vitrines VBWEB : Next 16, rendu serveur, admin JWT maison. Ce fichier est copié avec le modèle dans chaque nouveau site. Le mode d'emploi complet est dans le README : démarrer un site, où modifier quoi, vérifier, checklist de mise en ligne.

Ces règles étaient écrites pour Cursor dans `.cursor/rules/`. Désormais, c'est ce fichier qui fait foi.

## SEO

Chaque page doit être prête pour la Search Console dès le premier déploiement.

Pour chaque page publique (`src/app/(site)`) :
1. Métadonnées par `buildMetadata()` (`src/lib/seo.ts`) : titre complet de 60 caractères maximum, description de 155 maximum, canonical absolu, image de partage. Ne jamais déclarer `openGraph` à la main : Next fusionne en surface et l'image disparaîtrait.
2. Données structurées par les helpers de `src/lib/structured-data.ts`, rendues avec `<JsonLd>` dans le HTML servi (WebPage, BreadcrumbList, et selon la page Service, FAQPage, BlogPosting).
3. Texte important rendu côté serveur : composant serveur par défaut, `'use client'` seulement pour un îlot interactif. Vérifier avec `curl` que le HTML servi contient les textes, le h1 et le JSON-LD.
4. `noindex` uniquement sur les pages légales, l'aperçu et l'admin.

HTML sémantique :
- Un seul `<h1>` par page, hiérarchie h1, h2, h3 sans saut.
- `alt` descriptif sur toute image porteuse de sens, `alt=""` sur une image décorative.
- `aria-label` distinct sur chaque `<nav>`.

Sitemap, robots, llms.txt :
- `src/app/sitemap.ts` : toute nouvelle page publique y est ajoutée, avec sa vraie date de modification et ses images.
- `src/app/robots.ts` : ne bloque que `/admin`, `/api/` et `/apercu/`.
- `/llms.txt` : déposé par PHARE, texte par défaut dans `src/app/llms.txt/route.ts`.

Performance :
- `next/image` avec `sizes` exacts ; `preload` seulement sur l'image LCP au-dessus de la ligne de flottaison.
- Polices par `next/font` uniquement.
- Animations en CSS (`src/index.css` : reveal, parallax, keyframes), jamais de bibliothèque d'animation.
- Dans un composant client du site public, assembler les classes avec `cx` (`src/lib/cx.ts`) et non `cn`, pour ne pas embarquer tailwind-merge.

## Interface

Chaque composant doit être beau par défaut, sans alourdir la page.

- Primitives maison dans `src/components/ui` (Button, Card, Input, Label), sans dépendance.
- Couleurs : uniquement les tokens de `src/index.css` (`primary`, `primary-deep`, `primary-on-dark`, `surface-tint`...). La teinte de marque se règle dans `src/config/site.ts` (`theme.brandHue`). Jamais de beige, crème ou sable : fonds clairs en gris bleuté ou `surface-tint`.
- Espacement généreux et rythmé ; rayons et ombres alignés sur les tokens (`--shadow-*`).
- Mobile d'abord ; zones de clic confortables.
- Animations en CSS seulement : `animate-fade-up`, `reveal`, `reveal-left`, `parallax-y`, `gradient-ring`... Toujours compatibles `prefers-reduced-motion`.
- Composants serveur par défaut ; un composant client est un petit îlot interactif.
- Prévoir hover, focus-visible, active et disabled. Focus visible, `aria-*`, contrastes lisibles en clair comme en sombre.

## Textes

Français naturel. Jamais de tiret long (cadratin, demi-cadratin) : parenthèses, deux-points ou deux phrases.

## Avant mise en ligne

- `npm run build`, `npm test`, puis contrôle par curl (README, section « Vérifier un site »).
- Test des résultats enrichis : https://search.google.com/test/rich-results

## Règles de design, d'animation et de référencement (valables pour tout site)

Ces règles s'appliquent à tous les sites, quel que soit l'outil de design utilisé
(design-taste-frontend, animate, find-animation-opportunities, Impeccable, etc.).
Le design ne doit jamais coûter du référencement.

### Ce qu'un passage design ne touche jamais, sauf demande explicite
- Les balises title et meta description, les balises canoniques, robots, hreflang.
- La hiérarchie des titres : un seul h1 par page, h2 et h3 dans l'ordre. Un titre ne change de balise que pour une raison de contenu, jamais pour le style (utiliser une classe).
- Les URLs, les redirections, le sitemap, le maillage interne, les données structurées JSON-LD.
- Le texte visible : un redesign ne supprime, ne raccourcit ni ne cache aucun contenu rédactionnel.

### Performance (Core Web Vitals)
- Le contenu au-dessus de la ligne de flottaison (h1, image principale, premier paragraphe) ne s'anime pas en entrée : jamais d'opacity 0 par défaut, pas de translation de départ. Il est lisible dès le premier rendu, sans JavaScript.
- Animer uniquement transform et opacity, jamais width, height, top, left, margin (cause de décalage de mise en page, CLS).
- Durées courtes (150 à 300 ms), courbe ease-out pour les entrées, et respect de prefers-reduced-motion.
- Aucune bibliothèque d'animation lourde pour un effet simple : CSS d'abord. Toute dépendance JS ajoutée est signalée à l'utilisateur avec son poids.
- Polices : next/font (ou font-display: swap), deux familles au maximum, sous-ensemble latin, pas de chargement depuis un CDN externe quand on peut l'héberger.
- Images : dimensions width et height toujours renseignées, loading="lazy" sauf l'image principale (priority/fetchpriority="high"), formats modernes.
- Ne pas masquer du texte derrière un onglet, un accordéon ou un carrousel qui ne l'a pas dans le HTML rendu côté serveur.

### Avant de dire que c'est fini
- Vérifier dans un navigateur (Playwright) : un seul h1, aucun décalage visible au chargement, version mobile 375 px, formulaires et liens testés.
- Dire clairement ce qui a changé côté HTML (balises, titres, texte) et ce qui n'a changé que côté style.
- Ne rien déployer sans demande explicite.

