# Casse en carton

**[Jouer maintenant](https://kestrafell.com/casse-en-carton/)**, dans le navigateur, sur téléphone, tablette ou ordinateur.

Un jeu de mémoire et de cambriolage, seul ou à deux, en 2D ou en 3D.

1. **Visite** une maison et retiens tout, surtout la place des pendules.
2. **Reconstruis-la** de mémoire, en carton.
3. **Cambriole-la dans le noir** : tu ne vois que ta maquette. Les murs que tu as oubliés sont toujours là.

Quelqu'un dort dans la maison. Tes erreurs font du bruit, et prendre la dernière pendule arrête le tic-tac, ce qui réveille quelqu'un.

![Le casse en 2D](captures/casse-2d.png)
![Le casse en 3D](captures/casse-3d.png)

## Jouer

Télécharge le dossier et ouvre `index.html` dans un navigateur récent. Il n'y a rien à installer et tout marche sans connexion.

| | Seul, en 2D | Seul, en 3D |
|---|---|---|
| Marcher | flèches ou ZQSD | ZQSD |
| Tourner | | souris ou flèches |
| Se cacher | Espace | Espace |
| Tirer un carton, le lâcher | X | X |
| Voir la maquette | | C |
| Pause | P | P |

Au doigt, sur téléphone et tablette, on joue seul. À deux, il faut un clavier : ZQSD pour Rouge, flèches pour Menthe. Pour tirer un carton : X pour Rouge, Retour arrière pour Menthe.

## Le code

Pas d'étape de fabrication. Tout est dans `index.html`. Les règles du jeu, sans affichage, se trouvent entre `/*CORE*/` et `/*END*/`.

`bots.js` fait jouer des joueurs simulés pour mesurer la difficulté :

```bash
node bots.js 100 2
```

Le premier nombre est le nombre de parties, le second la maison (0 à 5).

Tout est inventé, et c'est fait uniquement pour jouer : ce jeu n'encourage en rien le cambriolage, ni aucune activité similaire.

Chacun garde son meilleur score dans son navigateur : il n'est pas envoyé.

Sur kestrafell.com seulement, le jeu compte les parties. Il demande un fichier presque vide du dossier `compte` quand une partie commence (`debut`), est réussie (`reussi`) ou ratée (`rate`), suivi du numéro de la maison, de 1 à 6. Les statistiques de l'hébergeur font le reste. Il n'y a ni cookie, ni identifiant, et rien n'est demandé si le navigateur refuse le suivi.

Les avis envoyés depuis « À propos » passent par Web3Forms, avec le captcha hCaptcha. Si tu mets en ligne ta propre version, le formulaire y est coupé : pour recevoir tes propres avis, mets ton adresse dans `CHEZ` et ta clé dans `CLE` (dans `index.html`), et ton e-mail à la place du nôtre.

## Licences

- Code : [GPL 3 ou ultérieure](LICENSE.txt), avec une permission supplémentaire pour les boutiques d'applications, décrite dans [LISEZMOI.txt](LISEZMOI.txt).
- Dessins, sons et textes : [CC BY-SA 4.0](LICENSE-dessins-sons.txt).
- three.js : [MIT](LICENSE-three.txt). Polices : [OFL 1.1](polices).
- Le nom et le logo Kestrafell sont exclus. Une version modifiée doit les retirer.

Conçu avec l'aide de Claude. Un problème, une idée ? Ouvre un ticket ici (onglet « Issues »), ou passe par le bouton « À propos » du jeu.
