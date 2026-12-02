# Audit SEO — Fleurs Roussel

> Document de travail. Ne renseigner que des constats vérifiés dans le dépôt, le navigateur ou un rapport. Ne pas deviner de score ni annoncer une correction avant de l'avoir vérifiée.

## 1. Comprendre la demande

- Lire le message de la cliente dans `pdf/message-cliente-6b06fe543e54a326624491.pdf`.
- Relever ses besoins, ses clients, ses services, les communes citées et les problèmes qu'elle observe.
- Distinguer les mots exacts de la cliente des idées de requêtes à valider.
- Installer et lancer le projet selon `README.md` : `npm install`, puis `npm run serve`.
- Vérifier que l'accueil et les adresses de pages s'ouvrent avant de lancer les mesures.

## 2. Choisir les requêtes visées

Choisir **3 à 5 requêtes** correspondant à la clientèle locale et aux occasions proposées. Pour chaque requête, préciser l'intention et la page la plus pertinente. Ne pas présenter une supposition comme un volume de recherche vérifié.

| Requête | Source / justification | Intention | Page visée |
|---|---|---|---|
| fleuriste Blois | Expression citée par Madame Roussel dans `pdf/message-cliente-6b06fe543e54a326624491.pdf` : elle indique qu'elle tape « fleuriste Blois » sur Google. | Trouver un fleuriste à Blois et découvrir la boutique. | Accueil (`index.html`) |
| livraison de fleurs à Blois | Expression citée par Madame Roussel; elle dit que des clients l'appellent après cette recherche. | Trouver un service de livraison de fleurs à Blois. | Livraison (`livraison.html`) |
| bouquet anniversaire Blois | Piste déduite du message de la cliente (ses clients viennent pour un anniversaire) et de l'occasion « anniversaire » dans `data/bouquets.json`; la formulation exacte n'est pas citée par la cliente. | Choisir un bouquet pour un anniversaire à Blois. | Bouquets (`bouquets.html`) |
| fleurs pour obsèques Blois | Piste déduite du message de la cliente (clients venant pour des obsèques) et de la fiche « Hommage » dans `data/bouquets.json`, qui décrit une gerbe livrée au funérarium de Blois; la formulation exacte n'est pas citée par la cliente. | Commander des fleurs de deuil pour des obsèques à Blois. | Bouquets (`bouquets.html`) |
| atelier floral Blois | Piste déduite du message de la cliente sur ses ateliers du samedi et de la page Ateliers; la formulation exacte n'est pas citée par la cliente. | Découvrir ou réserver un atelier de composition florale à Blois. | Ateliers (`ateliers.html`) |

Seules les deux premières expressions sont rapportées comme recherches effectivement tapées ou utilisées par les clients. Les trois autres sont des hypothèses de requêtes fondées sur les occasions et services cités; aucun volume de recherche n'a été vérifié.

## 3. Mesurer avant les corrections

Avant de modifier le code, lancer Lighthouse pour chaque page. Enregistrer les exports HTML dans `audit/` et noter les mêmes catégories et réglages pour pouvoir comparer après.

| Page | URL testée | Appareil / réglages | Fichier du rapport |
|---|---|---|---|
| Accueil | `http://127.0.0.1:5500/index.html` | Moto G Power (2022), Slow 4G simulé, Opera 140.0 / Chromium 157, Lighthouse 13.5.0 | `lighthouse-avant-accueil.html`, `lighthouse-apres-titre-accueil.html` (intermédiaire), `lighthouse-apres-alt-titres.html` (avant passage au SVG) et `lighthouse-apres-svg-accueil.html` |
| Bouquets | `http://127.0.0.1:5500/bouquets.html` | Moto G Power (2022), Slow 4G simulé, Lighthouse 13.5.0 | `lighthouse-apres-bouquets.html` (mesure valide); tentative échouée conservée séparément |
| Ateliers | `http://localhost:8080/ateliers` | À compléter | À compléter |
| Livraison | `http://localhost:8080/livraison` | À compléter | À compléter |
| Contact | `http://localhost:8080/contact` | À compléter | À compléter |
| Mentions légales | `http://localhost:8080/mentions-legales` | À compléter | À compléter |

## 4. Lire chaque page comme un robot

Pour chaque page :

