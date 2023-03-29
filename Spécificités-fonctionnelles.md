# Monopoly.sol
## Fonctions
### generateRandomNumber()
Génère un nombre aléatoire
### resetGame()
Réinitialise la partie
### getGameOn()
Recupère l'état de la partie
### getPlayerTurn()
Recupère le numero du joueur actif
### throwDice()
Fonction d'action du joueur qui comprend des sous-fonctions :
#### movePlayer(uint8 diceValue)
Déplace le joueur
#### checkOwner()
Regarde si il y a une maison appartenant à une autre propriétaire sur la case
#### setPlayerHasChoice()
Regarde si le joueur a la possibilité de contruire une maison
### buildHouse()
Le joueur construit une maison
### endTurn()
Le joueur renonce à construire et le tour passe au joueur suivant
### getHouses()
Récupère les maisons construites
### getAllPlayerPositions()
Récupère les positions des joueurs

## A faire :
### payRent()
Le joueur paye le loyer au propriétaire
### buildHotel()
Le joueur transforme ses maisons en hotel

# MoneyPoly.sol
## Fonctions
### mintTokens()
PHASE DE TEST Donne des jetons au joueur qui se connecte
### burnAll()
PHASE DE TEST Détruit les jetons de tous les joueurs a la fin de la partie

## A faire :
### payRent()
Le joueur paye le loyer au propriétaire
### buildHotel()
Le joueur transforme ses maisons en hotel
### burn()
Brule le nombre de tokens correspondant au cout de construction lors de la construction d'une maison