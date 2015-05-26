Voici notre page wiki concernant notre robot NXT qui se nomme KAISERSKORPION pour l'année 2015. Notre équipé est constituée de Mehinagic Ernad, Marsot Valentin et Dobias Perrine.

Here's our wiki page about our NXT robot named KAISERSKORPION for the year 2015. Our team is composed of Mehinagic Ernad, Marsot Valentin and Dobias Perrine.

27 Mars 2015

En premier lieu, nous avons modifié la position du capteur ultrason qui correspond à la tête pour l'orienter vers la droite du robot. Ainsi, le robot pourra calculer la distance qui sépare le capteur du mur. Nous savons que le labyrinthe est constitué de murs séparés de 40 cm de large. Donc, si la distance entre les deux est de moins de 40 centimètres, cela signifie que l'issue repérée est un cul-de-sac et que donc le robot peut ignorer celle-ci. Si la distance est supérieure à 40 centimètres, le robot se dirigera vers cette issue et effectuera les manoeuvres nécessaires pour se soritr de cette issue si c'est un cul-de-sac.
Deuxièmement, nous avons rajouté un capteur tactile à l'avant muni d'un amortisseur de chocs pour détecter à chaque fois que le robot se heurte à un mur du labyrinthe pour pouvoir effectuer les mouvements nécessaires pour continuer son chemin.
Ensuite, nous avons crée le programme principal nommé “Programme B1” s'occupant des différents déplacements du robot. Il est constitué d'un déplacement à l'avant constant et d'une commutation effectuant différents mouvements lorsque certains capteurs sont activés : lorsque le capteur sensoriel est activé, le capteur ultrasons sur le port 2 se met en marche. Si la distance calulée par le capteur ultrasons est inférieure à 40 centimètres, alors le robot va effectuer une rotation de 90° dans le sens inverse du capteur ultrasons. Si la distance calculée par le capteur ultrasons est supérieure à 40 centimètres, alors le robot va effectuer une rotation de 90° dans le sens du capteur ultrasons. Après avoir effectué la rotation, le robot continuera une course en ligne droite avec 50% de l'alimentation delivrée dans les deux moteurs. Cette commutation se répètera chaque fois que le capteur sensoriel sera enfoncé.
Quatrièmement, nous avons effectué un test dans un labyrinthe avec un angle de 90° vers la gauche. Le robot a réussi le test sans problème.
Dernièrement, plusieurs tiges d'amortissage ont été testées pour déterminer celle qui serait la plus efficiente pour le labyrinthe. Après avoir modifié la tige, le robot a réussi a sortir d'un labyrinthe à plusieurs angles sans cul-de-sac avec aisance.

March, the 27th 2015

* First, we have modified the position of the ultrasound's captor which corresponds to the robot's head to be able to rotate it on the robot's right side. It will then be able to determine the distance between the captor and the wall. We know that the labyrinth has got 40 cm-wide hallways. So, if the distance between the two is less than 40 cm, this means that the found issue is a dead-end and so the robot can ignore that one. If the distance is greater than 40 cm, the robot will follow this issue's path and will do the neccessary maneuvers if it is a dead-end.

* Second, we added a touch captor at the front of the robot equipped with a shock absorber to detect when the robot hits a wall from the labyrinth to be able to make the maneuvers to continue on its path.

* Third, we have created the main programme named “Programme B1” which is controlling the robot's movements. The first command it executes tells it to go in a straight line. Then, a switching executes if the front button is pressed : when the motion sensor is triggered, the ultrasonic sensor on port 2 activates. If the ultrasound sensor calculated a distance of less than 40 centimeters, then the robot will do a 90 degree rotation in the opposite direction of the ultrasound sensor. If the distance is greater than 40 centimeters, than the robot will rotate 90 degrees in the direction of the ultrasound sensor. After the robot is done with the rotation, it will continue to go in a straight line with 50% of the power delivered to the two engines. This switching will execute again if the motion sensor is pressed.

* Fourth, we have done a test in a labyrinth with a 90 degree turn on the left. The robot made it to the end flawlessly.

* Last, many damping sticks were tested to see which one was the best for the labyrinth. After modifying the stick, the robot got the end of a labyrinth with multiple angles and dead ends easily.

10 Avril 2015

