# Instructions pour Claude / autres assistants IA — GhostDesk

Ce fichier est destiné à **Reda** et à tout assistant IA utilisé dans ce dépôt.

## Contexte non négociable

- Projet académique de vision artificielle, binôme Omar et Reda, échéance **30 novembre 2026**.
- Windows, Python 3.11 (cible provisoire), OpenCV, MediaPipe, NumPy, PyAutoGUI, Jupyter.
- **Omar** est responsable de la structure commune, de la calibration, du clavier et de l'intégration.
- **Reda** est responsable du suivi de gestes, de la souris, du filtrage temporel et des tests associés.
- Les documents `README.md` et `docs/02_ARCHITECTURE_ET_CONTRATS.md` sont les références prioritaires. En cas d'ambiguïté, proposer un changement de contrat dans une PR **avant** de modifier les interfaces.

## Quand tu aides Reda

1. Ne modifie pas les fichiers `src/ghostdesk/core/events.py`, `core/interfaces.py`, `keyboard/`, ni les notebooks d'Omar sans accord explicite.
2. Développe dans `src/ghostdesk/mouse/`, `notebooks/05_mouse.ipynb`, `notebooks/06_gestures.ipynb` et `tests/test_mouse*.py`.
3. Le module de gestes **reçoit des landmarks**, il n'ouvre pas la caméra lui-même et n'appelle pas PyAutoGUI.
4. Le module **émet des événements typés** ; seul le dispatcher commun décide de les exécuter sur Windows.
5. Garde la logique indépendante des FPS : utilise les timestamps, cooldowns et états (idle, down, dragging).
6. Ajoute une fonction de réinitialisation des états pour les changements de mode et pertes de tracking.
7. Les tests doivent tourner **sans webcam ni écran physique** à partir de séquences synthétiques.
8. Ne désactive jamais le mécanisme d'arrêt d'urgence ni le mode simulation par défaut.
9. Écris une documentation en français ; noms des classes, fonctions et commits en anglais ou en français cohérent, mais sans mélanger les conventions dans un même module.
10. N'invente pas de résultats d'expérimentation (FPS, précision, latence). Mesure-les réellement.
11. Si tu proposes une dépendance supplémentaire, justifie-la et indique son impact Windows / Python.
12. Avant chaque livraison : formatter, lancer les tests et indiquer les commandes réellement exécutées.

## Tâche de départ à donner à Claude

> Lis `README.md`, `CLAUDE.md`, `docs/02_ARCHITECTURE_ET_CONTRATS.md` et `docs/04_REPARTITION_ET_GIT.md`. Implémente uniquement le module Reda `mouse/` conformément aux événements partagés, avec un mode simulation, tests unitaires à partir de landmarks synthétiques, et un notebook pédagogique. Ne change aucun fichier propriétaire d'Omar ; si l'interface commune est absente, travaille contre une interface fictive documentée et signale les points d'intégration au lieu de recréer une API incompatible.

## Format de pull request attendu

- **Fonctionnalités :** ...
- **Fichiers modifiés :** ...
- **Contrats utilisés / changements demandés :** ...
- **Tests effectués :** commande + résultat réel
- **Limites et risques connus :** ...
- **Démonstration reproductible :** étapes
