## 1. Présentation

L'une des améliorations possibles de notre maquette est l'utilisation de capteurs de couleurs. Néanmoins, leur prix reste élevé, aux environs de 300 €. Pour simuler des contraintes budgétaires importantes, on décide d'utiliser un système alternatif. La meilleure option est l'utilisation d'une caméra : c'est le dispositif qui permet de percevoir les couleurs au meilleur prix. La détection se fera à l'aide d'un Raspberry Pi qui intégrera un programme Python. Cette configuration très basique permet ainsi d'utiliser de très nombreuses technologies.

_L'ensemble de cette partie a été réalisé sans aucun cours._

## 2. Programme Python

Pour commencer, sachant que nous n'avons jamais utilisé ces technologies, nous allons uniquement traiter une image. Nous passerons ensuite à la vidéo. La détection de couleurs reste une opération d'une certaine complexité. Il est donc important de diviser chacun des processus en plusieurs étapes.

<img width="430" height="520" alt="Image initial" src="https://github.com/user-attachments/assets/3c98dd84-76e6-4dd8-9c8e-2d835c43497a" />

Pour réaliser l'ensemble du processus, nous utiliserons [OpenCV](https://fr.wikipedia.org/wiki/OpenCV) (Open Computer Vision), un outil spécialisé dans le traitement d'images en temps réel. Il propose une bibliothèque de très nombreuses fonctions qui nous seront utiles.

### 2.1 Prétraitement de l’image
 
Cette étape est essentielle pour toute la suite du traitement. Nous avons actuellement une image compréhensible par un humain, sur laquelle nous arrivons parfaitement à observer la pièce et à distinguer le fond. Un ordinateur n'a pas ce raisonnement. Grâce aux différents algorithmes, nous allons dissocier le fond de l'élément principal. Ainsi, l'algorithme de détection de formes arrivera à visualiser parfaitement la pièce.

#### 2.1.1 Lecture

OpenCV analyse les images en couleurs sous la forme BGR (Blue, Green, Red). On utilise la fonction `imread`, qui a été conçue pour charger les images, et on enregistre le résultat dans une variable. Ainsi, notre image est maintenant enregistrée dans une matrice qui contient l'ensemble des pixels. Visuellement, l'image originale et l'image stockée en mémoire sont similaires. Mais la façon dont elles sont enregistrées diffère.

Une matrice est un tableau de nombres rangés en lignes et en colonnes. Une matrice de taille $m \times n$ avec $m$ lignes et $n$ colonnes.

Dans notre cas, $n = 3$ pour les trois couleurs, dont les valeurs varient de 0 à 255, et $m$ correspond au nombre de pixels de l'image.

$$
I = \begin{pmatrix}
B_1 & G_1 & R_1 \\
B_2 & G_2 & R_2 \\
\vdots & \vdots & \vdots \\
B_m & G_m & R_m
\end{pmatrix}
$$

Ainsi, on obtient le code suivant. Le -1 correspond au second argument de la fonction, qui détermine comment charger l'image. Dans notre cas, nous ne souhaitons pas la modifier : cela correspond donc à _IMREAD_UNCHANGED = -1_.


```python
image = cv2.imread('.../Metal.JPEG', -1)
```

<img width="335" height="548" alt="Copie de Image initial" src="https://github.com/user-attachments/assets/1c41cb4b-4dba-4e3b-9085-44533e15e171" />

#### 2.1.2 Niveaux de gris

Notre objectif est de séparer la pièce du fond. Ici, les pièces sont en métal gris sur un fond blanc : la couleur n'apporte rien, seule la luminosité les distingue. De plus, la méthode d'Otsu utilisée à l'étape suivante exige une image à un seul canal. Cette méthode présente toutefois une limite : deux couleurs très différentes peuvent donner le même niveau de gris. Si l'objet et le fond ont la même luminosité, mais des couleurs différentes, cette étape fait perdre l'information utile. Il est donc possible que cette méthode ne fonctionne pas lors de sa mise en place sur la maquette.

On utilise la fonction `cvtColor`, qui prend deux arguments : l'image au format BGR, puis le code de conversion `COLOR_BGR2GRAY`. Ce dernier permet d'indiquer que l'on a une image BGR et que l'on souhaite la convertir en un seul canal. On enregistre ensuite le tout dans une variable `gray`.

