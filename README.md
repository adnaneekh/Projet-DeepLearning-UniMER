# UniMER : reconnaissance des émotions avec un grand modèle de langue

**ECE Paris · ING 5 APP Big Data & IA · Projet multimodal (2026)**

Ce projet reproduit l'article **UniMER** (Qin & Anastasiu, EMNLP 2026) : reconnaître l'émotion de chaque phrase d'un dialogue avec un grand modèle de langue, Gemma-3-12B, adapté avec LoRA. À la demande de notre encadrante, nous avons ensuite appliqué le même pipeline au jeu de données de l'article **DEVA** (Wu et al., AAAI 2025), en décrivant la voix et le visage avec des mots.

## Équipe

- Adnane Elkherchi
- Youness El Yacoubi
- Abudellah Ban
- Youssef Mrabet

## Objectifs du projet

1. Reproduire la méthode UniMER sur **MELD** (dialogues de la série *Friends*, 7 émotions), avec le pipeline du TP : Gemma-3-12B en 4 bits (QLoRA), LoRA, perte pondérée pour les émotions rares.
2. Répondre aux questions d'analyse (partie A) et réaliser une expérience au choix (partie B) : le **pooling par prototypes de classe** de l'article.
3. Appliquer le même pipeline au **jeu de données de DEVA** (CMU-MOSI), et mesurer si les descriptions de la voix et du visage améliorent les résultats.

## Contenu du dépôt

| Dossier | Contenu |
| --- | --- |
| [`1_UniMER_MELD/`](1_UniMER_MELD) | Notebook exécuté sur Kaggle, réponses aux questions (`reponses_questions.md`), rapport détaillé, résultats et figures (matrice de confusion, attention, schéma des prototypes) |
| [`2_UniMER_DEVA_MOSI/`](2_UniMER_DEVA_MOSI) | Le même pipeline sur CMU-MOSI : notebook exécuté, rapport et figures |
| [`presentation/`](presentation) | Présentation du projet (3 diapositives) |

## Résultats principaux

### MELD (test, 2 610 énoncés)

| Variante | Exactitude | Macro-F1 |
| --- | --- | --- |
| Toujours « neutral » | 48,1 | 9,3 |
| Modèle gelé, sans LoRA | 38,4 | 24,7 |
| LoRA + moyenne des états cachés (TP) | 66,5 | 52,0 |
| **LoRA + prototypes (partie B)** | **67,2** | **52,4** |
| Article UniMER, texte seul | 69,9 | 54,6 |

- **LoRA fait l'essentiel** : +27,7 points de macro-F1 par rapport au modèle gelé.
- **La peur (*fear*) est l'émotion la plus difficile** (F1 = 27,6) : elle est rare, et elle passe surtout par la voix et le visage.
- **Les prototypes gagnent +0,4 point** : c'est trop peu pour conclure, car leurs têtes regardent presque les mêmes mots.

### CMU-MOSI, le jeu de données de DEVA (test, 686 extraits, 3 graines)

| Variante | Acc-2 | F1 | MAE ↓ | Corrélation |
| --- | --- | --- | --- | --- |
| UniMER, texte seul | 87,1 ± 0,7 | 86,8 | **0,684** | **0,878** |
| **UniMER, texte + voix + visage** | **88,3 ± 0,8** | **88,1** | 0,703 | 0,872 |
| DEVA (article) | 86,29 | 86,30 | 0,730 | 0,787 |

- **Le pipeline UniMER fait mieux que DEVA** sur ce jeu de données.
- **Les descriptions de la voix et du visage apportent +1,2 point d'Acc-2**, avec les 3 graines, mais l'écart n'est pas significatif (p = 0,20) : un grand modèle de langue tire déjà presque tout du texte.

## Méthode

- **Modèle :** Gemma-3-12B gelé et chargé en 4 bits, avec LoRA (r = 64, α = 128) sur l'attention et le MLP. Seuls 2,1 % des paramètres sont entraînés.
- **Entrée :** `[CTX] 8 énoncés précédents [UTT] énoncé à classer [SEP]`, avec le nom du locuteur.
- **Pooling :** un prototype appris par classe, qui choisit les mots importants pour cette classe (équations 3 à 6 de l'article).
- **Perte :** entropie croisée pondérée par le nombre effectif d'exemples (β = 0,9999), avec un lissage des étiquettes de 0,15.
- **Extension DEVA :** les descriptions sont ajoutées après `[MMS]`. Pour la voix : hauteur, volume, jitter et shimmer. Pour le visage : les *Action Units*, mesurées avec MediaPipe. Exemple : « *The speaker made such an expression: raise inner brow, part lip.* »

## Reproduire

1. Importer un notebook sur [Kaggle](https://www.kaggle.com).
2. Choisir l'accélérateur **GPU T4 x2** et activer Internet.
3. Lancer **Run All**.

Les données (MELD, CMU-MOSI) sont téléchargées par les notebooks depuis leurs sources publiques ; elles ne sont pas incluses dans ce dépôt. Une exécution complète prend environ 7 h pour MELD, et environ 11 h pour MOSI.

## Références

- Qin & Anastasiu, *UniMER: Multilingual Multimodal Emotion Recognition with Prototype-Guided Attention Pooling*, EMNLP 2026.
- Wu et al., *Enriching Multimodal Sentiment Analysis through Textual Emotional Descriptions of Visual-Audio Content* (DEVA), AAAI 2025.
- Poria et al., *MELD: A Multimodal Multi-Party Dataset for Emotion Recognition in Conversations*, ACL 2019.
- Zadeh et al., *MOSI: Multimodal Corpus of Sentiment Intensity and Subjectivity Analysis in Online Opinion Videos*, 2016.
