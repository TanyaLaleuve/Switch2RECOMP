# Switch2RECOMP dans Lossnear

Fork de Switch2Recomp (SwitchRecomp by MZ Labs), sous la GNU AGPL v3 avec les conditions de `NOTICE.txt`, comme
l'original : le credit « SwitchRecomp by MZ Labs » et l'ecran de demarrage restent. Branche `lossnear/fork`,
partie de l'etiquette officielle `v0.4.1`. Ajouts additifs, marques `(lossnear)`. Aucune etiquette n'est poussee
vers ce depot, et ses Actions sont coupees : il ne publie rien lui-meme.

## Les ajouts

### `LOSSNEAR_VIRTUAL_PAD_PIPE=<tube>` : la manette virtuelle de Lossnear

Fichier : `runtime/backend_win32.c` (bloc `(lossnear)`, `video_poll`).

Lossnear calcule ce que fait le joueur (sa manette, son clavier, sa souris, traduits par son preset) et l'envoie
par un tube nomme, 250 fois par seconde. La trame de 64 octets est la meme que dans les forks Lossnear de Ryujinx,
melonDS, Eglantine et ReLink. Tant que le tube est branche, le jeu ne lit que lui (le clavier, la souris et XInput
appuieraient un second bouton pour un meme geste), meme quand sa fenetre n'est pas devant. Les boutons gardent les
positions de la table du runtime : A a droite, B en bas, X en haut, Y a gauche. Retour + Start est retire, parce
que c'est la combinaison qui ouvre le menu de Lossnear. Si le tube casse, plus rien ne reste appuye.

## La publication

Le runtime Windows de ce fork est compile et publie par le depot de l'application (`publier-switchrecomp.yml`), avec
l'archive du source de ce fork a cote.