```python
gray = cv2.cvtColor(image, cv2.COLOR_BGR2GRAY)
```

<img width="345" height="613" alt="Copie de Copie de Image initial" src="https://github.com/user-attachments/assets/afa2db42-8d12-4066-829a-1333442d2ff3" />

#### 2.1.3 Seuillage

Cette étape est essentielle. Grâce à un algorithme, nous allons déterminer, à partir d'un seuil, si un pixel appartient à la pièce ou à l'arrière-plan. Pour déterminer ce seuil, on utilise la méthode d'Otsu. On part de l'image en niveaux de gris, à partir de laquelle on crée un histogramme représentant le nombre de pixels pour chaque niveau de gris. Cela permet d'obtenir une répartition. Grâce à la méthode d'Otsu, on détermine un seuil. Si la valeur de notre pixel est supérieure à celle du seuil, le pixel devient blanc ; dans le cas contraire, il devient noir. Ainsi, on obtient un seuil variable qui dépend de l'image analysée.

L'objectif est que ce seuil se place exactement entre les deux pics (trait rouge). Ainsi, on obtient un seuil correct entre les pixels clairs et les pixels sombres. [On utilise le code suivant pour générer ce graphique.](https://github.com/ayssarmah/Projet-Festo/blob/main/Test/otsu.py)

<img width="640" height="480" alt="Figure_1" src="https://github.com/user-attachments/assets/7cc9f001-0cc9-4f16-893e-7f34890894c6" />

On utilise ainsi la fonction suivante, `threshold`, qui prend plusieurs arguments :

- `gray` - L'image en monochrome
- `0` - Le seuil, on utilise Otsu donc on renseigne 0
- `255` - La couleur des pixels que l'on voudra afficher
- `cv2.THRESH_BINARY` - C'est le mode qui décide de la valeur de sortie par rapport au seuil. Si la valeur du pixels est $pixels > T$, alors elle devient $255$ (blanc) ; inversement, si $pixels < T$, elle devient $0$ (noire).
- `+` - Regroupe les deux fonctions
- `cv2.THRESH_OTSU` - Active le calcul automatique de $T$ avec Otsu

La fonction nous renvoie deux valeurs : `ImageBinaire`, qui correspond à l'image binaire finale en noire et blanc, ainsi que `Seuil`, le seuil qui a été déterminé par Otsu.
```python
Seuil, ImageBinaire = cv2.threshold(gray, 0, 255, cv2.THRESH_BINARY + cv2.THRESH_OTSU)
```

<img width="354" height="500" alt="Copie de Copie de Image initial(2)" src="https://github.com/user-attachments/assets/c971ef6c-4729-4e31-be8c-7b7dbbcb3fd5" />

### 2.2 Contours

#### 2.2.1 Détection des contours

Nous avons maintenant une image binaire où chaque pixel vaut 0 ou 255, mais pour l'ordinateur ce n'est encore qu'un tableau de pixels. Pour pouvoir encadrer la pièce, il faut des coordonnées : l'objectif de cette étape est de passer d'une image à des données exploitables (une aire, un rectangle, un centre).

La fonction `findContours` parcourt l'image binaire et repère les frontières entre les zones blanches et les zones noires. Pour chaque zone blanche, elle renvoie la liste des points $(x, y)$ de son bord, en pixels.

On utilise la fonction `findContours`, qui prend trois arguments :

- `ImageBinaire` - L'image binaire dans laquelle on cherche les formes
- `cv2.RETR_EXTERNAL` - Le mode de récupération des contours : on ne garde que le contour extérieur de chaque forme. Les contours intérieurs (reflets, rayures) sont ignorés.
- `cv2.CHAIN_APPROX_SIMPLE` - La méthode d'approximation : on ne garde que les points utiles. Un côté droit est décrit par 2 points au lieu de plusieurs centaines

La fonction nous renvoie deux valeurs : `contours` qui correspond à l'ensemble des contours détectés, et `hierarchie` la hiérarchie des contours, que nous n'utilisons pas.

```python
contours, hierarchie = cv2.findContours(ImageBinaire, cv2.RETR_LIST, cv2.CHAIN_APPROX_SIMPLE)
```

