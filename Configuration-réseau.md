## 1. Présentation

Cette page est consacrée à la configuration réseau des automates. Elle permet ainsi de récupérer les valeurs des entrées d’un automate afin de les communiquer à un autre.

Elle comprend la configuration des deux automates Siemens à l’aide des fonctions de communication S7.

Cette configuration constitue une première base permettant de contrôler le fonctionnement de nos automates et de nos actionneurs. Elle permet ensuite de disposer d’une base fonctionnelle sur laquelle poursuivre le développement de l’automatisation.

## 2. Principe

Les actions réalisées sur les différents boutons-poussoirs sont acquises par l’automate S7-1200, tandis que la partie opérative est gérée par l’ET200S CPU. Il est donc essentiel que les informations puissent être échangées entre ces deux automates afin de pouvoir gérer la partie opérative depuis la partie supervision.

Cet échange de données devra être réalisé dans les deux sens, afin de recevoir les informations provenant des boutons-poussoirs et de commander les voyants présents sur le pupitre opérateur.

![](https://github.com/ayssarmah/Projet-Festo/blob/main/Images/Configuration_r%C3%A9seau/Copie%20de%20Profinet.jpeg)

## 3. Configurations (horloge et liaison S7)

Dans un premier temps, on configure l’horloge. Elle va permettre de définir la fréquence à laquelle les données sont envoyées. Plus la fréquence est élevée, plus les informations parviennent rapidement à l’autre automate.

Une horloge trop lente peut créer différents conflits. Dans notre cas, la variable reste à l’état logique 1 alors que le bouton est relâché. Elle ne revient à l’état logique 0 qu’au prochain cycle d’acquisition des données.

![](https://github.com/ayssarmah/Projet-Festo/blob/main/Images/Configuration_r%C3%A9seau/Capture%20d'%C3%A9cran%202026-12-07%20115321.png)


Ensuite, on configure une liaison S7 entre les deux automates. Cela permettra par la suite d’utiliser les fonctions de communication « PUT » et « GET ».

![](https://github.com/ayssarmah/Projet-Festo/blob/main/Images/Configuration_r%C3%A9seau/Capture%20d'%C3%A9cran%202026-12-07%20120514.png)

## 4. Fonctions de communication

Pour transmettre les données, il faut dans un premier temps les enregistrer dans des variables mémoire. Ce n’est pas obligatoire, mais pour des questions de praticité, cela est fortement recommandé.

![](https://github.com/ayssarmah/Projet-Festo/blob/main/Images/Configuration_r%C3%A9seau/Capture%20d'%C3%A9cran%202026-12-07%20122131.png)

Lorsque les valeurs sont enregistrées dans les variables, on utilise dans un premier temps la fonction « PUT », qui va permettre d’envoyer les valeurs des variables vers l’automate de la partie opérative.

![](https://github.com/ayssarmah/Projet-Festo/blob/main/Images/Configuration_r%C3%A9seau/Capture%20d'%C3%A9cran%202026-12-07%20133342.png)

REQ → L’adresse de l’horloge.
ID → L’identifiant de l’automate avec lequel on communique.
ADDR_1 → Les adresses de destination dans lesquelles on souhaite envoyer les données.
SD → Les variables sources contenant les données à envoyer.

On retrouve exactement le fonctionnement inverse avec la fonction « GET », qui va nous permettre de récupérer les données de la partie opérative pour pouvoir les transmettre à la partie supervision.

Pour la configurer, on utilise les mêmes paramètres que précédemment pour la fonction « PUT ».

![](https://github.com/ayssarmah/Projet-Festo/blob/main/Images/Configuration_r%C3%A9seau/Capture%20d'%C3%A9cran%202026-12-08%20140516.png)

## 5. Test

En testant les différents boutons de la partie opérative, on constate que le bras se déplace correctement. Les voyants s’allument également lorsque le bras arrive en butée à droite ou à gauche.

On peut donc conclure que la communication entre les deux automates fonctionne correctement et que les échanges de données permettent bien de commander la partie opérative depuis le pupitre opérateur.

![](https://github.com/ayssarmah/Projet-Festo/blob/main/Images/Configuration_r%C3%A9seau/Capture%20d'%C3%A9cran%202026-12-08%20152525.png)
