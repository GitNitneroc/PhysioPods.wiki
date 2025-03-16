# Présentation générale

Un mode de jeu demande du code et des paramètres, qui doivent être définis depuis l'interface web, compris par un handler, puis déboucher au lancement du mode de jeu... Ce sont donc plusieurs fichiers différents qui sont impliqués : 
* le html
* le web-handler
* les fichiers mode.h et mode.cpp

Sur cette page, nous prendrons comme exemple le mode FairyLights que vous pouvez trouver dans le code. Ce mode doit créer une guirlande, ou chaque pod s'allume successivement. La durée avant de passer au pod suivant doit pouvoir être définie par l'utilisateur. Le jeu doit intégrer automatiquement les pods qui se rajoutent/retirent en cours de partie. Quand on appuie sur un pod, ils doivent tous s'allumer brièvement.

# Le html
le fichier ./data/www/modeChoice.html est à modifier pour incorporer votre nouveau mode et ses paramètres. Ces paramètres sont à votre convenance et optionnels, à l'exception de "mode" qui doit avoir une value unique qui se réfère à votre mode de jeu. La page des destination doit être "/launchMode" Par exemple, on peut utiliser ce formulaire : 
```
<form action="/launchMode">
   <fieldset>
      <input type="hidden" id="mode" name="mode" value="FL">
      <label for="timeByPod">Time by pod (ms):</label>
      <input type="range" id="timeByPod" name="timeByPod" min="0" max="5000" value="500">
   </fieldset>
   <input type="submit" class="btn primary" value="Launch">
</form>
```
Le paramètre timeByPod a été inventé pour l'occasion et peut prendre des valeurs entre 0 et 5000. Le nom de ce mode est "FL" pour "FairyLights".

# Le web handler
Il faut maintenant que ce mode soit référencé par le serveur, pour qu'il puisse l'interpréter. C'est le fichier `./handlers/ModeLaunchHandler.cpp` qui est concerné. Pour notre exemple, on trouve la directive `#include "modes/FairyLightsMode.h"`, de façon à ce que le web handler connaisse l'existence de ce mode de jeu.
Il faut ensuite que le handler sache réagir au nom que vous avez choisi dans le html. Vous pouvez retrouver le code suivant dans `./handlers/ModeLaunchHandler.cpp` : 
```
else if (modeName == "FL") {
        //FAIRY LIGHTS MODE
        Serial.println("User wants to launch FairyLightsMode mode"); //message de débug
        validParams = FairyLightsMode::testRequestParameters(request);
        if (validParams) {
            sendSuccessResponse(request);
        } else {
            sendFailResponse(request);
        }
        return;
}
```
Le plus important ici est l'usage de testRequestParameters(request).
Cette méthode statique va tester que les paramètres rentrés sont valides, ce qui permettra que l'utilisateur sache si le mode peut être lancé ou pas.

# les fichiers mode.h et mode.cpp
Ces fichiers sont présents dans `./modes/`
Pour être un mode valide, il faut que notre classe FairyLightsMode hérite de PhysioPodMode. Consultez FairyLightsMode.h pour suivre. Le premier élément notable est le struct FairyLightsParameters, qui permet de stocker les paramètres.
``` 
struct FairyLightsParameters{
    int timeByPod;
};
```
On retrouve ensuite quelques méthodes qu'il est indispensable d'implémenter pour un créer un mode, comme vous pouvez le consulter dans PhysioPodMode.h : 
``` 
const char* getName() override { return "FairyLightsMode"; } //un mode doit pouvoir donner son nom
void start() override; //un mode sera démarré par l'appel de start()
void stop() override; //et il sera terminé par stop()
void update() override; //update() sera continuellement appelée, c'est donc ici que le mode peut compter du temps par exemple
void reset() override; //reset() doit permettre d'interrompre une partie avec remise à zéro avant un éventuel start()
String* returnScore() override; //quand cette méthode est appelée, le mode doit retourner un String contenant le score de la partie en cours.
void onPodPressed(uint8_t id) override; //onPodPressed est appelée quand un des pods est activé par l'utilisateur. Le paramètre id contient l'id du pod à l'origine de l'appel.
``` 

...A continuer, désolé !


