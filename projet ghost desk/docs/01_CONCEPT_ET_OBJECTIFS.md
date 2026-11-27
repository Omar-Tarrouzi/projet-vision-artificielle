# 01 — Concept et objectifs

## Problématique

Comment transformer une surface de travail ordinaire et des mouvements de main en interface de saisie et de navigation, sans clavier ni souris physiques, à l'aide d'une caméra RGB ?

## Scénario utilisateur

1. Lancer GhostDesk et sélectionner la caméra (index ou chemin de source vidéo).
2. Activer une visualisation des landmarks pour vérifier la détection.
3. Choisir le **mode clavier** ou le **mode souris**.
4. Pour le clavier : indiquer quatre coins de la zone de travail et observer la grille de touches projetée **à l'écran** (pas physiquement projetée sur la table).
5. Interagir avec les mains ; les événements reconnus s'affichent avec état et confiance.
6. Autoriser explicitement l'envoi des événements à Windows ou rester en simulation.
7. Arrêter immédiatement avec la touche d'urgence.

## Périmètre MVP (non négociable avant bonus)

- Capture vidéo robuste ; sélection et reprise d'une caméra ; affichage de FPS mesuré.
- Suivi d'une ou deux mains, 21 landmarks par main si détectés.
- Calibration et transformation des coordonnées image → bureau.
- Grille de touches QWERTY ou AZERTY **configurable** (AZERTY prioritaire).
- Une frappe détectée, un seul événement (debounce et release).
- Contrôle curseur, clic gauche, scroll, changement de mode.
- Mode simulation + arrêt d'urgence + tests hors caméra.

## Bonus ambitieux (uniquement après MVP stable)

- Clic droit, double clic, drag & drop, raccourcis, réglages de sensibilité.
- Animations et interface de diagnostic ; profils caméra.
- Robustesse éclairage/occlusion, lissage adaptatif, gestion mains multiples.
- Mesure de précision de frappe et matrice de confusion des gestes.

## Hypothèses et limites

- Une caméra USB/téléphone vue du dessus peut être utile pour le clavier ; la webcam frontale peut fonctionner moins bien.
- Une homographie transforme le plan du bureau mais ne donne pas l'altitude du doigt.
- Détecter une **frappe probable** exige une heuristique et une phase de validation ; ne pas promettre le toucher physique exact.
- Le clavier virtuel affiché à l'écran n'est pas un projecteur sur le bureau.

## Résultats à démontrer

Deux démos indépendantes (clavier / souris), puis une démo intégrée. Le rapport doit montrer : exemples d'images, transformations géométriques, règles de détection, résultats réels, cas d'échec et pistes d'amélioration.