- Lire le code source avec `Ctrl+U`; relever le title, la meta description, le canonical et les consignes robots.
- Vérifier la structure des titres, les liens, les images et leurs textes alternatifs.
- Vérifier ce qui reste visible sans JavaScript.
- Examiner les fichiers à la racine du site, notamment `robots.txt` et `sitemap.xml`.
- Conserver une preuve : extrait de code, capture ou rapport, avec le nom du fichier et l'endroit concerné.

## 5. Consigner et prioriser les constats

Un constat doit décrire ce qui est observé, pas une cause supposée. Chaque ligne doit avoir une preuve et une correction vérifiable.

| ID | Page / fichier | Priorité | Constat observé | Preuve précise | Correction prévue | Vérification après correction | Commit |
|---|---|---|---|---|---|---|---|
| 1 | Accueil (`index.html`) | P1 — Important | Le titre de la page était générique et ne précisait ni la boutique ni la ville. | Avant : `<title>Accueil</title>` dans le `<head>` de `index.html`. | Remplacé par le titre demandé; voir le `<head>` de `index.html`. | Le titre est présent dans le code. Le rapport intermédiaire après titre seul donne 61 en SEO; le blocage d'indexation (constat 2) reste visible. | `99a2b1b` |
| 2 | Accueil (`index.html`, `robots.txt`) | P0 — Bloquant | Lighthouse indique « Page is blocked from indexing ». | Rapport intermédiaire `lighthouse-apres-titre-accueil.html`; avant correction, `index.html` portait `noindex, nofollow` et un canonical vers la préproduction; `robots.txt` interdisait tout le site avec `Disallow: /`. | Suppression de `noindex`, canonical vers `https://fleurs-roussel.fr/` et retrait de l'interdiction globale dans `robots.txt`. | Le rapport `lighthouse-apres-alt-titres.html` passe l'audit « Page isn’t blocked from indexing ». | Corrige le blocage d'indexation |
| 3 | Accueil et bouquets (`index.html`, `bouquets.html`, `data/bouquets.json`) | P1 — Important | Lighthouse signalait une image sans attribut `alt`; les 12 images du catalogue avaient aussi un champ `alt` vide. | Rapport intermédiaire : « Image elements do not have [alt] attributes »; dans le code initial, `images/accueil.jpg` n'avait pas d'attribut `alt` et les 12 objets de `data/bouquets.json` avaient `"alt": ""`. | Ajout d'un texte alternatif à l'illustration d'accueil et aux 12 images du catalogue; correction des textes des trois images de bouquets de l'accueil après examen visuel. Les logos et icônes décoratifs conservent `alt=""`. | Le rapport `lighthouse-apres-alt-titres.html` passe l'audit « Image elements have [alt] attributes ». | Ajoute les textes alternatifs utiles |
| 4 | Pages HTML et catalogue (`index.html`, `bouquets.html`, `ateliers.html`, `livraison.html`, `contact.html`, `mentions-legales.html`, `js/catalogue.js`) | P2 — Amélioration | Le rapport signalait un ordre de titres non séquentiel; plusieurs pages avaient le nom de la boutique en `<h1>` avant le titre de page, l'accueil avait plusieurs `<h1>`, et Livraison passait de `<h1>` à `<h4>`. | Rapport intermédiaire : « Heading elements are not in a sequentially-descending order »; preuves dans les fichiers listés : `<h1>` dans l'en-tête répété sur chaque page, `<h1>` « Les bouquets de la semaine » et `<h4>` de sections de Livraison. | Le nom de la boutique dans l'en-tête est maintenant un `<span>`; chaque page conserve son titre principal en `<h1>`, les sections passent au niveau `<h2>` et les cartes du catalogue au niveau `<h2>`. | Le contrôle statique confirme un seul `<h1>` par page et aucun saut de niveau; le rapport `lighthouse-apres-alt-titres.html` passe l'audit « Heading elements appear in a sequentially-descending order ». | Rend la hiérarchie des titres cohérente |
| 5 | Les six pages (`index.html`, `bouquets.html`, `ateliers.html`, `livraison.html`, `contact.html`, `mentions-legales.html`) | P1 — Important | Plusieurs pages avaient un titre générique ou une meta description identique (« Bienvenue sur le site de Fleurs Roussel. »). | Titres et descriptions observés dans les `<head>` avant correction; notamment `Fleurs Roussel` répété pour Bouquets, Ateliers et Livraison. | Ajout de titles et meta descriptions uniques, liés aux services et à Blois; canonical ajoutés pour les six URL de production indiquées par le README. | Contrôle du code : chaque page a un title, une description et une URL canonique distincts. Nouvelle série Lighthouse nécessaire pour confirmer le SEO après ces derniers changements. | Complète les métadonnées des pages |
| 6 | Les six pages HTML | P2 — Amélioration | Le message de la cliente indique que le partage Facebook n'affiche qu'une adresse, sans image ni texte. Les pages ne contenaient pas de balises Open Graph. | Message cliente dans `pdf/message-cliente-6b06fe543e54a326624491.pdf`; absence de propriétés `og:*` dans les `<head>` avant correction. | Ajout de `og:title`, `og:description`, `og:url`, `og:image`, `og:image:alt`, `og:type` et `og:locale` sur chaque page. | Présence des balises vérifiée dans le code; l'aperçu Facebook n'a pas encore été testé sur le site public. | Ajoute les balises Open Graph |
| 7 | Racine du site (`robots.txt`, `sitemap.xml`) | P2 — Amélioration | Aucun `sitemap.xml` n'était présent dans le dépôt. | Liste des fichiers à la racine avant correction; `robots.txt` ne contenait pas d'adresse de sitemap. | Création d'un sitemap avec les six URL canoniques et ajout de sa directive dans `robots.txt`. | XML analysable localement; les six URL correspondent aux canonical déclarés. Vérification après publication à faire. | Ajoute le sitemap XML |
| 8 | Accueil (`index.html`) | P2 — Amélioration | Aucune donnée structurée de type commerce de fleurs n'était présente. | Aucun script JSON-LD dans la page d'accueil avant correction. | Ajout d'un objet JSON-LD `Florist` avec le nom, l'adresse, les horaires et les zones de livraison présents dans le site. Aucun téléphone n'est inclus, car deux numéros différents figurent dans les pages du dépôt. | JSON valide localement; test Google des résultats enrichis non effectué. | Ajoute les données structurées Florist |
| 9 | Catalogue (`data/bouquets.json`) | P1 — Important | Les 12 champs `description` étaient vides; certaines notes contenaient des détails personnels ou une offre expirée. | Valeurs `"description": ""` et notes source dans `data/bouquets.json`, dont le nom d'une cliente et l'offre de mai 2026. | Rédaction des 12 descriptions depuis les notes; retrait du nom personnel et de l'offre expirée; conservation des périodes saisonnières et des conditions de livraison. Vérification documentée dans `../prompts/descriptions.md`. | Les 12 descriptions sont présentes et le JSON se parse localement. Les disponibilités saisonnières doivent rester cohérentes avec la mise en vente. | Rédige les descriptions des bouquets |

