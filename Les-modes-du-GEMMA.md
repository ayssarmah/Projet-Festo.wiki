# Mode Manuel

## 1. Présentation

Pour tester les différents actionneurs dans le désordre, on utilise le mode manuel qui correspond au F4 du GEMMA. 

## 2. Programmation

Pour configurer cela, on utilise simplement des boutons-poussoirs. Leur avantage : quand le bouton est relâché, les actions sont arrêtées.

Pour configurer cela, le meilleur moyen est l'utilisation du Ladder : un booléen est à l'état logique 1, ce qui active la bobine et la sortie est à l'état logique 1.

<img width="484" height="182" alt="image" src="https://github.com/user-attachments/assets/3e96a8a8-c86d-40c9-ad16-57a17950054a" />

On utilise un OU cela permet que si l'un des boutons est appuyé, ou les deux, la sortie est à 1. Cela est concrètement expliqué par la table de vérité.

<img width="137" height="225" alt="image" src="https://github.com/user-attachments/assets/2a0d6f4a-666c-4bc0-a2e8-494eac101a8b" />

On peut donc ainsi utiliser toutes les interfaces simultanément.


## 2. Securite secondaire

Les securite secondaire evite l'usure de la partie operative, lorsque que notre bras est tous a gauche on rends impossible l'action de deplacement vers la gauche. Pour cela on ajoute a notre programme ladder l'impossibilite d'activer la bobine si le capteur est a l'etat logique haut.

<img alt="image" src="https://github.com/user-attachments/assets/91ee2010-b018-46ad-ba2b-97374130fbeb" />

Ainsi avec ce type de dispositif on protege le materiel de notre partie operative.

# Arrêt d’urgence 
# Préparation pour remise en route après défaillance
# Mise en condition initial
# Arrêt en état initial