La variable `contours` est un tuple. C'est un conteneur Python qui range plusieurs valeurs dans un ordre précis et qui ne peut plus être modifié une fois créé. Dans notre cas, on stocke des matrices qui contiennent les informations suivantes :

- $N$ : le nombre de points du contour ;
- $1$ : une dimension imposée par OpenCV, sans utilité pour nous ;
- $2$ : les coordonnées $(x, y)$ d'un point.

#### 2.2.2 Représentation des contours

Les coordonnées des contours de notre pièce sont maintenant obtenues. Néanmoins, elles sont encore enregistrées sous la forme de matrices. Pour les afficher visuellement, on commence par créer une image. Le meilleur moyen de procéder est de créer une matrice de taille identique à celle de l'image initiale. On assigne zéro à l'ensemble des éléments de la matrice, ce qui nous donne une image noire.

- `black_image` - Nom de la variable dans laquelle la matrice est enregistrée

$$
N = \begin{pmatrix}
0 & 0 & 0 \\
0 & 0 & 0 \\
\vdots & \vdots & \vdots \\
0 & 0 & 0
\end{pmatrix}
$$

- `np.zeros_like` - Est decompose avec `np` comme on utilise la bliblotheque _numpy_ ; `zeros` « zéros », donc une matrice remplie de 0 ; `like` « comme », donc à l'image de la matrice donnée en argument.
- `image` - Un exemple de la taille de la matrice

```python
black_image = np.zeros_like(image)
```

Nous avons donc notre matrice vierge et l'ensemble des coordonnées des points qui correspondent au contour. La dernière étape consiste à écrire une nouvelle valeur aux coordonnées des contours. Ainsi, on obtiendrà une représentation du contour.

Les dimensions sont représentées de la manière suivante dans OpenCV :

<img width="348" height="295" alt="Copie de Cospie de Image initial(5)" src="https://github.com/user-attachments/assets/c7a8f852-eb64-424e-bfea-5fe01a94211f" />


- `black_image` - L'image noire créée avec `np.zeros_like`, sur laquelle on dessine
- `contours` - Le tuple de matrices renvoyé par `findContours`, qui contient les contours à dessiner
- `-1` - Un entier qui indique combien de contours on dessine
- `(0, 255, 0)` - Un tuple de 3 valeurs représentant la couleur en BGR ; cela correspond à un trait vert
- `2` - Un entier qui indique l'épaisseur du trait, en pixels

```python
cv2.drawContours(black_image, contours, -1, (0, 255, 0), 2)
```

<img width="471" height="666" alt="Copie de Copie de Image initial(4)" src="https://github.com/user-attachments/assets/7a054217-565e-494c-a8d2-4299cbf06f8b" />

#### 2.2.3 Filtrage du bruit

Néanmoins, l'image comporte du bruit. Cela peut être corrigé à l'aide de calculs d'aire, en spécifiant que l'on souhaite uniquement conserver les aires supérieures à une certaine valeur. Ainsi, on supprime tous les problèmes précédemment détectés.

On détermine un seuil d'aire à 8 000. Cela permet de garder la pièce, dont l'aire est bien plus importante, et de supprimer le bruit.

$$
A = \frac{1}{2}\left|\sum_{i=1}^{N} \left(x_i \, y_{i+1} - x_{i+1} \, y_i\right)\right|
$$

- `SEUIL_AIRE = 5000` - un entier : l'aire minimale d'un contour pour être gardé, en pixels carrés. Un contour plus petit est considéré comme du bruit
- `grands = []` - une liste vide : elle recevra les contours gardés. On crée une nouvelle liste car contours est un tuple, donc non modifiable
- `for c in contours:` - une boucle : elle parcourt les contours un par un, et à chaque tour c désigne un seul contour (une matrice de forme $(N, 1, 2)$ )
- if `cv2.contourArea(c) > SEUIL_AIRE:` - un test : contourArea calcule l'aire du contour c en pixels carrés, et la ligne suivante n'est exécutée que si cette aire dépasse `SEUIL_AIRE`
- `grands.append(c)` - ajoute le contour c à la fin de la liste grands, uniquement s'il a passé le test

```python
SEUIL_AIRE = 8000
grands = []
for c in contours:
    if cv2.contourArea(c) > SEUIL_AIRE:
        grands.append(c)
```


