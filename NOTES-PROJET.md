# Notes de projet — site de Laurent Bourdoiseau et film « Faces »

Dernière mise à jour : 14 octobre 2026. Ce fichier sert à reprendre le travail dans une nouvelle session sans rien perdre.

---

## 0. Avant toute chose : ouvrir la session dans le bon dossier

**Le projet se trouve ici, et nulle part ailleurs :**

```
/Users/bourdoiseau/Desktop/Laurenzo75020.github.io
```

- C'est un dépôt Git (branche `main`, dépôt distant `https://github.com/Laurenzo75020/Laurenzo75020.github.io`), publié
  automatiquement sur `https://www.laurentbourdoiseau.com` à chaque `git push`.
- **La session doit être ouverte dans ce dossier** (dans l'application Claude : choisir ce dossier comme dossier de travail).
  Si la session est ouverte ailleurs, elle ne voit ni le site, ni ce fichier, ni les scripts, ni l'historique Git.
- **Ne pas confondre avec les dossiers de rushes du Bureau** (`~/Desktop/FACES/` : `11111`, `11111/_PL1`, `2222`, `Blood`, `rimmel`,
  `French FLAG`, `Packshot`, `EDITs` ; et `~/Desktop/___`). Ce ne sont **que des sources vidéo** (fichiers `.mp4` de plans générés par IA),
  pas des dépôts Git, pas le site. Une session ouverte dans `Desktop/FACES/11111` ne peut rien faire sur le site.
- Si une session est ouverte au mauvais endroit : demander à l'utilisateur de rouvrir la session dans
  `/Users/bourdoiseau/Desktop/Laurenzo75020.github.io`, ou d'y ajouter ce dossier.

**Au démarrage d'une session, dans cet ordre :**

1. Vérifier le dossier : `pwd` doit afficher `/Users/bourdoiseau/Desktop/Laurenzo75020.github.io`, et `git status -sb`
   doit afficher `## main...origin/main`.
2. Lire ce fichier en entier, puis `CLAUDE.local.md` (règles, à la racine, non publié) et `_atelier-video/LISEZ-MOI.md`
   (ateliers vidéo ; ses parties anciennes sont dépassées par ce fichier-ci, notamment la règle « demander avant de pousser »,
   remplacée par « pousser tout de suite »).
3. Regarder les derniers commits (`git log --oneline -15`) : chaque commit décrit en anglais ce qui a changé.
4. Reprendre à la section 8 (« Prochaines étapes »).

**Ce fichier est public** : il est dans le dépôt GitHub et lisible à `https://www.laurentbourdoiseau.com/NOTES-PROJET.md`.
Ne jamais y écrire de mot de passe, de clé ou de jeton. Si l'utilisateur préfère le garder privé, l'ajouter à
`.gitignore` (comme `CLAUDE.local.md`) et le retirer du dépôt avec `git rm --cached NOTES-PROJET.md` ; il restera alors
seulement sur son Mac.

---

## 1. Objectif du projet

Deux chantiers liés :

1. **Le site** `www.laurentbourdoiseau.com` (dépôt GitHub `Laurenzo75020/Laurenzo75020.github.io`, GitHub Pages, HTML/CSS/JS
   statiques, sans outil de construction). Laurent Bourdoiseau est artiste et réalisateur : photographie, cinéma, images et
   films générés par IA. Pages : accueil, IA (mur de films et d'images), Photo, Portfolio.
2. **Le film « Faces »** (51 s) et son **teaser** : montage de visages de femmes générés par IA, à la manière d'un film de
   parfum, calé sur la bande-son d'une bande-annonce de référence (« Les Diables »). Le film est sur Vimeo (« TRUTH_2 »,
   id `1235091825`) ; le teaser est la première vidéo de la page IA.

---

## 2. Règles de travail (fixées par l'utilisateur, toujours en vigueur)

- Répondre en français, simplement et honnêtement : dire ce qui a été vérifié et ce qui ne l'a pas été.
- **Site** : committer après chaque modification sans demander ; quand il demande d'exécuter une tâche, **pousser tout de
  suite** (`git push`), vérifier en ligne, et ne rapporter que le résultat vu en ligne.
- **Choix créatifs** (montage, sélection, rythme, placement) : demander d'abord ce qu'il veut. Il répond souvent « je te
  laisse faire, je réagis après » : alors proposer une version et l'envoyer.
- Une question (« peux-tu… », « y a-t-il un moyen… », « qu'en penses-tu ? ») est une question : répondre, proposer, attendre
  le feu vert. Ne pas exécuter.
- Ne jamais refaire le montage du film sans qu'il le demande.
- Ne jamais intégrer d'image d'un enfant ou d'un adolescent nu. Ne rien écrire sur le Bureau ni dans Téléchargements sans
  permission (lire y est permis). Jamais de clé ou de jeton (Vimeo…) dans le chat ni dans le dépôt.
- Ne pas changer le format d'une vidéo pour arranger la grille (Moon reste carrée, Air garde son format d'origine).
- Tests dans le navigateur intégré : **jamais de son** (couper, mettre en pause, fermer l'onglet à la fin). Il a déjà
  entendu de la musique tourner sur son Mac à cause d'un test.
- Messages de commit terminés par `Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>`.

---

## 3. Environnement technique

- Dépôt local : `/Users/bourdoiseau/Desktop/Laurenzo75020.github.io`. Branche `main`, publiée par GitHub Pages
  (`.nojekyll` présent : les fichiers sont servis tels quels). La mise en ligne prend 1 à 4 minutes après le push.
- `.gitignore` : `*.mp4`, `_atelier-video/`, `.claude/`, `CLAUDE.local.md`. Les vidéos publiées sont donc en **`.mov`**
  (H.264 + AAC, `-movflags +faststart` obligatoire, sinon le téléphone télécharge tout avant d'afficher). Après tout
  changement de fichier vidéo ou image, incrémenter le `?v=N` dans la page.
- ffmpeg : `python3 -c "import imageio_ffmpeg;print(imageio_ffmpeg.get_ffmpeg_exe())"`. Python avec numpy, PIL, imageio
  (pas d'OpenCV ni de scipy).
- Vérifier en ligne : `curl -s "https://www.laurentbourdoiseau.com/ia/?x=$RANDOM" | grep -q "<texte nouveau>"` en boucle.
- Le serveur d'aperçu local (`.claude/launch.json`, port 8008) ne sert plus le bon dossier et ne peut pas être relancé dans
  cet environnement. Pour tester sans risque : publier une **copie d'essai non liée** (ex. `ia/essai.html`), tester en
  ligne, puis la retirer.
- Navigateur intégré : la fenêtre est souvent cachée (`innerWidth` à 0, `requestAnimationFrame` arrêté, vidéos muettes
  refusées). Dans les tests : fixer la taille (`resize_window`), forcer `document.hidden=false`, remplacer
  `requestAnimationFrame` par un `setTimeout`, appeler `mesurer()` / `arbitrer(false)` à la main. Il n'affiche pas le
  lecteur Vimeo dans une iframe (écran noir) ; on peut ouvrir `player.vimeo.com/video/<id>` directement pour l'inspecter.
- Le navigateur d'Instagram (sur son iPhone) garde les pages en mémoire environ 10 minutes : beaucoup de « ça ne marche
  pas » juste après une mise en ligne venaient de là. La page IA se recharge désormais seule si sa copie est périmée.

---

## 4. Ce qui a été fait (état actuel en ligne)

### Accueil — `index.html`
- Depuis le 4 novembre 2026 : `accueil-baigneurs.jpg` (les baigneurs, version sombre qu'il a mise sur le Bureau,
  999 × 1421), peinte en fond d'un bloc (`.scene.still.plein::before`) qui ne dépasse jamais de la fenêtre.
  Téléphone (écran vertical) : plein cadre (`cover`, calé à 38 % de la hauteur). Ordinateur (`min-aspect-ratio:1/1`) :
  depuis le 4 novembre 2026 (après-midi), une autre photo : `accueil-velo.jpg` (le vélo bleu au coucher de soleil sur la
  Seine, « IMG_8468b copie 3 » du Bureau, 2219 × 1543), en `cover` calé à droite (il privilégie le vélo, la gauche peut
  être coupée). Avant : son recadrage des baigneurs `accueil-baigneurs-large.jpg` (gardé), calé à « center 40% », avec une bande noire à droite pour
  le menu. Avec la photo du vélo, plus de bande noire (sa demande) : la photo remplit tout l'écran, le menu est posé dessus.
- Ancienne image gardée de côté : `accueil-colonne.jpg` (la colonne de la Bastille, calage par `--gy`, `--gx`, `--iw`,
  en commentaire dans le CSS).
- Page Photo, 4 novembre 2026 (fin d'après-midi) : il a remplacé dans `photo/` `12b` par `12c` (les baigneurs, version sombre) et `28` par `28b` (deux garçons, ciel d'orage), et tagué `24.jpg` (affichée en grand). `28c.jpg` posé à la racine du dépôt (variante de 28b) n'est pas sur le site. Puis, à sa demande, `25.jpg` (la barrière rouge et blanche) et `46.jpg` (les cannes) retirés du dossier (51 photos), et la dernière ligne limitée à 5 photos (au-delà, deux rangées). 5 novembre 2026 : le bloc baigneurs + garçons au soleil + épaule remonté juste sous la première ligne, en renommant les fichiers (`12c` → `04a`, `13` → `04b`, `13b` → `04c`, tag gardé) : l'ordre de la page est l'ordre des noms. Il veut le bloc tel quel (deux photos empilées à gauche, épaule non réduite) : une photo taguée précédée de deux photos ordinaires ne prend plus de voisines après elle. Puis le bloc 09 (garçon au tee-shirt bleu, en grand) + 10, 11 2, 12 2, 12 remonté juste dessous : renommés `04d` à `04h`. 5 novembre : `04c` (l'épaule) remplacé par sa version horizontale (« IMG_6674_horiz copie » du Bureau, 1467 × 1033), pour qu'elle prenne environ un quart de place en moins ; tag gardé. Puis recadrée moins large (1125 × 1033, même fichier du Bureau) pour agrandir les deux photos de gauche. Finalement (sa demande) : la version large (1467 × 1033) remise, seule sur toute sa ligne (règle : une photo taguée horizontale sans voisines d'avant occupe seule la largeur) ; les baigneurs et les garçons au soleil descendent dans le bas de page (`04a` → `39b`, `04b` → `42b`). Le bas de page (après la dernière photo taguée) n'est plus fait de rangées de cinq : compositions imbriquées préférées aux simples rangées, grandes cases permises pour les photos non taguées, un carré n'impose plus de rangée, et les petits fichiers peuvent y aller jusqu'à 440 px de large (350 ailleurs).
- Menu de l'accueil (5 novembre 2026) : Photo, Portfolio, IA, Macro IA, Bombek, Santé mentale (le même que les autres pages, sans
  « ← Accueil »), en colonne à droite.
- Nom en blanc ; le haut du premier onglet du menu est aligné sur le haut des capitales du nom (0,1365 corps sur
  ordinateur, 0,267 sur téléphone). Barre du navigateur forcée en blanc (`theme-color`).
- Un clic sur la photo ou sur « IA » ouvre la page IA, préchargée dans une iframe cachée (`entrerAvecSon`,
  `sortirEnSilence`). La série « split screen » est mise de côté dans un `<template>`.
- Ancien portrait `accueil-visage-large.jpg` encore dans le dépôt, non affiché.

### Page IA — `ia/index.html` (le gros du travail)
- Grille construite depuis le tableau `CONFIG` (types `image | vimeo | series | hidden | video`). Ordre visible : Faces
  (teaser), film « Sans titre » 0:30, Mirror seul, structure + split screen, Shore Stories seul, puis la mosaïque (Air,
  L'Oréal, Moon carré, Human Bomb…).
- **Sept films avec version complète** sur Vimeo : Faces `1235091825` (0:51), Sans titre `1233706459` (0:30), Mirror
  `1189011702` (1:03), Shore Stories `1136094996` (2:11), Breaking-Up `1189011706` (0:38), Air `248891650` (5:45),
  L'Oréal Gold `248889179` (1:15). Moon et Human Bomb n'ont pas de lien (`noLink`).
- **Aperçus (teasers)** : une seule lecture quand on les regarde (au centre de l'écran), puis **image figée** et ne
  repartent plus, même si on revient dessus (`enApercu`, `figer`). Sur l'image figée, en blanc, typo du nom, à 70 % de la
  hauteur : « Voir la version complète ? » / « Watch the full video? ». Sous chaque cadre : « Voir la version complète ·
  m:ss → » (« Watch the full video · m:ss → »), qui s'efface pendant le blanc.
- **Son** : une seule vidéo sonore à la fois, celle dont le centre est dans le tiers central de l'écran ; montée du son
  d'une seconde intégrée aux fichiers ; aucun bouton de son. Le premier toucher sur téléphone autorise le son.
- **Mode isolement (le « blanc »)** : après 0,5 s sans geste, tout s'efface autour de la vidéo centrée (`body.calme`), sauf
  sur les photos, les cases `noIso` et les aperçus figés. Un clic (ordinateur) ou un toucher bref (téléphone) sur le blanc
  fait sortir du mode pour le reste de la visite.
- **Enchaînements** : à la fin d'un aperçu sonore, l'image figée reste 1 s (3 s pour Faces), puis la page glisse jusqu'à la
  vidéo suivante, sur ordinateur et téléphone, si le visiteur n'a pas défilé lui-même. À la sortie de la version complète
  de Faces, la page descend jusqu'au deuxième film, centré.
- **Visionneuse des films** : fond noir plein, page en pause derrière ; lecteur Vimeo sans titre, nom ni portrait, avec une
  bande noire de 64 px au-dessus et au-dessous. Elle se referme **toujours** à la fin du film, un quart de seconde avant la
  dernière image (pas de vignettes Vimeo). La fin est détectée par messages directs avec le lecteur Vimeo, plus la
  bibliothèque `player.js` quand elle est chargée. Échap ferme. Pas de navigation aux flèches (essayée puis retirée).
- **Faces sur téléphone** : le film complet est lu par le site lui-même (`images/faces_film.mov`, 12,7 Mo, version 31 =
  `TRUTH_2.mp4`), sans barre de commande, pour que le sous-titre « I had a vision » reste visible. Toucher = pause /
  reprise ; fermeture à la fin.
- Air affiché dans son format d'origine (676 × 540, 8 colonnes noires masquées), avec du blanc à gauche et à droite.
- Correctifs mobiles : liens qui s'ouvrent au toucher (`auToucher`), trois vidéos réécrites avec l'index en tête,
  affiche de départ et vraie image figée pour le teaser Faces (plus de rectangle noir).

### Écran ENTER (arrivée directe sur la page IA)
- `ia/index.html` ouverte directement renvoie vers `/?entree` : l'accueil affiche l'écran ENTER et charge la page IA en arrière-plan ; le clic l'affiche (même chemin que depuis l'accueil, pour le son et les vidéos dans Safari). Déplacé là le 30 octobre 2026.
- **Cadres noirs dans Safari (30 octobre 2026), cause non prouvée** : le déplacement de l'écran n'a pas suffi, le défaut persistait. Après avoir quitté Safari (Cmd + Q), tout remarche : accueil → IA, et Macro → IA → ENTER. La page de test (`test-video.html`, sans lien, noindex) lit aussi les vidéos, donc fichiers et serveur sont hors de cause. Piste la plus probable : Safari bloqué après une longue session. Si cela revient : avant de quitter Safari, ouvrir `test-video.html` dans un nouvel onglet. Vidéos normales = défaut dans la page IA ; vidéos absentes = Safari bloqué.

### Page Macro — `macro/index.html`
- **4 novembre 2026** : dossier source sur le Bureau, `_Macro_Select` (le site suit ce dossier : remplacer ou enlever d'après lui). 18 images (dernière mise à jour le 4 novembre en fin d'après-midi : 2 ajoutées, 1 retirée), `macro/images/macro_01..18.jpg` dans l'ordre du dossier, renumérotées à chaque mise à jour (les deux originaux en 2688 px ramenés à 2000 px). Mise en page Tetris comme `serie/essai.html` (compositions H/V, aucune case vide), adresse des images en `?v=N` (4 aujourd'hui), à augmenter à chaque mise à jour car les noms sont repris. `_Macro_ALL` sur le Bureau : toutes ses macros, pas utilisé par le site.
- Première mise en page (11 images, `macro/images/`), accessible seulement depuis les menus de la page IA (en haut et en bas), sous le nom « Macro IA » (anglais : « AI Macro »). Retirée du menu de l'accueil le 3 novembre 2026.

- Page IA, 5 novembre 2026 : l'image « Corps » (`images/image10.jpg`, deux femmes aux fleurs, gants bleu et rouge) retirée à sa demande (passée en `type:'hidden'`, la numérotation des images suivantes ne bouge pas ; le fichier reste dans `images/`).

### Page Santé mentale — `sante-mentale/index.html`
- Créée le 5 novembre 2026 (anglais : « Mental health »), même modèle que Bombek (tableau `RANGS`, rangées sans recadrage). Première image : `sante-mentale/images/sante_01.jpg` (1344 × 1295, deux personnes dos à dos couvertes de plaquettes de médicaments, logo Santé publique France), copiée depuis l'image qu'il a envoyée dans la conversation. Mise en page à décider avec lui quand la série grandira. Le même jour, remplacée par les trois images du dossier `~/Desktop/___Medoc/zzdef` (dossier source de la page), dans l'ordre du dossier : `sante_11.jpg` (les deux dos à dos, sans logo, 1344 × 900) seule en pleine largeur, puis `sante_12.jpg` (1757 × 1536) et `sante_13.jpg` (1344 × 768) côte à côte. Noms nouveaux à chaque remplacement (pas de vieille image en cache). Le 5 novembre au soir : dossier source déplacé sur le Bureau, `~/Desktop/zzdef` (14 images). Mises en ligne dans l'ordre du dossier, `sante_21..31.jpg`, deux par rangée, la dernière seule : 11 images. Écartées : `creation_3791275968` (doublon de la chambre `creation_3791280117`, on garde celle-ci), `magnific…__4807` et `magnific…__4805` d'abord tenues à l'écart (personnes d'apparence très jeune, règle « jamais d'image d'un enfant ou adolescent nu »), puis ajoutées (`sante_32`, `sante_33`, avant-dernière rangée) après sa confirmation : ce sont des adultes. 13 images. 6 novembre 2026 : 16 images réalistes du dossier `~/Desktop/Chambre_étuidants` (chambres d'étudiants envahies de médicaments) ajoutées, `sante_41..56.jpg` dans l'ordre du dossier. Sa demande : alterner les plans sur fond bleu (studio) et les plans réalistes. Ordre de lecture : un plan studio, deux réalistes, et ainsi de suite (rangées de deux : studio + réaliste, réaliste + studio, réaliste + réaliste) ; studio dans l'ordre 24, 26, 25, 27, 32, 28, 33, 29, 23, 31 ; les images presque semblables (tiroirs, murs, étagères) sont écartées les unes des autres. 29 images, la dernière seule. Puis (6 novembre) : 5 images réalistes du dossier `~/Desktop/II` ajoutées (`sante_57..61`, trois tiroirs sous le lit, deux autoportraits au miroir), et toutes les photos sur fond bleu retirées à sa demande (`sante_23`, `24` dos à dos, `25`, `31`, `32` fond bleu-gris, `33`). Restent 24 réalistes et 4 plans studio sur fond clair (`26` à `29`), placés environ toutes les six images, à gauche puis à droite ; les tiroirs sont espacés. 28 images, 14 rangées de deux. Puis (6 novembre) : les 4 plans studio sur fond blanc retirés aussi à sa demande (`sante_26` à `29`, petits personnages et femmes dans les plaquettes). Ne restent que des images réalistes : 24 images, 12 rangées de deux, tiroirs toujours espacés (rangées 4, 7, 10). Puis (6 novembre) : retirées `sante_44` (placard de cuisine) et `sante_59` (tiroir près de la fenêtre) ; ajoutées deux images envoyées dans la conversation, `sante_62` (jeune femme allongée, éclairée par son téléphone) et `sante_63` (selfie à l'appareil jetable, chemise d'uniforme), pas l'une à la suite de l'autre (sa demande) : rangées 5 et 11. Les quatre autoportraits sont aux rangées 3, 5, 8, 11. 24 images, 12 rangées de deux. Puis : ajoutée `sante_64` (gros plan, plaquette glissée dans une culotte rose ; copie du Bureau, original dans `~/Desktop/étudiants_originaux`), au milieu de la page, loin de `sante_21` qui lui ressemble : rangée 7, à trois images (51, 64, 42) pour ne pas laisser d'image seule. 25 images. Puis, à sa demande : `sante_64` en première place, à gauche de `sante_21` (les deux culottes roses ensemble en ouverture) ; `sante_49` prend sa place dans la rangée de trois (51, 49, 42). Puis retirées à sa demande : `sante_41` (tiroir sous le lit, pieds nus), `sante_30` (chambre aux murs de boîtes) et `sante_63` (appareil jetable). 22 images, 11 rangées de deux (plus de rangée de trois) : 64+21, 49+47, 43+60, 45+57, 62+48, 53+22, 51+42, 61+50, 46+58, 52+54, 55+56. Puis (6 novembre), à sa demande (« pas trois images sur la même ligne », « une composition en Tetris, quitte à recadrer ») : la page passe au modèle de `serie/essai.html` (tableau `COMPO`, blocs H/V imbriqués calculés en JavaScript, une image par ligne sur téléphone). Toutes les images ayant la même forme (1,75), un bloc « une grande + deux petites empilées » tombe juste, sans recadrage. Blocs : 64 grande + (21, 49) ; 47+43 ; (45, 57) + 60 grande ; 48+53 ; 62 grande + (22, 51) ; 42+50 ; (46, 58) + 61 grande ; 52+54 ; 55+56. Grandes images alternées à gauche et à droite. Puis, à sa demande, `sante_60` (autoportrait au miroir, t-shirt rouge) remontée au deuxième bloc, toujours en grand à droite : (47, 43) + 60, puis 45+57. Puis : retirées `sante_56` (blonde derrière l'étagère) et `sante_62` (jeune femme au téléphone) ; ajoutée `sante_65` (deux jeunes femmes, lit et baignoire, pistolet, médicaments collés partout ; original `~/Desktop/magnific__des-mdicaments-colors-de-tout-type-colls-partoutte__38193.png`, 2688 × 1536, réduit à 1774 px ; le badge « 1/80 » et l'icône de profil font partie de l'image) en position 3 du deuxième bloc, en grand à droite ; `sante_60` passe en grand à gauche du troisième bloc. Blocs : 64 + (21, 49) ; (47, 43) + 65 ; 60 + (45, 57) ; 48+53 ; 22+51 ; 42+50 ; (46, 58) + 61 ; 55 + (52, 54). 21 images. Puis, à sa demande (« la disposition en Tetris ne me satisfait pas, reviens aux lignes avec deux images pour que j'y voie plus clair ») : retour aux rangées de deux (tableau `RANGS`), même ordre de lecture, et `sante_65` en position 3, c'est-à-dire juste après les deux premières (début de la deuxième rangée) — c'était le sens de sa demande. Ordre : 64, 21 / 65, 49 / 47, 43 / 60, 45 / 57, 48 / 53, 22 / 51, 42 / 50, 46 / 58, 61 / 55, 52 / 54 seule en pleine largeur (21 images). Puis, à sa demande, quatre images remontées juste après la position 3, dans l'ordre qu'il a donné : 60 (miroir, t-shirt rouge), 53 (étagère, tête brune), 46 (livres sur mur vert), 22 (chambre au bureau) ; les autres décalées vers le bas. Ordre : 64, 21 / 65, 60 / 53, 46 / 22, 49 / 47, 43 / 45, 57 / 48, 51 / 42, 50 / 58, 61 / 55, 52 / 54 seule. Puis : ajoutée `sante_66` (jeune femme nue de dos dans une cuisine années 80, poster derrière elle) en position 3, les autres décalées. Source : sa copie recadrée `~/Desktop/magnific__femme-photographie-de-troisquart-face-avec-un-80mm__38198 copie.jpg` (833 × 448, trop petite) ; le même recadrage (sans le cadre blanc) refait sur l'original PNG 2688 × 1536, réduit à 1774 × 964. 22 images, 11 rangées de deux : 64, 21 / 66, 65 / 60, 53 / 46, 22 / 49, 47 / 43, 45 / 57, 48 / 51, 42 / 50, 58 / 61, 55 / 52, 54. Puis retirées : `sante_49` (pièce aux piles de livres, blonde à droite) et `sante_61` (autoportrait à l'appareil jetable devant les boîtes). 20 images : 64, 21 / 66, 65 / 60, 53 / 46, 22 / 47, 43 / 45, 57 / 48, 51 / 42, 50 / 58, 55 / 52, 54. Puis : ajoutée `sante_67` (femme agenouillée, voile de mariée, couverte de gélules, revolver ; 1646 × 951, envoyée dans la conversation) en position 3, les autres décalées ; 21 images, `sante_54` seule à la fin. (Une image de jambes aux socquettes blanches et chaussures d'écolière, jupe relevée, a été refusée : codes de l'enfance dans une pose suggestive ; je lui ai indiqué quoi changer.) Puis `sante_53` (étagère, tête brune) mise en première position, les autres décalées : 53, 64 / 21, 67 / 66, 65 / 60, 46 / 22, 47 / 43, 45 / 57, 48 / 51, 42 / 50, 58 / 55, 52 / 54 seule. Puis, à sa demande : `sante_64` (culotte rose) descendue au milieu de la page (position 11 sur 21) et `sante_67` (voile, revolver) tout à la fin, seule en pleine largeur : 53, 21 / 66, 65 / 60, 46 / 22, 47 / 43, 45 / 64, 57 / 48, 51 / 42, 50 / 58, 55 / 52, 54 / 67. Puis : ajoutée `sante_68` (jeune femme tenant un polaroïd d'elle-même, papier peint fleuri, gélules ; 1272 × 680) en position 3, les autres décalées ; 22 images, toutes par deux, 67 reste la dernière (à côté de 54). Puis `sante_65` (lit et baignoire) déplacée juste après la rangée 60 + 46 : 53, 21 / 68, 66 / 60, 46 / 65, 22 / 47, 43 / 45, 64 / 57, 48 / 51, 42 / 50, 58 / 55, 52 / 54, 67. Essai de mise en page « tirages éparpillés » (sa direction 1, esprit Polaroïd / appareil jetable) sur `sante-mentale/essai.html` (sans lien, noindex) : tirages à marge blanche, tailles variées (rangées de 2 et 3), inclinés de -3° à +3°, chevauchement sur les bords, ombre ; survol = passe devant et se redresse ; une colonne sur téléphone. En attente de son avis ; la vraie page ne change pas. Puis, à sa demande, rangées 2 et 3 réordonnées : 68, 60 / 46, 66 (le polaroïd ne bouge pas, le miroir passe 2e, les livres 3e, la cuisine 4e) ; même ordre sur l'essai. Puis retirées : `sante_52` (étagère métal noir, mur vert) et `sante_50` (salle de bain, garçon blond). 20 images : 53, 21 / 68, 60 / 46, 66 / 65, 22 / 47, 43 / 45, 64 / 57, 48 / 51, 42 / 58, 55 / 54, 67. Puis : `sante_68` (polaroïd) descendue à côté de `sante_65` (lit et baignoire), et ajoutée à sa place (position 3) `sante_69` (chambre tapissée de boîtes, porte, sac à dos ; 1376 × 768). 21 images : 53, 21 / 69, 60 / 46, 66 / 65, 68 / 22, 47 / 43, 45 / 64, 57 / 48, 51 / 42, 58 / 55, 54 / 67 seule. Puis retirée `sante_48` (bac plastique plein de médicaments sous la fenêtre). 20 images : 53, 21 / 69, 60 / 46, 66 / 65, 68 / 22, 47 / 43, 45 / 64, 57 / 51, 42 / 58, 55 / 54, 67. Puis retirée `sante_47` (placard blanc de cuisine) et la rangée 65 + 68 (lit-baignoire + polaroïd) mise en dernière ligne ; 67 (voile) seule en pleine largeur juste avant. 19 images : 53, 21 / 69, 60 / 46, 66 / 22, 43 / 45, 64 / 57, 51 / 42, 58 / 55, 54 / 67 / 65, 68. **6 novembre 2026 : la mise en page « tirages éparpillés » de l'essai remplace la page** (sa demande) : `sante-mentale/index.html` = copie de `essai.html` sans noindex ; ordre dans le tableau `IMAGES` (rangées alternées de 2 et 3 tirages, tableau `MOTIFS`). L'ancienne version en rangées de deux est dans l'historique git (commit 9cda9ca). `essai.html` reste en ligne, sans lien. Puis retirée `sante_68` (polaroïd, papier peint fleuri) : 18 images, la dernière est 65 (lit et baignoire). 7 novembre : retirée `sante_69` (chambre tapissée de boîtes, porte, sac à dos) : 17 images.

### Page Bombek (ex « New série ») — `serie/index.html`
- 5 novembre 2026 : renommée « Bombek » (anglais aussi « Bombek ») dans tous les menus et le titre, **adresse `/serie/` inchangée** : il a envoyé ce lien à des contacts. Règle : ne jamais changer l'adresse d'une page sans le prévenir.
- Créée le 3 novembre 2026 : les 30 images du dossier `Def` du Bureau (série aux visages couverts de gélules), copiées dans `serie/images/serie_01..30.jpg` dans l'ordre du dossier, deux par rangée. Le 3 novembre il en a retiré 6 du dossier (11, 14, 19, 21, 23, 29), retirées aussi du site : 24 images, numéros d'origine gardés. Le 4 novembre, 12 originaux recadrés ou retouchés dans `Def` (06, 07, 12, 13, 15, 16, 17, 20, 22, 25, 26, 27) remplacent les anciens. Le 4 novembre, `serie_01` retiré du dossier, donc du site (23 images). Le 4 novembre (fin d'après-midi), à sa demande : `serie_18` (l'étreinte, manteau ocre) retiré du site (22 images), et le diptyque `serie_06` + `serie_07` (gants rouges, débardeur rose) remonté en première ligne, sur `index.html` et sur `essai.html` ; les paires suivantes sont refaites dans l'ordre (20+22, 24+25, 26+27, 28+30). Puis la paire `serie_16` + `serie_17` (le chapeau à rayures, l'étreinte au manteau rouge) en deuxième ligne. Puis `serie_22` (le couple aux fleurs, fond rose) retiré (21 images) ; fin de page : 20+24, 25+26, 27+28, puis 30 (la robe en satin) seule en grand sur la dernière ligne (sa demande). 5 novembre : `serie_05` (costume beige, fond turquoise) et `serie_08` (costume gris, fond bleu pétrole) retirés (19 images) ; 04 et 09 forment une paire. 6 novembre : ajoutée `serie_31.jpg` (jeune homme torse nu au collier de gélules, fond bleu, logo Santé publique France, 1014 × 1620, envoyée dans la conversation) en position 1 de la ligne 3 ; la suite décalée : 31+02, 03+04, 09+10, 12+13, 15+20, 24+25, 26+27, 28+30 (20 images, toutes par deux). Puis `serie_31` et `serie_16` (chapeau, rayures rouges) interverties : 06+07, 31+17, 16+02, … Puis ajoutée `serie_32.jpg` (deux costumes, tête-gélule et tête de gélules, 1344 × 768) en ligne 3 à droite de 16, la suite décalée : 06+07, 31+17, 16+32, 02+03, 04+09, 10+12, 13+15, 20+24, 25+26, 27+28, 30 seule en grand (21 images). Puis `serie_31` (jeune homme au collier) déplacée entre 25 et 26 : 06+07, 17+16, 32+02, 03+04, 09+10, 12+13, 15+20, 24+25, 31+26, 27+28, 30. Proposition de mise en page moins linéaire sur `serie/essai.html` (sans lien, noindex) : compositions imbriquées H/V calculées en JavaScript, chaque bloc remplit toute la largeur, sans case vide ni recadrage (sa demande : des marges oui, mais pas de cases manquantes) ; une image par ligne sur téléphone. En attente de son avis (même modèle que la page Macro, tableau `RANGS`). Onglet « New série » (anglais : « New series ») dans les menus de la page IA, après « Macro IA ». Première mise en page, ordre et paires à valider avec lui. Rangées dans le tableau `RANGS`.

