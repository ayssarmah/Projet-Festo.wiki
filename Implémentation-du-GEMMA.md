## 1. Présentation

Cette page est consacrée à la configuration du GEMMA sur l'automates de la partie operative. C'est un guide graphique structuré et normalisé, qui permet de décrire les différents états de la machine, ainsi que les possibilités d’évoluer d’un état vers un autre.

Il a été conçue et mise au point par un carrefour de spécialistes réunis à l'ADEPA.

La configuration du GEMMA se fera a en SFC, ainsi depuis ce programme il suffira simplement d'appler les diffrents mode que l'on souhaite a la suite.

## 2. Selection des modes 

<img alt="GEMMA_pages-to-jpg-0001" src="https://github.com/user-attachments/assets/fe389a93-843c-4321-9931-9991591432e0" />

Le GEMMA contient de tres nombreux mode qui sont plus au moins utilise selon les projet sur lequel nous travaillons dans notre cas nous allons selectionne uniquement les plus pertinent pour notre cas

- A6 - Mise en condition initial -> Permet de placer le bras a gauche en haut 
- A1 - Arrêt en état initial -> Attendre pour savoir si l'on souhaite lancer un cycle automatique ou aller en mode manuel
- F1 - Production Normal -> Mode automatique 
- A2 - Arret demande en fin de cycle -> On termine un cycle automatique et on en relance pas un nouveau
- F4 - Mode Manuel, marche dans le desordre -> Tester l'ensemble des actionneurs dans le desordre 
- D1 - Arrêt d’urgence -> Arret de tous les actionneurs 
- A5 - Préparation pour remise en route après défaillance -> S'assurer que les conditions nécessaires au redémarrage sont réunies.

_Les modes F1 et A2 seront regroupés pour des raisons de simplicité._

Ainsi en selectionnant c'est mode on obtient un GEMMA complet pour notre cas les autres modes peuvent etre ajoute neamoins leurs plus value est tres faible pour notre systeme automatise.


On obtient donc le GEMMA suivant : 

<img alt="GEMMA pdf(2)" src="https://github.com/user-attachments/assets/145b9e07-71e8-46a3-b400-f85ff30f9d1f" />




## 3. Implementation  

On implemante donc le GEMMA a notre programme la meilleurs facon de realise cela est d'utilise le langage SFC de [la norme CEI 61131-3](https://fr.wikipedia.org/wiki/CEI_61131-3). 

En premier temps on supprimera tous les programmes contenues dans le "main" et on mets seulement notre GEMMA c'est lui s'occupera de quelle programme appele 

<img alt="image" src="https://github.com/user-attachments/assets/46eb5806-2520-45aa-885b-02a035de885e" />

Chaque etape du SFC corresponds a un mode precedement choisi ainsi on obtient le programme suivant

<img alt="image" src="https://github.com/user-attachments/assets/ae4753a5-618e-4cf8-bd66-25379affc2db" />

Chaque transitions depends a des conditions pour passer d'un etat a un autre pour le mode manuel c'est simplement la position du commutateur mais pour l'arret d'urgence de nombreux parametre rentre en compte 

On utilise que des ou afin que pour n'importe quelle situation d'urgence on puisse rentrer dans le mode D1, tous est en normalement ferme et on a la barriere optique qui a une temporisation de 600ms ce qui dans notre cas est largement suffisant si un le faisceau lumineux est coupe pour atteindre la maquette ainsi cela permet de laisser le temps a l'automate d'allumer le faisceau avant de l'eteindre. L'automate etant tres rapide il allume est analyse que la lumiere est coupe avant que le faisceau ne c'est rellement allume.

<img alt="image" src="https://github.com/user-attachments/assets/0fbd7241-ea89-4975-9e83-2a1adfaf6c42" />

Les programmes sont appeler a l'aide d'un qualifier "N" ainsi il reste uniquement actif le temps que l'etape est active. 

<img alt="image" src="https://github.com/user-attachments/assets/a0ea094a-9d8f-4bf7-b668-d7c4a45c38c4" />


## 4. Conclusion et test

Ainsi le GEMMA nous permet de simplifier la gestion des differents mode utilise dans l'automatisme. 

En realisant les tests tout marche parfaitement et cela est coherent avec la theorie. Les procedures d'urgences ainsi que leurs acquitement fonctionnent parfaitement.