En premier lieu, nous avons effectué un test dans un labyrinthe avec un mur. Le robot a bien effectué une rotation de 180° pour se sortir de cette impasse.
Ensuite, nous avons testé le robot dans un labyrinthe avec un cul-de-sac. Le robot est retourné au point de départ ce qui signifie que le robot a échoué le test.
Nous avons modifié le programme principal pour qu'il recule avant d'effectuer une rotation lorsque le capteur sensoriel est enfoncé. Nous avons aussi tenté de changer le moteur droit car il semblait manquer de puissance. Ce moteur a permis de stabiliser le mouvement rectiligne du robot mais il semble que cela ne résoud pas le probème des rotations trop brusques du robot qui le dévie de sa trajectoire.
Enfin, nous avons démonté entièrement le robot afin de le reconstruire différement. Notre nouveau robot sera équipé d'une propulsion arrière à l'aide de deux moteurs fixés sur chaque roue. Les roues avant seront reliés à l'aide d'un châssis et ces roues seront pivotables. Le boitier de contrôle est installé par dessus les roues en inclinaison afin d'avoir un meilleur accès aux différents ports et câbles.

April, the 10th 2015

* At first, we made a test on a labyrinth with a wall. The robot did make a 180 degree rotation to get out of this dead end.

* Then, we did a test on a labyrinth with a dead end and the robot came back to the starting point so it means that the robot failed the test.

* We modified the main programme so that the robot takes a step back when the motion sensor is triggered. We also changed the right engine because it seemed to lack power. The new engine stabilized the straight robot movement but it seems that this change doesn't solve the too stiff rotations of the robot which make him deviate from its path.

* Finally, we completely disassembled the robot to build it from our perspective. Our new robot will have a back propulsion with two engines attached to the back tires. The front wheels will be connected with a chassis and these will be swivelling. The control panel is put on top of the wheels inclined to have a better acces to ports and cables.

24 Avril 2015

Nous avons modifié le robot afin que ses roues avant soient mobiles et qu'ainsi elles puissent suivre le mouvement indiqué par les moteurs lors des différentes manœuvres effectuées. Cela a rendu le robot capable de se déplacer sur ses quatre roues et aussi stabilisé le robot dans l'ensemble.
Par la suite, nous avons modifié le programme afin que le robot effectue ses manœuvres plus rapidement. Cela a accru la consommation d'énergie du robot mais ses performances ont été améliorées en conséquence.

April, the 24th 2015

* We modified the robot to make its front tires moving and so that they can follow the path given by the engines during the different maneuvers. This modification made the robot able to drive on its four wheels and also stabilized the robot overall.

* After that, we modified the programme to make the robot execute the maneuvers faster. This increased the energy usage of the robot but its benchmarks have been greatly improved accordingly.

22 Mai 2015

Nous avons remplacé les roues avant par des pièces angulaires qui permettent d'offrir une meilleure maniabilité et des mouvements plus simples.
Ensuite, nous avons amélioré le système de “skis” pour que les skis soit en paires à l'avant pour offrir une meilleure stabilité au robot.
Nous avons, par la suite, espacé les pièces du robot pour régler un problème de frottement entre les pièces qui gêne le bon fonctionnement du moteur et des roues.
Nous avons par la suite effectué un brainstorming pour résoudre les différents soucis restants comme le bon déplacement droit du robot, les mouvements rotatifs…
De plus, nous avons pris des photographies et des captures d'écran de notre robot et de son programme principal pour avoir un aperçu visuel de notre travail sur cette page wiki.
Nous sommes prêts pour la compétition NXT ! (peut être…)

May, the 22nd 2015

* We replaced the front tires with corner pieces to make the robot's maneuvers easier and more accurate.

* Then, we improved the “skis” system so that the skis are in pairs on the front to offer a greater stability to the robot.

* Following, we spaced the robot's components to repair a friction problem that caused engine and tire malfunctions.

* After, we did a brainstorming and resloved the left robot's problems like following a straight path precisely, rotating with precise angles…

* We then took photos and screen captures of our robot and its main programme to have a visual clue of our work on this wiki page.

* We are ready for the NXT competition ! (maybe…)

Voici le site répertoriant tous les programmes utilisés sur notre robot : https://github.com/NXT2015/NXT-2015-Group-10-Project

Here's a repository of all programs created and used by our team on our robot : https://github.com/NXT2015/NXT-2015-Group-10-Project