### Page Photo — `photos/index.html`
- Les photos sont lues dans le dossier `photo/` via l'API GitHub (47 photos ; la première, `-1.jpg`, a été retirée).
- Mise en page en **bandes composées**, sans recadrage ni trou : des rangées où toutes les images ont la même hauteur, avec
  des piles d'images ; largeurs du simple au triple ; un paysage est toujours plus large qu'un portrait. Les fichiers de
  760 px de large ou moins restent petits (350 px au plus à l'écran, sur ordinateur). Téléphone : bandes de 1 à 4 images.

### Portfolio — `portfolio/`
- Version ordinateur : 25 pages (`photo/book/Page_1.jpg` à `Page_25.jpg`, numéro du fichier = numéro affiché ; à l’origine copiées de `~/Desktop/___/__BOOKS/site`) ; la dernière page
  ramène à l'accueil. La version mobile (`photo/book-mobile/`) n'a pas été touchée.

### Le film « Faces » (atelier, non publié)
- Versions `_atelier-video/faces/montage_faces_cale_reference_v2.mp4` à `_v31.mp4`, une par script
  `_atelier-video/scripts/make_faces_cale_reference_vN.py`. **La version 31 est celle de Vimeo** (identique à
  `~/Desktop/FACES/EDITs/TRUTH_2.mp4`).
- Structure de la v31 : partie 1A (plan 1 de la même femme en trois parties : cuts avec noirs, cuts rapides, doigt pointé
  en boucles de 2 / 3 images ; bouches ; blonde pâle en plan long ; larmes de sang sous « Laissez-moi vous dire. »),
  partie 1B (cils rouges, tête renversée de femme en femme, mascara bleu, gouttes de sang en cuts rapides, bouche tordue,
  langues, drapeau en plan fantôme alterné avec le regard bleu), cartons « I AM THE WAY » (8 images avant la blonde
  pâle), « THERE IS NO ALTERNATIVE » (sur l'image), « I AM THE TRUTH » (16 images avant la partie 2), partie 2 très cut
  avec les flacons, voix « Et j'ai peur. », dernier plan du flacon rouge.
- Cartons dessinés d'après ses maquettes (Helvetica gras, composition à quatre lignes). Sous-titres français des voix.
- Rushes utilisés : uniquement ses dossiers de sélection, tous dans `/Users/bourdoiseau/Desktop/FACES/` (rangés là le 14 octobre 2026) : `11111` (et
  `11111/_PL1` pour le plan 1), `2222`, `Blood`, `rimmel`, `French FLAG`, `Packshot`. Les scripts les lisent à ces
  chemins (variable `DOSSIERS`). **Ne jamais reprendre ceux du dossier `___`** (plans écartés).

### Le teaser Faces (sur le site)
- Version en ligne : n° 12 (15,4 s), script `_atelier-video/scripts/make_teasing_faces_v12.py`, fichier
  `images/teasing_faces_v12.mov`. Musique : celle qu'il a fournie (`_atelier-video/reglages/teaser_musique_v8.wav`, copie
  de `Téléchargements/EC1C149E-….MP4`), posée depuis le début.
- Déroulé : plan 1 (0 s), bouches, doigts pointés en boucles, rouge étalé, tête renversée de femme en femme, gouttes de
  sang et bouche tordue suivie d'elle-même retournée et à l'envers, carton « THERE IS NO ALTERNATIVE » au moment où la
  musique se lance (13,4 s), chaîne de raccords dans le mouvement (gestes de mains gauche/droite, haut/bas), fondu au noir
  de 7 images.
- Les images viennent d'un rendu du film sans sous-titres : `python3 make_faces_v31_sans_sous_titres.py <sortie.mp4>`,
  puis `python3 make_teasing_faces_v12.py <ce rendu> [sortie]`. Pour le site : réencoder en `.mov`
  (`-crf 26`, `-af afade=t=in:st=0:d=1`, `+faststart`).

---

## 5. Décisions prises et pourquoi

- **Aperçus lus une seule fois puis figés** : il trouvait oppressant d'entendre deux fois la même bande-son, et voulait que
  le visiteur aille voir la version complète.
- **Aucun bouton de son** : il les trouvait trop présents ; le son est piloté par la position de la vidéo à l'écran.
- **Fermeture automatique de la visionneuse et refermeture avant la fin** : il ne veut ni vignettes Vimeo ni enchaînement
  automatique sur un autre film (l'enchaînement et les flèches ont été essayés puis retirés à sa demande).
- **Faces lu par le site sur téléphone** : sur mobile, Vimeo dessine sa barre de commande sur l'image elle-même (vérifié) ;
  agrandir la bande noire ne servait à rien. Masquer la barre via Vimeo (`controls=0`, permis par son compte) supprimerait
  aussi le bouton de lecture, et le démarrage avec le son sur iPhone serait incertain.
- **Le toucher sur le blanc n'est jamais « avalé »** sur téléphone : c'est aussi le geste qui autorise le son. L'avaler a
  empêché le teaser de démarrer (corrigé le 13 octobre).
- **Les aperçus ne sont plus comptés comme des boucles** : le retour au début qui ouvre le son était pris pour une reprise
  de boucle et faisait tomber le volume d'un quart dans la première seconde (l'accroc sonore).
- **Image figée en vraie image** (`teasing_faces_fige.jpg`) pour Faces : sur iPhone, la vidéo arrêtée sur du noir ne
  revenait pas toujours en arrière.
- **Photo : bandes composées plutôt que colonnes** : il trouvait tout « trop homothétique » ; il voulait du simple au
  triple et un vrai écart entre portrait et paysage, sans recadrer les photos.
- **Montage** : jamais de zoom fort ni d'image retournée sur le plan 1 (le visage doit rester de face, dans l'axe) ; pas de
  plan qui se répète ; drapeau seulement en plan fantôme et bref ; on évite les rushes trop agrandis (flous).

