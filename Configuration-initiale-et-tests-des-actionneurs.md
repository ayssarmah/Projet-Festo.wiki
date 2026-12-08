## 1. Présentation

Cette page est consacrée à la configuration matérielle, des automates, à la mise en place de l'environnement de développement et à la configuration initiale des différents équipements.

Elle comprend la configuration des deux automates Siemens, la mise en place des interfaces de supervision et les premiers essais de fonctionnement de la partie opérative.

Ainsi, on obtient une base pour contrôler le fonctionnement de nos automates et des actionneurs pour ensuite pouvoir disposer d'une base fonctionnelle permettant de poursuivre le développement de l'automatisation.

## 2. État initial

La maquette est déjà assemblée, aucun branchement n'est nécessaire. Les automates ainsi que le panel constructeur sont connectés au réseau.

## 3. Configuration des automates

Nous disposons de deux automates : un ET 200S CPU qui va permettre de contrôler la partie opérative et un S7-1200 pour la supervision.

![](https://raw.githubusercontent.com/ayssarmah/Projet-Festo/main/Images/Configuration%20initiale%20et%20tests%20des%20actionneurs/IMG_2509.jpg)

Il faut dans un premier temps relever les références sur les équipements pour configurer la partie matérielle sur TIA Portal.

![](https://raw.githubusercontent.com/ayssarmah/Projet-Festo/main/Images/Configuration%20initiale%20et%20tests%20des%20actionneurs/IMG_1002.jpeg)

Il faut ensuite pouvoir se connecter aux automates. Étant connectés au réseau de la salle, on utilise un outil d'analyse pour repérer les appareils connectés sur le réseau et on relève les adresses MAC qui sont écrites sur chaque périphérique.

![](https://raw.githubusercontent.com/ayssarmah/Projet-Festo/main/Images/Configuration%20initiale%20et%20tests%20des%20actionneurs/IMG_0991.jpeg)

L'adresse MAC étant unique à chaque carte réseau, on fait le lien entre notre adresse MAC et l'IP qui lui est associée sur le réseau.

![](https://github.com/ayssarmah/Projet-Festo/blob/main/Images/Configuration%20initiale%20et%20tests%20des%20actionneurs/Capture%20d'%C3%A9cran%202026-12-08%20151254.png)

Cela permet donc de pouvoir renseigner l'adresse IP sur TIA Portal et ainsi se connecter à l'appareil.
![](https://github.com/ayssarmah/Projet-Festo/blob/main/Images/Configuration%20initiale%20et%20tests%20des%20actionneurs/Capture%20d'%C3%A9cran%202026-12-08%20151554.png)

Si aucune erreur n'apparaît, c'est que la configuration matérielle est correcte. Si on obtient une erreur, plusieurs causes sont possibles. La plus fréquente est une mauvaise référence.

## 4. Interfaces de supervision

Les interfaces sont configurées dans TIA Portal et constituent les supports de commande et de visualisation du système.

Pour configurer le KTP700 Basic sur le réseau, on utilise le même processus que pour les automates.

Pour le Panel PC, on sélectionne 

![alt](https://github.com/ayssarmah/Projet-Festo/blob/main/Images/Configuration%20initiale%20et%20tests%20des%20actionneurs/Capture%20d'%C3%A9cran%202026-12-08%20142536.png)

On ajoute ensuite 

![](https://github.com/ayssarmah/Projet-Festo/blob/main/Images/Configuration%20initiale%20et%20tests%20des%20actionneurs/Capture%20d'%C3%A9cran%202026-12-08%20142928.png)

On assigne comme IP celle de la machine qui va contrôler. Pour la déterminer, on peut faire un IP config.

![](https://github.com/ayssarmah/Projet-Festo/blob/main/Images/Capture%20d'%C3%A9cran%202026-12-08%20143049.png)

## 5. Implémentation des variables

Les tables E/S nous sont fournies dans l'énoncé, il faut simplement les implémenter dans chaque automate.

## 6. Mode manuel et tests des actionneurs

Un premier mode manuel a été développé sur le Panel PC. Cela permet simplement de tester avec une configuration minimale.

![](https://raw.githubusercontent.com/ayssarmah/Projet-Festo/main/Images/Configuration%20initiale%20et%20tests%20des%20actionneurs/IMG_2512.jpeg)

Il permet de commander individuellement les différents actionneurs afin de vérifier leur fonctionnement et de contrôler la bonne réponse de la partie opérative et de s'assurer qu'il n'y a pas d'erreurs dans la table d'E/S. Pour les entrées, on regarde simplement dans la table si leurs valeurs changent.

![](https://github.com/ayssarmah/Projet-Festo/blob/main/Images/Configuration%20initiale%20et%20tests%20des%20actionneurs/Capture%20d'%C3%A9cran%202026-12-08%20151652.png)

Les essais réalisés permettent ainsi de valider une première partie du fonctionnement matériel de l'installation. 