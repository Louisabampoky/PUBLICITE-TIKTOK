# Kit pub KANU – TikTok & Instagram (10 posts du plan 30 jours)

Construit avec les skills `.claude/skills/higgsfield-*` à partir du site lovekanu.com (lu le 21/12/2026).
**État Higgsfield : 0 crédit, plan gratuit.** Rien n'a été généré. Tout est prêt à coller dès que le compte a des crédits (voir §6).

## 1. Ce qu'est Kanu (source : lovekanu.com)

- **Produit** : une application privée pour les couples francophones, en Afrique et ailleurs. « Prenez soin de votre couple. L'amour se cultive à deux. »
- **5 espaces** : *Parlons-en* (un vrai moment de dialogue), *Messages* (un fil rien qu'à deux, loin des réseaux), *Question du jour* (révélée quand les deux ont répondu), *Lettres scellées* (écrire aujourd'hui, ouvrir ensemble à une date choisie), *Souvenirs & jeu* (photos, jalons, un jeu pour se redécouvrir).
- **Prix** : 5 000 FCFA/mois **pour le couple**, ou 40 000 FCFA/an (-33 %). **7 jours d'essai sans carte bancaire.** Résiliable à tout moment. Les données restent entre vous.
- **Ton** : délicat, intime, chaleureux, jamais racoleur. Couleur de fond du site : crème `#FAF6F3`.

## 2. Règles créatives (tirées des skills)

- **Accroche en 2 s**, une seule idée par vidéo, CTA à la fin. Moins de 20 mots de dialogue pour 10 s.
- **Look UGC** : téléphone, lumière naturelle, cadrage imparfait. Kanu doit ressembler à la vraie vie d'un couple, pas à une pub de banque.
- **Un couple récurrent** (même visage, même voix) dans toutes les vidéos Kanu, pour qu'on reconnaisse la marque.
- **Écrans de l'app : ne pas les faire inventer par l'IA.** Elle fabriquerait une interface fausse. Dans les plans générés, le téléphone est vu de dos ou l'écran est flou. Les vrais écrans (enregistrements de l'app) s'ajoutent au montage, en incrustation.
- **Aucun faux avis** : pour le témoignage (J14), utiliser une vraie citation d'utilisateur, avec son accord.
- **Label IA** activé sur TikTok et Instagram (visages réalistes générés), et mention « contenu commercial ».
- Texte à l'écran dans la zone sûre (laisser libres 14 % en haut, 35 % en bas et 6 % sur les côtés).

## 3. Le couple Kanu (personnages récurrents)

Couple inventé (aucune personne réelle) → **fiche personnage + Element** (skill `higgsfield-personnage-coherent`). Pas besoin de Soul ID, qui demande des photos réelles.

- **AÏCHA** : femme de 28 ans, peau brun foncé, tresses fines (box braids) mi-dos souvent relevées en chignon haut, petites créoles dorées, sourire avec une légère fossette à gauche. Tenue de base : chemise en lin couleur terracotta, manches retroussées.
- **KOFI** : homme de 31 ans, peau brun foncé, cheveux très courts, barbe courte bien taillée, lunettes rondes à monture fine noire. Tenue de base : t-shirt crème uni, surchemise vert olive.
- **Chez eux** : salon lumineux d'un appartement d'Abidjan / Dakar : canapé beige, coussins en wax, plantes, fenêtre avec voilage, lumière chaude de fin d'après-midi.
- **Voix** : une voix sauvegardée par personnage (Seed Audio 1.0 + Save settings, ou voix clonée avec accord), en français, avec un accent ouest-africain léger et naturel.

### Étape 0 : fiche personnage (image, à faire une fois)
```
Character sheet, photoreal, neutral light grey studio background, soft even daylight. Two original invented people, shown separately: front view, back view and face close-up for each.
AÏCHA: 28-year-old woman, dark brown skin, fine box braids gathered in a high bun, small gold hoop earrings, slight dimple on her left cheek, terracotta linen shirt with rolled sleeves, light blue jeans.
KOFI: 31-year-old man, dark brown skin, very short hair, short neat beard, thin black round glasses, plain cream t-shirt under an olive-green overshirt, dark chinos.
Natural skin texture, no retouching, no text, no logos.
```
Ensuite : vérifier les deux visages sur 4 images (face, profil, en pied, autre tenue), puis enregistrer **@aicha** et **@kofi** comme Elements, et **@salon** (une image du salon) comme lieu.

## 4. Les 10 posts Kanu

