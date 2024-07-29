Cette page est en cours !

# Composants à réunir
Vous pouvez utiliser la [Feuille de route des différents composants](https://lite.framacalc.org/qh2ci1g483-a8e7) pour visualiser les différents composants nécessaires à la fabrication de vos Pods. Entrez la quantité de Pod désirée et vous obtiendrez un aperçu du coùt de fabrication ainsi que les quantités à acheter.

Pour acheter les différents composants, voici une [Liste d'achat AliExpress](https://www.aliexpress.com/p/wishlist/shareReflux.html?groupId=afP5eqgDhE6RQVqTO1i1rTBBvAYjB%2Fnj%2Bz6Nbt9ddoo%3D). Pensez à bien vérifier les caractéristiques des différents produits (valeur de résistance, nombre de led sur le ring, etc) selon les valeurs indiquées sur la feuille de route vue précédemment.

# Instructions de montage du Pod
NE PAS PREPARER LES ESP AVEC LEURS HEADERS AVANT QUE CE NE SOIT DEMANDÉ !!

## Préparation de l'anneau de Leds :

* Préparer 3 fils de 10 cm : un noir pour la masse, un rouge pour le positif et un coloré pour la data DI (vert dans notre exemple) ;
* Dénuder les extrémités et les étamer ;
* Préparer les bornes GND, DI et 5V avec du flux et étamer ;
* Souder les fils avec les couleurs correspondantes : noir -> GND, rouge -> 5V et vert -> DI ;
* Ajouter de la colle chaude sur les soudures en maintenant les fils plaqués pour les sécuriser.
* Souder les composants au PCB : Pour se repérer dans les emplacements des composants, cf schéma et s'aider des marques sur le PCB.

## Les headers du module de charge :
* Positionner 4 headers sur les emplacements prévus du module de charge Bat+, Bat-, In+ et In- avec le bout court dans le PCB ;
* Placer le module de charge sur les headers : il ne sera pas soudé tout de suite mais il servira à bien orienter les headers ;
* Maintenir le module de charge au PCB avec une petite pince ou de la patafix ;
* Souder les headers au PCB ;
* Oter le module de charge.

## Les headers de l'ESP :
* Positionner les deux barrettes de headers sur les emplacements prévus pour l'ESP avec le bout court dans le PCB ;
* Placer l'ESP sur les headers : il ne sera pas soudé tout de suite mais il servira à bien orienter les headers ;
* Maintenir l'ESP au PCB avec une petite pince ou de la patafix ;
* Souder les headers au PCB ;
* Oter l'ESP.

## La résistance de 1M ohm pour le Piezo :
* Courber les deux pattes de la résistance pour former un U ;
* Insérer la résistance dans son emplacement Piezo ;
* Souder les pattes de la résistance ;
* Couper avec une pince l'excédent.

## La résistance de 1M ohm pour les Leds :
* Courber les deux pattes de la résistance pour former un U ;
* Insérer la résistance dans son emplacement Ring Led;
* Souder les pattes de la résistance ;
* Couper avec une pince l'excédent.

## L'anneau de Leds :
* A l'emplacement prévu, souder le fil noir sur GND, le fil rouge sur 3,3v et le dernier fil coloré sur l'emplacement GPIO 8 dans l'espace de branchement Ring Led ;
* Veiller à mettre de côté l'anneau de Leds et ses fils pour éviter d'emmêler les fils du Piezo dedans.

## Le capteur Piezo :
* A l'emplacement prévu, souder le fil noir sur le GND restant et le fil rouge sur l'emplacement GPIO 0 dans l'espace de branchement Piezo.

## Le connecteur de batterie (Optionnel) :
* A l'emplacement prévu, souder le connecteur coudé orienté vers l'extérieur du PCB. Attention, le connecteur en plastique est sensible à la chaleur : ne pas rester trop longtemps à souder et attendre le refroidissement avant la seconde soudure.
* Si vous n'avez pas opté pour un connecteur de batterie, soudez directement les fils de la batterie sur la borne correspondante.

## L'ESP :
* Placer et souder l'ESP sur les headers précédemment installés.
* Couper avec une petite pince les extrémités des headers dépassant de la soudure.

## Le module de charge :
* Placer et souder le module de charge sur les headers précédemment installés ;
* Couper avec une petite pince les extrémités des headers dépassant de la soudure.

## L'interrupteur :
* A l'emplacement prévu, souder l'interrupteur. Attention, l'intérieur de l'interrupteur est en plastique sensible à la chaleur : ne pas rester trop longtemps à souder et attendre le refroidissement entre chaque soudure.