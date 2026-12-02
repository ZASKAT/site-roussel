# Prompt et vérification des textes des bouquets

### Prompt utilisé pour les descriptions

> À partir du champ `notes` de chaque bouquet dans `data/bouquets.json`, rédige une description courte en français. N'ajoute aucun fait qui ne figure pas dans les notes. Ne reprends aucun nom ni détail personnel. N'inclus pas l'offre de livraison gratuite qui a expiré en mai 2026. Conserve les conditions de saison et de disponibilité telles qu'elles sont notées. Si une information est ambiguë, ne la devine pas. Ne modifie pas les textes alternatifs déjà vérifiés à partir des illustrations.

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
| `bouquet-du-marche` | Bouquet composé de renoncules, de marguerites et de brins de lavande. Sa composition change chaque semaine selon les fleurs disponibles chez les producteurs. | Conforme aux notes; composition variable conservée. | Illustration d'un bouquet de fleurs orange, jaunes, blanches et bordeaux avec des brins violets dans un vase | Vérifié dans l'illustration | Retenu; description et alt dans `data/bouquets.json`; alt également dans `index.html` |
| `roses-anciennes` | Roses parfumées en camaïeu de framboise, issues d'un rosiériste de Touraine. | Conforme aux notes; nom et détail de la cliente supprimés. | Illustration de fleurs rondes roses, framboise et bordeaux dans un vase | Vérifié dans l'illustration | Retenu; détail personnel omis. |
| `champetre` | Fleurs des champs, lavande et feuillages, dans un esprit de bord de Loire. | Conforme aux notes. | Illustration de fleurs blanches et jaunes avec des brins violets dans un vase | Vérifié dans l'illustration | Retenu. |
| `douceur-de-maman` | Bouquet proposé pour la fête des mères, avec des pivoines roses si la saison le permet, sinon des renoncules roses. | Conforme aux notes; conditions saisonnières conservées; livraison offerte expirée omise. | Illustration d'un bouquet de fleurs roses et blanches avec des touches de jaune dans un vase vert | Vérifié dans l'illustration | Retenu; promotion expirée omise. |
| `blanc-pur` | Roses blanches, lisianthus et eucalyptus. Cette composition ne contient pas de lys. | Conforme aux notes; mention d'absence de lys conservée, motif personnel omis. | Illustration de fleurs blanches et jaune pâle avec des tiges vertes dans un vase | Vérifié dans l'illustration | Retenu. |
| `le-petit-mot` | Petit bouquet rond à offrir pour dire merci. | Conforme aux notes; affirmation « le moins cher » omise. | Illustration de fleurs jaunes, blanches et bordeaux dans un petit vase | Vérifié dans l'illustration | Retenu. |
| `soleil-d-automne` | Tournesols, chrysanthèmes orangés et branches de baies. Proposé de septembre à novembre. | Conforme aux notes; période de disponibilité conservée. | Illustration de fleurs orange, jaunes, blanches et bordeaux avec des tiges violettes dans un vase vert | Vérifié dans l'illustration | Retenu; disponibilité saisonnière à respecter. |
| `hommage` | Gerbe en tons blancs et verts pour les obsèques, livrée directement au funérarium de Blois. | Conforme aux notes. | Illustration d'un bouquet de fleurs blanches et de feuillages verts dans un vase | Vérifié dans l'illustration | Retenu. |
| `bienvenue-bebe` | Composition aux tons pastel avec des roses et du gypsophile. Livraison possible à la maternité après accord du service. | Conforme aux notes; condition de livraison conservée. | Illustration de fleurs roses et blanches avec des touches de bleu dans un vase | Vérifié dans l'illustration | Retenu. |
| `pivoine-poudree` | Pivoines roses, eucalyptus et gypsophile. Proposé uniquement en mai et en juin. | Conforme aux notes; période de disponibilité conservée. | Illustration de fleurs rondes roses et framboise dans un vase | Vérifié dans l'illustration | Retenu; disponibilité saisonnière à respecter. |
| `orchidee-blanche` | Orchidée blanche en pot avec cache-pot en zinc. Un arrosage par semaine lui suffit et elle peut durer plusieurs semaines. | Conforme aux notes; entretien et durée indiqués par la cliente conservés sans promesse supplémentaire. | Illustration de fleurs blanches et roses avec des fleurs framboise dans un vase vert | Vérifié dans l'illustration | Retenu. |
| `coup-de-coeur` | Grande composition de roses rouges et d'anémones, un coup de cœur pour la Saint-Valentin. | Conforme aux notes; aucun nom de personne repris. | Illustration de cinq fleurs rondes rouges, roses et bordeaux dans un vase | Vérifié dans l'illustration | Retenu. |

Les descriptions retenues sont enregistrées dans les champs `description` de `data/bouquets.json`. Elles sont vérifiées par comparaison avec les notes du dépôt; la cliente doit confirmer les informations commerciales avant publication.