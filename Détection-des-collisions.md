Avant mon départ en vacances je vous mets quelques pistes pour le système de détection des collisions. Voici les tests que j'ai effectué :

Le plus simple me paraissait être la distance entre deux cercles. Cependant, il y a un risque que le joueur se collisionne avec lui même, juste en avançant, car les cercles se "superposent"...

Il serait possible de de faire seulement l'intersection avec le demi-cercle avant mais ça parait trop complexe à mettre en place. De plus, si la superposition est proche, le problème se pose toujours.

J'ai essayé de dessiner moins souvent de points, mais ça ne règle pas le problème de superposition.
Enfin, j'ai essayé en testant avec tous les autres points qu'on laisse derrière nous, sauf les quelques derniers (je clone le tableau history puis je retire les derniers). Après plusieurs tests j'avais trouvé une formule efficace qui dépend de plusieurs paramètres :

```javacript
var entities = cloneArray(this.history);
entities.splice(Math.round(-this.size * (1 / this.speed)), Math.round(this.size * (1 / this.speed)));
```

Ca enlève un certain nombre selon la taille du snake (s'il est gros, il y a + de superpositions) et la vitesse (inversement proportionnelle, en allant lentement, il faut en retirer plus).

Et là, ça marche !

Le problème restant : à 4 joueurs, au bout de 10 secondes de jeu, il y a trop de calculs à faire, ça rame, les commandes ne répondent plus...

J'ai ensuite tenté de mettre en place un Quadtree (http://www.mikechambers.com/blog/2011/03/21/javascript-quadtree-implementation/). Ca ne fonctionnait pas du tout, peut-être un problème d'arrondi des positions..? J'avais fait quelques réglages ensuite et ça marchait mieux. Mais là encore, trop de calculs...

Une idée trouvée quelque part, mais pas encore essayée, qui peut être pas mal : tracer une ligne avec le point actuel du snake et son dernier point dans l'historique, et voir ce qui rentre en collision avec cette ligne. Faire la collision entre une ligne et un cercle ne doit pas être si difficile...

Enfin, j'ai vu que le jeu Curvytron est aussi sur GitHub : https://github.com/Curvytron/curvytron. Ca peut toujours aider...