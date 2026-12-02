# Copie le style de montage de n'importe quelle vidéo avec Claude

Tu as commenté FIRST CHAT. Voilà la skill.

Tu donnes à Claude une vidéo dont tu adores le montage (un lien YouTube, Instagram ou TikTok, ou un fichier vidéo). Claude l'étudie image par image, comme le ferait un monteur. Il écrit exactement ce qui fait le style, puis il te fabrique une toute nouvelle vidéo d'exemple dans ce style, pour te prouver qu'il l'a compris.

Pas besoin de savoir monter. Pas besoin de coder. Claude fait le travail et t'explique en mots simples ce que tu as à faire.

## Ce que tu récupères

- **Une fiche style.** Une page qui décrit le style : les couleurs (avec leurs codes exacts), les polices, comment les éléments entrent et sortent de l'écran, la vitesse des coupes, où chaque chose est placée, et les signatures du monteur.
- **Une vidéo d'exemple.** Jusqu'à 20 secondes, avec de nouveaux mots et de nouveaux visuels, dans ce style. C'est pas une copie de sa vidéo : ton sujet, son look.

## Ce qu'il te faut

- **Claude Code.** C'est Claude qui travaille directement sur ton ordi : l'onglet Code de l'app Claude sur ordinateur, ou `claude` dans un terminal. Il est inclus dans les forfaits Claude payants.
- **Un Mac ou un PC Windows** (Linux marche aussi).
- **Une vidéo dont tu veux le style.** Un lien ou un fichier.

C'est tout. Ton ordi a aussi besoin de deux ou trois outils vidéo gratuits (Node.js et ffmpeg, plus yt-dlp si tu veux coller des liens). S'ils manquent, Claude le voit et t'accompagne pour les installer. Ça prend 5 minutes, une seule fois.

## Pour commencer

Ouvre Claude Code et colle ça :

```
Installe-moi la skill copy style depuis https://github.com/SeysGreg/claude-copy-style, puis vérifie que mon ordi est prêt.
```

Claude la télécharge, vérifie ton ordi et te dit s'il faut installer quelque chose. Quand il te dit que tout est prêt, donne-lui une vidéo :

```
Copie ce style : https://www.youtube.com/watch?v=...
```

Ou glisse un fichier vidéo dans le chat et dis « copie ce style ». Claude te demande de quoi doit parler l'exemple (ou il choisit un sujet de ta niche), puis il se met au travail. Compte 15 à 30 minutes.

## Comment ça marche

1. **Il récupère la vidéo.** Il la télécharge (ou il lit ton fichier) et en garde une minute maximum pour l'étudier : la première minute, sauf si tu lui indiques un passage.
2. **Il la lit image par image.** Claude ne peut pas regarder une vidéo, donc il la lit sous forme de planches d'images fixes : une par seconde d'abord, puis 12 par seconde sur chaque moment important, pour mesurer exactement la vitesse des animations. Il mesure les coupes et relève les vraies couleurs.
3. **Il écrit la fiche style.** Le look, le mouvement, le rythme, la mise en page et jusqu'à trois signatures, avec de vrais chiffres.
4. **Il construit l'exemple de zéro** avec [HyperFrames](https://github.com/heygen-com/hyperframes), un outil gratuit et open source qui transforme une page web en vidéo. Il compare des images de son travail avec l'original avant d'exporter, puis il sort le MP4.

Rien n'est envoyé en ligne. L'exemple n'utilise jamais les images, les mots, les logos ou les personnes de la vidéo d'origine : il copie le style, pas le contenu.

Tu veux une retouche ? Dis-le simplement : « mets le texte plus gros », « prends mes couleurs », « plus rapide ». Claude modifie et exporte à nouveau.

## Ce que cette version gratuite ne fait pas

Elle fait un seul job : copier un style et te le prouver avec un exemple. Elle ne fait pas :

- le montage de tes propres vidéos, ni l'application du style sur tes rushs
- l'enregistrement du style en preset pour toutes tes prochaines vidéos
- l'étude d'une vidéo entière (une minute à la fois ici)
- la coupe, les sous-titres, les effets sonores, la musique, ni le travail dans Premiere, Final Cut, DaVinci Resolve ou CapCut

## Tu veux que tes vidéos fassent des vues ?

Un beau montage, c'est bien. Mais ce qui fait exploser un compte, c'est le hook, le sujet et le volume. C'est exactement ce qu'on travaille avec Personal Ascension. Si tu veux qu'on regarde ensemble ton contenu, réserve ton appel :

**[personal-ascension.com/visible](https://personal-ascension.com/visible)**

## Les autres façons de l'installer

- **Tu as déjà cloné ce dossier ?** Ouvre Claude Code dedans et la skill est prête. Colle une vidéo.
- **À la main :** copie le dossier `.claude/skills/copy-video-style` dans `~/.claude/skills/` (sur Windows : `C:\Users\<toi>\.claude\skills\`). Elle est alors dispo dans toutes tes sessions Claude Code.

## Si quelque chose bloque

Dis à Claude ce qui s'est passé. Il sait régler les problèmes classiques (un outil qui manque, un téléchargement bloqué, un export raté). Si un lien ne se télécharge pas (Instagram et TikTok bloquent parfois), enregistre la vidéo sur ton ordi et glisse le fichier dans le chat. La vérification complète qu'il lance, c'est `node style.mjs check`.

## Pour Claude : installer cette skill

1. Download this repo: `git clone --depth 1 https://github.com/SeysGreg/claude-copy-style ~/claude-copy-style` (no git? download `https://github.com/SeysGreg/claude-copy-style/archive/refs/heads/main.zip` and unzip it there).
2. Copy `.claude/skills/copy-video-style` from it to the user's personal skills folder, `~/.claude/skills/copy-video-style`, so it works in every project. Ask first.
3. Read `~/.claude/skills/copy-video-style/SKILL.md` and do its Step 1 (the setup check) right away, in this session.
4. To update later: pull (or download) again and copy the folder over the old one.

## Crédits

Proposé par Evann Chatraix, fondateur de [Personal Ascension](https://personal-ascension.com/visible). Basé sur le projet open source claude-copy-style de Jason Cooperson (licence MIT). Rendu vidéo par [HyperFrames](https://github.com/heygen-com/hyperframes) (Apache 2.0). Téléchargements par [yt-dlp](https://github.com/yt-dlp/yt-dlp). Le code est sous licence MIT. Aucun lien avec Anthropic. Copie des styles, pas du contenu : utilise ce que tu crées sur tes propres vidéos.