<img width="469" height="352" alt="Image_screenshotwW_20 12 2026" src="https://github.com/user-attachments/assets/85a38f3d-6e9a-4a23-b8dc-148adf5772ff" />

### 2.3 Encadrement des pièces

#### 2.3.1 Détermination des coordonnées

Nous avons précédemment déterminé les coordonnées de l'ensemble des points avec la fonction `findContours`. Cette détection comportait de nombreux bruits, qui ont été supprimés grâce à un filtre. Le résultat de notre détection après filtrage est donc enregistré dans la variable `grands`.

Pour tracer ce rectangle, il nous faut sélectionner les quatre points correspondant aux coins du rectangle. On cherche donc $x_{min}$, $x_{max}$, $y_{min}$ et $y_{max}$.

<img width="571" height="465" alt="Copie de Copie de Copie de ImagedadQS initial(3)" src="https://github.com/user-attachments/assets/8f33ae47-f646-4467-a7ef-e815cd766c37" />

Ainsi, grâce à ces quatre points, on pourra déterminer un rectangle autour de la pièce. Pour effectuer ce tri, on utilise la fonction `boundingRect`, qui récupère les valeurs souhaitées dans la matrice contenue dans la variable `grands`.

- `x, y, w, h` - Les 4 points $x_{min}$, $x_{max}$, $y_{min}$ et $y_{max}$.
- `grands` - La variable dans laquelle on récupère les valeurs pour effectuer le tri.

```python
x, y, w, h = cv2.boundingRect(grands[0])
```

On a donc les coordonnées de tous les points. Il faut maintenant tracer le rectangle.

#### 2.3.2 Traçage du rectangle


On a donc les coordonnées de tous les points. Il faut maintenant tracer le rectangle.Le meilleur moyen est de decomposer en quatre ligne le triangle. Que l'on va dessiner independament. On utiliserà la fonction `line` pour tracer les lignes. 

- `image` - L'image sur laquelle on souhaite dessiner notre ligne
- `(x, y)` - Le point de départ
- `(x + w, y)` - Le point d'arrivée
- `(255, 0, 0)` - La couleur du trait
- `5` - L'épaisseur de notre trait

```python
cv2.line(image, (x, y),         (x + w, y),     (255, 0, 0), 5)  # haut
cv2.line(image, (x + w, y),     (x + w, y + h), (255, 0, 0), 5)  # droite
cv2.line(image, (x + w, y + h), (x, y + h),     (255, 0, 0), 5)  # bas
cv2.line(image, (x, y + h),     (x, y),         (255, 0, 0), 5)  # gauche
```
On obtient ainsi l'image suivante :

<img width="469" height="352" alt="Image_screenshot_21 12 2026" src="https://github.com/user-attachments/assets/61c1dda3-cd68-43e9-98eb-13cdb829ab98" />

<img width="469" height="352" alt="Image_screendqsdshot_21 12 2026" src="https://github.com/user-attachments/assets/6adbad8f-9b83-4aa9-8b73-9c0b7503db29" />

On observe que notre rectangle encadre une petite zone et possède la plus petite aire. Pour corriger cela, on applique un filtre.

#### 2.3.3 Application d'un filtre

On va sélectionner le contour ayant la plus grande aire avant de le donner à la fonction `boundingRect`. Ainsi, on ne gardera que la plus grande partie, qui correspond à la pièce.


- `plus_grand` - la variable qui reçoit le résultat : le contour d'aire maximale
- `max` - la fonction Python qui renvoie le plus grand élément d'une collection
- `grands` - la liste des contours gardés par le filtre, où `max` cherche
- `key=` - l'argument qui indique selon quel critère comparer les éléments
- `cv2.contourArea` - la fonction qui calcule l'aire d'un contour, donnée sans parenthèses : c'est `max` qui l'appelle sur chaque contour

```python
plus_grand = max(grands, key=cv2.contourArea)
x, y, w, h = cv2.boundingRect(plus_grand)
```

<img width="469" height="352" alt="Image_screegfnshot_21 12 2026" src="https://github.com/user-attachments/assets/4eaa9cf2-6a78-4407-8fd9-77302681c889" />


Après cela, on obtient donc un cadre parfait autour de notre pièce.

<img width="451" height="763" alt="Copie de Copie de Copie de Ixsmage initial(1)" src="https://github.com/user-attachments/assets/583623b2-fd30-4a2c-9d36-3925e90ed354" />

