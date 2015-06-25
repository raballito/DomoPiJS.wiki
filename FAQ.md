## Q: J'ai allumé la maquette, mais rien ne fonctionne...

## R:
Plusieurs solution sont possibles:  
1. La led Rouge d'allumage n'est pas allumée ==> Problème d'alimentation générale?  
2. La led Jaune à côté n'est pas allumée ==> Problème avec le programme principale et l'initialisation de l'Arduino  

Au démarrage, si le programme s'initialise correctement, la led jaune doit s'allumer.
Sinon:
* Problème de communication entre le RPi et l'Arduino
* Le RPi n'a pas lancé le programme ==> Lancer le programme dans */DomoPiJS/ avec node app.js
* Le RPi à lancé le programme, mais la carte ne réponds pas ==> Contrôler dans le fichier app.js si la variable "Port" est configurée correctement (COM# sous windows, /dev/ttyUSB# or /dev/ttyACM# sous linux)  


3. Il y a de la fumée ==> Extincteur, la maquette brûle, car il y a eut un faux branchement quelque part... 
==> Contrôler le circuit électrique de la maison au moyen des schémas disponibles.


## Q: Je veux ajouter un équipement dans une salle (Sortie)

## R:
Il y a plusieurs endroits ou il faux ajouter les équipements:
* App.js ==> ajouter dans la liste des équipements les infos correspondantes, ajouter dans la fonction "Board.on("ready"){...} les informations concernant l'équipement voulu (Suivant l'API J5), ajouter encore les information dans les fonctions de comportement inclus dedans (toggleEquipement, updateSlider, ...)

*newIndex.jade ==> ajouter un nouveau panneau dans la salle correspondante, ajouter un bouton respectant la nomenclature "btnToggleXY" où X = objet et Y = salle. Il faut être cohérent avec le nom donné dans app.js.

*style.css ==> ajouter la couleur de l'icône de la même manière que je l'ai fait, tout en étant cohérent avec le nom de l'équipement


## Q: La base de donnée MongoDB ne veut pas se lancer (i.e au démarrage du service: [FAIL] Starting database: mongodb failed!)

## R: 
La base de donnée est peut-être corrompue. Contrôler le log situé dans /var/lib/mongodb.log.

Essayer les commandes suivantes:
* sudo service mongod stop

Vérification si le service est lancé:
* ps wuax | grep mongo

S'il est toujours en fonction: 
* killall -15 mongod

Puis: 
* sudo rm /var/lib/mongodb/mongod.lock
* sudo mongod –repair –dbpath /var/lib/mongodb
* sudo service mongod start