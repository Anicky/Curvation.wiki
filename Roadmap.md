En parallèle :

* Créer la VM (ne pas oublier module forever ppour nodejs qui sert a relancer le serveur en cas de modifs des fichiers)

    * Refaire le systeme de collisions : utiliser la tete des snakes et comparer avec les items d'abord, puis les autres joueurs. Il est important d'utiliser la tete et pas juste tout le cercle, sinon le snake peut se collisionner avec lui meme juste en avancant. Enfin il est possible d'améliorer le système en partitionnant le canvas en zones plus petites (ex Quadtree)

    * Faire fonctionner le online : cela va obliger a restructurer une bonne partie de ce qui a ete fait manuellement. Il faut creer des methodes pour dessiner a partir d'infos fournis. Il faut essayer de creer un seul moteur de jeu utilisable en local et online. Le online ferait des emit tandis que le local dessinerait directement.

Ensuite, en parallele :

* Les items

* Le score a atteindre

* Les rooms

* Differents modes de jeu ? Equipe, domination...?

* La creation de son compte

* Les autres pages du "site" : actus (blog),  inscription, compte, chercher une room, en creer une avec des options...