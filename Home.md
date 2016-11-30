Bienvenue sur le wiki de Land Of Love !

Jeu en réseau, avec stockage de la base de données sur un serveur

## Principe des échanges réseau
Le serveur et les joueurs écoutent les modifications des autres sur un channel IRC.

### Serveur
Le serveur met à jour sa base de donnée: elle est téléchargée par les joueurs lorsqu'ils lancent leur jeu.

### Joueur
Les cubes sont stockés dans un dictionnaire, les modifications du joueur et les modifications venant de l'IRC mettent à jour ce dictionnaire.

Ces échanges ne sont pas sécurisés. Le message doit respecter un format particulier pour définir un point.

## Blender Game Engine
Les threads dans le Game Engine marchent. Mais ils continuent à tourner après avoir quitter le jeu. Il ne faut lancer le jeu qu'avec le blenderplayer.

Voir mpff qui n'a pas permit d'avoir un thread TCP rapide à 60 fps.

### Les attributs de bge.logic sont conservés pendant toutes la durée du jeu.

Exemple:

from bge import logic as gl

gl.mon_machin = "n'importe quoi"

gl.mon_machin peut être une variable, une liste, un dictionnaire ... un objet python ... un attribut d'un objet python ...
