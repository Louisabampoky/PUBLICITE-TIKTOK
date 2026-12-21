---
name: higgsfield-claude-mcp
description: Piloter Higgsfield depuis Claude avec le connecteur Higgsfield MCP pour générer des pubs vidéo, des images, des voix et des variantes, et publier sur TikTok. Couvre le flux brief → coût → confirmation → génération → vérification → variantes, et les skills Higgsfield (/ugc-flow, /marketing-hook-variants, /microdrama-ads, etc.). À utiliser quand on demande à Claude de générer ou décliner une pub avec Higgsfield.
---

# Higgsfield depuis Claude (MCP)

Synthèse des articles du blog Higgsfield sur MCP et Claude (déc. 2026).

## Connexion

- URL du connecteur : `https://mcp.higgsfield.ai/mcp`. Dans claude.ai : Customize → Connectors → + Add → Add custom connector, nommer « Higgsfield », se connecter. Pas de clé API.
- Pour tester, demander : « Quel est mon solde de crédits Higgsfield ? »
- Abonnement actif nécessaire. **Via un agent, chaque génération est facturée au tarif normal** : l'illimité ne s'applique que sur higgsfield.ai.
- Dans cet environnement, les outils s'appellent `mcp__Higgsfield__*` : `generate_video`, `generate_image`, `estimate_video_cost`, `show_marketing_studio_v2`, `ads_studio_*`, `virality_predictor`, `tiktok_prepare_publish`, `media_upload`, `get_preset_instructions`, etc. Suivre les instructions du serveur (par ex. appeler `get_preset_instructions` avant un workflow nommé).

## Ce que fait Claude, seul ou avec le connecteur

- **Claude seul** : brief, concept, script, propositions d'accroches, analyse des résultats exportés (CSV ou captures).
- **Avec Higgsfield MCP** : vidéos finies (30+ modèles), images jusqu'à 4K, voix off, clonage de voix, doublage, personnage Soul récurrent, détourage, upscale, outpaint, reframe, variantes (Ad Multiplier, Genjutsu), **publication directe sur TikTok**.
- Avec Meta Ads MCP (connecteur séparé) : recherche dans la bibliothèque publicitaire Meta, campagnes créées **en pause**, métriques. La vidéo s'importe à la main dans Ads Manager.

## Flux de travail standard (avec des points de validation)

1. **Importer le produit** : ouvrir la fenêtre d'import Higgsfield (`media_upload`). Une image jointe au chat **n'arrive pas** jusqu'à Higgsfield. Pour une image en ligne, donner son URL directe.
2. **Brief** : bénéfice mis en avant, plateforme, ton, durée et format (ex. 10 s en 9:16). Ou un prompt plan par plan (voir `higgsfield-prompts-video`).
3. **Toujours demander le coût d'abord** : terminer la demande par « Tell me the credit cost and wait for my confirmation before generating. » Ne rien générer sans l'accord de l'utilisateur.
4. **Vérifier la 1re pub (4 points)** : le produit (étiquette, couleur, forme sur chaque plan), l'accroche dite en entier au début, un son clair et synchro, le CTA avant la fin. Signaler le problème précis (« l'étiquette devient floue dans la dernière seconde ») et demander une correction.
5. **Variantes, une modification par version** :
   - Accroches : `/marketing-hook-variants`. Il trouve où l'accroche se termine, génère une nouvelle ouverture parlée et garde la suite telle quelle.
   - Personne, produit, tenue ou lieu : Ad Multiplier (pub de 4 à 30 s, mouvement, coupes, timing et audio conservés).
   - Pour chaque lot : montrer les nouvelles phrases + le coût total, et attendre la confirmation.
6. **Publier** : TikTok directement via Higgsfield MCP (`tiktok_prepare_publish`) **après validation humaine**, avec le label IA activé.

Trois niveaux d'autonomie : **assistant** (écrit), **opérateur** (génère), **agent** (publie et lit les performances). Garder des validations humaines avant toute publication, mise en ligne ou dépense.

## Skills Higgsfield utiles (catalogue sur higgsfield.ai/mcp ; `/help` dans Claude)

- **UGC Factory** : Product Review (`/ugc-flow`), Unboxing, Try-on, Tutorial, SaaS UGC. Photo ou page produit → vidéo verticale avec présentateur, script et sous-titres.
- **Marketing** : Physical UGC Video, Ad Multiplier, Hook Multiplier (`/marketing-hook-variants`), Ad Recreator (`/marketing-adapt-video`, pour construire une pub originale sur la structure d'une autre), Brandkit, TV Commercials, Micro drama ads (`/microdrama-ads`).
- **Faceless Content Factory** : Whiteboard Doodle, Stickman Cartoon, Editorial Motion Graphics, Watercolor, Pixel Art, Claymotion (vidéos de marque sans présentateur).
- **Utility** : Voiceover, Subtitles, Localization, Personal Clipper, Shorts Maker.
- **Autres** : `/content-factory` (idées « what if »), Website Building (landing page de campagne).

## Exemples de demandes

- Accroches : « Use @Higgsfield to run /marketing-hook-variants on the approved video. Create 3 versions with new spoken opening hooks: 1) …, 2) …, 3) …. Keep the product demo, the rest of the script, and the final line unchanged. Before generating, show me the three opening lines and the total credit cost, and wait for my confirmation. »
- Ad Multiplier : « Recreate the reference ad using @produit as the product. Replace the woman with @modele and move the scene to [lieu]. Change the hook to "…" and end with the CTA "…". »
- Micro drama : `/microdrama-ads` seul ouvre les cartes histoire du moment. Suivi de son histoire, il écrit le script et génère la vidéo (9:16 par défaut ; 480p, 720p ou 1080p).