### 2.4 Identification de la couleur

Grâce au processus précédent, nous avons maintenant parfaitement identifié la pièce dans notre environnement. Il ne reste plus qu'à déterminer sa couleur.

#### 2.4.1 Le dictionnaire

OpenCV utilise le format de couleur BGR (Blue, Green, Red). Néanmoins, l'inconvénient est qu'il intègre toutes les composantes de l'image. En fonction de la luminosité, la couleur détectée peut être différente. On utilise donc le format HSV (Hue, Saturation, Value), qui permet de décomposer l'image et ainsi d'isoler la couleur des paramètres qui peuvent la perturber, comme la luminosité.

Il est représenté de la manière suivante :

<img width="347" height="347" alt="Triangulo_HSV(1)" src="https://github.com/user-attachments/assets/d9c86a48-1289-4cd2-960e-644efb261b89" />

- **Hue** - Correspond à la teinte de la pièce, et donc à la couleur. C'est ce paramètre qui va nous intéresser pour la détection.

- **Saturation** - correspond à l'intensité de la couleur, c'est-à-dire à son écart avec le gris. Elle varie de 0 à 255 : 0 donne un gris (ou du blanc ou du noir), 255 une couleur pure et vive. Elle permet d'écarter les pixels ternes, dont la teinte n'est pas fiable.

- **Value** - correspond à la luminosité du pixels. Elle varie de 0 à 255 : 0 donne du noire, 255 un pixel à sa luminosité maximale. C'est le seul canal qui change quand l'éclairage varie, ce qui permet de reconnaître une même couleur à l'ombre ou en pleine lumière.

La première étape consiste à créer un dictionnaire dans notre code, qui va correspondre à de très nombreuses couleurs.

On déclare notre dictionnaire `COULEURS`, qui va contenir deux informations : $(H_{max}, S_{max}, V_{max})$ et $(H_{min}, S_{min}, V_{min})$.
C'est la plage d'une couleur, qui est composée de deux tuples d'entiers. Le rouge est une exception : il contient deux plages. La teinte étant représentée par un angle compris entre 0 et 180°, le rouge se trouve donc au début et à la fin de l'échelle.

```python
COULEURS = {
    "rouge":  [((0, 70, 51), (10, 255, 255)), ((170, 70, 51), (180, 255, 255))],
    "orange": [((11, 70, 51), (22, 255, 255))],
    "jaune":  [((23, 70, 51), (33, 255, 255))],
    "vert":   [((34, 70, 51), (85, 255, 255))],
    "bleu":   [((90, 70, 51), (130, 255, 255))],
    "violet": [((131, 70, 51), (169, 255, 255))],
    "noir":   [((0, 0, 0),    (180, 255, 50))],
    "gris":   [((0, 0, 51),   (180, 69, 200))],
    "blanc":  [((0, 0, 201),  (180, 69, 255))],
}

```

#### 2.4.1 La fonction de recherche de couleur

Le programme ne connaît pas la couleur de la pièce. On crée une fonction qui va fonctionner de la manière suivante : elle va analyser l'ensemble des pixels de la zone où la pièce est détectée. Elle va ensuite comparer la couleur de chaque pixel de l'image avec celles de la bibliothèque. Ainsi, la couleur présente dans le plus grand nombre de pixels et correspondant à une couleur contenue dans la bibliothèque sera considérée comme la couleur de notre pièce.

