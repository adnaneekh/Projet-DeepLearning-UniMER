# Réponses aux questions (UniMER sur MELD, Gemma-3-12B + QLoRA)

**Résultats (test, 2 610 énoncés) :**

| Variante | Exactitude | F1 pondéré | Macro-F1 |
| --- | --- | --- | --- |
| Toujours « neutral » | 48,1 | 31,3 | 9,3 |
| Modèle gelé + régression logistique | 38,4 | 39,2 | 24,7 |
| LoRA + moyenne (TP) | 66,5 | 66,3 | 52,0 |
| LoRA + prototypes (partie B) | 67,2 | 66,6 | 52,4 |
| Article, texte seul (sans prototypes) | 69,9 | 69,3 | 54,6 |

**A1.** Répondre toujours « neutral » donne 48,1 % d'exactitude, mais seulement 9,3 de macro-F1 : ce modèle ne reconnaît aucune émotion. L'exactitude est trompeuse, car *neutral* représente presque la moitié du test. La macro-F1 donne le même poids aux 7 émotions, donc elle révèle l'échec sur les émotions rares.

**A2.** Nous obtenons 67,2 / 66,6 / 52,4, contre 71,1 / 70,7 / 58,7 pour le système complet de l'article.
- **L'absence de vidéo** est la cause principale : dans l'article, elle coûte 2,7 points de macro-F1. Face à la ligne « texte seul » de l'article, l'écart n'est plus que de 3,4 points d'exactitude.
- **Le contexte réduit** (k = 8 au lieu de 40) devrait peu compter : l'article dit que MELD y est peu sensible.
- **La quantification en 4 bits** joue probablement peu.
- **Le reste** s'explique par une seule graine, une seule époque à taux constant, et l'absence de la régularisation KL.

LoRA apporte +27,7 points de macro-F1 par rapport au modèle gelé.

**A3.** La classe la plus faible est *fear* (F1 = 27,6). Elle est rare (2,7 % de l'entraînement, 50 exemples de test), et le modèle la prédit trop souvent à cause de son poids élevé dans la perte : sa précision n'est que de 19 %. La peur passe surtout par la voix et le visage. Exemple : « *Look, we have enough, just walk away* » paraît neutre en texte, alors que dans l'article, c'est la vidéo qui révèle la peur.

**A4.** Gemma est causal et entraîné à prédire le mot suivant. L'état caché du dernier token sert surtout à deviner la suite, et il dépend beaucoup de ce dernier mot (`[SEP]`). La moyenne des états cachés utilise toute la phrase et donne un vecteur plus stable.

**B7 (prototypes).** Les prototypes gagnent +0,4 point de macro-F1 sur la moyenne, un peu plus sur *fear* et *disgust*. Cet écart est plus petit que la variation d'une graine à l'autre dans l'article (1,3 point) : on ne peut pas conclure. Les têtes de classe regardent presque les mêmes tokens (différence moyenne de 0,005, contre 0,022 pour une attention uniforme). C'est l'effondrement des têtes que l'article cherche à éviter.
