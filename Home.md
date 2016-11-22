Bienvenue sur le wiki de Land Of Love !

Jeu en réseau, avec stockage de la base de données sur un serveur

## Principe des échanges réseau
Le serveur et les joueurs écoutent les modifications des autres sur un channel IRC.

### Serveur
Le serveur met à jour sa base de donnée: elle est téléchargée par les joueurs lorsqu'ils lancent leur jeu.

### Joueur
Les cubes sont stockés dans un dictionnaire, les modifications du joueur et les modifications venant de l'IRC mettent à jour ce dictionnaire.

Ces échanges ne sont pas contrôlés, vérifiés.

## Blender Game Engine
Les scripts python dans le Game Engine doivent se terminés à chaque frame. Pas de run_forever !!

Donc pas de robots IRC ou de TCP_server.

Seulement un client. Ce client communique à chaque frame (envoi, réception) avec un script externe (lol.py) qui lui n'a pas de contrainte et qui comprend entre autre un serveur TCP et un robot IRC. 

Petite contrainte: il faut tuer ce script à la fermeture de Blender ou du blenderplayer.

### Les attributs de bge.logic sont conservés pendant toutes la durée du jeu.

Exemple:

from bge import logic as gl

gl.mon_machin = "n'importe quoi"

gl.mon_machin peut être une variable, une liste, un dictionnaire ... un objet python ... un attribut d'un objet python ...