---

## 6. Fichiers importants

| Fichier | Rôle |
|---|---|
| `index.html` | Accueil (photo plein écran, menu, préchargement de la page IA) |
| `ia/index.html` | Page IA : `CONFIG`, grille, son (`sonores`, `arbitrer`, `mesurer`, `demarrerSon`), aperçus (`enApercu`, `figer`), blanc (`calmer`, `reveiller`, sortie par le blanc), glissements (`glisserJusqua`, `glisserVersSuivante`, `apresLeFilm`), visionneuse (`openLbVideo`, `lireVimeo`, `lireSurLeSite`, `closeLb`), contrôle de fraîcheur |
| `photos/index.html` | Page Photo (bandes composées : `MODELES`, `composer`, `tracer`) |
| `portfolio/index.html` | Portfolio (`BACK_URL` vers l'accueil) |
| `lang.js` | Bascule français / anglais (attributs `data-en` / `data-fr`, `window.t`) |
| `images/teasing_faces_v12.mov`, `teasing_faces_debut.jpg`, `teasing_faces_fige.jpg` | Teaser Faces, son affiche, son image figée |
| `images/faces_film.mov` | Film Faces complet, lu par le site sur téléphone |
| `images/*.mov` | Aperçus des autres films (Mirror allongé à 15 s, Shore Stories baissé de 3 dB…) |
| `accueil-colonne.jpg` | Photo d'accueil |
| `photo/` | Photos de la page Photo ; `photo/book/` et `photo/book-mobile/` : pages du portfolio |
| `_atelier-video/scripts/` | Scripts du film (`make_faces_cale_reference_v2…v31.py`) et des teasers (`make_teasing_faces_v2…v12.py`) |
| `_atelier-video/faces/` | Rendus du film et des teasers (non publiés) |
| `_atelier-video/reglages/` | Timeline de référence, son de référence, musique du teaser, police Barlow Condensed |
| `CLAUDE.local.md`, `_atelier-video/LISEZ-MOI.md` | Règles et passation (non publiés) |

Sources hors dépôt, toutes dans `~/Desktop/FACES/` : `11111` (+ `_PL1`), `2222`, `Blood`, `rimmel`, `French FLAG`, `Packshot`, `EDITs`
(exports, dont `TRUTH_2.mp4`), et, resté sur le Bureau, `~/Desktop/___` (archives et plans écartés) ; film Mirror d'origine :
`~/Documents/___Mid/_AI_film_demo/Mon film_Mirror.mp4`.

---

## 7. Problèmes en cours

- **Glissement vers le deuxième film après la version complète, sur téléphone** : il n'a vu « qu'un petit mouvement ».
  Corrigé le 13 octobre (descente complète, vérifiée en émulation), mais **non confirmé sur son iPhone** ; probablement une
  ancienne page gardée en mémoire. Le contrôle de fraîcheur ajouté ensuite doit l'éviter.
- **Accroc sonore dans la première seconde du teaser** : cause trouvée et corrigée (fausse reprise de boucle), **non
  confirmé à l'écoute**.
- **Démarrage du teaser sur téléphone** : il a confirmé que ça fonctionne (« c'est parfait »), après la correction du
  toucher sur le blanc.
- **Barre Vimeo sur ordinateur** : elle se pose aussi sur l'image (pas dans la bande noire) ; il trouve le sous-titre
  visible sur ordinateur, donc rien n'est prévu. La bande de 64 px n'a pas d'utilité réelle et réduit un peu l'image.
- **Poids** : il a demandé de ne plus s'en occuper. Pour mémoire : Mirror 4,3 Mo, Shore Stories 9,2 Mo, L'Oréal en
  1920 × 1080, plusieurs aperçus vers 7 Mb/s.
- **Air** : l'aperçu ne fait que 540 px de haut ; un original de meilleure définition permettrait de le refaire.
- **Photo d'accueil** : 1723 px de large seulement ; un original plus grand serait plus net sur grand écran et sur iPhone.

---

## 8. Prochaines étapes

0. Entrée temporaire du site (14 → 21 octobre 2026, l'adresse du site ouvrait l'écran ENTER de la page IA) : terminée,
   code retiré le 23 octobre. Les boutons « Accueil » mènent toujours à `index.html?accueil` (sans effet, laissé tel quel).

1. **Attendre sa réponse sur la coupure du son par le blanc.** Proposition faite le 13 octobre, non réalisée : un clic ou
   un toucher sur le blanc ferait sortir du mode isolement **et** couperait le son, la vidéo continuant en muet ; le son
   reviendrait à la vidéo suivante quand on fait défiler la page. Autre piste évoquée (ordinateur seulement) : son
   uniquement quand la souris est sur la vidéo.
2. **Lui faire confirmer sur son iPhone**, après avoir fermé et rouvert la page dans Instagram : (a) la descente jusqu'au
   deuxième film à la fin de la version complète de Faces ; (b) la disparition de l'accroc sonore au début du teaser ;
   (c) le sous-titre « I had a vision » visible dans la version complète.
3. Si la descente ne marche toujours pas sur iPhone : lui demander s'il arrive par l'accueil ou directement sur la page
   IA, et si le film s'est terminé seul ou a été fermé ; vérifier dans `apresLeFilm` que la case « suivante » est bien le
   film de 0:30 sur iPhone.
4. Points laissés en suspens, à lui rappeler s'il le souhaite :
   - l'image figée du teaser (aujourd'hui le visage du plan 1) : en vouloir une autre ?
   - point d'interrogation aussi sous le cadre (« Voir la version complète ? · 0:51 → ») ?
   - baisser aussi l'aperçu d'Air (le plus fort : −14,8 dB de niveau moyen) ? Shore Stories peut descendre de 2 dB de plus ;
   - Photo sur téléphone : deux portraits occupent seuls toute la largeur ; les accompagner ?
   - page Photo : choisir lui-même quelles photos sont les grandes (aujourd'hui, c'est le rythme des bandes qui décide).
5. Ménage possible (avec son accord) : anciens fichiers non utilisés (`accueil-visage-large.jpg`, `images/teasing_faces_boucle.mov`,
   anciennes scènes split screen), réparer le serveur d'aperçu local.
6. À chaque nouvelle modification du teaser ou du film : partir du dernier script (`make_teasing_faces_v12.py`,
   `make_faces_cale_reference_v31.py`), créer une nouvelle version numérotée, envoyer le fichier, et ne mettre en ligne
   que s'il le demande ou valide.

### Bandeau et retour vers la page IA (3 novembre 2026)
- Bandeau gris (titre de section + nombre d'images, entre deux filets) retiré des pages Photo, Macro et New série, à sa demande.
- `ia/index.html` : l'écran ENTER n'apparaît plus quand on vient d'une autre page du site (test sur `document.referrer`, même domaine avec ou sans www). Seule une arrivée directe (lien reçu, favori) passe encore par `/?entree`. Sans ENTER, les vidéos démarrent muettes et le son vient au premier clic ou toucher.

### Listes d'images Photo et Portfolio (3 novembre 2026)
- « Erreur de chargement » sur le Portfolio : les pages demandaient la liste des images à GitHub, limité à 60 demandes par heure et par visiteur. Elles lisent maintenant `photo/liste.json`, `photo/book/liste.json` et `photo/book-mobile/liste.json` (GitHub seulement en secours si la liste manque).
- **Après tout ajout, retrait ou remplacement d'image** dans `photo/`, `photo/book/` ou `photo/book-mobile/` : lancer `python3 _outils/listes.py` et committer les listes avec les images. Sinon l'image n'apparaît pas (ou l'ancienne version reste).

### Menu des pages intérieures (4 novembre 2026)
- Toutes les pages sauf l'accueil (qui a les mêmes onglets sans « ← Accueil ») ont le même menu, en haut et en bas, dans cet ordre : ← Accueil, Photo, Portfolio, IA, Macro IA, Bombek (adresse `/serie/`), Santé mentale (pages `ia`, `photos`, `macro`, `serie`, `serie/essai.html`, `sante-mentale`, `portfolio`). Sur sa propre page, l'onglet remonte en haut. Le menu du haut est **en ligne** (et non plus en colonne) sur toutes ces pages : six onglets en colonne couvraient le texte de présentation de la page IA, la mention « English version » et le haut des premières images. Le bouton Sound off/on de la page IA garde sa hauteur d'avant (150 px au moins).

### Photos « en grand » (4 novembre 2026)
- Il pose un tag du Finder (n'importe quelle couleur, aujourd'hui jaune) sur les photos de `photo/` qu'il veut voir en grand. `_outils/listes.py` lit ces tags et ajoute `"grand": true` dans `photo/liste.json` (le tag lui-même ne part pas en ligne) : relancer le script après tout changement de tag.
- Page Photo, ordinateur : la première ligne reste une simple rangée de quatre. Une photo taguée ouvre sa bande, à côté de quatre photos ordinaires en deux rangées de deux (à droite puis à gauche) ; deux taguées qui se suivent sont côte à côte. Téléphone : une taguée occupe seule la largeur.


- 7 novembre 2026, page IA : le polaroïd sur papier peint fleuri (`images/ia_polaroid.jpg`, 1314 × 768, envoyé dans la conversation) ajouté en ligne 4, à côté de Split Screen, juste avant « Désir » dans `CONFIG` (`horsCompte:true`, titre « Sans titre XII ») ; « Désir » descend d'un cran.
  Annulé aussitôt : la grille IA donne la taille de chaque case selon sa position (`.cell:nth-child(n)` dans le CSS), donc ajouter une case décale toute la page (Faces passait en pleine largeur, etc.). Pour ajouter une image sans tout décaler : remplacer une case existante (même position), pas en insérer une. `images/ia_polaroid.jpg` reste dans le dépôt.
  Refait le 7 novembre (sa règle : « mettre quelque part » = insérer et décaler le reste vers le bas, jamais remplacer) : l'image est ajoutée EN FIN de `CONFIG` (les formes des autres cases ne bougent pas) avec `cls:'ajout-l4'` ; la classe CSS `.grid .cell.ajout-l4 { order:-5; span 2; 16/9 }` la place juste après Split Screen (ligne 4). Désir et la suite descendent d'un cran.
  Corrigé le même jour : il voulait l'image SEULE sur la ligne 4 (pleine largeur), les deux images de cette ligne (Split Screen + Désir) descendant ensemble en ligne 5, et tout le reste d'une ligne. Classe : `order:-6; grid-column:1 / -1; aspect-ratio:1314/768`.

- Bombek : serie_03 (tête fleur de gélules, fond jaune) retirée le 7 nov. 2026, le reste décalé (20 images, 10 lignes de deux).

- IA (9 nov. 2026) : Mirror remonté en ligne 1 (order -10), le teasing Faces et tout le reste descendent d une ligne.

- IA (9 nov. 2026) : ligne 4 = trois images côte à côte (type trio, cellule ajout-l4) : appareil photo, salon aux polaroïds, nouvelle version du polaroïd (ia_polaroid2.jpg ; ia_polaroid.jpg supprimée).

- IA (9 nov. 2026) : Sans titre VIII (image27) retirée par display:none sur la case 35 (ne pas retirer l entrée de CONFIG : décalerait les nth-child) ; case 38 en pleine largeur.

- IA (9 nov. 2026) : image dos à dos aux gélules (ia_gelules_dos.jpg) seule en ligne 3 (classe ajout-l3, order -8) ; film Sans titre (cell-hero) passé à order -7.

- IA (9 nov. 2026) : ordre du haut = Mirror / Faces + Sans titre I / film Sans titre (-8) / gélules dos à dos HD (ajout-l3, -7) / Pantone + salon (ajout-l4) / appareil + polaroïd (ajout-l5) / Split Screen + Désir...

- IA (9 nov. 2026) : ligne 1 = serie_17 (couple) + serie_16 (clown), classe ajout-l1, order -11 ; images partagées avec Bombek.

- IA (9 nov. 2026) : le polaroïd (ia_polaroid2) remplace Latence (case 15, carrée, object-position 45%) ; ligne appareil photo seule.

- IA (9 nov. 2026) : femme sous blister (ia_blister_corps.jpg, classe ajout-l3b) seule sous Sans titre XIII ; tout le reste descend.

- IA (9 nov. 2026) : ia_gelules_hanche.jpg à côté de l appareil photo (ligne ajout-l5).

- IA (9 nov. 2026) : ligne 1 = mosaïque (type mosaique, classe mosaique-haut) : couple + clown, blister dessous, dos à dos coupés en 2 panneaux (ia_dos_fille/garcon.jpg). Mobile : quatuor-mobile (4 images en 2x2) + Désir (case 6) à droite, lignes ajout-l4/l5 masquées.
- 9 nov. 2026 : IA, mosaïque du haut : nouveaux formats verticaux de la fille et du garçon (remplacent les deux moitiés découpées).
- 9 nov. 2026 : IA, mosaïque du haut réorganisée : couple + clown, femme sous blister dessous (pleine largeur), puis fille et garçon fond bleu côte à côte.
- 9 nov. 2026 : Bombek : nouvelle version des deux hommes aux gélules (serie_33 remplace serie_32) ; nouvelle ligne 4 avec les deux distributeurs de chewing-gum (serie_34, serie_35).
- 9 nov. 2026 : Bombek : retrait de serie_20 (couple de dos, têtes en gélules) et serie_26 (tête en gélules à oreilles, fond gris) ; les images suivantes sont remises par deux.
- 9 nov. 2026 : IA : fille et garçon remis à 6 px sous le blister ; pas d'agrandissement au survol dans les lignes de deux images (l'espace disparaissait) ; clip Air de nouveau seul sur sa ligne en 16:9, film au format d'origine (il était en case carrée).
- 9 nov. 2026 : Bombek : serie_24 (visage en gélules, fond beige) retirée, remplacée à sa place par serie_34 (distributeur bleu) ; le militaire (serie_35) reste seul en ligne 4.
- 9 nov. 2026 : IA : la page s'ouvre en haut (plus de calage automatique sur la vidéo) ; fondu blanc et glissement de fin gardés. Bombek mobile : images côte à côte comme sur ordinateur.
- 9 nov. 2026 : Santé mentale mobile : tirages côte à côte et superposés comme sur ordinateur (plus empilés un par un).
- 9 nov. 2026 : Bombek : trio — serie_04 et serie_09 superposées à gauche, le militaire (serie_35) à droite.
- 9 nov. 2026 : IA : plus de blanc d'office à l'arrivée (la page restait blanche sur mobile depuis qu'elle s'ouvre en haut).
- 12 nov. 2026 : nouvelle page /phallocracy/ (série IA, visages masqués par Laurent) : 4 images en 2 rangées ; de Gaulle mis de côté (mention © Documentation française). Pas encore dans les menus des autres pages.
- 12 nov. 2026 : Phallocracy ajoutée au menu de toutes les pages (après Santé mentale) ; image de Gaulle (nouvelle version sans mention) ajoutée en ligne 1.
- 12 nov. 2026 : Phallocracy : nouvelle version de Gaulle (phallo_06 remplace phallo_05).
- 12 nov. 2026 : IA : nouveau film (export Edit 16:9, compressé 7,5 Mo avec son, images/ia_film_2026.mov) en toute première ligne, au-dessus de la mosaïque.
- 12 nov. 2026 : IA : son à l'arrivée rétabli — la page s'ouvrant en haut, aucune vidéo n'était au centre au moment du clic d'entrée ; la première vidéo sonore visible prend maintenant le son.
- 12 nov. 2026 : IA : retour de l'arrivée directe sur la première vidéo (le nouveau film, qui prend le rôle de « première vidéo » : blanc autour, flèche, descente à la fin) ; Faces devient une vidéo ordinaire.
- 12 nov. 2026 : IA — seule la ligne couple + clown reste entre le nouveau film et Mirror ; blister + fille/garçon déplacés sous Shore Stories.
- 12 nov. 2026 : IA — espaces égaux au-dessus et au-dessous de la ligne couple + clown.
- 12 nov. 2026 : IA — sous Shore Stories, même espace entre blister et duo qu'entre les lignes de la page.
- 12 nov. 2026 : IA mobile — écarts sous le premier film et sous couple + clown réduits (15 %).
- 13 nov. 2026 : Phallocracy — Kim (phallo_07) entre Milei et le golfeur ; de Gaulle descend en ligne 2, à côté de Lénine/Staline.
- 13 nov. 2026 : Phallocracy — un envoi direct sur GitHub (13 h 23) avait remplacé les images par des versions non masquées ; annulé, versions masquées remises.
- 13 nov. 2026 : Phallocracy — nouvelles images masquées (envoi GitHub) mises en place avec leurs vraies proportions ; les cases suivent désormais le format réel de chaque image.
- 14 nov. 2026 : Photo — nouvelle photo (main sur la vitre) en ligne 1 position 1 (photo/0-0.jpg, triée avant 0.jpg).
- 14 nov. 2026 : Photo — la main sur la vitre et la fresque (feu rouge) échangées : fresque en ligne 1 position 1 (0-0.jpg), main à la place 03.jpg.
- 18 nov. 2026 : Macro IA — nouvelle image (macro_19, trou dans la poussière sur la route) seule en haut, pleine largeur ; le reste descend.
- 18 nov. 2026 : Macro IA — macro_20 (vague de fibres orange) en position 2, à côté de macro_19 en ligne 1.
- 18 nov. 2026 : Macro IA — macro_21 (arche blanche et orange) en position 3, ligne 1, à côté de macro_20.
- 18 nov. 2026 : Macro IA — retirées : 07 (fleur bleue), 09 (oursin aux rubans), 18 (glace au chocolat).
- 18 nov. 2026 : Macro IA — ligne 1 : macro_19 + macro_20 ; ligne 2 : macro_21 seule, pleine largeur.
- 18 nov. 2026 : Macro IA — 02 (verre sur fond rouge) retirée ; 03 remplacée par sa vidéo (macro_03_video.mov), en boucle sans son.
- 18 nov. 2026 : Macro IA — corrigé : ligne 1 = macro_20 + macro_21 (ciels bleus), ligne 2 = macro_19 seule en large.
- 18 nov. 2026 : Macro IA — vidéo de l'amas rose remplacée par la bonne : celle de la page IA (images/structure_loop.mov).
- 18 nov. 2026 : Macro IA — macro_22 (matière argentée) seule en ligne 2 ; la route (macro_19) et le reste descendent d'une ligne.
- 18 nov. 2026 : Macro IA — ligne 2 : macro_23 (sac rouge) remplace macro_22 (argent couleur, retirée) ; macro_24 (argent noir et blanc) seule en bas de page.
- 18 nov. 2026 : Macro IA — en bas, rangée réduite (60 %, centrée) : macro_24 (argent N&B) + macro_08 (rose et or).
- 18 nov. 2026 : Macro IA — ligne 2 : macro_25 (cristal rayé) ; le sac rouge (macro_23, nouveau recadrage) rejoint la dernière rangée (80 %, centrée).
- 18 nov. 2026 : Macro IA — dernière rangée (argent N&B, rose et or, sac rouge) sur toute la largeur.
- 18 nov. 2026 : Bombek — militaire (serie_35) et fleur de gélules (serie_02) intervertis.
- 18 nov. 2026 : Macro IA — 15 (bulle rose sur fond beige) retirée.
- 18 nov. 2026 : Macro IA — 12 nouvelles images de cristaux (macro_26 à 37) réparties en 4 nouvelles lignes intercalées après la ligne 5.
- 18 nov. 2026 : Macro IA — 36 et 37 (cube bleu, plume irisée) retirées avec leur ligne.
- 18 nov. 2026 : Macro IA — cube net (30) et fleur de cristal aux pétales (34) intervertis.
- 18 nov. 2026 : Macro IA — chargement progressif réparé (loading=lazy était caché dans un commentaire : les ~30 images se chargeaient toutes d'un coup) ; vidéo en preload metadata.
- 18 nov. 2026 : Bombek — clown aux gélules (serie_16) et militaire (serie_35) intervertis.
- 18 nov. 2026 : Macro IA — 28 et 29 retirées ; ligne 6 = les deux cristaux verticaux côte à côte.
- 18 nov. 2026 : Bombek — serie_31 (jeune homme aux gélules, polaroïd) retirée ; serie_27 reste seule sur sa ligne.
- 18 nov. 2026 : Macro IA — 28 et 29 remises (retour à la ligne 6 précédente : vertical / deux superposées / vertical).
- 18 nov. 2026 : Macro IA mobile en mise en page Tetris comme sur ordinateur ; accueil sur ordinateur : retour de l'écran ENTER (visage, entree_ia.jpg) à l'arrivée (pas avec ?accueil).
- 18 nov. 2026 : page IA, Mirror et Sans titre XVI (visage aux cheveux) intervertis : Mirror en ligne 1.
- 18 nov. 2026 : accueil sur ordinateur (bouton Accueil / ?accueil) : le visage d'entree_ia.jpg remplace le vélo, nom et menu en noir (cadre noir, sans fond).
- 18 nov. 2026 : Macro ligne 2 : pavot blanc (macro_38) + cristal recadré (macro_39, à la place de macro_25).
- 18 nov. 2026 : Macro ligne 3 : main N&B (macro_40) à côté de la route (macro_19).
- 18 nov. 2026 : Macro ligne 6 : silhouette N&B (macro_41) au centre, à la place de macro_28 + macro_29.
- 18 nov. 2026 : Macro ligne 3 inversée : route à gauche, main à droite.
- 19 nov. 2026 : Macro ligne 9 : image N&B voilée (macro_42) ajoutée à gauche de 13 et 14.
- 23 nov. 2026 : Macro ligne 7 : image verticale de la vague (macro_43) ajoutée à droite.
- 23 nov. 2026 : Macro : vague striée (macro_44, nouveau fichier sans cadre) à gauche sur les lignes 2 et 3 ; retirée de la ligne 7 (macro_43 supprimé).
- 23 nov. 2026 : Macro : marbre rose et or (macro_08) retiré de la dernière ligne.
- 23 nov. 2026 : Macro : voile blanc sur la mer (macro_45) au centre de la dernière ligne, à la place du rose et or.
- 23 nov. 2026 : Macro : cœur orange voilé (macro_46) ajouté à droite de la ligne cœur en verre + fourrure rose.
- 23 nov. 2026 : Macro : pavot (38) et main (40) de part et d'autre de la silhouette (41) ; cristal (39) et route (19) superposés à droite de la vague ; cristaux verticaux 26 et 27 sur la ligne suivante.
- 23 nov. 2026 : Macro : 34 + 33 associées sur une ligne avec la nouvelle mer rayée (macro_47) ; 31+32 puis 30+35 en lignes de deux.
- 23 nov. 2026 : Macro : cristaux verticaux 26/27 encadrent 31+32 superposés (ligne de 2 supprimée) ; mer rayée (47) et route (19) interverties.
- 23 nov. 2026 : Macro : mer rayée (47) et route (19) de nouveau interverties ; argent N&B (24) et silhouette voilée (42) intervertis.
- 23 nov. 2026 : Macro IA, ajout de macro_48 (sculpture de câbles colorés) à droite de la ligne 30 + 35.
- 24 nov. 2026 : Macro IA, fin de page plus « Tetris » : chambre rouge (macro_49) en grand avec 30/35 superposés ; 48 + 16/17 superposés + 46.
- 24 nov. 2026 : Macro IA, dernière ligne : 23 + 42/45 superposés + salon aux nuages (macro_50) en grand à droite.
- 24 nov. 2026 : Macro IA, les blocs chambre rouge (49) puis salon aux nuages (50) remontés sous la ligne 1.
- 24 nov. 2026 : Macro IA, la fumée verte sur la falaise (macro_51) remplace la fleur de cristal (macro_39, fichier gardé), au-dessus de la route.
- 24 nov. 2026 : Macro IA, la fleur de cristal (39) prend la place du cristal vertical (27, fichier gardé).
- 24 nov. 2026 : Macro IA, les cristaux bleus 30/35 descendus juste sous la ligne des cristaux (avec 48 et 46) ; 16/17 montés à côté de la chambre rouge.
- 24 nov. 2026 : Macro IA, fleur 31 retirée (fichier gardé), remplacée par l'argent noir et blanc (24) ; la ligne 13 + 14 reste à deux.
- 24 nov. 2026 : Macro IA, 16/17 redescendus en bas (entre 13 et 14) ; 42/45 montés à côté de la chambre rouge ; 23 + 50 côte à côte.
- 24 nov. 2026 : Macro IA, correction : 31 remise ; c'est la fleur 34 (avant-dernière ligne) qui est retirée, remplacée par l'argent noir et blanc (24).
- 24 nov. 2026 : Macro IA, tous les cristaux (26, 31, 32, 39, 33, 30, 35) réunis en un bloc de deux rangées ; 48 + 24/47 superposés + 46.
- 24 nov. 2026 : Macro IA, ajout de 52/53/54 (sculptures ondulées, superposées) + 55 (visage en lignes, en grand), avant la dernière ligne.
- 24 nov. 2026 : Macro IA, salon aux nuages (50) et route (19) intervertis.
- 24 nov. 2026 : Macro IA, visage 55 réduit : 52/53 superposées + 55 + 54.
- 25 nov. 2026 : Macro IA, chambre rouge (49) + sac rouge (23) et route (19) superposés en un bloc ; 42/45 passés à droite du bloc vague striée.
- 25 nov. 2026 : Macro IA, 48 et 47 retirées (fichiers gardés) ; 42/45 descendus à leur place, avec 24 et 46.
- 25 nov. 2026 : Macro IA, image cassée vue une fois (macro_30, le fichier est sain) : les images réessaient seules de charger en cas d'échec.
- 25 nov. 2026 : Macro IA, salon aux nuages (50) retiré (fichier gardé) ; 49, 23/19, 44 et 51 réunis en un bloc de deux rangées.
- 25 nov. 2026 : page IA, visionneuse : on passe d'une image à l'autre sur toute la page (glisser sur téléphone, flèches et clavier sur ordinateur), vidéos sautées.
- 25 nov. 2026 : Macro IA, visionneuse en carrousel (voisines visibles sur 10 %, voile clair flouté sur la page, glisser au doigt, flèches, s'arrête aux bouts).
- 26 nov. 2026 : Macro IA, ajout du baiser aux couronnes (macro_56) à droite de la ligne 01 + vidéo 03.
- 26 nov. 2026 : Macro IA, baiser (56) agrandi : en grand à gauche, 01 et vidéo 03 superposées.
- 28 nov. 2026 : baiser aux couronnes retiré de Macro, placé sur la page IA (case 35, à côté des tulipes) ; Désir entière sur fond noir ; blister + fille + garçon sur une seule ligne.
- 28 nov. 2026 : Macro IA, retirées : fleur 31, silhouette voilée 42, voile blanc 45 (fichiers gardés). Bas de page (bloc 52-55 et dernière ligne) : NE JAMAIS CHANGER.
- 28 nov. 2026 : page IA, salon aux polaroïds retiré ; Désir (carrée) à côté du Pantone sur ordinateur, en grand carré sur mobile ; split screen pleine largeur.
- 28 nov. 2026 : page IA, série aux masques en un bloc en bas (Spectre, masque tulipes, masque tulle, Désir) ; Pantone à la place du masque aux tulipes ; ligne Pantone/Désir masquée.
- 28 nov. 2026 : page IA, Pantone à la place du visage rouge (Nuit blanche), qui descend à côté du baiser.
- 28 nov. 2026 : page IA, bloc série aux masques remonté sous Shore Stories, sur deux rangées (Spectre + Désir, puis les deux masques).
- 28 nov. 2026 : page IA, L'Absence ajoutée au bloc série aux masques (Spectre + Désir / L'Absence + 2 masques) ; visage rouge en pleine largeur en bas.
- 28 nov. 2026 : page IA, les deux sculptures de la série Fragment passent à droite du clip Air, sur la même ligne (Air dans son format, à gauche) ; la case de la série est masquée.
- 28 nov. 2026 : page IA, le visage rouge (carré) comble la dernière ligne sur ordinateur et sur téléphone.
- 28 nov. 2026 : page IA, clip Air en grand à gauche (environ deux tiers), les deux sculptures l'une sur l'autre à droite, en carré.
- 30 nov. 2026 : page IA sur téléphone, les cases libres prennent le format de leur image (plus d'image coupée), lignes de même hauteur, grille en flex.
- 30 nov. 2026 : page IA téléphone, la série Le Réel (jupe relevée) à côté de l'image du dessus ; espace entre les blocs réduit (36 -> 12 px).
- 30 nov. 2026 : page IA téléphone, la mention « Voir la version complète » du clip Air collée sous Air (elle semblait posée sur Human Bomb).
- 30 nov. 2026 : teaser Faces (images/teaser2.mov) : carton THERE IS NO ALTERNATIVE retiré des 19 dernières images, remplacées par le plan d'origine sans texte (rush 2222/creation_3712574639, images 50 à 91). Ancienne version : _atelier-video/faces/teaser2_avec_carton.mov.
- 30 nov. 2026 : page IA téléphone, écarts verticaux uniformes (14 px, 22 px sous les films à mention) ; le blanc s'applique aussi sur téléphone aux vidéos du haut + Air + L'Oréal (pas Breaking-Up ni Moon, qui perdent aussi la mention) ; au blanc, la vidéo revient au centre et Air perd ses deux sculptures.
- 30 nov. 2026 : page IA, le blanc et le son ne se déclenchent que si le centre de la vidéo est dans le quart central de l'écran (avant : tiers pour le son, n'importe où pour le blanc).
- 30 nov. 2026 : page IA téléphone, la vidéo des bulles (Sans titre I) partage sa ligne avec l'appareil photo et les gélules, superposés à droite.
- 30 nov. 2026 : page IA, Breaking-Up retrouve le blanc (recentré) sur téléphone, et passe avec le son (comme les autres films).
- 30 nov. 2026 : page IA ordinateur, Faces seul sur sa ligne ; la vidéo des bulles rejoint l'appareil photo et les gélules (trio, vidéo à gauche) ; Breaking-Up en grand sur les deux versions.
- 30 nov. 2026 : aperçu Breaking-Up (images/break_up.mov) refait avec le début du film (0 à 17,4 s : lits, fauteuils, cuisine, canapé ; il s'arrête avant les cheveux). Film complet rangé en copie dans _atelier-video/breaking_up/Breaking_up.MP4 (original sur le Bureau), ancien aperçu : break_up_ancien_apercu.mov.
- 30 nov. 2026 : page IA, bloc aux masques et bloc blister avec les mêmes écarts que le reste de la page (ordinateur 36/6 px, téléphone 14/6 px) ; Moon avec le son, et jamais seule sur téléphone.
- 30 nov. 2026 : Breaking-Up, le site montre le film entier (images/break_up.mov, 0 à 36,1 s, jusqu'à la fin du fondu au noir) ; plus de mention « version complète » ni de lien Vimeo (sansVersion) ; figé ensuite sur la première image (0,5 s).
- 30 nov. 2026 : page IA, à la fin de chaque film la page glisse vers le film suivant (ou descend de 60 % d'écran s'il n'y en a plus), même après que le visiteur a fait défiler la page ; on s'abstient seulement s'il vient de bouger (1,5 s) ou si le film n'est plus au centre.
- 30 nov. 2026 : page IA, série Le Réel avec l'image 9 en tête ; Moon muette, son au clic seulement ; ordinateur : la série reprend sa case 16:9, image9/image14/image26 en 16:9 (plus recadrées).
- 30 nov. 2026 : menus de toutes les pages, « Macro IA » renommé « Macro » (libellé seulement, adresse macro/ inchangée) et placé après Bombek (plus collé à IA).
- 30 nov. 2026 : IA mobile, la série Le Réel n'était plus visible (minuscule, à trois sur sa ligne) : Moon rejoint la ligne du dessus, la série reste avec le polaroïd.
- 30 nov. 2026 (bis) : IA mobile, Moon n'est plus jamais seul : la série Le Réel en pleine largeur, puis le polaroïd et Moon côte à côte.
- 30 nov. 2026 : séries IA, la grosse flèche centrale remplacée par un petit compteur discret en bas à droite (1/9).
- 30 nov. 2026 : séries IA, compteur + flèche (1/9 ›) en bas à droite, et à la première apparition l'image glisse un peu à gauche puis revient.
- 30 nov. 2026 : séries IA, mouvement d'appel retiré ; flèche fine et plus grande au-dessus du compteur.
- 30 nov. 2026 : séries IA, flèche et compteur trois fois plus grands, trait un peu plus épais.
- 30 nov. 2026 : séries IA, flèche et compteur trois fois plus grands, trait un peu plus épais.
- 30 nov. 2026 : séries IA, sur téléphone flèche et compteur moitié moins grands (ils prenaient presque toute la hauteur).
- 30 nov. 2026 : séries IA, flèche réduite d'un tiers en hauteur, trait un peu plus gras que le compteur.
- 30 nov. 2026 : IA, Moon au clic s'agrandit au centre, seul sur le blanc (les deux versions) ; L'Oréal de nouveau seul en pleine largeur sur téléphone (il s'isole comme Air).
- 1er déc. 2026 : Macro, nouvelle image (forme orange et verte en U, macro_57) en ligne 1 à droite des deux ciels.
- 1er déc. 2026 : Bombek, la femme à la tête de gélules remplacée par la version recadrée par Laurent (serie_27b.jpg, 1327x857).
- 1er déc. 2026 : Macro, la forme en U (57) et le sac rouge (23) inversés : 23 en ligne 1, 57 au-dessus de la route en ligne 2.
- 11 déc. 2026 : nouvelle page catalogue /bismillah/ (« Bismillah c'est les ténèbres ») : 158 photos du dossier SITE du Bureau, cadre blanc retiré, vignettes 640 px + grandes 2000 px ; fiches dans bismillah/catalogue.js ; correspondance réf → fichier dans bismillah/_correspondance.txt. Pas encore dans les menus.
- 11 déc. 2026 : lien « Bismillah » ajouté dans les menus de toutes les pages, juste après Photo.
- 11 déc. 2026 : Bismillah, 23 photos retirées (003 004 008 010 020 026 037 038 039 040 042 043 044 055 059 060 066 068 069 070 071 072 074) ; 135 restent.
- 11 déc. 2026 : Bismillah, 26 photos de plus retirées (087 088 090 094 096 102 104 105 109 110 115 120 123 125 129 131 132 134 135 136 137 141 147 150 151 155) ; 109 restent.
- 11 déc. 2026 : Bismillah, 24 photos de plus retirées (023 078 080 081 083 084 085 089 100 107 111 113 116 118 119 121 128 139 142 143 144 146 149 153) ; 85 restent.
- 11 déc. 2026 : Bismillah, 9 photos de plus retirées (018 024 056 067 075 095 099 130 145) ; 76 restent.
- 11 déc. 2026 : accueil, les onglets du menu passent en bas à droite (ordinateur et téléphone).
- 11 déc. 2026 : Bismillah 017 remplacée par la nouvelle version de Laurent (IMG_2942 copie 3).
- 11 déc. 2026 : Bismillah, 011 et 012 retirées ; 74 restent.
- 11 déc. 2026 : Bismillah, 012 remise (seule la 011 devait partir) ; 75 photos.
- 11 déc. 2026 : Bismillah 025 remplacée par la nouvelle version (IMG_2994b copie, Bureau).
- 11 déc. 2026 : page Photo, 03.jpg = l'homme au chien (tour Saint-Jacques), cadre retiré, 300 Ko ; l'ancienne 03 (main sur la vitre) rangée dans _archives/photo/03_main_vitre.jpg en attendant une place.
- 16 déc. 2026 : IA, la 2e vidéo (ia_film_2026.mov) réencodée en 720p yuv420p standard (elle était en 1080p yuvj420p plage complète, écran noir sur iPhone) ; original gardé dans _atelier-video/ia_film_2026/.
- 16 déc. 2026 : IA, break_up.mov réencodé aussi en yuv420p standard (même risque d'écran noir sur iPhone).
