# GhostDesk — Guide de collaboration

**Projet de Vision Artificielle — Omar & Reda**  
**Échéance : 30 novembre 2026**  
**Plateforme : Windows (webcam intégrée et caméra externe)**  
**Ambition : clavier invisible + contrôle gestuel + interface de démonstration**

> Ce dépôt est d'abord un **contrat de collaboration**. Les notebooks servent à comprendre et expérimenter ; les modules `src/ghostdesk/` servent à exécuter l'application.

## Commencer ici

1. Lire [`docs/01_CONCEPT_ET_OBJECTIFS.md`](docs/01_CONCEPT_ET_OBJECTIFS.md).
2. Lire **ensemble** [`docs/02_ARCHITECTURE_ET_CONTRATS.md`](docs/02_ARCHITECTURE_ET_CONTRATS.md) avant d'implémenter.
3. Omar : suivre [`docs/03_INSTALLATION_WINDOWS.md`](docs/03_INSTALLATION_WINDOWS.md) et publier le squelette.
4. Omar et Reda : suivre [`docs/04_REPARTITION_ET_GIT.md`](docs/04_REPARTITION_ET_GIT.md) et [`docs/05_PLANNING_ET_VALIDATION.md`](docs/05_PLANNING_ET_VALIDATION.md).
5. Reda avec Claude : consulter [`CLAUDE.md`](CLAUDE.md) **avant de demander du code**.
6. Chaque changement doit respecter [`docs/06_REGLES_QUALITE.md`](docs/06_REGLES_QUALITE.md).

## Démonstration cible

- L'utilisateur choisit sa caméra et voit les mains suivies.
- **Mode clavier** : calibration de la surface, touches virtuelles, détection de frappe et retour visuel.
- **Mode souris** : curseur, clic gauche/droit, double clic éventuel, glisser-déposer et défilement.
- Basculer de mode sans déclencher involontairement d'action système.
- **Mode simulation par défaut** : les événements sont affichés dans les journaux, pas envoyés à Windows.
- Activer explicitement le contrôle Windows et disposer d'un arrêt immédiat.

## Vérité technique importante

Une caméra RGB monoculaire ne mesure pas directement le contact doigt–table. La frappe est une **inférence** fondée sur calibration, trajectoire et stabilité, à évaluer expérimentalement. La vue plongeante est privilégiée pour le clavier ; la webcam du PC est une solution de repli avec performances potentiellement réduites.

## Organisation suggérée

```text
projet ghost desk/
├── README.md                  # Ce guide
├── CLAUDE.md                  # Instructions pour tout assistant IA
├── requirements.txt          # À figer après test sur Windows
├── pyproject.toml             # Packaging Python
├── .gitignore
├── config.yaml
├── main.py
├── docs/
│   ├── 01_CONCEPT_ET_OBJECTIFS.md
│   ├── 02_ARCHITECTURE_ET_CONTRATS.md
│   ├── 03_INSTALLATION_WINDOWS.md
│   ├── 04_REPARTITION_ET_GIT.md
│   ├── 05_PLANNING_ET_VALIDATION.md
│   └── 06_REGLES_QUALITE.md
├── notebooks/
│   ├── 00_capture.ipynb
│   ├── 01_landmarks.ipynb
│   ├── 02_calibration.ipynb
│   ├── 03_keyboard.ipynb
│   ├── 04_tap_detection.ipynb
│   ├── 05_mouse.ipynb
│   ├── 06_gestures.ipynb
│   └── 07_evaluation.ipynb
├── src/ghostdesk/
│   ├── core/                 # Interfaces, caméra, suivi, modes, dispatch
│   ├── keyboard/             # Omar
│   ├── mouse/                # Reda
│   ├── ui/                   # Overlay et feedback
│   └── utils/                # Géométrie pure
├── tests/
└── data/                     # Vidéos privées ignorées par Git
```

**État de cette livraison :** documentation et contrat de projet uniquement. Aucun notebook ni module fonctionnel n'est prétendu implémenté. Les TPs de cours doivent encore être inspectés pour rattacher les méthodes au programme exact.
