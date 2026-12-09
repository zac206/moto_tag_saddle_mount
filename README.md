# Support de Moto Tag 2 sous selle de vélo (FreeCAD)

Support 3 pièces pour **Motorola Moto Tag 2** (Ø 31,9 mm × 8 mm), qui se fixe
sur les rails ronds de selle de vélo (Ø 7 mm standard), à l'image des montages
« AirTag hidden saddle mount » de MakerWorld.

## Fichiers

- `moto_tag2_saddle_mount.FCMacro` : macro FreeCAD paramétrique

## Utilisation dans FreeCAD

1. Menu **Macro → Macros… → Créer**, coller le contenu du fichier (ou copier
   le fichier dans le dossier de macros de FreeCAD, puis l'ouvrir).
2. **Exécuter** : les 3 pièces sont créées dans un document
   `MotoTag2_SaddleMount`, en position assemblée (chacune est un objet
   séparé, prêt à exporter/imprimer) :
   - **Partie 1 – Assise** : sous les rails, deux encoches en U épousant les
     rails, goupilles de centrage et pré-perçages M3.
   - **Partie 2 – Corps** : par-dessus les rails (encoches inversées),
     logement circulaire du tag surélevé, passages de vis fraisés.
   - **Partie 3 – Couvercle** : disque à emboîter par friction sur le
     logement, avec encoche de démontage.
3. Export STEP : décommenter/appeler `exporter_step("/chemin/fichier.step")`
   dans la console FreeCAD.

## Paramètres (en tête de macro)

| Paramètre | Défaut | Rôle |
|---|---|---|
| `RAIL_TO_TAG_HEIGHT` | 4.0 | **Hauteur configurable** : dessus des rails → fond du logement du tag |
| `RAIL_SPACING` | 45.0 | Entraxe des rails — **à mesurer sur votre selle** (généralement 40–50 mm) |
| `RAIL_DIAMETER` | 7.0 | Diamètre des rails |
| `TAG_DIAMETER` / `TAG_THICKNESS` | 31.9 / 8.0 | Moto Tag 2 |
| `TAG_FIT` | 0.4 | Jeu d'impression autour du tag |
| `RAIL_FIT` | 0.25 | Jeu dans les encoches |
| `LID_CLEARANCE` | 0.15 | Jeu latéral du couvercle |

## Fixation

- 2 × **vis M3 tête fraisée** (voir longueur recommandée affichée par la
  macro dans la console, ~25 mm avec les réglages par défaut) en diagonale,
  à travers le corps dans l'assise.
- Le couvercle se tient par friction ; un point de colle peut être ajouté
  pour un montage définitif.

## Impression 3D

- Matière conseillée : PETG ou ASA (extérieur, UV/vibrations).
- Orientation : partie 2 et couvercle à plat (logement vers le haut),
  partie 1 à plat (encoches vers le haut). Pas de support nécessaire.
- Périmètres : 3, remplissage : 40 %+.
