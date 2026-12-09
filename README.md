# Support de Moto Tag 2 sous selle de vélo (FreeCAD)

Support 3 pièces pour **Motorola Moto Tag 2** (Ø 31,9 mm × 8 mm), qui se fixe
sur les rails ronds de selle de vélo (Ø 7 mm standard), à l'image des montages
« AirTag hidden saddle mount » de MakerWorld.

## Fichiers

- `moto_tag2_saddle_mount.FCMacro` : macro FreeCAD paramétrique (version primitives, 2 vis)
- `moto_tag2_saddle_mount_sketches.FCMacro` : version PartDesign, sketches éditables, 4 vis, assise fine
- `moto_tag2_mount_original.FCMacro` : **version fidèle au modèle d'origine** — bottom et couvercle
  importés depuis les STL (géométrie identique), corps reconstruit en sketches avec hauteur paramétrable
- `Bike+saddle+airtag+mount-*.STL` : pièces d'origine (requises par `moto_tag2_mount_original.FCMacro`,
  à placer dans le même dossier que la macro)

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

- 4 × **vis M3 tête cylindrique** vissées par dessous, à travers l'assise,
  dans des trous borgnes du corps (schéma repris du modèle d'origine :
  rectangle de vis entre les rails, entraxe 13 × 19 mm). La longueur
  recommandée s'affiche dans la console FreeCAD à l'exécution.
- Le couvercle se tient par friction ; un point de colle peut être ajouté
  pour un montage définitif.

## Conception

Structure inspirée du modèle « AirTag hidden bike saddle mount » de
MakerWorld (analyse par rétro-conception des 3 STL fournis : 4 vis
d'assemblage assise/corps, logement du tag surélevé, couvercle Emmailloté
par friction), adaptée au Moto Tag 2 (Ø 31,9 × 8 mm) :

- l'assise d'origine épouse la courbure de la selle du concepteur ; ici les
  encoches sont des cylindres droits paramétriques (à ajuster à votre selle
  via `RAIL_SPACING` et `RAIL_DIAMETER`) ;
- l'assise est volontairement plus fine et plus courte que le logement du
  tag (25 × 5,5 mm contre 40 × 11 mm dans l'original) ;
- la hauteur entre le dessus des rails et le fond du logement du tag est
  libre (`RAIL_TO_TAG_HEIGHT`).

## Impression 3D

- Matière conseillée : PETG ou ASA (extérieur, UV/vibrations).
- Orientation : partie 2 et couvercle à plat (logement vers le haut),
  partie 1 à plat (encoches vers le haut). Pas de support nécessaire.
- Périmètres : 3, remplissage : 40 %+.
