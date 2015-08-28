Welcome to the Curvation wiki!

# JEREMIE (message temporaire)
J'ai changé la façon dont se rafraichit l'écran. En fait ça se basait juste sur un setTimeOut et donc la vitesse des snakes dépendait de la puissance des PC (d'où le fait que ce soit lent sur le pc de julien). Il fallait donc passer sur une loop avec des FPS etc...Après avoir regardé plusieurs tutos, je suis finalement parti sur une implémentation existante plutot que de réinventer la roue : c'est le "mainloop.js". Du coup j'ai dû modifier pas mal l'organisation du code pour que cela fonctionne ; désolé, ça va sûrement péter tous vos trucs en cours...
Et en même temps j'ai testé l'ajout d'un autre joueur, ce qui fait que la branche de Julien n'est plus nécessaire...

Mais voilà, le "core" devrait être stable maintenant ! :)