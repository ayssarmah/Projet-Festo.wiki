## 1. Présentation

Cette page est consacrée à la configuration réseau des automates. Elle permet ainsi de récupérer les valeurs des entrées d’un automate afin de les communiquer à un autre.

Elle comprend la configuration des deux automates Siemens à l’aide des fonctions de communication S7.

Ainsi, cette configuration constitue une première base permettant de contrôler le fonctionnement de nos automates et de nos actionneurs. Elle permet ensuite de disposer d’une base fonctionnelle sur laquelle poursuivre le développement de l’automatisation.

## 2. Principe

Les actions réalisées sur les différents boutons-poussoirs sont acquises par l’automate S7-1200, tandis que la partie opérative est gérée par l’ET200S CPU. Il est donc essentiel que les informations puissent être échangées entre ces deux automates afin de pouvoir gérer la partie opérative depuis la partie supervision.

Cet échange de données devra être réalisé dans les deux sens, afin de recevoir les informations provenant des boutons-poussoirs et de commander les voyants présents sur le pupitre opérateur.

![](https://github.com/ayssarmah/Projet-Festo/blob/main/Images/Configuration_r%C3%A9seau/Copie%20de%20Profinet.jpeg)

## 3. Configurations ( Horloge et Liaison S7 )

Dans un premier temps on configure l'horloge elle va permettre de donner la fréquence a la quelle les donnes sont envoyé plus la fréquence est haute plus les informations parviennent rapidement. Une horloge trop lente peut crée différent conflit dans notre cas la variable reste a l'etat logique 1 alors que le bouton est relâche il revient a l'etat logique 0 jusqu’à que le prochain cycle d’acquisition des donnes s’exécute .

![](https://github.com/ayssarmah/Projet-Festo/blob/main/Images/Configuration_r%C3%A9seau/Capture%20d'%C3%A9cran%202026-12-07%20115321.png)

Ensuite on configure une liaison S7 entre les deux automates cela permettra ensuite d'utiliser les fonctions de communications "PUT" et "GET"  

![](https://github.com/ayssarmah/Projet-Festo/blob/main/Images/Configuration_r%C3%A9seau/Capture%20d'%C3%A9cran%202026-12-07%20120514.png)

## 4. Fonction de communications

Pour transmettre les données il faut en premier temps les enregistrer dans des variable mémoire ce n'est pas obligatoire mais pour des questions de praticité cela est fortement recommande.

![](https://github.com/ayssarmah/Projet-Festo/blob/main/Images/Configuration_r%C3%A9seau/Capture%20d'%C3%A9cran%202026-12-07%20122131.png)

Quand les valeur sont enregistre dans les variables on utilise en premiers temps la fonction "PUT" qui va permettre d'envoyer les valeurs des variables vers l'automates de la partie operative.

![](url)

//Test
