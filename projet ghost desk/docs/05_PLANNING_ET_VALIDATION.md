# 05 — Planning du 4 au 30 novembre 2026

**Livraison finale : lundi 30 novembre 2026.** Les dates intermédiaires sont des cibles de gestion, ajustables selon les tests.

| Dates | Omar | Reda | Critère de sortie |
|---|---|---|---|
| 04–06 nov. | Dépôt, contrats, capture, modes | Clone, compréhension API, fixtures | Installation documentée + événements validés |
| 07–12 nov. | Calibration et layout clavier | Déplacements du curseur et détection gestes | Deux démonstrations indépendantes en simulation |
| 13–18 nov. | Tap detector, debounce et overlay | Clic, drag, scroll, filtrage | Tests synthétiques + premières mesures |
| 19–23 nov. | Dispatcher et intégration | PR gestes, correction intégration | Modes clavier/souris combinés, arrêt d'urgence |
| 24–27 nov. | Tests clavier et caméras | Tests précision/latence geste | Rapport chiffré + défauts documentés |
| 28–30 nov. | Packaging, notebooks, démo | Nettoyage, documentation, soutenance | Exécution reproductible sur Windows |

## Jalons bloquants

- **06/11 :** aucune fonctionnalité tant que l'interface `HandObservation` / `InteractionEvent` n'est pas stabilisée.
- **12/11 :** si le contact clavier est instable, afficher un mode démonstration avec frappe **probable** et calibration claire ; ne pas bloquer la souris.
- **18/11 :** gel du périmètre : tout bonus doit avoir moins de risque que sa valeur pédagogique.
- **23/11 :** dernière date cible pour les changements d'architecture.
- **27/11 :** les fonctionnalités doivent fonctionner ; derniers jours réservés à la validation.

## Matrice de tests

| ID | Test | Mesure |
|---|---|---|
| C01 | Capture de chaque caméra | ouverture, résolution, FPS, perte de frame |
| H01 | Détection de 1–2 mains | présence landmarks, stabilité |
| K01 | Projection de 4 coins | erreur de reprojection en pixels |
| K02 | 30 frappes demandées | taux de bonnes touches / erreurs / doublons |
| M01 | Déplacement vers 10 cibles | distance finale / temps / taux de réussite |
| M02 | 20 clics demandés | précision, faux positifs, latence |
| M03 | Drag puis release | état relâché à la fin |
| S01 | Perte de suivi, changement de mode | aucune touche/bouton coincé |
| S02 | Stop urgence | plus aucune action après arrêt |
| P01 | 60 s de fonctionnement | FPS moyen et latence (avec matériel précisé) |

## Métriques

- **Précision frappe** = bonnes touches / tentatives de frappe.
- **Taux faux positifs** = événements indésirables / durée ou nombre d'essais (toujours préciser le dénominateur).
- **Latence** = timestamp événement reconnu − timestamp repère de geste, quand ce dernier est annoté.
- **FPS** = nombre de frames traitées / durée mesurée.
- Comparer au moins deux conditions d'éclairage et deux angles ou caméras si matériel disponible.

## Données d'évaluation

Écrire des scripts pour exporter des CSV anonymisés (timestamp, geste attendu, geste reconnu, temps, caméra, éclairage). Pas de vidéo montrant des informations personnelles dans le dépôt public.

## Journal d'avancement

À chaque séance, inscrire : date, auteur, objectif, résultat réel, blocage, prochaine action. Les résultats non mesurés doivent rester `À mesurer`.
