Docker images:
Une image est un package en lecture seule contenant tout ce dont on a besoin pour executer une application.
Pour un developpeur l'image peut etre assimile a une classe - on peut creer plusieurs objets a partir d'une classe comme 
on peut creer plusieurs containers a partir d'une image.

Les images sont créées en empilant des couches indépendantes et en les représentant comme un seul objet unifié.
Une couche peut avoir les composants du système d'exploitation, une autre couche peut avoir des dépendances d'application
et une autre couche peut avoir l'application. Docker empile ces couches et les fait ressembler à un système unifié.

Intro to Image:
Une image est un container stopper.Tu peux meme arreter un container et creer une nouvelle image a partir de ce container.
La commande docker run est la commande la plus commune pour demarrer un container a partir d'une image.
Les containers sont concus pour executer une seule application ou un microservice.
