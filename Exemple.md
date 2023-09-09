Exemple avec j'ai 10 ans de Souchon.

Étapes :

1. Transcription sur Ableton Live
2. Conversion de la structure au format Guitar Pro

# 1. Transcription sur Ableton Live

![image](https://github.com/Bludwarf/als-to-gpx/assets/6860189/b0272f09-c2e8-4c2d-8c3f-82537efb8acd)

- Les marqueurs correspondent aux sections du morceau
- La 1ère piste, par exemple "Original", correspond à l'audio transcrit, et contient des marqueurs pour synchroniser l'audio avec le rythme suite au Wrap d'Ableton Live **et les corrections manuelles**
- La 2e piste décrit les motifs principaux du morceau, ainsi que leurs répétitions

# 2. Conversion de la structure au format Guitar Pro

- On reprend le titre du morceau
- Le tempo est une moyenne des tempos analysés par Ableton (à voir si on doit forcer l'utilisation du mode Slave, ou bien recalculer cette moyenne à partir des WarpMarkers
- On crée une piste par défaut ? Possibilité d'avoir une piste "Master" dans GP ?
- On crée une section à chaque marqueurs, éventuellement ajouter une initiale

# 3. Conversion des motifs au format Guitar Pro

# 4. Génération du fichier final Guitar Pro

# 5. Génération des fichiers Go Play Along

## Fichier XML

Exemple :

```xml
<?xml version="1.0" encoding="utf-8"?>
<track id="1" title="Bullets from my soul" artist="Lobsters&apos;O">
  <scoreUrl>1. Bullets from my soul.gp</scoreUrl>
  <audioUrl>1. Bullets from my soul.mp3</audioUrl>
  <sync>160#2018;0;0;499.49#[...]#317561;159;0;505.25</sync>
</track>
```

### Encodage des données de synchro dans Go Play Along

Liste des champs séparés par `#` :

1. Nombre de mesures
1. Marqueur de synchro : Champs séparés par `;` : 
  1. Timecode dans l'audio en millisecondes
  1. Numéro de mesure 0-indexée
  1. Numéro de temps dans la mesure ? 0-indexé
  1. Nombre inconnu entre 482.50 et 521.75

Exemple XML :

```xml
<?xml version="1.0" encoding="utf-8"?>
<track id="1" title="Bullets from my soul" artist="Lobsters&apos;O">
  <scoreUrl>1. Bullets from my soul.gp</scoreUrl>
  <audioUrl>1. Bullets from my soul.mp3</audioUrl>
  <sync>160#2018;0;0;499.49#[...]#317561;159;0;505.25</sync>
</track>
```