# Reconnaissance des émotions avec un grand modèle de langue : UniMER sur MELD et sur le jeu de données de DEVA

Reproduction de l'article **UniMER** (Qin & Anastasiu, EMNLP 2026) avec Gemma-3-12B, quantifié en 4 bits et adapté avec LoRA (QLoRA), puis application du même pipeline au jeu de données de l'article **DEVA** (Wu et al., AAAI 2025).

## Contenu

| Dossier | Contenu |
| --- | --- |
| `1_UniMER_MELD/` | Reproduction d'UniMER sur MELD (série *Friends*, 7 émotions) : notebook exécuté, réponses aux questions, rapport, résultats et figures |
| `2_UniMER_DEVA_MOSI/` | Le même pipeline sur CMU-MOSI, le jeu de données de DEVA, avec les descriptions de la voix et du visage : notebook exécuté, rapport et figures |
| `presentation/` | Présentation du projet (3 diapositives) |

## Résultats principaux

**MELD (test, 2 610 énoncés)**

| Variante | Exactitude | Macro-F1 |
| --- | --- | --- |
| Toujours « neutral » | 48,1 | 9,3 |
| Modèle gelé, sans LoRA | 38,4 | 24,7 |
| LoRA + moyenne des états cachés | 66,5 | 52,0 |
| LoRA + prototypes | **67,2** | **52,4** |
| Article UniMER, texte seul | 69,9 | 54,6 |

**CMU-MOSI (test, 686 extraits, 3 graines)**

| Variante | Acc-2 | F1 | MAE | Corrélation |
| --- | --- | --- | --- | --- |
| UniMER, texte seul | 87,1 ± 0,7 | 86,8 | 0,684 | 0,878 |
| UniMER, texte + voix + visage | **88,3 ± 0,8** | **88,1** | 0,703 | 0,872 |
| DEVA (article) | 86,29 | 86,30 | 0,730 | 0,787 |

## Méthode

- **Modèle :** Gemma-3-12B gelé et chargé en 4 bits, avec LoRA (r = 64, α = 128) sur l'attention et le MLP.
- **Entrée :** l'énoncé à classer, précédé des 8 énoncés précédents du dialogue, avec le nom du locuteur.
- **Pooling :** pooling par prototypes de classe (équations 3 à 6 de l'article UniMER).
- **Perte :** entropie croisée pondérée par le nombre effectif d'exemples, avec un lissage des étiquettes de 0,15.
- **Sur MOSI :** les descriptions de DEVA sont ajoutées au texte après `[MMS]`. La voix est décrite par la hauteur, le volume, le jitter et le shimmer ; le visage par les Action Units, mesurées avec MediaPipe.

## Reproduire

Les notebooks tournent sur Kaggle : accélérateur **GPU T4 x2**, Internet activé, puis *Run All*. Les données (MELD, CMU-MOSI) sont téléchargées par les notebooks depuis leurs sources publiques ; elles ne sont pas incluses dans ce dépôt.
