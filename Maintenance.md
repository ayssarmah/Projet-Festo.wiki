## 1. Identification du problème

Lors des essais de fonctionnement des actionneurs, un dysfonctionnement a été constaté sur le vérin de l’éjection des pièces du magasin.

![](https://raw.githubusercontent.com/ayssar074/Projet-Festo/main/Images/Maintenance/IMG_1006.jpg)

## 2. Diagnostic

### 2.1 Vérification de la commande automate

La première étape consiste à vérifier l’activation de la sortie automate associée au vérin.

Lors de la commande, la sortie correspondante passe bien à l’état logique 1 sur la carte de sorties.

Résultat : la commande est correctement générée par l’automate.

![](https://raw.githubusercontent.com/ayssar074/Projet-Festo/main/Images/Maintenance/IMG_1032.jpg)

### 2.2 Vérification de la transmission électrique

La vérification est ensuite effectuée directement au niveau de l’électrovanne.

La LED de signalisation de celle-ci s’allume lors de l’activation de la commande.

La transmission du signal électrique entre l’automate et l’électrovanne est donc assurée. Une erreur d’adressage de la sortie peut ainsi être écartée.

Résultat : le signal de commande arrive correctement jusqu’à l’électrovanne.

![](https://raw.githubusercontent.com/ayssar074/Projet-Festo/main/Images/Maintenance/IMG_1033.jpg)

### 2.3 Vérification du vérin pneumatique

Le vérin étant commandé par une électrovanne bistable, il est possible de modifier manuellement sa position à l’aide de la commande prévue sur l’électrovanne.

![](https://raw.githubusercontent.com/ayssar074/Projet-Festo/main/Images/Maintenance/IMG_1001.jpg)

Cet essai permet de vérifier le fonctionnement mécanique et pneumatique du vérin indépendamment de la commande électrique.

Lors de la manipulation :

Le vérin sort sans difficulté.
Aucun blocage mécanique apparent n’est constaté.
Aucun bruit de fuite d’air n’est détecté.
Résultat : le vérin fonctionne correctement lors de la commande manuelle.

<!-- Insérer ici une photographie du vérin et de son électrovanne -->

## 3. Identification de la défaillance

Les différents contrôles permettent de constater que :

La sortie automate fonctionne.
Le signal électrique arrive jusqu’à l’électrovanne.
Le vérin effectue correctement sa course lors d’une commande manuelle.
Le dysfonctionnement est donc localisé au niveau de l’électrovanne. Son mécanisme interne de commutation est suspecté d’être défectueux, malgré la réception du signal électrique.