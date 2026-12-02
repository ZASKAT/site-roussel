# Rapports Lighthouse

Exporter les rapports au format HTML dans ce dossier. Garder les exports originaux; ne pas modifier leur contenu. Faire les mesures avant toute correction, puis les refaire avec les mêmes pages et réglages après.

## Réglages des mesures

- Date et heure : accueil avant le titre, 2026-12-02 à 11 h 48; mesure intermédiaire après le titre, à 12 h 15; après alts et titres, à 12 h 29; après le remplacement du JPG par le SVG, à 14 h 36.
- Navigateur / version : Opera 140.0 (Chromium 157); Lighthouse 13.5.0.
- Appareil choisi dans Lighthouse : Moto G Power (2022), avec Slow 4G simulé.
- Catégories mesurées : Performance, Accessibilité, Bonnes pratiques et SEO.
- Pages ayant des mesures disponibles : Accueil et Bouquets. Les quatre autres pages restent à mesurer.

## Fichiers

| Page | Rapport avant | Rapport après |
|---|---|---|
| Accueil | [lighthouse-avant-accueil.html](./lighthouse-avant-accueil.html) — export présent | [lighthouse-apres-svg-accueil.html](./lighthouse-apres-svg-accueil.html) — mesure du 2026-12-02 à 14 h 36 |
| Bouquets | À exporter | [lighthouse-apres-bouquets.html](./lighthouse-apres-bouquets.html) — mesure valide du 2026-12-02 à 14 h 26 |
| Ateliers | À exporter | À exporter |
| Livraison | À exporter | À exporter |
| Contact | À exporter | À exporter |
| Mentions légales | À exporter | À exporter |

Pour chaque rapport, reporter les scores dans `audit-seo.md`. Ne pas recopier un score depuis une autre page ou une autre mesure.

La mesure intermédiaire [lighthouse-apres-titre-accueil.html](./lighthouse-apres-titre-accueil.html) affiche SEO 61, Performance 75, Accessibilité 91 et Bonnes pratiques 96; elle signale encore un blocage d'indexation. La mesure après les corrections d'indexation, des `alt` et des titres, mais avant le remplacement du JPG, affiche SEO 100, Performance 74, Accessibilité 100 et Bonnes pratiques 96.

La mesure après remplacement du JPG par le SVG affiche SEO 100, Performance 100, Accessibilité 100 et Bonnes pratiques 96. Elle confirme aussi le passage des audits d'indexation, d'attributs `alt` et d'ordre des titres.

La mesure de `bouquets.html` du 2026-12-02 à 14 h 19 a échoué avec `NO_FCP` (« The page did not paint any content »). Le rapport exporté ne fournit pas de scores valides; relancer Lighthouse en gardant la page visible pendant le chargement.

La nouvelle mesure de `bouquets.html`, effectuée à 14 h 26 avec Lighthouse 13.5.0, Moto G Power (2022) et Slow 4G simulé, est valide : SEO 100, Performance 75, Accessibilité 100 et Bonnes pratiques 96. Le rapport d'échec précédent est conservé comme trace, mais n'est plus la mesure à refaire.