# Présentation
Le filtre podLille1 permet de remplacer de façon automatique une url vers une vidéo enrichie par un lecteur contenant cette vidéo directement dans une activité Moodle.


# Installation
- Récupérez l'archive .zip de github
- Désarchivez-la dans le dossier /votre-moodle/filter/
- Renommez le dossier filter_podlille1-master en podlille1
Vous devez alors avoir l'arborescence : /votre-moodle/filter/podlille1/


# Utilisation
Pour des raisons de performances, mais aussi pour éviter d'éventuel problème d'incompatibilité avec d'autres filtres, nous recommandons de n'activer le filtre qu'au niveau de l'activité qui en aura l'utilité, ou - au pire - au niveau du cours.

À l'installation, vous pourrez configurer :
- l'url du serveur pod sur lequel se trouveront vos vidéos à filtrer ; par défaut à http://pod.univ-lille1.fr
- la qualité de la vidéo (240 ou 480) ; par défaut à 480
- la hauteur et la largeur du lecteur dans votre cours moodle

Ces mêmes informations seront adaptables pour chaque cours.
Et à l'intérieur de chaque cours, vous pourrez les modifier pour chaque activité sur laquelle le filtre sera positionné.