Modèle conseillé : **Seedance 2.5** (son et image générés ensemble, références `@`). Brouillon en 480p, puis final en 1080p, en 9:16. Les prompts sont en anglais, les dialogues en français.

### J2 (20/10) – Vidéo · Présentation : « Kanu, c'est pour vous si… »
```
UGC-style couple video, 10 seconds, vertical 9:16, shot on a slightly grainy phone camera, warm late-afternoon window light, authentic and tender, NOT polished commercial footage.
CHARACTERS: @aicha and @kofi, identical to references in every shot. LOCATION: @salon, beige sofa, wax-print cushions, plants, sheer curtain, soft warm light from the window on frame left.
TIMELINE:
0-3s (handheld selfie, Aïcha holds the phone, Kofi leaning into frame behind her shoulder): she looks straight into the lens, half-smiling, and says: "Kanu, c'est pour vous si vous vous aimez… mais vous ne vous parlez plus vraiment."
3-7s (phone propped on a shelf, static medium shot): they sit side by side on the sofa, each holding a phone, screens facing away from camera. Kofi reads something, laughs softly, turns to her; she bumps her shoulder against his.
7-10s (handheld selfie again): both faces in frame, Kofi says: "Un espace rien qu'à nous deux." Aïcha smiles at him.
DIALOGUE (French, natural pace, light West African accent, under 20 words total).
AUDIO: quiet apartment ambience, distant street sounds, soft laugh. No background music.
STYLE: minor handheld shake, imperfect framing, natural skin texture, warm natural color, no captions, no readable phone screens, no logos.
```
Texte à l'écran au montage : « KANU – prenez soin de votre couple ». Légende : « Vous vous aimez. Mais quand avez-vous vraiment parlé pour la dernière fois ? 💛 » · CTA : **Suivez-nous**.

### J5 (23/10) – Vidéo · Problème → solution : « Le problème que personne ne règle… »
```
Vertical 9:16, 10 seconds, photoreal, handheld phone look, @salon at night, practical lights only (a warm floor lamp and the blue glow of phones).
CHARACTERS: @aicha and @kofi.
0-4s: wide static shot, both on the sofa at opposite ends, each scrolling their own phone in silence, faces lit by the screens. Aïcha's voice-over: "Le problème que personne ne règle : on vit ensemble… mais chacun dans son écran."
4-7s: close-up, Aïcha's phone vibrates (screen not visible), she looks up and smiles, then turns toward Kofi.
7-10s: medium shot, Kofi has moved next to her, both looking at one phone, she says: "Ce soir, on répond ensemble."
AUDIO: soft room tone, phone buzz, no music. No readable screens, no text, no logos.
```
Incrustation au montage : le vrai écran **Question du jour**. Légende : « Une question par jour, révélée seulement quand vous avez répondu tous les deux. » · CTA : **Commentez « OUI »** si vous voulez essayer.

### J8 (26/10) – Vidéo · Démo : « Regardez ce que fait Kanu »
Format recommandé : **vraie capture d'écran de l'app** (en plein écran) + 3 plans de réaction générés de 3 s. Chaque plan de réaction suit ce modèle :
```
Vertical 9:16, 3 seconds, handheld phone look, @salon daylight. @aicha alone on the sofa reading her phone (screen facing away), eyes widen, she covers her mouth and laughs, then looks off-camera toward the kitchen. Natural skin, no text, no logos.
```
Ordre du montage : accroche dite face caméra (« Regardez ce que fait Kanu ») → *Lettres scellées* (écran réel) → réaction → *Souvenirs & jeu* (écran réel) → réaction → CTA. Légende : « Écrivez aujourd'hui. Ouvrez ensemble le jour choisi. ✉️ » · CTA : **Lien en bio**.

### J11 (29/10) – Carrousel photos · Coulisses : « Une journée chez Kanu »
Six images (modèle d'image, `use_case: people_lifestyle`, en 4:5) : le matin, café et question du jour · le midi, un message rapide · le soir, *Parlons-en* sur le canapé · une lettre scellée écrite en cachette · une photo souvenir ajoutée · la nuit, les deux qui rient sur un jeu. Base de prompt :
```
Candid photo, 4:5, shot on phone, @aicha and @kofi in @salon, [moment], natural window light from left, real skin texture, phones seen from behind, no readable screens, no text, no logos.
```
Si vous préférez de vraies coulisses (l'équipe Kanu), mieux vaut de vraies photos. CTA : **Sauvegardez**.

### J14 (01/11) – Photo · Témoignage : « Leur avis sans filtre sur Kanu »
**À faire uniquement avec un vrai avis** (texte + prénom ou initiales, avec accord). Visuel : affiche crème `#FAF6F3` avec la citation (Marketing Studio > Posters, ou GPT Image 2.6 pour avoir un texte exact). Pas de visage généré présenté comme « le client ». CTA : **Partagez à un ami**.

### J17 (04/11) – Carrousel · 3 astuces : « L'astuce que 90 % ignorent »
Évitez le chiffre « 90 % », qui n'est pas vérifiable. Proposition : « 3 rituels de 5 minutes qui changent un couple ».
1) Une question par jour, répondue chacun de son côté. 2) Une lettre à ouvrir dans 6 mois. 3) Un souvenir ajouté chaque dimanche.
Chaque slide : fond crème, illustration douce du couple (`use_case: illustration`), le texte posé au montage ou avec GPT Image 2.6. CTA : **Sauvegardez**.

