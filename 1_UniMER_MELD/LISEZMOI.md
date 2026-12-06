# Projet UniMER : reconnaissance des émotions sur MELD

Reproduction, en texte seul, de la méthode UniMER (Qin & Anastasiu, EMNLP 2026) avec le pipeline du TP : Gemma-3-12B gelé et quantifié en 4 bits (QLoRA), LoRA r = 64, contexte de 8 énoncés avec le nom du locuteur, perte pondérée par le nombre effectif d'exemples.

## Contenu de l'archive

| Fichier | Contenu |
| --- | --- |
| `Projet_UniMER_TP_anglais_MELD.ipynb` | Notebook principal (MELD), exécuté avec toutes les sorties : données, modèle, référence sans adaptation, entraînement (moyenne et prototypes), résultats, réponses aux questions |
| `reponses_questions.md` | Réponse écrite (environ une demi-page) aux questions A1 à A4 et B7, avec le tableau de résultats |
| `results/rapport.md` | Rapport rédigé : tableau de résultats, F1 par classe, réponses aux questions A1 à A4 et à l'expérience B7, limites |
| `results/rapport_meld.md` | Rapport généré automatiquement par le notebook |
| `results/tableau_resultats_*.csv` | Exactitude, F1 pondéré et macro-F1 de chaque variante, avec les chiffres de l'article |
| `results/f1_par_classe_*.csv` | Précision, rappel et F1 par classe pour la meilleure variante |
| `results/confusion_*.png` | Matrice de confusion de la meilleure variante |
| `results/schema_prototypes.png` | Schéma du pooling par prototypes pour une classe (équations 3 à 6) |
| `results/attention_*.png` | Attention des 7 têtes de classe (pooling par prototypes) sur un exemple |
| `results/preds_*.npy`, `results/exp_*.json` | Prédictions brutes et description de chaque expérience |
| `annexe_demo_CPU/` | Travail préliminaire avec le pipeline de démonstration (Gemma-3-270M) : diagnostic et correction de trois problèmes d'entraînement |

## Partie B

Expérience choisie : **7, pooling par prototypes de classe** (équations 3 à 6 de l'article), comparé à la moyenne des états cachés du TP.

## Reproduire

Sur Kaggle (GPU T4 x2, Internet activé) : *Run All*. Le notebook adapte la durée d'entraînement au temps de la session (12 h au maximum), réessaie avec un micro-lot plus petit en cas de manque de mémoire, et écrit tous les résultats dans `results/`.
