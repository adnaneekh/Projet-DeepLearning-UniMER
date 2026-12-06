# Rapport : le pipeline UniMER sur le jeu de données de DEVA (CMU-MOSI)

## Objectif

Appliquer **le même pipeline que notre projet UniMER** (sur MELD) au **jeu de données de l'article DEVA**, et vérifier si l'idée de DEVA (décrire la voix et le visage avec des mots) améliore le résultat.

- **UniMER** : Qin & Anastasiu, *UniMER*, EMNLP 2026.
- **DEVA** : Wu et al., *Enriching Multimodal Sentiment Analysis through Textual Emotional Descriptions of Visual-Audio Content*, AAAI 2025.

## Données

**CMU-MOSI**, le jeu anglais de DEVA : 2 199 extraits de vidéos YouTube où une personne donne son avis sur un film, notés de −3 (très négatif) à +3 (très positif). Le découpage est celui de DEVA : 1 284 extraits d'entraînement, 229 de validation (non utilisés) et 686 de test.

## Méthode

### Le pipeline UniMER, inchangé

| | Projet UniMER (MELD) | Ce travail (MOSI) |
| --- | --- | --- |
| Modèle | Gemma-3-12B gelé en 4 bits + LoRA (r = 64, α = 128) | identique |
| Entrée | `[CTX] 8 énoncés précédents [UTT] phrase [SEP]` | identique |
| Tâche | 7 classes (émotions) | 7 classes (niveaux −3 à +3) |
| Perte | entropie croisée pondérée (nombre effectif d'exemples, β = 0,9999) + lissage 0,15 | identique |
| Pooling | prototypes, un par classe | identique |
| Taux d'apprentissage | 5e-5 constant | identique |
| Époques / lot | 1 / 48 | 3 / 24 |

La dernière ligne est la seule différence. C'est le réglage que l'article UniMER utilise lui-même pour ses jeux plus petits que MELD (M3ED, AkaCE) : MOSI est 8 fois plus petit que MELD.

Pour comparer avec DEVA, on transforme les 7 probabilités en un **score attendu** : la somme des probabilités multipliées par les niveaux, qui donne un nombre entre −3 et +3. On calcule ainsi les métriques de DEVA (Acc-2, F1, Acc-5, MAE, corrélation). L'Acc-7 et la macro-F1 viennent de la classe la plus probable.

### Les descriptions de DEVA

Elles sont calculées à partir des vidéos, puis ajoutées au texte après `[MMS]` :
- **Voix** : hauteur, volume, *jitter* et *shimmer*, chacun classé *low / normal / high*. Exemple : « *The speaker made such a tone: high pitch, high loudness, low jitter, normal shimmer.* »
- **Visage** : les mouvements du visage (*Action Units*, tableau 2 de DEVA) présents sur au moins 3 images de suite, en gardant les 4 qui durent le plus longtemps. Exemple : « *The speaker made such an expression: raise inner brow, raise outer brow, part lip.* »

Les plus fréquentes sont *part lip* (2 010 extraits), *raise outer brow* (1 333), *tighten lid* (1 314) et *raise inner brow* (1 227). La voix est décrite pour 100 % des extraits, le visage pour au moins 99,5 %.

## Résultats (test, 686 extraits)

| Variante | Graines | Acc-2 (nég/non nég) | Acc-2 (nég/pos) | F1 (nég/pos) | Acc-5 | Acc-7 | MAE ↓ | Corr | Macro-F1 (7) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Modèle gelé + régression logistique (sans LoRA) | 1 | 60,6 | 60,7 | 60,9 | 29,2 | 26,4 | 1,357 | 0,257 | 20,4 |
| **UniMER, texte seul** | 3 | 84,2 ± 0,8 | 87,1 ± 0,7 | 86,8 ± 0,7 | 49,6 ± 0,6 | **51,0 ± 1,7** | **0,684 ± 0,016** | **0,878 ± 0,005** | 47,5 ± 3,4 |
| **UniMER, texte + voix + visage** | 3 | **85,3 ± 1,1** | **88,3 ± 0,8** | **88,1 ± 0,9** | 48,9 ± 3,0 | 50,0 ± 2,7 | 0,703 ± 0,046 | 0,872 ± 0,005 | **48,7 ± 2,6** |
| DEVA, article (texte + audio + vidéo + descriptions) | – | 84,40 | 86,29 | 86,30 | **51,78** | 46,32 | 0,730 | 0,787 | – |
| DEVA, texte + descriptions seulement (tableau 5) | – | 82,07 | 84,15 | 84,21 | – | 43,29 | 0,751 | 0,773 | – |
| DEVA, sans descriptions (tableau 5) | – | 82,36 | 84,15 | 84,19 | – | 43,00 | 0,744 | 0,784 | – |
| ALMT (tableau 3 de DEVA) | – | 83,24 | 85,37 | 85,46 | 50,29 | 44,75 | 0,738 | 0,776 | – |
| Self-MM (tableau 3 de DEVA) | – | 82,54 | 84,45 | 84,44 | 52,22 | 45,56 | 0,719 | 0,794 | – |

### Résultat par graine

| Graine | Texte seul : Acc-2 / Acc-7 / MAE | Texte + voix + visage : Acc-2 / Acc-7 / MAE | Écart d'Acc-2 |
| --- | --- | --- | --- |
| 42 | 86,6 / 50,9 / 0,683 | 87,2 / 46,9 / 0,684 | +0,6 |
| 123 | 86,7 / 49,0 / 0,704 | 89,2 / 53,5 / 0,659 | +2,5 |
| 456 | 88,1 / 53,2 / 0,666 | 88,6 / 49,6 / 0,766 | +0,5 |

(Acc-2 dans la convention négatif / positif.)

## Analyse

**1. Le pipeline UniMER fait mieux que DEVA.** Sur MOSI, il dépasse DEVA sur presque toutes les métriques, même en texte seul :
- en Acc-2 négatif / positif : +0,8 point en texte seul, +2,0 avec les descriptions (dans l'autre convention, le texte seul est au niveau de DEVA : 84,2 contre 84,4) ;
- +3,7 à +4,7 points d'Acc-7 ;
- une MAE plus basse (0,684 contre 0,730) ;
- une corrélation nettement plus haute (0,878 contre 0,787).

Seule l'Acc-5 reste un peu en dessous (49,6 contre 51,8). Les méthodes de DEVA entraînent de petits réseaux, alors qu'un grand modèle de langue (12 milliards de paramètres) comprend beaucoup mieux le texte des avis.

**2. LoRA fait l'essentiel, comme sur MELD.** Sans adaptation, le modèle gelé n'obtient que 60,7 d'Acc-2. Avec LoRA, il passe à 87,1, soit +26 points (sur MELD : +27,7 points de macro-F1).

**3. Les descriptions de DEVA aident un peu, sans que ce soit prouvé.** Avec la voix et le visage, l'Acc-2 gagne +1,2 point en moyenne, et elle est meilleure avec chacune des 3 graines (+0,6, +2,5, +0,5). Mais l'écart reste du même ordre que la variation entre graines, et le test de Welch donne p = 0,20 : **ce n'est pas significatif**. L'Acc-7 et la MAE ne s'améliorent pas : la MAE varie beaucoup d'une graine à l'autre (0,659 à 0,766). Dans DEVA, les descriptions apportent environ +2 points (86,28 contre 84,15). L'explication la plus probable : un grand modèle de langue tire déjà presque toute l'information du texte, donc des descriptions approximatives de la voix et du visage ajoutent peu.

**4. Le modèle utilise les descriptions, mais faiblement.** On lui a donné la même phrase avec trois vidéos décrites différemment :

| Phrase | Sourire, voix animée | Sourcils froncés, voix basse | Visage neutre |
| --- | --- | --- | --- |
| *It was okay, nothing special.* | −0,28 | −0,41 | −0,24 |
| *Well, that was certainly an interesting movie.* | 0,55 | 0,41 | 0,49 |
| *I don't know what to say about it.* | −1,10 | −1,13 | −0,97 |

Le sourire rend le score un peu plus positif que les sourcils froncés, mais l'effet est petit (0,03 à 0,14 point). C'est le texte qui décide.

**5. Les avis positifs sont sous-estimés.** L'étude fine (comme le tableau 7 de DEVA, figure `etude_fine.png`, variante texte seul) montre une erreur faible pour les scores négatifs ou neutres, et forte pour les scores positifs :

| Intervalle de score | [−3, −2) | [−2, −1) | [−1, 0) | [0, 1) | [1, 2) | [2, 3] |
| --- | --- | --- | --- | --- | --- | --- |
| Nombre d'extraits | 96 | 167 | 116 | 124 | 104 | 79 |
| MAE | 0,654 | 0,459 | 0,376 | 0,568 | 0,988 | 1,305 |

Sur le nuage de points, les prédictions sont presque toutes sous la diagonale pour les avis positifs. Cause probable : la pondération des classes d'UniMER. Le niveau −3 est très rare à l'entraînement (24 extraits), donc il reçoit le plus gros poids (3,44, contre 1,80 pour +3 et 0,27 pour +2). Le modèle est ainsi poussé vers les scores négatifs. C'est la même pondération qui faisait trop prédire *fear* sur MELD.

**6. Les prototypes.** Comme sur MELD, les têtes de classe regardent surtout la fin de l'entrée (`[SEP]`), avec quelques différences entre têtes (figure `attention_prototypes.png`, sur un modèle texte seul et l'exemple « *oh my gosh bad movie* »).

## Limites

- **Ablation incomplète.** Les variantes voix seule, visage seul et moyenne du TP n'ont pas été lancées : la session Kaggle (11 h) a servi aux 6 entraînements principaux (3 graines × 2 variantes, 80 à 96 minutes chacun). On ne sait donc pas si la voix ou le visage aide le plus.
- **Fichiers de résultats perdus.** Les prédictions brutes n'ont pas pu être récupérées : la session Kaggle s'est terminée avant le téléchargement de l'archive. Tous les chiffres de ce rapport viennent des sorties du notebook exécuté. Pour la même raison, on n'a pas pu calculer la part d'attention donnée aux descriptions, ni tracer l'étude fine de la variante avec descriptions.
- **Outils.** Le visage est analysé avec MediaPipe au lieu d'OpenFace, et la voix avec nos propres mesures au lieu d'OpenSMILE. Quelques extraits (au plus 0,5 %) n'ont pas de description du visage : au démarrage, le modèle de détection a été lu avant la fin de son téléchargement.
- **Comparaison avec DEVA.** Notre modèle voit aussi les 8 extraits précédents de la même vidéo, alors que DEVA analyse chaque extrait seul. DEVA est entraîné 80 époques en régression, avec sélection sur la validation ; nous entraînons 3 époques en classification, sans validation.
- **3 graines seulement.** Il faudrait plus de graines pour savoir si le gain de +1,2 point des descriptions est réel.

## Conclusion

Le pipeline UniMER, appliqué sans modification au jeu de données de DEVA, **obtient de meilleurs résultats que DEVA** (88,3 d'Acc-2 contre 86,3, 0,87 de corrélation contre 0,79). L'idée de DEVA, décrire la voix et le visage avec des mots, apporte un **petit gain régulier mais non significatif** avec un grand modèle de langue, qui comprend déjà très bien le texte. Les pistes les plus prometteuses sont :
- revoir la pondération des classes pour les scores positifs ;
- tester plus de graines ;
- remplacer les descriptions fixes par les descriptions plus riches d'UniMER (générées par un LLM multimodal).