Repères de priorité :

- **P0 — Bloquant** : empêche l'exploration ou l'indexation des pages importantes.
- **P1 — Important** : empêche de comprendre correctement la page ou de la présenter dans les résultats.
- **P2 — Amélioration** : structure, contenu ou partage social à améliorer sans blocage direct.

## 6. Corriger sans mélanger les sujets

1. Corriger d'abord les blocages d'indexation prouvés.
2. Corriger ensuite les autres constats, par sujet ou groupe de causes liées.
3. Vérifier la correction dans le code ou le navigateur.
4. Faire un commit clair par correction cohérente; ne pas mélanger des sujets sans rapport.

Ne pas corriger une hypothèse non vérifiée. Si un fait métier est incertain, demander confirmation à la cliente au lieu de l'inventer.

## 7. Compléter le contenu

- Relier chaque texte produit à la note source du bouquet.
- Vérifier séparément la description et le texte alternatif de l'image.
- Exclure les données personnelles et les offres expirées.
- Consigner le prompt et la vérification dans `../prompts/descriptions.md`.

## 8. Vérifier les éléments techniques demandés

Noter le résultat et conserver une preuve pour chacun :

| Élément | Vérification / preuve | Résultat |
|---|---|---|
| `robots.txt` autorise les pages destinées à l'indexation | `User-agent: *`, `Allow: /` et directive Sitemap | Fichier présent; vérifier après publication |
| `sitemap.xml` est lisible et contient les URL canoniques | Six URL de production du README; XML analysé localement | Structure vérifiée; vérifier les URL après publication |
| JSON-LD `Florist` cohérent avec les informations fournies | `index.html`, adresse, horaires et zones repris des pages existantes | JSON valide localement; téléphone omis car les pages affichent deux numéros différents |
| Test des résultats enrichis | À effectuer sur la version publique | Non effectué |
| Balises Open Graph et aperçu de partage | Balises ajoutées sur les six pages; image existante `images/accueil.jpg` | Code vérifié; aperçu Facebook à tester après publication |

