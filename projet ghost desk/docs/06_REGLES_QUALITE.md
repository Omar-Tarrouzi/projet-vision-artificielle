# 06 — Qualité, pédagogie et définition de terminé

## Une fonctionnalité n'est terminée que si…

- Elle a une **description mathématique** ou logique et un exemple dans son notebook.
- Son algorithme principal vit dans `src/ghostdesk/`, pas uniquement dans un notebook.
- Un test sans caméra valide les cas nominaux, les seuils et un cas d'échec.
- L'implémentation utilise les types communs, sans dupliquer les interfaces.
- Les valeurs arbitraires (seuils, lissage, cooldown) sont configurables et motivées.
- Elle ne provoque aucune action Windows en mode simulation.
- Elle ne laisse jamais de bouton maintenu lors de l'arrêt.
- Les limitations observées et commandes testées sont documentées.

## Modèle obligatoire pour chaque notebook

1. Objectif pédagogique.
2. Rappel du TP de cours **si le TP a été réellement consulté**, avec référence.
3. Théorie (équations, coordonnées, limites).
4. Imports et explication des dépendances.
5. Expérience minimale reproductible.
6. Import du module de production et comparaison.
7. Visualisation ou tableau de résultats.
8. Tests et cas d'échec.
9. Résumé et étapes suivantes.

## Conventions de code

- Python 3.11 ; annotations de types ; docstrings courtes mais utiles.
- Constantes de configuration centralisées ; pas de chemins utilisateurs codés en dur.
- La détection ne dépend pas de PyAutoGUI ; le contrôleur n'analyse pas les images.
- Les transformations géométriques dans `utils/geometry.py` doivent être des fonctions pures.
- Ne jamais cacher une dépendance réseau ou un modèle à télécharger : documenter son origine et sa licence.
- Utiliser un pré-commit ou procédure d'effacement des outputs Jupyter.

## Critères de remise

- Instructions Windows à partir d'un clone propre.
- Démonstrations clavier, souris, intégrée et sécurité.
- Tests `pytest` et résultats réels.
- Rapport d'évaluation et limites explicites.
- Répartition précise des contributions des deux étudiants (PRs / commits).
- Captures et schémas issus du vrai projet.

## À vérifier avec les TPs

Les supports des TPs ne sont pas fournis dans cette livraison. Après inspection, compléter une table : **concept vu en cours → notebook → module → démonstration → résultat**. Les possibilités incluent seuillage, géométrie projective, filtrage, segmentation/repérage, suivi temporel. Ne pas inventer des techniques déjà enseignées.
