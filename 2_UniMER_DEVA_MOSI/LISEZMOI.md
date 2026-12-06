# Le pipeline UniMER sur le jeu de données de DEVA (CMU-MOSI)

Extension du projet UniMER : le même pipeline (Gemma-3-12B gelé en 4 bits + LoRA, perte pondérée, pooling par prototypes) est appliqué au jeu de données de l'article DEVA (AAAI 2025), avec les descriptions de la voix et du visage de DEVA ajoutées au texte.

| Fichier | Contenu |
| --- | --- |
| `Projet_UniMER_DEVA_MOSI.ipynb` | Notebook exécuté sur Kaggle (GPU T4 x2), avec toutes les sorties : données, descriptions de DEVA, référence sans LoRA, 6 entraînements (texte seul et texte + voix + visage, 3 graines chacun), résultats, comparaison avec DEVA, analyse de nouvelles phrases |
| `rapport.md` | Rapport : méthode, résultats, comparaison avec DEVA, analyse, limites |
| `figures/distribution_scores.png` | Répartition des scores de sentiment (entraînement et test) |
| `figures/etude_fine.png` | Score prédit contre score réel, et erreur par intervalle de score (texte seul) |
| `figures/attention_prototypes.png` | Attention des 7 prototypes sur un extrait du test |

**Résultat principal :** 88,3 ± 0,8 d'Acc-2 et 0,872 de corrélation (texte + voix + visage, 3 graines), contre 86,29 et 0,787 pour DEVA.