## 9. Mesurer après les corrections

Relancer Lighthouse sur les mêmes pages avec les mêmes réglages qu'à l'étape 3. Exporter les rapports après dans `audit/`, puis reporter les scores exacts ci-dessous.

| Page | SEO avant | SEO mesuré après corrections antérieures | Accessibilité avant | Accessibilité mesurée après corrections antérieures | Performance avant | Performance mesurée après corrections antérieures | Bonnes pratiques avant | Bonnes pratiques mesurées après corrections antérieures |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| Accueil | 61 | 100 | 91 | 100 | 75 | 100 | 96 | 96 |
| Bouquets | À relever | 100 | À relever | 100 | À relever | 75 | À relever | 96 |
| Ateliers | À relever | À relever | À relever | À relever | À relever | À relever | À relever | À relever |
| Livraison | À relever | À relever | À relever | À relever | À relever | À relever | À relever | À relever |
| Contact | À relever | À relever | À relever | À relever | À relever | À relever | À relever | À relever |
| Mentions légales | À relever | À relever | À relever | À relever | À relever | À relever | À relever | À relever |

Ne pas inscrire de score avant d'avoir lu le rapport correspondant. Vérifier notamment le seuil SEO demandé (95) et qu'il n'y a pas de baisse en accessibilité ou en performance. Les rapports enregistrés ont été faits avant l'ajout des nouvelles métadonnées, du JSON-LD et des descriptions ci-dessus; refaire les mesures après ces changements.

La tentative de mesure de Bouquets du 2026-12-02 à 14 h 19 a échoué (`NO_FCP` : aucun contenu affiché pendant le chargement). Les scores contenus dans cet export sont des zéros/valeurs indisponibles liés à l'échec; ils ne sont pas reportés dans le tableau. Le rapport valide suivant, effectué à 14 h 26, affiche SEO 100, Performance 75, Accessibilité 100 et Bonnes pratiques 96. Aucun rapport « avant » de Bouquets n'a encore été fourni; les comparaisons avant/après restent à compléter.

### Mesure intermédiaire de l'accueil

Les rapports avant (11 h 48) et après la correction du titre seulement (12 h 15) affichent respectivement **SEO 61, Performance 75, Accessibilité 91 et Bonnes pratiques 96**. Ils ont été capturés sur Moto G Power, avec Slow 4G, Lighthouse 13.5.0 et Chromium 157. Le rapport après titre signale encore le blocage d'indexation.

Le rapport du 2026-12-02 à 12 h 29, après les corrections d'indexation, des textes alternatifs et de la hiérarchie des titres, mais avant le remplacement du JPG, affiche **SEO 100, Performance 74, Accessibilité 100 et Bonnes pratiques 96**. À cette étape, la performance était inférieure d'un point à la mesure initiale.

Le rapport du 2026-12-02 à 14 h 36, après le remplacement de `accueil.jpg` par `accueil.svg`, affiche **SEO 100, Performance 100, Accessibilité 100 et Bonnes pratiques 96**. Les audits d'indexation, d'attributs `alt` et d'ordre des titres passent. Par rapport à la mesure initiale, aucun des quatre scores n'a baissé dans ce rapport. Ce rapport précède toutefois l'ajout des nouvelles meta descriptions, balises Open Graph et données structurées; il ne constitue donc pas la mesure finale de la version actuelle.

## 10. Préparer le compte rendu

Rédiger `message-cliente.md` avec des mots simples : ce qui a été constaté, ce qui a été corrigé, les résultats réellement mesurés et ce qui reste à faire. Ne pas promettre une position dans Google ni un délai d'indexation.