* `def trouver_couleur(image_hsv, masque_piece):` - Définit la fonction en prenant deux paramètres : l'image convertie en espace HSV (`image_hsv`) et le masque noir et blanc de la pièce isolée (`masque_piece`).
* `meilleur_nom, meilleur_nb = "inconnue", 0` - Initialise deux variables pour garder en mémoire la meilleure correspondance trouvée jusqu'ici (aucun nom connu et 0 pixels compté par défaut).
* `for nom, plages in COULEURS.items():` - Parcourt un par un chaque élément du dictionnaire `COULEURS`, en récupérant son nom (ex: `"rouge"`) et sa liste de plages HSV (`plages`).
* `masque = np.zeros_like(masque_piece)` - Crée une image entièrement noire (remplie de zéros) de la même taille que `masque_piece` pour y accumuler les pixels correspondant à la couleur en cours de test.
* `for bas, haut in plages:` - Boucle sur chaque paire de seuils `(bas, haut)` associée à la couleur testée (utile notamment pour le rouge qui possède deux plages distinctes).
* `masque = cv2.bitwise_or(masque, cv2.inRange(image_hsv, np.array(bas), np.array(haut)))` - `cv2.inRange` repère en blanc les pixels de `image_hsv` compris entre `bas` et `haut` (convertis en tableaux NumPy). `cv2.bitwise_or` fusionne ensuite ce résultat avec le `masque` précédent pour additionner les différentes plages d'une même couleur.
* `masque = cv2.bitwise_and(masque, masque_piece)` - Applique un « ET logique » entre le masque de couleur et le masque de la pièce. Seuls les pixels blancs présents dans les deux masques sont conservés : cela permet d'ignorer le fond et de ne tester que l'intérieur de la pièce.
* `nb = cv2.countNonZero(masque)` - Compte le nombre total de pixels non noirs (donc blancs) restants dans `masque`, ce qui donne la quantité de pixels de cette couleur dans la pièce.
* `if nb > meilleur_nb:` - Vérifie si la couleur en cours de test a obtenu plus de pixels que la meilleure couleur enregistrée précédemment.
* `meilleur_nom, meilleur_nb = nom, nb` - Si c'est le cas, met à jour le nom et le score de la couleur gagnante.


```python

def trouver_couleur(image_hsv, masque_piece):
    meilleur_nom, meilleur_nb = "inconnue", 0
    for nom, plages in COULEURS.items():
        masque = np.zeros_like(masque_piece)
        for bas, haut in plages:
            masque = cv2.bitwise_or(masque, cv2.inRange(image_hsv, np.array(bas), np.array(haut)))
        masque = cv2.bitwise_and(masque, masque_piece)     # seulement dans la pièce
        nb = cv2.countNonZero(masque)
        if nb > meilleur_nb:
            meilleur_nom, meilleur_nb = nom, nb
    return meilleur_nom

```

#### 2.4.1 Application

Cette partie du code prépare l'image au format adapté à l'analyse des couleurs, puis isole chaque grande pièce détectée une par une afin de pouvoir appeler la fonction `trouver_couleur` sur chacune d'elles.

* `image_hsv = cv2.cvtColor(image, cv2.COLOR_BGR2HSV)` - Convertit l'image originale de l'espace colorimétrique **BGR** (Bleu, Vert, Rouge) vers l'espace **HSV** (Teinte, Saturation, Valeur), beaucoup plus fiable pour reconnaître des couleurs.
* `for c in grands:` - Parcourt un par un chaque contour `c` contenu dans la liste `grands` (les pièces suffisamment grandes pour être analysées).
* `masque_piece = np.zeros_like(gray)` - Crée une image entièrement noire (remplie de zéros) de la même taille et du même format (1 seul canal) que `gray`. Elle servira de masque vierge pour isoler la pièce en cours.
* `cv2.drawContours(masque_piece, [c], -1, 255, -1)` - Dessine le contour `[c]` sur l'image noire `masque_piece`. Le premier `-1` indique qu'on dessine tout ce qui est dans la liste (ici le seul contour `[c]`), `255` définit la couleur blanche, et le dernier `-1` indique qu'il faut **remplir l'intérieur** du contour.
* `couleur = trouver_couleur(image_hsv, masque_piece)` - Appelle la fonction `trouver_couleur` en lui passant l'image HSV et le masque blanc de la pièce isolée, puis enregistre le nom de la couleur majoritaire retourné dans la variable `couleur`.

```python

image_hsv = cv2.cvtColor(image, cv2.COLOR_BGR2HSV) #Convertie de BGR vers HSV

for c in grands:
    masque_piece = np.zeros_like(gray) 
    cv2.drawContours(masque_piece, [c], -1, 255, -1)       # contour rempli
    couleur = trouver_couleur(image_hsv, masque_piece)

```

#### 2.4.2 Amélioration 

Pour faciliter les tests, on ajoute pour l'utilisateur un choix de la couleur qui va sélectionner le fichier correspondant à chaque couleur.

