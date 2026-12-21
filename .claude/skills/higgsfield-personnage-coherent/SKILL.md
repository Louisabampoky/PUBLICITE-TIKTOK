---
name: higgsfield-personnage-coherent
description: Garder le même visage, le même personnage, la même mascotte et la même voix d'une pub à l'autre sur Higgsfield (Soul ID, Elements, références, Face Swap / Genjutsu, voix clonée ou preset sauvegardé). À utiliser dès qu'une marque a un porte-parole, un avatar ou une mascotte récurrents, ou quand un visage change d'un clip à l'autre.
---

# Personnage et voix cohérents sur Higgsfield

Synthèse des guides du blog Higgsfield (déc. 2026).

## Pourquoi le visage change

Le modèle n'a pas de mémoire d'une image à l'autre. Chaque image réinterprète le prompt, et « une femme brune à la mâchoire marquée » peut correspondre à des centaines de visages. La solution : une **ancre d'identité** que le modèle applique au lieu de la réinterpréter.

## Quelle méthode choisir

| Situation | Méthode |
|---|---|
| Porte-parole, créateur ou influenceur IA présent chaque semaine | **Soul ID** : 20 à 80 photos d'une seule personne, entraînement en quelques minutes, 25 à 30 crédits |
| Personnage inventé, ou quelques plans seulement | **Référence `@character`** dans une génération Seedance, ou un **Element** sauvegardé qu'on tague dans chaque prompt |
| Image ou vidéo qui existe déjà | **Face Swap** (photo : un visage par génération) ou **Genjutsu > Objects swap** (vidéo de 4 à 30 s) |
| Plusieurs vues d'un personnage inventé | **AI Cast** (fiche face, dos et gros plan) ou **Soul Cinema** > Make your own character (jusqu'à 5 photos) |
| Influenceur IA créé de zéro (humain ou non) | **AI Influencer Studio**, puis entraîner l'identité finale en Soul ID avant de produire en série |

Soul ID marche dans les modèles d'image Soul. En vidéo (Seedance, Cinema Studio), on ajoute le personnage comme **Element**. Il reste valable dans Marketing Studio et LipSync Studio, sans renvoyer les photos.

## Photos pour un bon Soul ID

- Angles et expressions variés, sans répéter la même pose.
- Photos nettes, bien éclairées, sans ombres dures.
- Au moins **une photo en pied**, pas que des portraits.
- Photos récentes (4 à 5 derniers mois) si le look a changé.
- Pas de lunettes de soleil, de chapeau ni d'écharpe. **Une seule personne par photo.**
- Uniquement ses propres photos ou celles d'une personne qui a donné son accord.

## Contrôle à 4 images avant toute vidéo (Soul 2.0, en 2K)

Corriger un visage sur une image coûte environ 0,125 crédit, contre environ 80 crédits pour 5 s de Seedance 2.5 en 1080p.
1. Gros plan de face, lumière du jour uniforme : **l'image de comparaison** pour tout le reste.
2. Profil, même tenue, même lumière : c'est sous cet angle que le visage dérive le plus.
3. Plan en pied, même tenue : le visage est petit, est-ce encore la même personne ?
4. Plan moyen, **nouvelle tenue**, même lumière : sert ensuite de référence pour le 2e clip.

## Règles de cohérence dans une série

- Décrire le même visage, les mêmes cheveux et la même tenue dans **chaque** plan, et ajouter une image de départ (start frame).
- Faire une **fiche personnage** (face, dos, visage) et l'enregistrer comme Element, à taguer avec `@` dans chaque prompt.
- Garder les décors, tenues et accessoires comme Elements. Utiliser la même image de lieu pour tous les plans.
- Changer **une seule variable** entre deux plans (décor OU angle OU lumière).
- Deux personnages dans une scène : chacun a sa référence ou son Element. Fixer qui est à gauche et qui est à droite (« always on the man's LEFT side »), et tester ce plan en premier.
- Mascotte de marque : même méthode (fiche personnage + Element). Préciser le style (3D, clay, 2D) dans chaque prompt.

## Voix cohérente

- **Une seule source de voix** par personnage pendant tout le projet (preset ou clone).
- **Sauvegarder la configuration** : expression, humeur, vitesse, hauteur, volume. Ne pas la refaire à la main à chaque fois.
- Option A, preset : Seed Audio 1.0 (50+ voix), régler les curseurs, activer **Save settings**, puis réutiliser.
- Option B, clone : MiniMax Speech 2.8 HD > Create Custom Voice. Nommer la voix d'après le personnage. Enregistrer jusqu'à 2 min (lire le script fourni donne un meilleur clone) ou importer un MP3/WAV de moins de 11 Mo. Environ 40 crédits. **Seulement une voix qu'on possède ou qu'on a le droit d'utiliser.**
- Modèles : Eleven v3 (émotion avec des balises dans le texte), Qwen Audio 3.0 (voix naturelle, très peu chère), Seed Speech (30+ langues), Seed Audio 1.0 (plusieurs voix + ambiance).
- Face caméra : générer **la voix d'abord** (c'est elle qui anime le visage), puis LipSync Studio ou Intone avec le Soul ID.

## Pour les 3 marques du plan 30 jours

Si une marque a un visage récurrent, créer **un Soul ID ou un Element par marque** dès le jour 1, avec **une voix sauvegardée par marque**, et les réutiliser dans les 10 vidéos de cette marque. C'est ce qui rend le compte reconnaissable.
