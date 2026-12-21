# Audit ergonomique – lovekanu.com (21/12/2026)

Méthode : le site en ligne a été testé dans un vrai navigateur (Playwright) sur iPhone 13 et sur ordinateur (1280 px). Les pages vérifiées sont l'accueil, `/auth` et `/guide`. On a contrôlé le contraste, la navigation au clavier, les tailles de zones tactiles, le formulaire et le sélecteur de prix, en suivant les règles *Web Interface Guidelines* (Vercel). Le code source du site n'est pas dans ce dépôt : les correctifs indiquent quoi changer, pas le fichier exact.

## Ce qui va bien ✅

- Aucune erreur JavaScript. Chargement en 1,1 s sur ordinateur et 2,9 s en mobile simulé.
- Page en français (`lang="fr"`), zoom autorisé, pas de défilement horizontal sur mobile.
- Titres bien ordonnés (un H1, puis H2 et H3). Balises `main` et `footer` présentes.
- **Contraste conforme** partout (calculé sur les couleurs réellement affichées).
- Le focus clavier est visible (anneau autour des cartes et des boutons). Les animations respectent `prefers-reduced-motion`.
- Sélecteur Mensuel/Annuel accessible (`role="radio"`). Le calcul est juste : 40 000 FCFA/an = 20 000 FCFA d'économie.
- Formulaire `/auth` : libellés reliés aux champs, `type="email"`, `autocomplete` présent, bouton pour afficher le mot de passe, consigne de mot de passe claire. Connexion par Google, e-mail ou WhatsApp : très bien pour l'Afrique.

## À corriger en priorité 🔴 (conversion)

1. **On ne voit jamais l'application.** Aucune capture d'écran ni vidéo sur tout le site. Pour une app intime, les gens veulent voir à quoi ça ressemble avant de s'inscrire. → Ajouter des captures d'écran (Question du jour, Lettres scellées) dans le hero et dans chaque carte. Elles serviront aussi pour les pubs TikTok (voir `KANU_KIT_PUB.md`).
2. **Le hero mobile répète le logo.** Sur téléphone, le grand bloc « logo + KANU » (déjà affiché dans l'en-tête) occupe un écran entier, avec une ligne verticale qui n'a plus de sens. Les fonctionnalités n'arrivent qu'au 2e écran. → Sur mobile, remplacer ce bloc par une capture de l'app, ou le masquer.
3. **« Se connecter » mène à la création de compte.** Le bouton de l'en-tête ouvre `/auth` en mode « Commençons doucement / Créer mon espace ». Un utilisateur qui a déjà un compte doit chercher « Se connecter » en bas du formulaire. → Faire pointer « Se connecter » vers le mode connexion (par ex. `/auth?mode=login`) et garder « Commencer ensemble » pour l'inscription.
4. **Les 5 liens « Essayer » mènent tous à `/auth`**, sans rien expliquer. → Les relier à la section correspondante de `/guide`, ou garder `/auth` en renommant le lien « Commencer ». « Essayer » laisse penser qu'on peut tester sans compte.
5. **Aucune réassurance sur la confidentialité ni sur les questions fréquentes.** « Vos données restent entre vous » n'est pas expliqué (chiffrement ? qui peut lire ?). Pas de FAQ : que se passe-t-il si l'autre ne rejoint pas ? si on se sépare ? comment payer (Mobile Money, carte) ? → Ajouter une petite FAQ avant le bloc prix.

## Ergonomie mobile 🟠

6. **Zones tactiles trop petites** (moins de 44 px recommandés) : boutons Mensuel/Annuel (32 px de haut), « Se connecter » et « Commencer l'essai gratuit » (40 px), liens du pied de page (16 px). → Monter à au moins 44 px de haut.
7. **Le prix « 5 000 » est difficile à lire** : la police à chiffres anciens (Cormorant) fait descendre le 5 et transforme « 000 » en « ooo ». → `font-variant-numeric: lining-nums tabular-nums;` sur le prix.
8. Le « Comment ça marche » (`/guide`) est caché dans le pied de page. → Ajouter un lien dans l'en-tête ou sous le bouton principal.

## Finitions 🟡

9. Champs `/auth` sans attribut `name` : à ajouter (`name="email"`, `name="password"`) pour les gestionnaires de mots de passe.
10. Pas de lien d'évitement (« Aller au contenu ») pour la navigation au clavier.
11. Les cartes (lien entier) n'ont pas d'état « survol » marqué sur ordinateur, et l'anneau de focus apparaît sur la carte, pas sur « Essayer ». C'est acceptable, mais un léger soulèvement au survol aiderait.
12. Ajouter `translate="no"` sur « KANU » pour éviter les traductions automatiques bizarres.
13. Pas de preuve sociale (nombre de couples, avis). À ajouter dès qu'il y a de **vrais** avis.

## Captures

Prises pendant le test (dans le dossier de travail de la session, pas dans le dépôt) : accueil mobile et ordinateur, page `/auth` mobile, focus clavier sur ordinateur.
