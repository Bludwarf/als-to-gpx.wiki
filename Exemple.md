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

Deux modes doivent être possibles : 

1. Générer à partir de zéro un nouveau fichier final
2. Régénérer un fichier déjà existant, qui a potentiellement été modifié => il faut donc conserver les parties existantes

# 5. Génération des fichiers Go Play Along

Fichiers essentiels d'un export d'exemple :

* artworks
* songs
  * Alain Souchon
  * 1. Jai 10 ans.gp
  * 1. Jai 10 ans.wav
* library.json

## Fichier library.json

La propriété `syncs` contient les marqueurs de synchro avec :

* `t` timecode en secondes avec 3 chiffres après la virgules
* `b` le *tick* = (numéro de mesure - 1) * `resolution`
* `totalTime` timecode total
* `totalTicks` durée du morceau en *ticks*
* `resolution` nombre de *ticks* par mesure

Les checksums semblent être optionnelles.