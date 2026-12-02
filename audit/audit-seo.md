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
| À compléter | À compléter | À compléter | À compléter |
| À compléter | À compléter | À compléter | À compléter |
| À compléter | À compléter | À compléter | À compléter |

## 3. Mesurer avant les corrections

Avant de modifier le code, lancer Lighthouse pour chaque page. Enregistrer les exports HTML dans `audit/` et noter les mêmes catégories et réglages pour pouvoir comparer après.

| Page | URL testée | Appareil / réglages | Fichier du rapport |
|---|---|---|---|
| Accueil | `http://localhost:8080/` | À compléter | `lighthouse-avant-accueil.html` |
| Bouquets | `http://localhost:8080/bouquets` | À compléter | À compléter |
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
| 1 | Accueil (`index.html`) | P1 — Important | Le titre de la page était générique et ne précisait ni la boutique ni la ville. | Avant : `<title>Accueil</title>` dans le `<head>` de `index.html`. | Remplacé par le titre demandé; voir le `<head>` de `index.html`. | Après : vérifier le `<title>` dans le `<head>` et confirmer le nouveau titre dans le rapport Lighthouse après. | À renseigner |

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
| `robots.txt` autorise les pages destinées à l'indexation | À compléter | À vérifier |
| `sitemap.xml` est lisible et contient les URL canoniques | À compléter | À vérifier |
| JSON-LD `Florist` cohérent avec les informations fournies | À compléter | À vérifier |
| Test des résultats enrichis | Outil, date et résultat à noter | À vérifier |
| Balises Open Graph et aperçu de partage | Extrait ou capture à joindre | À vérifier |

## 9. Mesurer après les corrections

Relancer Lighthouse sur les mêmes pages avec les mêmes réglages qu'à l'étape 3. Exporter les rapports après dans `audit/`, puis reporter les scores exacts ci-dessous.

| Page | SEO avant | SEO après | Accessibilité avant | Accessibilité après | Performance avant | Performance après | Bonnes pratiques avant | Bonnes pratiques après |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| Accueil | À relever | À relever | À relever | À relever | À relever | À relever | À relever | À relever |
| Bouquets | À relever | À relever | À relever | À relever | À relever | À relever | À relever | À relever |
| Ateliers | À relever | À relever | À relever | À relever | À relever | À relever | À relever | À relever |
| Livraison | À relever | À relever | À relever | À relever | À relever | À relever | À relever | À relever |
| Contact | À relever | À relever | À relever | À relever | À relever | À relever | À relever | À relever |
| Mentions légales | À relever | À relever | À relever | À relever | À relever | À relever | À relever | À relever |

Ne pas inscrire de score avant d'avoir lu le rapport correspondant. Vérifier notamment le seuil SEO demandé (95) et qu'il n'y a pas de baisse en accessibilité ou en performance.

## 10. Préparer le compte rendu

Rédiger `message-cliente.md` avec des mots simples : ce qui a été constaté, ce qui a été corrigé, les résultats réellement mesurés et ce qui reste à faire. Ne pas promettre une position dans Google ni un délai d'indexation.