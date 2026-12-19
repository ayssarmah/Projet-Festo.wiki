# Ejecteur magasin

## 1. Identification du problème

Lors des essais de fonctionnement des actionneurs, un dysfonctionnement a été constaté sur le vérin de l’éjection des pièces du magasin.

<img alt="image" src="https://github.com/user-attachments/assets/ca21a607-e278-46eb-805f-f085ee289e50" />

## 2. Diagnostic

### 2.1 Vérification de la commande automate

La première étape consiste à vérifier l’activation de la sortie automate associée au vérin.

Lors de la commande, la sortie correspondante passe bien à l’état logique 1 sur la carte de sorties.

Résultat : la commande est correctement générée par l’automate.

<img width="441" height="299" alt="image" src="https://github.com/user-attachments/assets/89d09b63-dc7a-4249-a52d-eb58c16ce4d3" />

### 2.2 Vérification de la transmission électrique

La vérification est ensuite effectuée directement au niveau de l’électrovanne.

La LED de signalisation de celle-ci s’allume lors de l’activation de la commande.

La transmission du signal électrique entre l’automate et l’électrovanne est donc assurée. Une erreur d’adressage de la sortie peut ainsi être écartée.

Résultat : le signal de commande arrive correctement jusqu’à l’électrovanne.

<img width="299" height="441" alt="image" src="https://github.com/user-attachments/assets/cd2c4a46-7408-42e8-a818-d9032a509f55" />

### 2.3 Vérification du vérin pneumatique

Le vérin étant commandé par une électrovanne bistable, il est possible de modifier manuellement sa position à l’aide de la commande prévue sur l’électrovanne.

<img width="299" height="441" alt="image" src="https://github.com/user-attachments/assets/143fe35d-a750-4431-bcb5-18552acf2299" />

Cet essai permet de vérifier le fonctionnement mécanique et pneumatique du vérin indépendamment de la commande électrique.

Lors de la manipulation :

Le vérin sort sans difficulté, aucun blocage et aucun bruit de fuite d’air n’est détecté
Résultat : le vérin fonctionne correctement lors de la commande manuelle.

<img width="696" height="552" alt="Capture d&#39;écran 2026-12-08 180031" src="https://github.com/user-attachments/assets/9d063679-9573-45c9-8d10-ff3207fda782" />


## 3. Identification de la défaillance

Les différents contrôles permettent de constater que :

La sortie automate fonctionne.
Le signal électrique arrive jusqu’à l’électrovanne.
Le vérin effectue correctement sa course lors d’une commande manuelle.
Le dysfonctionnement est donc localisé au niveau de l’électrovanne. Son mécanisme interne est suspecté d’être défectueux.

![](https://github.com/ayssarmah/Projet-Festo/blob/main/Images/Maintenance/Copie%20de%20Profinet.jpeg)


# Magasin piece

## 1. Identification du problème

Lors des essais les pieces contenue dans le magasin avait tendance a se retourner cela est du a la forme initial du magasin qui est rectangulaire et tres large par raport a la taille des pieces.

<img width="432" height="576" alt="image" src="https://github.com/user-attachments/assets/c8a4e630-6614-4855-98d6-eb8c0b04cf5f" />


## 2. Conception

On concoit donc un magasin circulaire qui permettra au piece de descendre sans se retourner, pour cela on prends differente mesure des pieces pour connaitre le diametre du tube, il est essentiel un espace entre les mesure et la largeur final ce qui permettra au piece de parfaitement glisser.

<img width="959" height="540" alt="image(2)" src="https://github.com/user-attachments/assets/6093ff51-4223-464d-86d3-87fc59a3881e" />
 
On optimiste ensuite l'utilisation de la matiere a en retirant certaine partie sur les bords on obtient ainsi ce modele final

<img width="959" height="540" alt="image" src="https://github.com/user-attachments/assets/9c7c11be-862b-4994-927d-858ae9789cb0" />

On obtient un modele qui reponds parfaitment a notre cahier des charges ainsi qu'une optimisation de la matiere 

## 3. Premiere Impression 3D

On obtient une premiere version neamoins une problematique lors de l'impression avec les suports qui sont responsable de maintenir des surface on fait echoue l'impression a moitie on obtient quand meme une premiere version qui permet de s'assurer de nos mesures et d'ameliorer notre piece 

<img width="521" height="569" alt="image" src="https://github.com/user-attachments/assets/5249ba5c-2bd8-44ae-a11b-a0ada630b187" />

<img width="377" height="573" alt="image" src="https://github.com/user-attachments/assets/292e5828-72d1-421f-b560-d5201549749f" />

## 3. Essaie et piste d'amelioration 

En essayant cette premiere version les pieces glisses parfaitement, neamoins un autre probleme survient plusieurs pieces sont ejecter en meme temps

<img width="315" height="420" alt="image" src="https://github.com/user-attachments/assets/d9a3492f-fc25-44a0-955c-930326f2739c" />

On ajoute allonge donc la piece de quelque centimetre, juste assez pour bloquer la piece du dessus mais pour laisser passer la piece du magasin.

On supprimera les cotes sans matiere, leurs but initial etait l'economie de matiere mais l'utilisation des support et obligatoire. Ainsi le remplisage de c'est zone devient interessant.

## 3. Ajout des ameliorations

//Ajouter les ameliorations cite precedements sur solids works

## 4. Seconde impression 3D

//Image durant et resultat

## 5. Test final

# Piece en acier 

## Presentation 

Notre projet dispose initialement de deux type de pieces en plastique, de couleurs differente
<img alt="Ajouter un titre(1)" src="https://github.com/user-attachments/assets/a95618c1-a7bc-4124-9c49-29c7c5e3ea0f" />

Une amelioration consiste a utiliser des capteur pour la detection des materiaux comme des capteurs inductif pour les mateiaux metalique ainsi on pourra proposer un mode de trie en fonction de la matiere et bien d'autre option. On aura donc besoin de crée des piece metalique. 

## Conception 

Pour cela on mesure les pieces en plastique a l'aide d'un pied a coulisse pour avoir des pieces de la meme dimension cela nous permet ainsi de determiner la taille parfaite pour le transite sur la maquette.

Different matériaux s'offre a nous, le choix a ete fait sur l'acier, le poids n'etant pas une contrainte c'est le meilleur matériaux pour la detection avec notre capteur.

//Photo de mesure avec pieds a coulisse 

Dans un seconds temps on fourni un schema avec les tailles afin de permetrre leurs creations par les techniciens.

//Schema des pieces 

On rajoute un chanfrein pour faciliter le deplacement des pieces ainsi que pour eviter des degats sur la maquette.

On obtient ainsi les pieces suivante 

<img width="1749" height="1237" alt="Ajouter un titre(3)" src="https://github.com/user-attachments/assets/2020e5b7-6dc2-44cd-a7f7-91db928a034e" />

## Essaie

Avec un mode automatique on mets en place les pieces en metal dans le magasin et on lance un cycle, les pieces sont bien traite elle ne restent bloque a aucun endroit et leurs poids important ne gene en rien leurs manipulations.

//Photo triple piece avec les pieces en metal


# Ajout des capteur 

# Pupitre operateur
