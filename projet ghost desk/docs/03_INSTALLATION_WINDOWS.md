# 03 — Installation Windows et démarrage

> Les versions exactes doivent être **vérifiées ensemble sur un PC** puis figées dans `pyproject.toml` / `requirements.txt`. Ce guide n'affirme pas que l'environnement a déjà été testé.

## Prérequis

- Python **3.11 64 bits** (cible proposée ; vérifier le support MediaPipe réel au moment de l'installation).
- Git installé, webcam fonctionnelle et autorisation caméra Windows.
- PowerShell, VS Code ou PyCharm, JupyterLab ou extension Notebook.
- Disposer d'un environnement Python dont l'exécution n'est pas bloquée par WDAC / Code Integrity.

## Étape 1 — Vérifier le poste

```powershell
py -0p
py -3.11 --version
git --version
```

## Étape 2 — Créer et activer le venv

```powershell
cd 'C:\Users\Mr Tarouzi\OneDrive\Bureau\5IAD G1\vision art\projet ghost desk'
py -3.11 -m venv .venv
.\.venv\Scripts\python.exe -m pip install --upgrade pip
```

Utiliser `python.exe -m pip` sans activation pour éviter les restrictions PowerShell. Si Windows empêche l'exécutable ou une extension signée de se charger, **ne pas contourner la politique de sécurité** ; diagnostiquer l'événement Code Integrity et choisir un interpréteur ou environnement approuvé.

## Étape 3 — Installer les bibliothèques (après création des fichiers)

Bibliothèques prévues : `opencv-python`, `mediapipe`, `numpy`, `pyautogui`, `jupyterlab`, `ipykernel`, `pytest`, `pyyaml` et éventuellement `matplotlib`, `pandas` pour les mesures.

```powershell
.\.venv\Scripts\python.exe -m pip install opencv-python mediapipe numpy pyautogui jupyterlab ipykernel pytest pyyaml matplotlib pandas
.\.venv\Scripts\python.exe -m pip check
.\.venv\Scripts\python.exe -m ipykernel install --user --name ghostdesk --display-name 'Python (GhostDesk)'
```

Dès que les modules sont testés, remplacer cette installation exploratoire par un fichier de dépendances **figé** et reproductible. Éviter de committer un `pip freeze` contenant des chemins locaux.

## Étape 4 — Tests rapides caméra

```python
import cv2
cam = cv2.VideoCapture(0, cv2.CAP_DSHOW)
print('Camera ready:', cam.isOpened())
ok, frame = cam.read()
print('Frame ready:', ok, 'shape:', None if frame is None else frame.shape)
cam.release()
```

Pour une caméra USB, tester successivement les indices `0`, `1`, `2`. Pour un téléphone, une application de webcam virtuelle ou un flux vidéo doit être configuré séparément ; sa compatibilité dépend du logiciel choisi.

## Étape 5 — Tests tracking

Vérifier l'import de `mediapipe` et l'accès aux modèles nécessaires. L'API actuelle peut demander un fichier de modèle `.task` et une configuration `HandLandmarker` : ne pas supposer que les anciennes API MediaPipe `solutions.hands` existent dans toutes les versions.

## Étape 6 — Évaluation notebook

Tester d'abord : capture → landmark → visualisation. Exécuter ensuite les tests unitaires sur fixtures sans activer PyAutoGUI.

## Checklist d'installation

- [ ] Python reconnu et exécutable
- [ ] Environnement virtuel opérationnel
- [ ] `pip check` sans conflit
- [ ] `import cv2, mediapipe, numpy, pyautogui` réussit
- [ ] Caméra interne lue
- [ ] Caméra externe lue (si disponible)
- [ ] Kernel GhostDesk visible dans Jupyter
- [ ] Premier test de landmarks sur vidéo
- [ ] `dry_run` vérifié actif par défaut

## Si l'installation locale échoue

Les notebooks purement algorithmiques peuvent être exécutés dans Colab sur des images/vidéos enregistrées, mais le **contrôle interactif de Windows** doit être exécuté et testé localement. Colab ne peut pas agir comme backend de souris native sur le PC distant.
