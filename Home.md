Welcome to the NXT-2015-Group-10-Project wiki!
 27 Mars 2015

    En premièrement, nous avons modifié la position du capteur ultrason qui correspond à la tête pour l'orienter vers la droite du robot. Ainsi, le robot pourra calculer la distance qui sépare le capteur du mur. Nous savons que le labyrinthe est constitué de murs séparés de 40 cm de large. Donc,si la distance entre les deux est de moins de 40 centimètres, cela signifie que l'issue repérée est un cul-de-sac et que donc le robot peut ignorer celle-ci. Si la distance est supérieure à 40 centimètres, le robot se dirigera vers cette issue et effectuera les manoeuvres nécessaires pour se soritr de cette issue si c'est un cul-de-sac.

    Deuxièmement, nous avons rajouté un capteur tactile à l'avant muni d'un amortisseur de chocs pour détecter à chaque fois que le robot se heurte à un mur du labyrinthe pour pouvoir effectuer les mouvements nécessaires pour continuer son chemin.

    Ensuite, le programme principal nommé “Programme B” s'occupant des différents déplacements du robot. Il est constitué d'un déplacement à l'avant constant et d'une commutation effectuant différents mouvements lorsque certains capteurs sont activés : lorsque le capteur sensoriel est activé, le capteur ultrasons sur le port 2 se met en marche. Si la distance calulée par le capteur ultrasons est inférieure à 40 centimètres, alors le robot va effectuer une rotation de 90° dans le sens inverse du capteur ultrasons. Si la distance calculée par le capteur ultrasons est supérieure à 40 centimètres, alors le robot va effectuer une rotation de 90° dans le sens du capteur ultrasons. Après avoir effectué la rotation, le robot continuera une course en ligne droite avec 50% de l'alimentation delivrée dans les deux moteurs. Cette commutation se répètera chaque fois que le capteur sensoriel sera enfoncé.

    Quatrièmement, nous avons effectué un test dans un labyrinthe avec un angle de 90° vers la gauche. Le robot a réussi le test sans problème.

    Dernièrement, plusieurs tiges d'amortissage ont été testées pour déterminer celle qui serait la plus efficiente pour le labyrinthe. Après avoir modifié la tige, le robot a réussi a sortir d'un labyrinthe à plusieurs angles sans cul-de-sac avec aisance.

10 Avril 2015

    En premier lieu, nous avons effectué un test dans un labyrinthe avec un mur. Le robot a bien effectué une rotation de 180° pour se sortir de cette impasse.

    Ensuite, nous avons testé le robot dans un labyrinthe avec un cul-de-sac. Le robot est retourné au point de départ ce qui signifie que le robot a échoué le test.

    Nous avons modifié le programme principal pour qu'il recule avant d'effectuer une rotation lorsque le capteur sensoriel est enfoncé. Nous avons aussi tenté de changer le moteur droit car il semblait manquer de puissance. Ce moteur a permis de stabiliser le mouvement rectiligne du robot mais il semble que cela ne résoud pas le probème des rotations trop brusques du robot qui le dévient de sa trajectoire.
