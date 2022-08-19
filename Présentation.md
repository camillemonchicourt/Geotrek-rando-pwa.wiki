Sylvain Chauffaille - Juillet 2022
----------------------------------

J'ai fait ce POC sur votre application pour encapsuler ta PWA dans une «coquille» React Native. 

Ce Proof Of Concept a plusieurs limitations, qui peuvent être résolues en y passant plus de temps, à savoir : 
- Le démarrage à froid offline ne fonctionne pas (cad qu'on peut lancer l'application uniquement si on est connecté à internet. Si internet est perdu après le lancement, ce n'est plus un problème)
- la version iOS n'est pas cablée
- Il n'y a pas de bridge notifications natives / utilisateur connecté etc ...
- Il y a un système de cache assez agressif, une fois qu'une page est téléchargée sur le mobile il n'est plus jamais mis à jour

De mémoire j'avais quand même cablé le GPS, mais je ne suis pas sûr de l'avoir testé.

Toutes ces limitations sont essentiellement dues au temps passé dessus et pourraient être corrigées pour une version de production.

A noter que je n'ai pas creusé la partie «Une application pour tous [les Geotrek]» mais c'est également possible.

Évidemment, il y a quelques bugs présents, mais l'objectif de démontrer si c'est possible ou pas me semble convaincant.