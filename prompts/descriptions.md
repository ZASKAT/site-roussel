# Prompt et vérification des textes des bouquets

## Prompt utilisé

Colle ici le prompt exact que tu as donné à l'assistant. Si tu reprends le modèle ci-dessous, garde-le comme prompt utilisé et note les éventuelles modifications.

Pour cette correction, la demande exacte était : « donne des alt aux images pertinentes et rends cohereant l'ordre des titres ». Aucun texte de description de bouquet n'a été produit dans cette étape. Les textes alternatifs ci-dessous décrivent les illustrations visibles; les noms d'espèces ne sont pas ajoutés quand le dessin ne permet pas de les identifier.

### Modèle de prompt

> À partir des notes de chaque bouquet dans `data/bouquets.json`, propose une description courte et un texte alternatif en français. N'ajoute aucun fait qui ne figure pas dans les notes. Ne reprends pas de nom ni de détail personnel. N'inclus pas de promotion expirée. Pour le texte alternatif, vérifie l'illustration associée : décris ce qui est réellement visible et n'affirme pas qu'une espèce est représentée si l'image ne permet pas de l'identifier. Conserve une proposition par bouquet avec son identifiant. Signale les faits incertains au lieu de les deviner.

## Vérification avant publication

Pour chaque proposition :

- Comparer les fleurs, couleurs, occasions, saisons, prix ou conditions de livraison aux notes de ce bouquet.
- Vérifier le texte alternatif en regardant le fichier image lui-même; les notes seules ne prouvent pas ce que montre l'illustration.
- Retirer les détails personnels, les promotions expirées et toute promesse non étayée.
- Corriger la formulation, puis marquer le résultat comme vérifié seulement après cette lecture.

| Bouquet / identifiant | Description proposée | Vérification avec les notes | Texte alternatif proposé | Vérification visuelle de l'image | Décision / correction |
|---|---|---|---|---|---|
| `bouquet-du-marche` | Non produite | Non vérifiée | Illustration d'un bouquet de fleurs orange, jaunes, blanches et bordeaux avec des brins violets dans un vase | Vérifié dans l'illustration | Retenu; recopié dans `data/bouquets.json` et `index.html` |
| `roses-anciennes` | Non produite | Non vérifiée | Illustration de fleurs rondes roses, framboise et bordeaux dans un vase | Vérifié dans l'illustration | Retenu; recopié dans `data/bouquets.json` et `index.html` |
| `champetre` | Non produite | Non vérifiée | Illustration de fleurs blanches et jaunes avec des brins violets dans un vase | Vérifié dans l'illustration | Retenu; recopié dans `data/bouquets.json` et `index.html` |
| `douceur-de-maman` | Non produite | Non vérifiée | Illustration d'un bouquet de fleurs roses et blanches avec des touches de jaune dans un vase vert | Vérifié dans l'illustration | Retenu; recopié dans `data/bouquets.json` |
| `blanc-pur` | Non produite | Non vérifiée | Illustration de fleurs blanches et jaune pâle avec des tiges vertes dans un vase | Vérifié dans l'illustration | Retenu; recopié dans `data/bouquets.json` |
| `le-petit-mot` | Non produite | Non vérifiée | Illustration de fleurs jaunes, blanches et bordeaux dans un petit vase | Vérifié dans l'illustration | Retenu; recopié dans `data/bouquets.json` |
| `soleil-d-automne` | Non produite | Non vérifiée | Illustration de fleurs orange, jaunes, blanches et bordeaux avec des tiges violettes dans un vase vert | Vérifié dans l'illustration | Retenu; recopié dans `data/bouquets.json` |
| `hommage` | Non produite | Non vérifiée | Illustration d'un bouquet de fleurs blanches et de feuillages verts dans un vase | Vérifié dans l'illustration | Retenu; recopié dans `data/bouquets.json` |
| `bienvenue-bebe` | Non produite | Non vérifiée | Illustration de fleurs roses et blanches avec des touches de bleu dans un vase | Vérifié dans l'illustration | Retenu; recopié dans `data/bouquets.json` |
| `pivoine-poudree` | Non produite | Non vérifiée | Illustration de fleurs rondes roses et framboise dans un vase | Vérifié dans l'illustration | Retenu; recopié dans `data/bouquets.json` |
| `orchidee-blanche` | Non produite | Non vérifiée | Illustration de fleurs blanches et roses avec des fleurs framboise dans un vase vert | Vérifié dans l'illustration | Retenu; recopié dans `data/bouquets.json` |
| `coup-de-coeur` | Non produite | Non vérifiée | Illustration de cinq fleurs rondes rouges, roses et bordeaux dans un vase | Vérifié dans l'illustration | Retenu; recopié dans `data/bouquets.json` |

Les textes finaux validés doivent ensuite être copiés dans les champs correspondants de `data/bouquets.json`.