# Rapport : reproduction d'UniMER sur MELD (pipeline du TP)

**Configuration.** gemma-3-12b-it, gelé et quantifié en 4 bits (QLoRA), LoRA r = 64, α = 128 sur les projections d'attention et du MLP, contexte de k = 8 énoncés avec le nom du locuteur, longueur maximale 256 tokens, 1 époque, lot effectif 48, lr = 5e-05, poids par nombre effectif d'exemples (β = 0,9999) et lissage ε = 0,15. Entraînement sur 9989 énoncés, test sur 2610, graine(s) [42].

## Tableau de résultats (test)

| variante | exactitude | F1_pondere | macro_F1 |
| --- | --- | --- | --- |
| toujours neutral | 48.1 | 31.3 | 9.3 |
| gelé + rég. log. (référence) | 38.4 | 39.2 | 24.7 |
| LoRA + mean | 66.5 | 66.3 | 52.0 |
| LoRA + prototype | 67.2 | 66.6 | 52.4 |
| article : complet (texte + vidéo, prototypes) | 71.1 | 70.7 | 58.7 |
| article : sans prototypes | 70.6 | 70.4 | 57.3 |
| article : texte seul, sans prototypes | 69.9 | 69.3 | 54.6 |
| article : sans prototypes ni LoRA | 66.7 | 65.6 | 49.7 |

## F1 par classe (prototype, graine 42)

|  | precision | rappel | F1 | support |
| --- | --- | --- | --- | --- |
| neutral | 0.759 | 0.863 | 0.807 | 1256 |
| anger | 0.78 | 0.391 | 0.521 | 345 |
| disgust | 0.36 | 0.471 | 0.408 | 68 |
| fear | 0.194 | 0.48 | 0.276 | 50 |
| joy | 0.782 | 0.465 | 0.583 | 402 |
| sadness | 0.535 | 0.404 | 0.46 | 208 |
| surprise | 0.524 | 0.744 | 0.615 | 281 |


## A1. Classifieur « toujours neutral »

Prédire toujours *neutral* donne **48,1 % d'exactitude**, mais une macro-F1 de seulement 9,3 : il ne reconnaît aucune émotion, et la macro-F1 lui donne 0 sur six classes sur sept. L'exactitude seule est trompeuse parce que *neutral* représente 48,1 % du test : un modèle peut obtenir une exactitude correcte en favorisant cette classe tout en ratant *fear* et *disgust*. La macro-F1, moyenne simple des F1 des 7 classes, donne autant de poids à *fear* (1,9 % du test) qu'à *neutral* : c'est elle qui révèle l'échec sur les classes rares. La référence sans adaptation (modèle gelé + régression logistique) obtient 38,4 % d'exactitude et 24,7 de macro-F1 : elle fait moins bien que « toujours neutral » en exactitude, alors que sa macro-F1 est supérieure : c’est la meilleure illustration des limites de l’exactitude.

## A2. Comparaison avec l'article

Notre meilleure variante (LoRA + prototypes) atteint **67,2 % d'exactitude, 66,6 de F1 pondéré et 52,4 de macro-F1**, contre 71,1 / 70,7 / 58,7 pour le système complet de l'article, soit un écart de 3,9 points d'exactitude et 6,3 points de macro-F1. LoRA apporte 27,7 points de macro-F1 par rapport au modèle gelé. Dans l'article, retirer LoRA (à partir de la version sans prototypes) coûte 7,6 points de macro-F1 sur MELD (tableau 7 : 57,3 → 49,7), le plus grand effet de son ablation.

Répartition probable de l'écart, avec prudence (une seule graine, pas d'expérience isolant chaque facteur) :
- **Absence de vidéo.** C'est la cause la mieux chiffrée : la ligne « texte seul » de l'article donne 69,9 / 69,3 / 54,6, soit 2,7 points de macro-F1 de moins que la même version avec vidéo (« sans prototypes », 57,3) : c'est le coût de l'absence de vidéo dans l'article. Cette ligne n'a pas non plus de prototypes, donc **la comparaison juste est avec notre variante LoRA + moyenne** : l'écart n'est plus que de 3,4 points d'exactitude et 2,6 points de macro-F1.
- **Contexte réduit** (k = 8 au lieu de 40). L'article indique que MELD est peu sensible à la longueur du contexte, et M3ED davantage : l’effet attendu est faible sur MELD.
- **Quantification en 4 bits.** Elle perturbe un peu les représentations du modèle gelé ; son effet n'est pas mesuré ici, mais QLoRA est en général proche d'un entraînement en 16 bits.
- **Autres différences** : les chiffres du tableau 7 viennent d'une seule graine (42) ; sur 5 graines, l’article obtient en moyenne 70,7 / 70,3 / 57,3. Il utilise aussi un calendrier cosinus avec échauffement, un arrêt anticipé, une régularisation KL (λ = 0,02, équation 7) et des entrées jusqu'à 1024 tokens. Nous suivons le TP : une seule graine, un taux constant, pas de terme KL et des entrées tronquées à 256 tokens.

