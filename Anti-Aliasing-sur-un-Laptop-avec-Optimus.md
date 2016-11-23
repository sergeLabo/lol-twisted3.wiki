Anti Aliasing avec Optimus

# Documentation

* [Bumblebee-Project Nvidia antialiasing 272](https://github.com/Bumblebee-Project/Bumblebee/issues/272)
* [Bumblebee-Project Nvidia antialiasing 296](https://github.com/Bumblebee-Project/Bumblebee/issues/296)
* [Primusrun sur Arch wiki](https://wiki.archlinux.org/index.php/bumblebee)

## Anti Aliasing
optirun est capricieux, utiliser primusrun pour lancer le blenderplayer

Dans le *.blend, le moteur de rendu doit être Blender Game, puis dans la fenêtre Properties, Render Panel, Standalone Player, sélectionner:

* AA Samples = 8x

#### Primusrun vs optirun

* [Primusrun sur Arch wiki](https://wiki.archlinux.org/index.php/bumblebee#Primusrun)

### Bug

### Bonus: vérification de la prise en charge de l'AA par la carte Nvidia
Réglage de l'AA dans le .blend à 0 puis:
* export FSAA_MODE=7
* primusrun blender

Pas d'AA !! La carte Nvidia ne prends pas en charge l'AA avec bumblebee

### Valeur maximum pour l'AA
####SAA_MODE=14
    pierre@PC01:~$ export FSAA_MODE=14
    pierre@PC01:~$ primusrun blender
    ...
    /build/blender-5_gB1L/blender-.b+dfsg0/intern/ghost/intern/GHOST_WindowX11.cpp:253: oversampling requested 16 but using 8 samples
    ...

#### FSAA_MODE=7
    pierre@PC01:~$ export FSAA_MODE=7
    pierre@PC01:~$ primusrun blender
    ...
    /build/blender-5_gB1L/blender-.b+dfsg0/intern/ghost/intern/GHOST_WindowX11.cpp:253: oversampling requested 16 but using 8 samples
    ...

La valeur

    oversampling requested 16 but using 8 samples

vient de blender. Avec:
* AA Samples = 8x
il n'y a plus d'erreur !