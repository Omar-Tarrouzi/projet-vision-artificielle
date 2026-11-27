# 04 — Répartition indépendante et Git

## Responsabilités

| Bloc | Responsable | Dossier | Dépendance interne |
|---|---|---|---|
| Squelette Git, architecture, contrats partagés | **Omar** | racine + `core/` | aucune |
| Capture caméra, intégration, sécurité | **Omar** | `core/`, `main.py` | contrats |
| Calibration + homographie | **Omar** | `keyboard/calibration.py` | points normalisés |
| Clavier, frappe, overlay clavier | **Omar** | `keyboard/`, `ui/` | contrats |
| Gestes et mouvement souris | **Reda** | `mouse/` | contrats |
| Click / drag / scroll + filtrage | **Reda** | `mouse/` | contrats |
| Tests des gestes et notebook explicatif | **Reda** | `tests/test_mouse*.py`, notebooks 05–06 | fixtures |
| Tests d'intégration, mesures, présentation | **Les deux** | `tests/`, `docs/`, notebooks 07 | interfaces stabilisées |

La détection des landmarks est une **infrastructure partagée** : Omar fournit le format de données ; Reda peut travailler d'emblée à partir de fixtures et de séquences simulées, sans attendre la caméra.

## Jour 1 : première livraison Omar

1. Créer le dépôt avec dossiers, documentation, `.gitignore`, `core/events.py` et `core/interfaces.py` ; fichiers explicitement marqués TODO si non fonctionnels.
2. Écrire **au moins un test** de validation du schéma des événements.
3. S'assurer que Git n'embarque ni `.venv`, ni données privées, ni notebooks volumineux avec sorties.
4. Publier sur `main` et transmettre à Reda le lien du dépôt et les fichiers `README.md`, `CLAUDE.md`, `02_ARCHITECTURE_ET_CONTRATS.md`.
5. Reda clone et ouvre sa branche, puis développe uniquement ses fichiers.

## Commandes de travail typiques

```powershell
# Omar — initialisation (dans projet ghost desk)
git init
git add .
git commit -m "chore: initialize GhostDesk structure and contracts"
git branch -M main
# Ajouter remote APRÈS création du dépôt GitHub :
# git remote add origin <URL_REELLE_DU_DEPOT>
# git push -u origin main

# Reda — depuis un clone du dépôt
# git clone <URL_REELLE_DU_DEPOT>
# cd <dossier-clone>
git switch -c feature/gesture-control
# coder, tester, puis :
git add src/ghostdesk/mouse tests notebooks/05_mouse.ipynb notebooks/06_gestures.ipynb
git commit -m "feat(mouse): add gesture-based cursor and click detection"
git push -u origin feature/gesture-control
```

Pour Omar, branche de travail suivante : `feature/virtual-keyboard`. Éviter les modifications directes de `main` après le squelette ; privilégier PRs avec relecture mutuelle.

## Règles anti-conflit

- Les notebooks sont **assignés par propriétaire** ; aucun travail simultané dans le même fichier `.ipynb`.
- Éviter les sorties de notebooks committées : effacer outputs et compteurs avant commit.
- La configuration commune et les modèles de données changent uniquement après discussion.
- Chaque PR explique quels événements sont émis et quels tests les couvrent.
- Les modules ne doivent jamais importer les autres modules métier directement (`mouse` n'importe pas `keyboard`, inversement).
- Les chemins Windows personnels ne doivent pas être codés en dur dans les modules.

## Passage de relais attendu

Reda publie une PR avec tests autonomes et une capture d'écran ou courte vidéo (si pertinente), sans données privées. Omar vérifie contrats, intégration et documentation. Si les modules échouent à l'intégration, corriger le **contrat commun** au lieu de multiplier les adaptateurs ad hoc.
