---
name: higgsfield-pub-tiktok
description: Produire des publicités TikTok / Instagram Reels avec Higgsfield (UGC IA, vidéo produit, Marketing Studio, Ads Studio, Ad Multiplier, Hook Multiplier, localisation, publication). À utiliser pour toute vidéo ou photo pub du plan 30 jours (Keemaan, Kanu, Kaay), pour décliner une pub en variantes, ou pour vérifier une pub avant publication (règles TikTok sur l'IA, TikTok Shop).
---

# Pubs TikTok & Reels avec Higgsfield

Synthèse des guides du blog Higgsfield (déc. 2026). Index de tous les articles : `references/index-blog-higgsfield.md`.
Skills voisins : `higgsfield-prompts-video` (écrire le prompt), `higgsfield-personnage-coherent` (même visage et même voix), `higgsfield-claude-mcp` (piloter Higgsfield depuis Claude), `higgsfield-modeles-credits` (choix du modèle et budget).

## 1. Le pipeline en 6 étapes

1. **Planifier la semaine en un prompt.** Niche, fréquence, formats (face caméra, démo produit, trend, tuto), thèmes. Sur Higgsfield : Supercomputer. Ici : on part de `PLAN_PROMO_30_JOURS.md`.
2. **Créer le personnage une seule fois.** Soul ID (20 à 80 photos), AI Cast ou Soul Cinema. Puis on le réutilise partout (voir `higgsfield-personnage-coherent`).
3. **Générer chaque clip** avec le bon outil (tableau §3). Une pub de 30 s = en général 3 clips de 10 s : **accroche → démo / histoire → CTA**.
4. **Audio et sous-titres.** Lip-sync (Intone, LipSync Studio), musique (fichier audio en référence + mention `@` dans le prompt). Sous-titres « incrustés » : les écrire dans le prompt quand l'accroche doit marcher sans le son.
5. **Format et publication.** 9:16, 3 à 5 hashtags, **activer le label « contenu généré par l'IA »**, et en plus la mention de contenu commercial si c'est une pub.
6. **Produire par lots.** Par jour ou par format (tous les clips face caméra dans une session, avec le même personnage et la même structure de prompt). Un job planifié doit tout préciser : modèle, nombre de clips, format, durée, sous-titres.

## 2. Ce qui fait marcher une vidéo TikTok

- **Les 2 premières secondes décident de tout.** Testez 5 à 10 accroches avec le même personnage, et regardez-les avec la voix avant de choisir.
- Types d'accroche : question directe, affirmation forte, plainte « relatable », objet inattendu dans le cadre, état « avant ».
- Une affirmation qui contredit ce que le spectateur croit marche mieux qu'une description du produit.
- **Look « micro-créateur »** pour l'UGC : cadrage imparfait, lumière naturelle, ton de conversation. Une pub trop léchée se voit tout de suite comme une pub.
- Script de 15 à 60 s : accroche en 2 s, **une seule idée**, puis la récompense ou le CTA.
- Maîtriser **un** format avec un preset, publier tous les jours, puis ajouter un format. Ne pas se disperser sur 10 formats.
- Varier les presets : utilisés trop souvent, ils donnent un rendu « template ».

### Genres UGC (exemples d'accroches)
| Genre | Accroche type |
|---|---|
| GRWM / routine | « J'ai remplacé toute ma routine du matin par un seul produit » |
| Tuto | « Vous l'utilisez mal depuis le début » |
| Avant / après | « Jour 1 vs jour 30 » |
| Témoignage | « J'étais sceptique jusqu'à la 2e semaine » |
| Unboxing | « Rien que l'emballage m'a convaincu(e) » |
| POV démo | « POV : ton bureau a enfin du sens » |

### 10 formats produit sans tournage (+ preset Higgsfield)
1. Unboxing surprise (*Unpacking*) : son ambiant (papier, petit souffle).
2. Avant / après (*Luxury Ad*, *Minimalist Corporate*) : transition de 2 à 3 s.
3. Day in the life (*Dynamic Sport Ad*) : nommer la lumière (« morning glow through window »).
4. POV walkthrough (*First-Person POV with Product*) : écrire le trajet, ce qu'on approche, où le plan finit.
5. Réaction (*Reaction*) : finir sur un 2e angle ou un dézoom (ça pousse à revoir).
6. Trend remix (*Gen-Z TikTok Edit*) : garder le rythme de la trend, réécrire l'histoire visuelle.
7. ASMR produit (*ASMR*) : très peu d'audio, le quasi-silence fait plus « qualité ».
8. Streamer / vlog (*Streamer Highlight*) : sous-titres, car la plupart regardent sans le son.
9. Epic fail → produit héros (*Epic Fail*) : un échec court, puis coupe rapide vers la solution.
10. Boucle produit minimaliste (*Minimalist Corporate*) : moins de 7 s, légère rotation.

## 3. Quel outil Higgsfield pour quel besoin

| Besoin | Outil |
|---|---|
| Pub vidéo / UGC à partir d'une photo ou d'une URL produit | **Marketing Studio** (1 500+ templates : Product Shots, Ads, Marketplace, Posters, UGC Videos, Motion). Clips jusqu'à 15 s |
| UGC : Faceless, Talking Head ou Silent | Marketing Studio > UGC Videos (template ou **pub de référence** dont on reprend la structure) |
| Animer une photo produit sans abîmer l'emballage | Marketing Studio > **Motion** (Hypermotion, 2D Product Motion, Mixed Media, Motion Design) |
| Pubs statiques en masse avec angles de vente | **Ads Studio** : brand kit une fois, puis jusqu'à 20 pubs par produit (4 crédits / pub) |
| Décliner une pub existante (personnage, produit, tenue, lieu, accroche, script, CTA) | **Ad Multiplier** : vidéo de référence de 4 à 30 s, jusqu'à 20 images, mentionnées avec `@` |
| Nouvelles accroches sur une pub validée | **Hook Multiplier** (`/marketing-hook-variants` via MCP) |
| Pub « mini-drame » (héros, problème, rival, produit qui sauve) | Ads Studio > **Micro Drama Ads** (8 styles, 44 cartes histoire). `/microdrama-ads` via MCP |
| Personnage IA + effet viral | AI Influencer Studio + **Viral Presets** (60+ effets) |
| Présentateur récurrent qui parle | Soul ID + **LipSync Studio** / **Intone** |
| Découper une vidéo longue (jusqu'à 2 min) en shorts | **Shorts Studio** (40+ presets) |
| Remplacer le produit dans une pub | **Genjutsu Object Swap** |
| Changer un élément (fond, tenue, accessoire) | **Seedance 2.5 Edit** (prompt ou *Draw to Edit*) |
| Changer la lumière d'une vidéo finie | **Relight** (Silhouette, Practicals, Window, Overhead Fall, Contre Jour, Soft Cross) |
| Traduire / doubler | **Audio > Translate**, puis **LipSync Studio**, puis **Reframe** (9:16, 1:1, 16:9) |
| Estimer le potentiel avant de dépenser du budget pub | **Virality Predictor** |

## 4. Recette : pub UGC en 5 étapes

1. **Visuels produit** : coller le lien produit ou importer une photo (fond uni, étiquette lisible). Les enregistrer **une fois** comme produit et les réutiliser.
2. **Visage de la marque** : avatar de la bibliothèque, avatar créé par prompt, ou photo d'une personne qui a donné son accord.
3. **Accroche + script** : le preset décide du look, le script décide de ce qui est dit. Ce sont deux choix séparés.
4. **Lot de 4 maximum, une seule variable à la fois.** Pour tester l'accroche, on garde le produit, le créateur, le preset et le décor, et on ne change que la première phrase. On compare les formats dans un autre lot.
5. **Relire avant de dépenser** : voix off, rythme, chaque affirmation sur le produit. Puis exporter au bon format.

**Passer à l'échelle** : garder le créateur et la structure gagnante, changer le produit. 5 produits × 5 accroches × 4 langues = **100 variantes**, en changeant **une couche à la fois** : pub maître, puis accroches, puis produit, puis langue, puis format.

## 5. Vidéo produit TikTok Shop : construire autour d'**une** question d'acheteur

| Partie | Contenu |
|---|---|
| Accroche | La question de l'acheteur (dite à l'oral ou écrite à l'écran) |
| Réponse | Le produit en usage, qui répond à la question |
| Détail | Une caractéristique réelle (taille, volume, contenu de la boîte) |
| CTA | « Touchez le produit ci-dessous » |

Modèles de prompt (remplacer les crochets) :
- « Comment je l'utilise ? » → `A woman in a bright kitchen shows how to use [product]: she [first action], then [second action]. She explains each step to the camera. Handheld camera.`
- « Ça rentre ? » → `A man places [product] into [bag/shelf/car holder] and shows it fits, then says its size: [size from listing]. Close-up, handheld camera.`
- « Qu'est-ce que je reçois ? » → `A presenter opens the box of [product] on a table and takes out each item: [items]. She names each one to the camera. Top-down shot, then a close-up.`

## 6. Checklist avant publication

- [ ] Le produit est identique à la réalité : taille, couleur, forme, matière, quantité, accessoires. Sur TikTok Shop, une IA qui modifie le produit = « produit non conforme ».
- [ ] Étiquette et logo lisibles, couleurs justes, mains qui tiennent le produit naturellement, pas de bords qui « fondent ».
- [ ] Les effets montrés sont réels, avec des durées réalistes. **Santé et beauté : pas d'effet principal ni d'avant/après généré par IA** (règles TikTok Shop de nov. 2026).
- [ ] Au moins 3 s de contenu en mouvement (pas d'image fixe ou en boucle pendant toute la vidéo).
- [ ] Le texte à l'écran correspond à ce qui est dit. Prix, promo et stock correspondent à la fiche.
- [ ] L'accroche est dite en entier dans les premières secondes, et le CTA est dit ou affiché avant la fin.
- [ ] Textes et logos dans la zone sûre (Reels : laisser libres 14 % en haut, 35 % en bas et 6 % sur chaque côté).
- [ ] **Label IA activé** (« AI-generated content ») si visage, voix, décor ou photo produit réalistes générés par IA. TikTok détecte aussi les métadonnées C2PA et pose le label lui-même, et ce label ne peut plus être retiré. Le label ne réduit pas la portée. Une pub = activer aussi la mention de contenu commercial.
- [ ] Visages et voix utilisés avec autorisation. Cloner seulement une voix qu'on possède.
- [ ] Traduction relue par une personne native (devise, CTA et mentions légales adaptés au marché).

## 7. Coûts indicatifs (blog, déc. 2026 : toujours vérifier le bouton Generate)

1 crédit ≈ 0,05 $. Marketing Studio vidéo : 8 s en 720p ≈ 48 cr, 15 s en 720p ≈ 89 cr. Image Product Shot 2K ≈ 1,5 cr. Ads Studio : 4 cr / pub statique. Intone : 42 cr pour 3 s en 720p. Seedance 2.6 : 80 cr pour 10 s en 720p. Brouillon Seedance 2.5 en 480p : 30 cr pour 10 s. Veo 3.1 : 80 cr pour 8 s en 1080p. Micro drama : 7 cr / s en 720p. Ad Multiplier (accroche + CTA, 720p) : jusqu'à environ 140 cr. Une génération terminée est facturée même si on la jette : prévoir des essais.
