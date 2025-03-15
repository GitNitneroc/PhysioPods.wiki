# Présentation générale

Un mode de jeu demande du code et des paramètres, qui doivent être définis depuis l'interface web, compris par un handler, puis déboucher au lancement du mode de jeu... Ce sont donc plusieurs fichiers différents qui sont impliqués : 
* le html
* le web-handler
* les fichiers mode.h et mode.cpp

# Le html
le fichier ./data/www/modeChoice.html est à modifier pour incorporer votre nouveau mode et ses paramètres. Ces paramètres sont à votre convenance et optionnels, à l'exception de "mode" qui doit avoir une value unique qui se réfère à votre mode de jeu. La page des destination doit être "/launchMode" Par exemple, on peut utiliser ce formulaire : 
```
<form action="/launchMode">
   <fieldset>
      <input type="hidden" id="mode" name="mode" value="FL">
      <-- autres paramètres ici -->
   </fieldset>
   <input type="submit" class="btn primary" value="Launch">
</form>
```

# Le web handler
Il faut maintenant que ce mode soit référencé par le serveur, pour qu'il puisse l'interpréter. C'est le fichier `./handlers/ModeLaunchHandler.cpp` qui est concerné. Il faut d'abord rajouter un nouveau `#include "modes/MonBeauMode.h`.
Il faut ensuite que le handler sache réagir au nom que vous avez choisi dans le html : 

...A continuer, désolé !


