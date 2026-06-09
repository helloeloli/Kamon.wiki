[![](https://img.plantuml.biz/plantuml/svg/dPB1QiCm38RlWRo3RccXwmFqCCfo2BkCGDbfxA3QWdfrR6CxxVesk-OvycAJqeQnxRGb46B_qgTVihSfOynzPyj2ti0Beqn0bw71ZW0JDF1xV-ynwaby-A6sU7OYj6NHmDsz16oWjQX8b4MmUA6ONfxeFRVJ_-kwzjR7LV1fMHQeiZbX9iuh2nyog0Ef8oG3jkgpiIQns4SOFy0IwEXD1at0oHGXiQ0eSxR2H6K1_73zsKKjgDexRRBnhlLfiRp6x2FX4MhVMq7x7dQNRk-P_-XEQ8scbHXG5QKiLKEapd2vm1G8qbe4Y-9X0eE4cLlc-ik5s83hafmkY-dphSN0a_7E4RXgmet3r9imfJMkyP--djqL8RRqEBpnw6wc-Sp-Og-_WN36Z4D6dh_Gnc4cCQU5pUviiZeqtkhPJCiLv50dxbnGxjoMT_W2VW80)](https://editor.plantuml.com/uml/dPB1QiCm38RlWRo3RccXwmFqCCfo2BkCGDbfxA3QWdfrR6CxxVesk-OvycAJqeQnxRGb46B_qgTVihSfOynzPyj2ti0Beqn0bw71ZW0JDF1xV-ynwaby-A6sU7OYj6NHmDsz16oWjQX8b4MmUA6ONfxeFRVJ_-kwzjR7LV1fMHQeiZbX9iuh2nyog0Ef8oG3jkgpiIQns4SOFy0IwEXD1at0oHGXiQ0eSxR2H6K1_73zsKKjgDexRRBnhlLfiRp6x2FX4MhVMq7x7dQNRk-P_-XEQ8scbHXG5QKiLKEapd2vm1G8qbe4Y-9X0eE4cLlc-ik5s83hafmkY-dphSN0a_7E4RXgmet3r9imfJMkyP--djqL8RRqEBpnw6wc-Sp-Og-_WN36Z4D6dh_Gnc4cCQU5pUviiZeqtkhPJCiLv50dxbnGxjoMT_W2VW80)

## Description :
G -> GB : PlacePawn(players[NextPlayer].Color,pos) : Le jeu (Game) demande au plateau de jeu (Gameboard) de placer un pion. Les paramètres incluent la couleur du joueur dont c'est le tour et la position où il veut placé son pion.


Activation de Gameboard : Le Gameboard est activé pour traiter la demande.


Vérification de la condition de placement : Un bloc opt (optionnel) vérifie si l'utilisateur a le droit de poser son pion sur la case qu'il a choisi (check si l'utilisateur à le droit de poser sur cette case).

GB -> GB : CheckConditionPos() : Le Gameboard effectue une vérification de la position si c'est le premier pion et sinon si la case qu'il a choisi respecte les conditions pour poser un pion.

break Couleur ou Symbole Invalide, si c'est le premier pion placer la position est invalide. : Si la condition n'est pas remplie (par exemple, la couleur ou le symbole est invalide, ou la première position est invalide), le processus est interrompu.

GB --> G : Le Gameboard renvoie une exception à Game.


 
Vérification de la condition de placement : Un autre bloc opt vérifie si personne n'a déjà joué sur la case choisi (check si personne n'a posé de pion sur la case).

GB -> GB : CheckConditionPos() : Le Gameboard effectue une vérification.

break Un pion est déjà placer ici : Si un pion est déjà présent, le processus est interrompu.

GB --> G : Le Gameboard renvoie une exception au Game.



Vérification de l'état du pion : Un troisième bloc opt vérifie si un pion a déjà été placé (check si un pion a déjà était placé).

GB -> P :SwitchGold() : Si toutes les conditions sont réspectées alors le Gameboard va poser un nouveau pion donc, l'ancien ne doit plus être doré ; demande au Pawn de changer son état doré vers false.

P --> GB : Le Pawn ne renvoi rien au Gameboard.



GB --> G : Le Gameboard renvoie le contrôle au Game après avoir traité le placement du pion.


G -> G : isGameOver : Le Game vérifie si le jeu est terminé. Cette vérification est effectuée par le Game lui-même.

