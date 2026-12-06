# Rapport : reproduire UniMER sur MELD

## Ce que j'ai fait

J'ai repris la méthode de l'article UniMER pour reconnaître l'émotion de chaque phrase d'un dialogue de la série *Friends* (jeu de données MELD, 7 émotions). J'ai travaillé uniquement sur le texte, sans la vidéo.

- **Modèle :** Gemma-3-12B. Ses poids sont gelés et chargés en 4 bits (QLoRA) pour tenir sur les GPU de Kaggle.
- **Adaptation :** LoRA (r = 64, α = 128) sur les couches d'attention et du MLP. Seuls 2,1 % des paramètres sont entraînés (262 millions sur 12,4 milliards), contre 2,4 % dans l'article.
- **Entrée :** les 8 phrases précédentes du dialogue servent de contexte, avec le nom de la personne qui parle, et l'entrée est coupée à 256 tokens.
- **Entraînement :** 1 époque, lot de 48, taux d'apprentissage 5e-5. Les émotions rares comptent plus dans la perte (pondération par le nombre effectif d'exemples, β = 0,9999), avec un lissage des étiquettes de 0,15.
- **Données :** 9 989 phrases pour l'entraînement et 2 610 pour le test (MELD complet). Une seule graine (42).

## Résultats sur le test

| Variante | Exactitude | F1 pondéré | Macro-F1 |
| --- | --- | --- | --- |
| Toujours répondre « neutral » | 48,1 | 31,3 | 9,3 |
| Modèle gelé + régression logistique (sans adaptation) | 38,4 | 39,2 | 24,7 |
| LoRA + moyenne (méthode du TP) | 66,5 | 66,3 | 52,0 |
| LoRA + prototypes (partie B) | 67,2 | 66,6 | 52,4 |
| Article : système complet (texte + vidéo, prototypes) | 71,1 | 70,7 | 58,7 |
| Article : sans prototypes | 70,6 | 70,4 | 57,3 |
| Article : texte seul, sans prototypes | 69,9 | 69,3 | 54,6 |
| Article : sans prototypes ni LoRA | 66,7 | 65,6 | 49,7 |

Les chiffres de l'article viennent de son tableau 7 (une seule graine, 42).

**F1 par classe (meilleure variante : prototypes)**

| Émotion | Précision | Rappel | F1 | Exemples de test |
| --- | --- | --- | --- | --- |
| neutral | 0,76 | 0,86 | 0,81 | 1256 |
| anger | 0,78 | 0,39 | 0,52 | 345 |
| disgust | 0,36 | 0,47 | 0,41 | 68 |
| fear | 0,19 | 0,48 | 0,28 | 50 |
| joy | 0,78 | 0,47 | 0,58 | 402 |
| sadness | 0,54 | 0,40 | 0,46 | 208 |
| surprise | 0,52 | 0,74 | 0,61 | 281 |

## A1. Un modèle qui répond toujours « neutral »

Près d'une phrase sur deux du test est neutre (48,1 %). Un modèle qui répond toujours « neutral » a donc **48,1 % d'exactitude** sans rien comprendre aux émotions. Pourtant, sa macro-F1 n'est que de 9,3 : il a 0 sur les six autres émotions.

L'exactitude est trompeuse parce qu'elle est dominée par la classe la plus fréquente. La macro-F1 fait la moyenne des 7 émotions avec le même poids pour chacune : *fear*, qui ne représente que 1,9 % du test, compte autant que *neutral*. C'est donc elle qui montre si le modèle reconnaît les émotions rares.

Notre modèle sans adaptation le montre bien. Il a une exactitude plus basse que « toujours neutral » (38,4 contre 48,1), mais une macro-F1 bien meilleure (24,7 contre 9,3). Il est en réalité plus utile, alors que l'exactitude seule le ferait paraître moins bon.

## A2. Comparaison avec l'article

Notre meilleure variante obtient **67,2 / 66,6 / 52,4** (exactitude / F1 pondéré / macro-F1). Le système complet de l'article obtient 71,1 / 70,7 / 58,7. Nous sommes donc à 3,9 points d'exactitude et 6,3 points de macro-F1 de l'article.

**LoRA est l'élément le plus important.** Il fait passer la macro-F1 de 24,7 (modèle gelé) à 52,4, soit +27,7 points. Dans l'article aussi, LoRA est l'élément qui compte le plus sur MELD : l'enlever fait perdre 7,6 points de macro-F1 (de 57,3 à 49,7).

D'où vient l'écart avec l'article ? Avec une seule graine, on ne peut donner que des explications probables :

