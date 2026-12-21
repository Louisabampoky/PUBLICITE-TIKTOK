---
name: higgsfield-prompts-video
description: Écrire des prompts vidéo et image efficaces pour Higgsfield (Cinema Studio, Seedance, Kling, Veo, Marketing Studio) : structure du prompt, caméra, lumière, mouvement réaliste, éviter les déformations, mains et visages, et prompt UGC vertical avec timeline. À utiliser avant chaque génération vidéo, ou quand un résultat ne suit pas le prompt, paraît faux ou se déforme.
---

# Prompts vidéo Higgsfield

Synthèse des guides prompt du blog Higgsfield (déc. 2026). Les prompts s'écrivent **en anglais**. Les dialogues peuvent être dans la langue de la pub (en français, entre guillemets).

## Principe : tout ce qui n'est pas écrit, le modèle le devine

Le même prompt donne un résultat différent à chaque fois, parce que le modèle comble les trous (âge exact, source de lumière, point d'arrivée de la caméra). Une image de référence fixe **l'apparence**, pas le mouvement ni la caméra. Un paragraphe trop dense disperse l'attention du modèle, et ce sont les mains et les visages qui en souffrent en premier. Chaque personne ou action en plus multiplie les risques.

« Cinematic », « realistic » et « high quality » ne sont **pas** des instructions. Il faut décrire la physique : la source, la direction, le poids, la trajectoire.

## Structure en 6 blocs (Cinema Studio 4.0, valable partout)

1. **Style + caméra** : genre, nombre de plans et de coupes, objectif et ouverture, mouvement. Ex. `Horror film. Single continuous shot, no cuts. Camera movement: dolly zoom.`
2. **Scène** : lieu, moment de la journée, météo, quelques objets concrets.
3. **Personnages** : âge, cheveux, vêtements, plus **un détail qui individualise** (stylo derrière l'oreille…). Préciser qu'ils restent identiques d'un plan à l'autre.
4. **Temps forts minutés** (si plusieurs actions) : `0-2.5 s: …`, `2.5-5 s: …`. Les répliques courtes entre guillemets.
5. **Lumière** : le schéma et les vraies sources (néon, fenêtre, lampes).
6. **Son + exclusions** : ce qu'on entend, puis `No text, no logos, no watermarks.`

Format Seedance 2.5 (sections étiquetées dans un seul bloc) : `GLOBAL STYLE` → `SCENE` (une ligne) → `CHARACTERS` → `LOCATION` → `FIRST FRAME AND BLOCKING` → `Shot 1… Hard cut. Shot 2…` → `OPTICS / CAMERA` → `PHYSICS` → `LIGHTING` → `AUDIO` (en dernier, souvent « No music, no discernible dialogue »). Une règle visuelle en haut, une règle son en bas, les plans au milieu.

## Habitudes qui économisent des essais

- **Garder les gens en mouvement** : « He is alive and restless, never frozen » + 2 ou 3 petites actions. Sinon, 5 s ressemblent à une photo.
- **Écrire le mouvement deux fois** : le choisir dans le réglage Camera > Movement **et** le décrire dans le prompt, avec où il commence et où il finit.
- **Un plan = une fonction.** Couper tout ce qui ne sert pas cette fonction.
- **Placer avant d'animer** : qui est où par rapport aux autres et à la caméra, dans quelle direction ça bouge. Garder le même côté caméra (pas d'inversion).
- **Décrire l'action en position de départ → position d'arrivée** plutôt qu'avec un adjectif (« running » est ambigu, « left foot forward, right arm back, torso leaning in » ne l'est pas).
- **Nommer chaque point de contact** (main sur l'épaule, doigts autour du pot). C'est de là que viennent les doigts en trop et les mains fusionnées.
- **Une seule source de lumière nommée** (direction et couleur), et exclure ce qui ne doit pas se dédoubler : « gorgeous sunlight » donne deux soleils.
- **L'émotion passe par une action visible** (regard, respiration retenue, soupir), pas par un adjectif.
- **Marques et lieux inventés** : un produit sans marque, une ville fictive, des véhicules sans logo. Moins de texte parasite.
- **Un seul trajet pour une poursuite** (ruelle, puis escaliers, puis route). Sinon la géographie casse entre les coupes.

## Réalisme : lumière, poids, caméra

- **Lumière** : nommer la source et la direction (« soft window light from frame left »), pas « moody ».
- **Mouvement** : décrire le transfert de poids (pied à pied, boiterie, hésitation). Un corps qui glisse sans appui, ça se voit tout de suite.
- **Caméra** : une caméra trop stable fait faux. Donner une raison d'être imparfaite : légère dérive, flou sur un pano rapide, faible profondeur de champ.
- UGC : `shot on a slightly grainy phone camera, natural daylight, minor shake, imperfect framing, one small exposure shift, NOT polished commercial footage`.
- Anti « plastique » : `photoreal natural skin, real micro-detail, light film grain, NOT 3D render, NOT plastic CGI sheen`.

## Éviter les déformations (10 règles)

1. Prompt précis (sujet, scène, action, position de la caméra).
2. Références de qualité : nettes, bien éclairées, sous plusieurs angles (face + trois-quarts).
3. Une **identité entraînée** (Soul ID) plutôt qu'une description du visage.
4. Pas de mouvements de caméra extrêmes. Un seul sens à la fois, et l'énergie vient du montage.
5. Fixer objectif, lumière et caméra en **réglages** (Cinema Studio), ou les décrire à l'identique dans chaque prompt.
6. Ancrer le décor avec une image du lieu, la même pour tous les plans.
7. Positions de départ et d'arrivée pour les gestes complexes.
8. **Changer une seule variable entre deux plans** (décor OU angle OU lumière).
9. Clips courts enchaînés : la dernière image d'un clip devient la première du suivant (first/last frame). La dérive augmente après 30 s.
10. **Tester d'abord le plan le plus difficile** (plusieurs personnages, action).

Mains et visages : décrire **en premier** dans le prompt le détail le plus difficile. Joindre une image de référence du geste exact. Régler focale et ouverture selon la place que prend la main ou le visage dans l'image.

## Réglages Cinema Studio 4.0 (pour référence)

Genre (General, Action, Comedy, Drama, Epic, Horror, Noir), Era (années 60 à 2020), Tempo (Auto, Single shot, Calm, Dynamic, Chaotic). Caméra (Modern, 35mm, 8mm, DV). Objectif (Clean Sharp, Anamorphic, Vintage Anamorphic, Warm Vintage, Halation Vintage). Ouverture (f/1.4, f/4, f/11). 30+ mouvements (taper `#` dans le prompt ; l'ordre compte). 50+ palettes. Lumières : Window (produit sur une table en plein jour), Practicals (intérieur de nuit), Silhouette, Contre jour (verre, liquide, cheveux), Overhead fall, Soft cross. Jusqu'à 50 références (`@` pour un élément sauvegardé), 4 à 30 s, jusqu'à 1080p, lot de 1 à 4.
Mouvements utiles pour un produit : Tilt up/down (révéler de haut en bas), Crane up (ouverture), Rack focus (attirer l'œil vers le produit), POV (vue de l'utilisateur), Robot arm (tour rapide), Snorricam (suivre une personne qui utilise le produit).

## Modèle de prompt UGC vertical (repris de l'exemple « Bearly » du blog)

```
UGC-style vlog video, 10 seconds, vertical 9:16, shot on a slightly grainy phone camera, natural daylight, authentic creator energy, NOT polished commercial footage.
CHARACTER: [âge, cheveux, signes distinctifs, tenue précise]. Charismatic, natural on camera, talks like she's facetiming a friend, real pauses, genuine smile.
LOCATION: [lieu concret + 3 détails + météo/lumière].
PRODUCT: [contenant, couleurs, texte exact de l'étiquette "Marque" + slogan].
TIMELINE:
0-3s (HOOK, handheld selfie mode): [action d'accroche, produit qui entre dans le cadre], says: "[accroche]".
3-7s (tripod, static medium shot): [démo du produit, geste précis, point de contact].
7-10s (handheld selfie again): [produit à côté du visage, étiquette face caméra], says: "[CTA / slogan]".
DIALOGUE ([langue], relaxed pace, under 20 words total so it fits 10 seconds).
AUDIO: real ambience [sons du lieu], product foley [bruit du produit]. No background music.
STYLE: cuts between handheld and tripod, slight motion blur on transitions, authentic UGC imperfections, warm natural color, no captions, no logos except the product label.
```
Règle de rythme : **moins de 20 mots pour 10 s** de dialogue.

## Animer une photo produit sans abîmer l'emballage

Enregistrer le produit avec plusieurs angles et des gros plans de l'étiquette. Commencer chaque prompt par **la même phrase qui décrit l'emballage**, puis ne décrire **que** le mouvement (caméra, rythme, fond, lumière). Photo source : nette, éclairage uniforme, produit qui remplit le cadre, texte lisible, sans main ni reflet sur l'étiquette.

## Vérifier une prise

En plein écran, à vitesse normale, puis en s'arrêtant sur la première, la moyenne et la dernière image. Une fois avec le son, une fois sans. Problème sur un seul détail → *Edit video* / Seedance Edit. Problème sur toute la durée → *Recreate* avec un prompt plus précis.