```python
choix = input("Couleur? ").lower()

if choix == "jaune":
    chemin = "/Jaune.JPEG"
elif choix == "rouge":
    chemin = "/Rouge.JPEG"
elif choix == "violet":
    chemin = "/Violet.JPEG"
elif choix == "gris":
    chemin = "/Metal.JPEG"
elif choix == "noir":
    chemin = "/Noir.JPEG"
elif choix == "bleu":
    chemin = "Bleu.JPEG"
elif choix == "vert":
    chemin = "Vert.JPEG"
else:
    print("Choix invalide !")
    exit()
```


### 2.5 Essaie

#### 2.5.1 Détection des pièces 

Le programme est en theorie parfaitment fonctionnel, on simule de nombreuse couleurs de pieces (Grace a l'inteligence artificel) pour realiser un test, on obtient ainsi les resultat suivant 

<img width="500" height="500" alt="Sans titre" src="https://github.com/user-attachments/assets/a2a48006-3719-4493-b23a-deaed2da472b" />

La piece avec c'est tres nombreuses couleurs est parfaitement analyse sans aucun probleme. 

L'analyse de contours ainsi que la zone de la piece detecte est parfaite. Neamoins une petit ombre situé en bas de la piece est presente, elle restera negligable dans notre cas.

<img width="384" height="288" alt="Contour_screenshot_25 12 2026" src="https://github.com/user-attachments/assets/6e1849c8-a7da-4e9f-81a9-0b9b4e3a3a89" />
<img width="384" height="288" alt="Masque_screenshot_25 12 2026" src="https://github.com/user-attachments/assets/0c7ad8c5-2ef2-45cf-984b-f478c5792f45" />

#### 2.5.2 Répartition colorimétrique en HSV

On réalise des tests pour vérifier la pertinence de la colorimétrique HSV. L'ensemble des tests nous donne la bonne couleur en sortie. Nous intégrons maintenant un test plus poussé.

Ce test permet d'aller au-delà d'un simple résultat en mesurant la marge de confiance du programme pour chaque couleur. Il permet ainsi d'évaluer le niveau de confiance du programme dans l'identification de la couleur de chaque pièce.[Le fichier Excel contenant les données](https://github.com/ayssarmah/Projet-Festo/blob/main/Documents/Test%20de%20r%C3%A9partition%20colorim%C3%A9trique%20HSV.xlsx)

<img width="694" height="520" alt="Test de répartition colorimétrique HSV pdf(2)" src="https://github.com/user-attachments/assets/e7308601-d3fc-46cc-a981-0ab7b868acda" />

#### 2.5.3 Fiabilité du HSV face aux variations d'éclairage

Ce test a été réalisé pour vérifier la fiabilité de la détection HSV face aux variations d'éclairage sur la maquette. Les résultats montrent qu'en dessous de -20 % à -40 % de luminosité, la détection devient instable car les pixels passent sous le seuil du dictionnaire COULEURS et basculent dans la catégorie noir (notamment pour le gris et le violet). À l'inverse, en haute luminosité (de +0 % à +60 %), toutes les couleurs restent parfaitement fiables et stables, bien que le noir diminue légèrement en se rapprochant du gris. [L'utilisation du programme Python suivant pour effectuer le test.](https://github.com/ayssarmah/Projet-Festo/blob/main/Test/HSV%20variations%20d'%C3%A9clairage.py)

<img width="1000" height="550" alt="Figure_1" src="https://github.com/user-attachments/assets/aa93ad4d-90f0-4b8d-ae13-d3075bef5134" />

On obtient des résultats très concluants, avec très peu d'ambiguïtés. L'analyse HSV fonctionne parfaitement. Cette méthode d'analyse sera donc conservée.

#### 2.5.4 Application

On applique notre code à notre maquette, qui présente un environnement complexe.

<img width="500" height="279" alt="Contour_screeqwxnshot_25 12 2026" src="https://github.com/user-attachments/assets/140a83e1-2a5f-41b0-8c33-8c03018076d4" />
<img width="500" height="279" alt="Image_screenshot_25 12 2026" src="https://github.com/user-attachments/assets/cb80bffb-66bb-40a6-9dbe-bdaf581ccd17" />
<img width="500" height="279" alt="Masque_screenssxhot_25 12 2026" src="https://github.com/user-attachments/assets/f6549021-1d23-4e3a-94e7-4a3c1e82f632" />

On obtient des résultats qui ne sont absolument pas exploitables. Il va donc falloir adapter notre code.

Cela est dû à nos seuils : nous analysons l'ensemble de l'image avec seulement deux seuils, alors qu'elle contient bien plus de nuances.

### 2.6 Améliorations du programme

```python
# ============ PARTIE 3 : réglages (AJOUT) ============
# Fenêtres de détection : (X1, Y1, X2, Y2), à placer là où une pièce se pose
FENETRES = {
    "A": (395, 485, 485, 545),
    "B": (552, 480, 645, 525),
}
SEUIL_DIFF = 30          # écart minimal (sur 255) pour qu'un pixel compte comme "changé"
SEUIL_PRESENCE = 0.30    # part minimale de pixels changés pour dire "il y a une pièce"
```

```python
# ============ PARTIE 4 : fonction d'analyse d'une fenêtre (AJOUT) ============
def analyser_fenetre(image, vide, fenetre):
    X1, Y1, X2, Y2 = fenetre
    zone      = image[Y1:Y2, X1:X2]
    zone_vide = vide[Y1:Y2, X1:X2]

    # différence avec la fenêtre vide
    difference = cv2.absdiff(cv2.GaussianBlur(zone, (7, 7), 0),
                             cv2.GaussianBlur(zone_vide, (7, 7), 0))
    gray = cv2.cvtColor(difference, cv2.COLOR_BGR2GRAY)
    _, masque = cv2.threshold(gray, SEUIL_DIFF, 255, cv2.THRESH_BINARY)

    # y a-t-il une pièce ?
    taux = cv2.countNonZero(masque) / masque.size
    if taux < SEUIL_PRESENCE:
        return "aucune pièce", taux

    # si oui, quelle couleur ? (sur les pixels qui ont changé, bords rognés)
    masque = cv2.erode(masque, np.ones((5, 5), np.uint8))
    zone_hsv = cv2.cvtColor(zone, cv2.COLOR_BGR2HSV)
    return trouver_couleur(zone_hsv, masque), taux
```

```python
image = cv2.imread('/home/ayssar/Bureau/Vision/reel3.png', -1)
vide  = cv2.imread('/home/ayssar/Bureau/Vision/zone_vide.png', -1)

# même taille automatiquement (recadrage commun, sans étirer)
h = min(image.shape[0], vide.shape[0])
l = min(image.shape[1], vide.shape[1])
image = image[:h, :l]
vide  = vide[:h, :l]
```

```python
resultat = image.copy()
for nom, fenetre in FENETRES.items():
    couleur, taux = analyser_fenetre(image, vide, fenetre)
    print(f"Fenêtre {nom} : {couleur} ({taux * 100:.0f} % de pixels changés)")

    X1, Y1, X2, Y2 = fenetre
    cv2.rectangle(resultat, (X1, Y1), (X2, Y2), (255, 0, 0), 2)
    cv2.putText(resultat, f"{nom}: {couleur}", (X1, Y1 - 8), cv2.FONT_HERSHEY_SIMPLEX, 0.7, (255, 0, 0), 2)
```

#### 2.6.x Fonction cyclique 

#### 2.6.x Lecture video

### 2.7 Problemaitique polarisation 


## 3 Configuration materiel

### 3.1 Rasberry Pi

#### 3.1.1 Implementation du code

#### 3.1.1 Fonction S7


### 3.2 Camera

## Source
[Tuto OpenCV Python #5- Contours et Détection De forme](https://youtu.be/g2xPdt3lVrw?si=wPPU0bGoBkJb5B1D)

[Tuto OpenCV Python #3- Dessiner (Lignes, Rectangle, Cercle et Texte)](https://youtu.be/VxoeM1ztAOY?si=3n-qxKWPVabdWFya)

[Les tuples](https://courspython.com/tuple.html)

[numpy.zeros_like](https://numpy.org/doc/2.2/reference/generated/numpy.zeros_like.html)

[IMREAD_UNCHANGED = -1](https://docs.opencv.org/4.5.1/d6/d87/imgcodecs_8hpp.html)

[max(..., key=...)](https://docs.python.org/3/builtins/functions.html#max)

[cv2.contourArea)](https://docs.opencv.org/4.13.0/dd/d49/tutorial_py_contour_features.html)