## A3. Classe la plus faible

La classe au F1 le plus faible est **fear** (F1 = 27,6, rappel 48,0, précision 19,4, 50 exemples de test). Elle représente 2,7 % de l'entraînement (268 exemples sur 9989), donc reste rare malgré la pondération. Causes probables : elle partage des indices textuels avec des émotions proches (voir ses confusions ci-dessous) ; et beaucoup d'énoncés de MELD sont courts, avec une émotion portée surtout par la voix ou le visage. Exemples mal classés :

- prédit **neutral** : `'re way ahead of the game. Ross: Oh my god. Chandler: What? Ross: There's something new in the bowl. [UTT] Chandler: Look, we have enough, just walk away. [SEP]`
- prédit **surprise** : `e told me something about you wanting to rip your arm off and throw it at me. [UTT] Joey: And you got a 'hate' from that?! Your taking a big leap there... [SEP]`
- prédit **sadness** : `oman named Wendy Bagina.  What is that? Chandler: Sounds like two people are really enjoying the Dewey decimal system. [UTT] Female Student: I’m so sorry! [SEP]`
- prédit **sadness** : `[CTX] none [UTT] Chandler: Yeah, but what if it's not? What if there    is a reason why we can't have a baby? [SEP]`

Ses confusions principales : neutral (11), surprise (10), sadness (4).


## A4. Pourquoi la moyenne des états cachés plutôt que le dernier token

Gemma est un modèle **causal** : chaque token ne voit que les tokens précédents. En principe, le dernier token résume donc toute l'entrée, mais son état caché a été entraîné à **prédire le token suivant**, pas à représenter le sens de la phrase. Il dépend fortement de ce dernier token (souvent `[SEP]` ou une ponctuation). La moyenne sur tous les vrais tokens (le remplissage étant exclu par le masque) utilise l'information de chaque position, donne un vecteur plus stable, et ne dépend pas d'un seul token. C'est aussi un point de départ simple pour comparer avec un pooling appris, comme les prototypes (B7).


## B7. Expérience choisie : pooling par prototypes de classe

Nous avons remplacé la moyenne par le pooling par prototypes de l'article (équations 3 à 6 : un prototype appris par classe, un softmax sur les tokens par classe, puis un MLP sur les 7 vecteurs concaténés). Résultats :

| | Exactitude | F1 pondéré | Macro-F1 |
| --- | --- | --- | --- |
| Moyenne (TP) | 66,5 | 66,3 | 52,0 |
| Prototypes | 67,2 | 66,6 | 52,4 |

L'écart de macro-F1 vaut **0,4 point(s)** et reste inférieur à l'écart-type entre graines de l'article (1,3 point de macro-F1) : on ne peut pas conclure qu'une variante est meilleure. Par classe (F1, moyenne → prototypes) : fear 26,4 → 27,6, disgust 40,0 → 40,8. Dans l'article lui-même, retirer les prototypes ne coûte que 1,4 point de macro-F1 sur MELD avec une seule graine (tableau 7), alors que l'écart-type entre ses 5 graines est de 1,3 point ; l'article note que le gain grandit avec le déséquilibre (−4,0 points sur AkaCE). Attention : dans l'article, la version « sans prototypes » utilise un pooling d'attention multi-tête classique, alors que notre référence est la simple moyenne du TP. La différence moyenne entre les distributions d'attention des têtes vaut 0,0048, pour un poids uniforme de 0,0218 : les têtes regardent en grande partie les mêmes tokens, ce qui limite l’intérêt d’une tête par classe. C'est l'effondrement des têtes que l'article cherche à éviter (et que le cours illustre avec des prototypes identiques) : avec une seule époque, les prototypes n'ont probablement pas eu le temps de se spécialiser par classe. Sur l'exemple de la figure, 27,6 % de l'attention va aux 3 derniers tokens (`[SEP]` et les crochets qui l'entourent), contre 10,7 % pour une attention uniforme : les têtes regardent nettement plus la fin de l'entrée que les autres mots. Le modèle étant causal, ces positions finales ont vu toute l'entrée et la résument déjà.

## Limites

- Une seule graine : les écarts de l'ordre de 1 point entre variantes ne sont pas interprétables sans plusieurs graines.
- Pas de vidéo : l'apport principal de l'article (les résumés multimodaux) n'est pas testé.
- Contexte de 8 énoncés au lieu de 40, entrées tronquées à 256 tokens, 1 époque à taux constant, sans la régularisation KL de l'article (comme dans le TP).
- Les classes rares restent les plus difficiles : leur F1 dépend de quelques dizaines d'exemples de test.
