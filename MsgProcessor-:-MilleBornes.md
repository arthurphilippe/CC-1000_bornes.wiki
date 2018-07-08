## Messages serveur -> joueur
Le serveur doit formater les informations envoyées à chaque joueur. Parmi les informations à envoyer on retrouve : 
- Au moment de la connexion le joueur reçois son identifiant unique `id [id du joueur]`
- La liste des joueurs connectés `lsplayers [id1] [id2] [id3] ...`
- Les informations concernant un joueur avec `playerstate [id] [dist] [carte incident] [booléen limité ?] [booléen as du volant] [booléen citerne] [booléen increvable] [booléen prioritaire]`
- Avant de jouer, le joueur reçoit le contenu de sa main `lscards [carte pos 1] [carte pos 2] ... [carte pos n]`
- Au moment ou un joueur est prié de joueur, il reçoit le prompt suivant `your_turn`
- A la fin de la partie, quel joueur à gagné `winner [id gagant]`
- A la fin de la partie, au cas où il ne reste qu'un joueur connecté, il reçoit `forfeit`

## Messages joueur -> serveur
Le joueur n'a besoin que de répondre au serveur lorsque c'est à son tour de jouer.
Pour se faire le joueur dispose des commandes suivantes : 
- Pour attaquer un joueur `use [position de la carte dans la main] [id du joueur à attaquer]`
- Pour utiliser une carte qui n'est pas une attaque `use [position de la carte dans la main]`
- Pour jeter une carte `discard [position de la carte dans la main]`