## 1. Présentation

Cette page est consacrée à la configuration réseau des automates. Elle permet ainsi de récupérer les valeurs des entrées d’un automate afin de les communiquer à un autre.

Elle comprend la configuration des deux automates Siemens à l’aide des fonctions de communication S7.

Ainsi, cette configuration constitue une première base permettant de contrôler le fonctionnement de nos automates et de nos actionneurs. Elle permet ensuite de disposer d’une base fonctionnelle sur laquelle poursuivre le développement de l’automatisation.

## 2. Principe

Les actions réalisées sur les différents boutons-poussoirs sont acquises par l’automate S7-1200, tandis que la partie opérative est gérée par l’ET200S CPU. Il est donc essentiel que les informations puissent être échangées entre ces deux automates afin de pouvoir gérer la partie opérative depuis la partie supervision.

Cet échange de données devra être réalisé dans les deux sens, afin de recevoir les informations provenant des boutons-poussoirs et de commander les voyants présents sur le pupitre opérateur.

![](https://github.com/ayssarmah/Projet-Festo/blob/main/Images/Configuration_r%C3%A9seau/Copie%20de%20Profinet.jpeg)

//Configurations ( Horloge et S7 )
//Fonction de communications
//Programme qui mets dans les vars memoire
//Test
