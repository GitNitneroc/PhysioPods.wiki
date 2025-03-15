# Bienvenue sur le Wiki des PhysioPods !

Ce document doit être la référence sur l'utilisation et la création de physiopods.

# Utilisation
Notre but est d'avoir un outil facile d'usage, qui ne demande pas de se plonger dans des pages de documentation, mais on va quand même faire quelques pages sur l'utilisation et le paramétrage.

# Création
Le but principal de ce wiki est de décrire et faciliter la création et la modification de physiopods.

## Création des boîtiers
Les fichiers permettant d'imprimer ou de faire imprimer en 3D les boîtiers sont inclus...
Il est conseillé d'attendre d'avoir les composants pour lancer l'impression, afin de vérifier les dimensions des composants reçus : les anneaux de LEDs existent avec des tailles différentes en particulier. Les emplacements prévus sur le boîtier pourraient ne pas correspondre où devoir être ajustés.

## Electronique
[[La page dédiée à l'assemblage électronique|1.-Création-Electronique]]

## Programmer l'ESP32

# Comment ça marche ?
Les Physiopods reposent sur des ESP32. De nombreuses options sont possibles (testé sur S3 par exemple), mais les tests ont surtout été faits sur des [ESP32-c3](https://www.espressif.com/en/products/socs/esp32-c3). Ces composants sont capables de créer un réseau wifi, ce qui permet à tous les pods de se connecter entre eux, mais aussi à l'utilisateur de se connecter. Il est alors redirigé vers l'interface utilisateur, qui va lui permettre d'interragir avec les pods (par exemple pour lancer une partie, ou pour consulter les scores).

## Architecture générale
Tous les pods sont interchangeables, mais le premier pod allumé va prendre un rôle différent et sera désigné comme ServerPod : c'est lui qui va créer le réseau wifi et c'est lui qui centralisera tout. Les autres pods seront des ClientPod et ne feront que recevoir des ordres du ServerPod (par exemple pour qu'il s'allume en vert clignotant), ou pour envoyer des informations au ServerPod (par exemple pour dire qu'il a été activé par le joueur).
![architecture générale](https://github.com/user-attachments/assets/c193e19a-e7cc-404a-8e0a-291c4d4a0179)

# Modifications du programme
## Création d'un nouveau type de capteur
## Création d'un nouveau mode de jeu
[[La page dédiée à la création d'un mode de jeu|Création Mode de Jeu]]

* Ajouter le mode dans la page "ModeLaunchHandler.cpp" dans scr>handlers (include + ajouter le lancement du mode à la fin sur le même modèle que les autres modes)
* Dans l'onglet scr>modes, créer deux fichier
  - NouveauMode.ccp
  - NouveauMode.h