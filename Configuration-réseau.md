## 1. Présentation

Cette page est consacrée à la configuration réseau des automates. Elle permet ainsi de récupérer les valeurs des entrées d’un automate afin de les transmettre à un autre.

Elle comprend la configuration de deux automates Siemens à l’aide des fonctions de communication S7.

Cette configuration constitue une première base permettant de contrôler le fonctionnement de nos automates et de nos actionneurs. Elle permet ensuite de disposer d’une base fonctionnelle sur laquelle poursuivre le développement de l’automatisation.

Tous les équipements sont reliés à l'aide d'un switch Ethernet industriel Siemens SCALANCE XB005. Celui-ci étant non configurable, il ne sera donc pas pris en compte dans la configuration réseau.

<img width="380" height="500" alt="IMG_1312" src="https://github.com/user-attachments/assets/fc22f843-6482-4f1e-adbf-d78acb6f06c7" />

## 2. Principe

Les actions réalisées sur les différents boutons-poussoirs sont acquises par l’automate S7-1200, tandis que la partie opérative est gérée par l’ET200S CPU. Il est donc essentiel que les informations puissent être échangées entre ces deux automates afin de pouvoir gérer la partie opérative depuis la supervision.

Cet échange de données devra être réalisé dans les deux sens, afin de recevoir les informations provenant des boutons-poussoirs et de commander les voyants présents sur le pupitre opérateur.

![](https://github.com/ayssarmah/Projet-Festo/blob/main/Images/Configuration_r%C3%A9seau/Copie%20de%20Profinet.jpeg)

## 3. Configuration (horloge et liaison S7)

Dans un premier temps, on configure l’horloge. Elle va permettre de définir la fréquence à laquelle les données sont envoyées. Plus la fréquence est élevée, plus les informations parviennent rapidement à l’autre automate.

Une horloge trop lente peut entraîner différents problèmes. Dans notre cas, la variable reste à l’état logique 1 alors que le bouton est relâché. Elle ne revient à l’état logique 0 qu’au prochain cycle d’acquisition des données.

![](https://github.com/ayssarmah/Projet-Festo/blob/main/Images/Configuration_r%C3%A9seau/Capture%20d'%C3%A9cran%202026-12-07%20115321.png)

Ensuite, on configure une liaison S7 entre les deux automates. Cela permettra par la suite d’utiliser les fonctions de communication « PUT » et « GET ».

![](https://github.com/ayssarmah/Projet-Festo/blob/main/Images/Configuration_r%C3%A9seau/Capture%20d'%C3%A9cran%202026-12-07%20120514.png)

## 4. Fonctions de communication

Pour transmettre les données, il faut dans un premier temps les enregistrer dans des variables mémoire. Ce n’est pas obligatoire, mais, pour des raisons de praticité, cela est fortement recommandé.

![](https://github.com/ayssarmah/Projet-Festo/blob/main/Images/Configuration_r%C3%A9seau/Capture%20d'%C3%A9cran%202026-12-07%20122131.png)

Lorsque les valeurs sont enregistrées dans les variables, on utilise dans un premier temps la fonction « PUT », qui va permettre d’envoyer les valeurs des variables vers l’automate de la partie opérative.

![](https://github.com/ayssarmah/Projet-Festo/blob/main/Images/Configuration_r%C3%A9seau/Capture%20d'%C3%A9cran%202026-12-07%20133342.png)

REQ → L’adresse de l’horloge.
ID → L’identifiant de l’automate avec lequel on communique.
ADDR_1 → Les adresses de destination dans lesquelles on souhaite envoyer les données.
SD → Les variables sources contenant les données à envoyer.

On retrouve exactement le fonctionnement inverse avec la fonction « GET », qui va nous permettre de récupérer les données de la partie opérative afin de les transmettre à la partie supervision.

Pour la configurer, on utilise les mêmes paramètres que précédemment pour la fonction « PUT ».

![](https://github.com/ayssarmah/Projet-Festo/blob/main/Images/Configuration_r%C3%A9seau/Capture%20d'%C3%A9cran%202026-12-08%20140516.png)

## 5. Test

En testant les différents boutons de la partie opérative, on constate que le bras se déplace correctement. Les voyants s’allument également lorsque le bras arrive en butée à droite ou à gauche.

On peut donc conclure que la communication entre les deux automates fonctionne correctement et que les échanges de données permettent bien de commander la partie opérative depuis le pupitre opérateur.

![](https://github.com/ayssarmah/Projet-Festo/blob/main/Images/Configuration_r%C3%A9seau/Capture%20d'%C3%A9cran%202026-12-08%20152525.png)

## 6. Amélioration

Notre système fonctionnait parfaitement. Néanmoins, quelques problèmes ont été rencontrés. Notre précédente horloge avait une fréquence de 10 Hz, ce qui nous donnait une actualisation des sorties toutes les 0,1 s. Cette fréquence était beaucoup trop faible dans notre cas. Nous souhaitions donc l’augmenter, mais il s’agissait de la fréquence la plus élevée proposée par défaut par l’automate. Nous avons donc décidé de créer notre propre horloge.

Pour cela, nous allons utiliser le bloc OB30. Ce bloc est exécuté par l’automate de manière cyclique toutes les 20 ms, ce qui nous donne une fréquence de 50 Hz. L’automate S7-1200 peut aller jusqu’à un cycle de 1 ms, ce qui correspond à une fréquence de 1 kHz, largement suffisante pour notre application.

<img width="687" height="521" alt="Capture d&#39;écran 2026-12-08 173949" src="https://github.com/user-attachments/assets/bdf1ee48-3de2-42e6-bc7b-3ef9e6e998de" />

On crée ensuite une variable « Clock_Rapide ». C’est elle qui va alterner entre l’état logique bas et l’état logique haut.

<img width="458" height="17" alt="Capture d&#39;écran 2026-12-08 172314" src="https://github.com/user-attachments/assets/76eb0084-e8c3-4068-baf3-d7eca249985a" />

Pour la faire varier, on inverse sa valeur à chaque front montant.

<img width="1129" height="666" alt="Capture d&#39;écran 2026-12-08 172524" src="https://github.com/user-attachments/assets/cd0bbc41-6a6b-4051-af88-d90e53c12b72" />

Enfin, on remplace la précédente horloge par la nouvelle afin d’augmenter la fréquence d’acquisition des fonctions de communication.

<img width="629" height="635" alt="Capture d&#39;écran 2026-12-08 172604" src="https://github.com/user-attachments/assets/e07cee6b-2e67-4732-83cc-4cf1291ba840" />

Lors des tests, on observe ainsi une réponse immédiate à l’appui sur un bouton-poussoir. Le problème est donc résolu.