### J20 (07/11) – Photo · Avant / après : « Le résultat est dingue »
Pour une app de couple, un « avant/après » est forcément une mise en scène. Restez honnête : **« Notre soirée avant / notre soirée avec Kanu »** (deux scènes jouées, comme J5) plutôt qu'une promesse de résultat. Diptyque vertical :
```
Vertical split image, 9:16. TOP labeled area left blank: @aicha and @kofi on @salon sofa at night, apart, each on their phone, cold screen light. BOTTOM: same sofa, same outfits, same framing, warm lamp light, they sit close, laughing over one phone (screen facing away). Photoreal, identical faces, no text, no logos.
```
Textes « Avant » / « Avec Kanu » ajoutés au montage. CTA : **Lien en bio**.

### J23 (10/11) – Vidéo · Trend : son tendance + clin d'œil produit
Format : **« Question du jour, réponses en même temps »**. Les deux révèlent leur réponse face caméra en même temps, et c'est la même (ou totalement différente), avec un fou rire. Prompt sur le modèle de J2 : timeline 0-3 s (question lue à voix haute : « Qu'est-ce qui t'a fait craquer chez moi ? »), 3-7 s (ils se regardent, comptent « 1, 2, 3 »), 7-10 s (réponses simultanées, rire). Le son tendance s'ajoute dans TikTok. Alternative : un **Viral Preset** appliqué à une photo du couple. CTA : **Taguez-nous** / taguez votre moitié.

### J26 (13/11) – Photo · Offre + FAQ : « Vous nous demandez tous ça… »
Affiche crème, texte exact (GPT Image 2.6 ou Posters) :
- **7 jours offerts, sans carte bancaire**
- 5 000 FCFA/mois **pour vous deux** · ou 40 000 FCFA/an (-33 %)
- « Mes messages sont-ils privés ? » → Vos données restent entre vous.
- « Je peux arrêter quand je veux ? » → Oui, résiliable à tout moment.
⚠️ « Offre limitée 48 h » et code promo : **seulement si cette offre existe vraiment** (sinon, mettre en avant l'essai gratuit). CTA : **Lien en bio**.

### J29 (16/11) – Vidéo · Récap : « Tout Kanu en 20 s »
Deux clips Seedance de 10 s à monter ensemble. Clip A : accroche « Tout Kanu en 20 secondes » + un montage rapide de moments du couple, avec les mêmes Elements. Clip B : cinq plans d'une seconde associés aux 5 espaces (vrais écrans en incrustation), puis les deux face caméra : « Sept jours offerts. Pour vous deux. » CTA : **Commandez / commencez l'essai – lien en bio**.

## 5. Légendes et hashtags

Une phrase d'accroche + un CTA + 3 à 5 hashtags : `#Kanu` + `#couple #amour` + 1 de niche (`#viedecouple`, `#coupleafricain`, `#relationship`) + 1 tendance du jour.

## 6. Budget et prochaine étape

Estimation (prix du blog, à vérifier sur le bouton Generate) :
- 5 vidéos × (2 brouillons 480p à 30 cr + 1 final 1080p à 160 cr) ≈ **1 100 crédits**. Les plans de réaction J8 sont en plus et coûtent peu.
- Fiche personnage, contrôles visage, carrousels et affiches : environ 50 à 100 crédits.
- **Total ≈ 1 200 crédits.** Le plan **Plus (59 $/mois, 1 200 crédits)** couvre tout juste la campagne et donne accès à Seedance 2.5. Avec des essais en plus, prévoir une recharge.

À fournir pour aller plus loin : **des enregistrements d'écran de l'app** (Question du jour, Lettres scellées, Souvenirs), le logo, et un vrai avis client pour J14.
