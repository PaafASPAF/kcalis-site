# kcalis-site

Site vitrine et pages légales de l'application Kcalis, publié par GitHub Pages sur https://kcalis.app (branche `main`, racine).

Site 100 % statique : HTML et CSS, sans framework, sans étape de construction, sans JavaScript, sans cookie ni traceur, sans ressource externe.

## Fichiers

| Fichier | Rôle |
| --- | --- |
| `index.html` | Accueil |
| `confidentialite.html` | Politique de confidentialité |
| `conditions.html` | Conditions d'utilisation |
| `mentions-legales.html` | Mentions légales |
| `support.html` | Aide (questions fréquentes) |
| `404.html` | Page introuvable |
| `assets/style.css` | Feuille de style unique (aucun style inline : la CSP l'interdit) |
| `assets/logo.png` | Le mot « Kcalis. » du fichier de l'app, en noir sur fond transparent |
| `assets/captures/` | Vraies captures de l'app (WebP, deux largeurs par image) |
| `assets/fonts/` | Inter (variable, caractères latins) et sa licence OFL |
| `assets/coche.svg` | Coche des listes Gratuit et Pro |
| `assets/og.png` | Image de partage (1200 × 630), titre et deux vraies captures |
| `favicon-32.png`, `apple-touch-icon.png` | Icône d'onglet (32 px) et icône de l'app (180 px) |
| `app-ads.txt` | Déclaration AdMob |
| `robots.txt`, `sitemap.xml` | Référencement |
| `.well-known/security.txt` | Contact sécurité (à renouveler avant le 4 novembre 2027) |
| `.nojekyll` | Indique à GitHub Pages de publier `.well-known` |
| `CNAME` | Domaine personnalisé |

## Modifier le site

- L'en-tête, le pied de page et le `<head>` sont recopiés dans chaque page : une modification doit être faite dans toutes les pages.
- Sur téléphone (moins de 48rem), l'en-tête a deux lignes : le logo et « Aide », puis le menu. Au défilement, seul le menu reste collé en haut (`--nav-h`). Tout est en CSS, sans bouton ni script.
- Ne jamais ajouter d'attribut `style`, de balise `<style>`, de script ni de ressource venant d'un autre domaine : la politique de sécurité (CSP) de chaque page les bloquerait.
- Les valeurs à fournir sont marquées `[à compléter]` (classe CSS `todo`). Pour les retrouver : `grep -n "à compléter" *.html`.
- Après une modification d'une page légale, mettre à jour la date « Dernière mise à jour » et `lastmod` dans `sitemap.xml`.
- Le jour de la sortie sur l'App Store : dans `index.html`, le bloc `<p class="store">` devient un lien `<a class="store" href="https://apps.apple.com/fr/app/id6821615256">` et « Bientôt sur » devient « Télécharger sur » ; retirer aussi « Bientôt sur l'App Store » des trois descriptions du `<head>`.
- Style : fond clair et chaud, titres en deux tons (une ligne noire, une ligne grise), panneaux arrondis. Le bleu est la seule couleur : jamais de jaune ni d'or.
- Animations : une seule, l'apparition douce des cartes (classe `monte`), uniquement sur `transform` et `opacity`, pilotée par le défilement (`animation-timeline`) et déclarée seulement dans `@supports (animation-timeline: view())` et `@media (prefers-reduced-motion: no-preference)`. Sans cette fonction, ou avec « Réduire les animations », rien ne bouge et tout reste lisible.
- Captures : uniquement de vrais écrans de l'app, jamais de fausse interface, aucune autre marque que Kcalis, sans notification ni roue dentée de développement. Exporter en WebP en 960 et 640 px de large pour un écran entier (1059 et 640 px pour une carte recadrée), 100 Ko au plus, avec un texte alternatif qui décrit l'écran. Les petits dessins des cartes Sommeil, Série et Amis (classe `deco`) sont un décor, pas une interface.
- Couleurs : tout couple texte/fond reste au contraste AA, y compris sur les panneaux.
- Tableaux des pages légales : chaque cellule `<td>` porte un `data-label` (titre de sa colonne), affiché quand le tableau devient une liste de cartes sous 600 px.