- **Pas de vidéo.** C'est la cause la plus claire. Dans l'article, enlever la vidéo fait perdre 2,7 points de macro-F1 (de 57,3 à 54,6). La ligne « texte seul » de l'article n'a pas non plus de prototypes, donc la comparaison juste est avec notre variante LoRA + moyenne. L'écart n'est alors que de **3,4 points d'exactitude et 2,6 points de macro-F1**.
- **Moins de contexte** (8 phrases au lieu de 40). L'article dit que MELD est peu sensible à la longueur du contexte : l'effet devrait être faible.
- **Modèle en 4 bits.** Cela abîme un peu les représentations du modèle. Nous ne l'avons pas mesuré, mais QLoRA donne en général des résultats proches d'un modèle en 16 bits.
- **Entraînement plus simple.** Comme le TP, nous n'avons pas de calendrier cosinus, pas d'arrêt anticipé, pas de régularisation KL (λ = 0,02 dans l'article), et nos entrées sont coupées à 256 tokens au lieu de 1024.
- **Une seule graine.** Sur 5 graines, l'article obtient en moyenne 70,7 / 70,3 / 57,3, avec un écart-type de 1,3 point de macro-F1. Une partie de l'écart peut donc venir simplement du hasard.

## A3. L'émotion la plus difficile : *fear*

*Fear* a le F1 le plus bas : **27,6**. C'est une émotion rare : 268 phrases sur 9 989 à l'entraînement (2,7 %) et seulement 50 au test.

Le modèle trouve environ la moitié des vraies peurs (rappel 48 %). En revanche, il répond « fear » beaucoup trop souvent : sur 124 phrases prédites *fear*, seules 24 le sont vraiment (précision 19 %). Les fausses alarmes viennent surtout de *sadness* (34), *neutral* (30) et *joy* (17). C'est probablement un effet de la pondération : *fear* reçoit le poids le plus fort dans la perte (2,25), donc le modèle a tendance à la prédire « au cas où ».

Quand le modèle rate une vraie peur, il répond surtout *neutral* (11 fois), *surprise* (10 fois) ou *sadness* (4 fois). Exemples :

- **Prédit *neutral* :** « Look, we have enough, just walk away. » Le texte seul paraît calme. C'est justement l'exemple du tableau 1 de l'article : c'est la vidéo (visages inquiets) qui révèle la peur. Sans vidéo, le modèle ne peut pas la voir.
- **Prédit *surprise* :** « And you got a 'hate' from that?! Your taking a big leap there... » Le « ?! » ressemble à de la surprise.
- **Prédit *sadness* :** « I'm so sorry! » et « What if there is a reason why we can't have a baby? » L'inquiétude et la tristesse utilisent des mots très proches.

Ces erreurs montrent que la peur est souvent portée par la voix ou le visage plus que par les mots. Avec la vidéo, l'article obtient 39,6 de F1 sur *fear*.

Autre remarque : la plus grosse erreur en nombre n'est pas *fear*, c'est la confusion vers *neutral*. 131 phrases *joy* et 91 phrases *anger* sont classées *neutral*.

## A4. Pourquoi faire la moyenne des tokens plutôt que prendre le dernier

Gemma lit le texte de gauche à droite : chaque token ne voit que ceux qui sont avant lui. Le dernier token a donc vu toute la phrase, et on pourrait penser qu'il la résume. Mais le modèle a été entraîné à **prédire le mot suivant**, pas à résumer le sens. L'état du dernier token dépend donc beaucoup de ce dernier mot, qui est ici souvent `[SEP]` ou un signe de ponctuation.

La moyenne de tous les tokens (sans le remplissage) utilise l'information de toute la phrase. Elle donne un vecteur plus stable, qui ne dépend pas d'un seul token. C'est aussi un point de départ simple, avant d'essayer un pooling appris comme les prototypes (B7).

## B7. Expérience choisie : le pooling par prototypes

**Le principe** (schéma : `schema_prototypes.png`). Au lieu de faire une seule moyenne, on donne à chaque émotion son propre vecteur appris, appelé prototype. Pour chaque émotion, le prototype donne un score à chaque token, puis on fait une moyenne pondérée des tokens avec ces scores. On obtient ainsi 7 vecteurs, un par émotion, qu'on colle ensemble puis qu'on passe dans un petit réseau (équations 3 à 6 de l'article). L'idée : chaque émotion peut regarder les mots qui l'intéressent.

**Résultats :**

| | Exactitude | F1 pondéré | Macro-F1 |
| --- | --- | --- | --- |
| Moyenne (TP) | 66,5 | 66,3 | 52,0 |
| Prototypes | 67,2 | 66,6 | 52,4 |

Les prototypes font un peu mieux : +0,4 point de macro-F1, et un peu mieux sur les émotions rares (*fear* : 26,4 → 27,6 ; *disgust* : 40,0 → 40,8). Mais cet écart est plus petit que la variation d'une graine à l'autre dans l'article (1,3 point). **On ne peut donc pas conclure que les prototypes sont meilleurs.**

C'est cohérent avec l'article : sur MELD, enlever les prototypes ne coûte que 1,4 point de macro-F1. L'article montre que le gain grandit quand les classes sont plus déséquilibrées (−4,0 points sur AkaCE). Attention, dans l'article la comparaison se fait avec un pooling d'attention à plusieurs têtes, alors que la nôtre se fait avec la simple moyenne du TP.

**Les têtes regardent-elles des tokens différents ? Presque pas.** La différence moyenne entre les poids d'attention de deux têtes est de 0,0048, alors qu'une attention uniforme donnerait 0,0218 par token. Les 7 têtes regardent donc presque les mêmes tokens. Sur l'exemple de la figure d'attention, 28 % de l'attention va aux 3 derniers tokens (`[SEP]` et les crochets autour), contre 11 % si l'attention était uniforme : les têtes regardent nettement plus la fin de la phrase que les mots qui portent l'émotion. Comme le modèle lit de gauche à droite, ces derniers tokens ont vu toute la phrase et la résument déjà.

C'est l'**effondrement des têtes** que l'article cherche à éviter, et que le cours montre avec des prototypes identiques. Avec une seule époque, les prototypes n'ont sans doute pas eu le temps de se spécialiser. C'est ce qui explique un gain aussi faible.

## Limites

- **Une seule graine.** Des écarts d'environ 1 point entre variantes ne veulent rien dire sans plusieurs graines.
- **Pas de vidéo.** La principale idée de l'article (décrire la vidéo en texte) n'est pas testée.
- **Entraînement simplifié par rapport à l'article :** 8 phrases de contexte au lieu de 40, entrées coupées à 256 tokens, 1 époque à taux constant, pas de régularisation KL.
- **Peu d'exemples rares au test.** *Fear* n'a que 50 exemples : quelques erreurs de plus ou de moins changent son F1 de plusieurs points.
