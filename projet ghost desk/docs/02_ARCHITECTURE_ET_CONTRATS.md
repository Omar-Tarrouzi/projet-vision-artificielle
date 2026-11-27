# 02 — Architecture et contrats partagés (À LIRE À DEUX)

## Flux

```text
Source caméra OpenCV
  → Hand tracker MediaPipe (frame + timestamp)
  → HandObservation[] (coordonnées normalisées/image)
  → KeyboardDetector OU GestureDetector (selon mode)
  → InteractionEvent[]
  → EventRouter (vérification mode, priorités, cooldown, simulation)
  → WindowsBackend (PyAutoGUI) / LoggingBackend
  ↘ Overlay (landmarks, touches, statuts, métriques)
```

**Une seule couche ouvre la caméra.** **Une seule couche envoie des actions au système d'exploitation.** Les modules métier ne font ni l'un ni l'autre.

## Contrat de données v0.1 (à implémenter dans `core/events.py` / `core/interfaces.py`)

```python
from dataclasses import dataclass
from enum import Enum

@dataclass(frozen=True)
class Point3D:
    x: float      # [0, 1], coordonnée normalisée image
    y: float      # [0, 1], coordonnée normalisée image
    z: float      # profondeur relative MediaPipe, PAS mètres

@dataclass(frozen=True)
class HandObservation:
    landmarks: tuple[Point3D, ...]  # exactement 21 éléments
    timestamp_s: float              # temps monotone
    image_width: int
    image_height: int
    handedness: str | None = None   # 'Left'/'Right' selon sortie du tracker
    confidence: float | None = None

class EventType(str, Enum):
    KEY_PRESS = 'KEY_PRESS'
    MOUSE_MOVE = 'MOUSE_MOVE'
    MOUSE_DOWN = 'MOUSE_DOWN'
    MOUSE_UP = 'MOUSE_UP'
    MOUSE_CLICK = 'MOUSE_CLICK'
    SCROLL = 'SCROLL'
    MODE_SWITCH = 'MODE_SWITCH'

@dataclass(frozen=True)
class InteractionEvent:
    kind: EventType
    timestamp_s: float
    payload: dict[str, object]
    confidence: float | None = None
```

**Ce schéma est une proposition à figer en premier commit**, pas encore un module installé. Utiliser un type d'événement strict pour éviter les chaînes magiques dispersées.

## Règles de payload (contrat v0.1)

| Événement | Payload | Domaine |
|---|---|---|
| KEY_PRESS | `{'key': 'a'}` | touche reconnue |
| MOUSE_MOVE | `{'x': 850, 'y': 430}` | pixels écran Windows |
| MOUSE_CLICK | `{'button': 'left'}` | `left`, `right`, `middle` |
| MOUSE_DOWN / MOUSE_UP | `{'button': 'left'}` | bouton maintenu/relâché |
| SCROLL | `{'steps': -2}` | entier relatif |
| MODE_SWITCH | `{'mode': 'keyboard'}` | `keyboard`, `mouse`, `disabled` |

## API fonctionnelle de référence

```python
class KeyboardDetector:
    def process(self, hands: list[HandObservation]) -> list[InteractionEvent]: ...
    def reset(self) -> None: ...

class GestureDetector:
    def process(self, hands: list[HandObservation]) -> list[InteractionEvent]: ...
    def reset(self) -> None: ...
```

L'ordre des observations et les identifiants éventuels de mains doivent être traités prudemment : ne pas supposer qu'un index de liste correspond toujours à la même main. Une perte de suivi déclenche `reset()` ou une libération des clics maintenus.

## Calibration

- Identifier quatre points sur le plan de travail, toujours dans le même ordre.
- Calculer l'homographie avec OpenCV et la valider (polygon non croisé, dimension minimale, projection cohérente).
- Coordonnées transformées exprimées dans un rectangle bureau (0..1 ou pixels virtuels). Le choix final doit être documenté ; **ne pas les confondre avec les pixels écran du module souris**.
- Sauvegarder un profil par caméra/résolution si nécessaire ; invalider une calibration si l'angle change.

## Détection temporelle

- Antirebond de frappe et séparation appui/relâchement.
- Gestes à seuils avec hystérésis et cooldown en secondes.
- Lissage de trajectoire du pointeur (EMA ou One Euro Filter si justifié).
- Gestion de mode explicite : aucun événement d'un mode inactif ne part vers Windows.

## Sécurité d'exécution

- `dry_run = true` **par défaut**.
- Activation Windows volontaire, visible dans l'interface.
- Une touche d'arrêt accessible (ex. `Esc`) ; conserver le fail-safe PyAutoGUI.
- Éviter les boucles générant des actions incontrôlées ; limiter la fréquence de dispatch.
- À la perte de suivi / arrêt, envoyer les libérations `MOUSE_UP` nécessaires.

## Convention de collaboration

Le contrat partagé est possédé par Omar au départ. Reda peut proposer une amélioration via PR et tests, mais ne duplique pas `HandObservation` ou `EventType` dans ses modules. Si une dépendance bloque, créer dans les tests des **fixtures** conformes au contrat, sans intégrer une copie divergente dans le code de production.
