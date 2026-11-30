# Partie 7 du 2026-11-29

## Partie 7 : rapide - victoire par mat
- Lien : https://www.chess.com/game/live/188306821108

- Rapide (10 min), tu jouais les blancs contre human_not_robot (615) : victoire par mat.
- Ouverture : Scotch Game.
- Au coup 10, la position était nettement meilleure pour toi.
- Au coup 20, la position était gagnante pour toi.
- 3 erreurs décisives de ta part (perte d'au moins 2 pions).
- L'adversaire t'a offert 5 occasions d'avantage ; tu en as saisi 3.
- Théorie d'ouverture : Au coup 4 des noirs, l'adversaire a joué f5 au lieu de Nf6 (coup du livret). Avant, la partie suivait la ligne « Principale » (Partie écossaise (Scotch)). Ligne complète et position finale : theorie.md.

### Moment clé 7.1 (corrigé)
- Partie : https://www.chess.com/game/live/188306821108 - coup 12, tu jouais les blancs
- Ton coup : la dame blanche va de c3 en c5 (Qc5)
- Meilleur coup : la dame blanche va de c3 en c6 et prend le pion noir (échec) (Qxc6+)
- Perte mesurée : 2.7 pion(s) ; évaluation +3.4 avant, +0.7 après (profondeur 18)
- Pourquoi : Pas de gain immédiat pour l'adversaire, mais après Qd5 (dans la suite du moteur) la dame blanche en c5 est attaquée et n'est pas défendue : ton coup te fait perdre du temps et de l'initiative.
- Thème (étiquette automatique, approximative) : erreur positionnelle
- Ce qui se passe après ton coup (ligne du moteur) :
  1. la dame noire va de d8 en d5 (Qd5) - la dame blanche en c5 est attaquée et n'est pas défendue
  2. la dame blanche va de c5 en d5 et prend la dame noire (Qxd5) - prise de la dame noire ; le fou noir en f5 est attaqué et n'est pas défendu
  3. le pion noir va de c6 en d5 et prend la dame blanche (cxd5) - prise de la dame blanche
  4. le roi fait le grand roque (O-O-O)
- Ligne conseillée par le moteur, coup par coup :
  1. la dame blanche va de c3 en c6 et prend le pion noir (échec) (Qxc6+) - prise du pion noir
  2. le fou noir va de f5 en d7 (Bd7) - la dame blanche en c6 est attaquée et n'est pas défendue
  3. la dame blanche va de c6 en c4 (Qc4)
  4. la dame noire va de d8 en e7 (échec) (Qe7+)
  5. le fou blanc va de f1 en e2 (Be2)
- Autre option solide : la dame blanche va de c3 en c4 (Qc4) (évaluation +1.5)
- Autre option solide : la dame blanche va de c3 en d2 (Qd2) (évaluation +1.0)
- Temps restant sur ton horloge : 8:58

### Moment clé 7.2 (corrigé)
- Partie : https://www.chess.com/game/live/188306821108 - coup 18, tu jouais les blancs
- Ton coup : la dame blanche va de g7 en h8 et prend la tour noire (échec) (Qxh8+)
- Meilleur coup : le fou blanc va de f1 en b5 (échec) (Bb5+)
- Perte mesurée : 4.9 pion(s) ; évaluation mat en 3 pour toi avant, +5.1 après (profondeur 18)
- Pourquoi : Tu avais un mat en 3 coups et ton coup l'a laissé passer.
- Thème (étiquette automatique, approximative) : mat manqué
- Ce qui se passe après ton coup (ligne du moteur) :
  1. le roi noir va de e8 en f7 (Kf7) - la dame blanche en h8 est attaquée et n'est pas défendue ; la tour blanche en h1 est attaquée et n'est pas défendue ; la tour blanche en d1 est attaquée par une pièce de moindre valeur
  2. la tour blanche va de d1 en d7 (échec) (Rd7+) - la tour noire en a8 est attaquée et n'est pas défendue ; le cavalier noir en f2 est attaqué et n'est pas défendu
  3. la dame noire va de e6 en d7 et prend la tour blanche (Qxd7) - prise de la tour blanche ; la dame blanche en h8 est attaquée et n'est pas défendue ; la tour blanche en h1 est attaquée et n'est pas défendue
  4. la dame blanche va de h8 en f6 (échec) (Qf6+) - le cavalier noir en f2 est attaqué et n'est pas défendu
- Ligne conseillée par le moteur, coup par coup :
  1. le fou blanc va de f1 en b5 (échec) (Bb5+) - la tour noire en h8 est attaquée et n'est pas défendue ; le cavalier noir en f2 est attaqué et n'est pas défendu
  2. le pion noir va de c7 en c6 (c6) - le fou blanc en b5 est attaqué et n'est pas défendu ; la tour blanche en h1 est attaquée par une pièce de moindre valeur ; la tour blanche en d1 est attaquée par une pièce de moindre valeur
  3. le fou blanc va de b5 en c6 et prend le pion noir (échec) (Bxc6+) - prise du pion noir ; la tour noire en h8 est attaquée et n'est pas défendue ; la tour noire en a8 est attaquée et n'est pas défendue ; le cavalier noir en f2 est attaqué et n'est pas défendu
  4. la dame noire va de e6 en d7 (Qd7) - la dame blanche en g7 est attaquée et n'est pas défendue ; le fou blanc en c6 est attaqué et n'est pas défendu ; la tour blanche en h1 est attaquée par une pièce de moindre valeur ; la tour blanche en d1 est attaquée par une pièce de moindre valeur
  5. la dame blanche va de g7 en e7 (échec et mat) (Qe7#) - la tour noire en a8 est attaquée et n'est pas défendue ; la dame noire en d7 est attaquée par une pièce de moindre valeur ; le cavalier noir en f2 est attaqué et n'est pas défendu
- Autre option solide : le fou blanc va de f1 en c4 (Bc4) (évaluation mat en 6 pour toi)
- Autre option solide : le fou blanc va de h4 en f2 et prend le cavalier noir (Bxf2) (évaluation +8.0)
- Temps restant sur ton horloge : 7:41

