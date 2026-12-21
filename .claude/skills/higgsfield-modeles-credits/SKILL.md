---
name: higgsfield-modeles-credits
description: Choisir le bon modèle Higgsfield (Seedance 2.5/2.6, Kling 3.0/4.x, Veo 3.1, Cinema Studio 4.0, WAN, Hailuo, Grok Imagine, images Soul, Nano Banana, GPT Image, Seedream) et maîtriser le budget en crédits (brouillons, résolution, échecs et remboursements). À utiliser pour estimer le coût d'une campagne ou choisir un modèle pour un plan donné.
---

# Modèles et crédits Higgsfield

Chiffres tirés du blog Higgsfield (oct. à déc. 2026). **Les prix changent : la référence reste le coût affiché sur le bouton Generate** (ou `estimate_video_cost` via MCP). 1 crédit ≈ 0,05 $.

## Quel modèle vidéo pour quoi

| Modèle | Points forts | Coût indicatif |
|---|---|---|
| **Seedance 2.6** | Démo produit et lifestyle, références modèle + lieu, multi-plans en une prise, jusqu'à 4K. Pas de mode brouillon | 80 cr / 10 s en 720p · 180 en 1080p · 320 en 4K |
| **Seedance 2.5** | Films multi-plans, pubs, action et VFX. Image et son générés ensemble, 50 références, 30 s max, Region Edit. **Brouillon 480p** | 30 cr / 10 s en 480p (brouillon) · ~70 en 720p · 160 en 1080p |
| **Cinema Studio 4.0** | Contrôle caméra, lumière et objectif en réglages, 50 références, 30 s | 16 cr / s en 1080p (7 en 720p, 3 en 480p) |
| **Kling 3.0** | Histoires portées par des personnages, jusqu'à 6 coupes, physique (tissu, cheveux, liquides), 4K, Voice Binding | 10 cr / 5 s en 720p · 25 / 10 s en 1080p |
| **Veo 3.1** | Révélation produit cinématique, extérieurs, météo. Moins bon sur les gros plans de visage. 8 s max | 80 cr / 8 s en 1080p (Lite : 16) |
| **WAN 2.7 / 3.0** | Prises longues avec plusieurs personnages, restyle à partir d'une vidéo de référence, lip-sync | ~35 cr / 10 s en 1080p |
| **MiniMax Hailuo 2.3** | Court, rapide, UGC, anime. Texte à l'écran net | 10 cr / 6 s en 1080p |
| **Grok Imagine 1.5** | Personnages qui parlent, images animées avec dialogue | 80 cr / 10 s en 1080p |
| **Gemini Omni Flash** | Retouche itérative en conversation, VFX sur des images réelles | 45 cr / 10 s en 1080p |
| **Intone** | Face caméra lip-synchronisé. La durée suit l'enregistrement audio | 42 cr / 3 s en 720p |

Images : **GPT Image 2.6** pour les packshots avec texte exact (GIF, SVG, fonds transparents). **Seedream 5.5** pour garder l'identité d'un modèle. **Soul 2.0** pour la mode et l'esthétique, avec un Soul ID. **Nano Banana Pro / 2 / 3** pour la retouche et l'édition polyvalente. Marketing Studio Product Shot en 2K ≈ 1,5 cr.

Plans (déc. 2026) : Starter 19 $/mois (270 cr, Seedance 2.0 Fast/Mini, Wan Speak). **Plus 59 $/mois (1 200 cr) nécessaire pour Seedance 2.5/2.6 et Veo 3.1.** Ultra : 3 000 cr/mois.

## Dépenser moins

- **Brouillon d'abord** : valider l'accroche et le rythme en 480p (Seedance 2.5 Draft) ou en 720p, puis rendre en 1080p ou 4K **seulement la prise retenue**, avec le même prompt, les mêmes références et la même seed.
- La **résolution** pèse en général plus lourd que la durée. Passer de 720p à 1080p double presque le prix sur certains modèles.
- Apprendre sur les modèles pas chers (Kling 3.0, WAN). Passer à Cinema Studio ou Seedance quand on a besoin de contrôle caméra et de cohérence : ils demandent moins d'essais.
- Fixer caméra et lumière en **réglages**, et le visage avec un **Soul ID**. Chaque réinterprétation = une régénération payée.
- Vérifier le visage sur une **image** avant de faire la vidéo.
- Compter les essais : souvent **environ 3 lots de 4** pour un plan cinématique. Une génération terminée est facturée, même jetée.

Exemple du blog : 1 clip Seedance 2.6 de 10 s en 720p par jour = 2 400 cr/mois. Avec un brouillon 480p avant chaque clip = 3 300 cr/mois.

## Échecs de génération

- **Échec avec erreur** (pas de clip) : les crédits reviennent en général automatiquement. Une tâche annulée dans la file est remboursée sur Higgsfield.
- Causes : filtre de contenu (« NSFW / Protected content detected » ; changer le prompt ou le fichier), prompt ou fichier trop lourd (simplifier, réduire la taille), erreur passagère « Something went wrong » (rafraîchissement forcé : Ctrl+Shift+R), trop de générations en même temps. Seedance 2.5 peut bloquer des portraits de personnes réelles.
- **Clip terminé mais raté** (déformation, scintillement) : facturé. Corriger avec Region Edit / Edit video sur la partie en cause plutôt que tout régénérer, et préciser le prompt (voir `higgsfield-prompts-video`).
