Je vous propose de mettre dans cette page des articles/pages web/autres types de ressources qui pourraient être très intéressants pour le projet.

### Quadtree

* http://www.mikechambers.com/blog/2011/03/21/javascript-quadtree-implementation/

### Trigonometry for Game programming
* http://www.raywenderlich.com/35866/trigonometry-for-game-programming-part-1
* http://www.raywenderlich.com/35944/trigonometry-for-game-programming-part-2

Un peu de révisions de maths, ça va nous être utile !

### Game programming patterns
* http://gameprogrammingpatterns.com/contents.html

Propose pleins de bonnes façons de faire pour programmer un jeu. Il y a des exemples concrets de code, et les explications claires. Il parle aussi de comment utiliser certains design pattern célèbres : Observer, Singleton, ...

### MainLoop.js
* L'explication : http://www.isaacsukin.com/news/2015/01/detailed-explanation-javascript-game-loops-and-timing
* Projet Git : https://github.com/IceCreamYou/MainLoop.js
* Documentation API : http://icecreamyou.github.io/MainLoop.js/docs/#!/api/MainLoop

Un "framework" pour implémenter facilement une game loop

> Jérémie : Une des premières briques à mettre en place dans un jeu est la "game loop". Au début j'étais parti sur un simple "setTimeOut", ce qui était une très mauvaise idée, car chaque PC a sa propre puissance et donc le jeu tournait plus ou moins vite sur différents PC...J'ai ensuite cherché des bonnes façons de faire la loop, et plutôt que de tout refaire, je suis tombé sur ce petit morceau de code très bien fait et simple à utiliser.

### HTML5 Canvas
* http://www.alsacreations.com/tuto/lire/1484-introduction.html

Pour apprendre les bases du canvas facilement.

> Jérémie : Ce sont vraiment les bases...Il manque par exemple l'explication de la fonction clip() qui peut nous être utile.

### Socket.io et NodeJS
* https://openclassrooms.com/courses/des-applications-ultra-rapides-avec-node-js/socket-io-passez-au-temps-reel

Pour apprendre à utiliser NodeJS et les websockets, et rendre ainsi le jeu online en temps réel

> Jérémie : J'ai déjà commencé à tester un petit peu, ça marche plutôt bien ! :) Actuellement, plusieurs personnes peuvent se connecter au jeu, choisir leur pseudo, et voir leur nom apparaitre dans la liste de scores.

### Création d'un jeu multijoueur avec websockets
* http://rawkes.com/articles/creating-a-real-time-multiplayer-game-with-websockets-and-node.html

Cette page présente, de manière bien faite avec des exemples concrets, comment commencer un jeu avec les websockets. Ca nous permettra d'avoir des idées sur la manière de faire pour les bases du jeu.

* http://buildnewgames.com/real-time-multiplayer/

Cette page va plus loin, en montrant tous les problèmes potentiels du multijoueur. Par exemple, le fait de ne pas se reposer entièrement sur le serveur à cause des latences, et de devoir "prédire" les actions des autres joueurs en attendant la future réponse du serveur.

### Organisation d'un projet en JS
* http://buildnewgames.com/js-game-code-org/

Propose des idées sur comment organiser/architecturer un projet Javascript.

### Principles Of HTML5 Game Design
* http://www.smashingmagazine.com/2015/09/principles-of-html5-game-design/