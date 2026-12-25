## 1. Presentation

L'une des ameliorations possible de notre maquette est l'utilisation de capteur de couleurs, neamoins leurs prix reste eleve au environ de 300€ pour simuler des contraintes budgetaire importante, on decide d'utiliser un systeme alternatif, la meilleur option est l'utilisation d'une camera c'est le dispositif qui percoit les couleurs avec le meilleurs prix, et la detection se fera a l'aide d'un Rasberry Pi qui integrera un programme python. Cette configuration tres basique permet ainsi d'utiliser de tres nombreuse technologie. 

_L'ensemble de cette partie a ete realise sans aucun cours_

## 2. Programme Python

Pour commencer sachant que nous avons jamais utiliser c'est technologie nous allons uniquement traiter une image, nous passerons ensuite a la video. La detection de couleurs reste une operation avec une certaine complexite. Il est donc important de diviser en plusieurs etape chacun des processus. 

<img width="430" height="520" alt="Image initial" src="https://github.com/user-attachments/assets/3c98dd84-76e6-4dd8-9c8e-2d835c43497a" />

Pour realiser l'esemble de processus on utilisera, [OpenCV](https://fr.wikipedia.org/wiki/OpenCV) (Open Computer Vision) un outils spécialisée dans le traitement d'images en temps réel. Il propose une bibliotheque de tres nombreuses fonctions qui nous serons utile.

### 2.1 Prétraitement de l’image
 
Cette etape est essentiel tous la suite du traitement en depends, nous avons actuellement une image comprehensible par un humains ou l'on arrive parfaitement a observe la piece et distinguer le fonds, un ordinateur n'as pas ce rainsonnement. Grace au differente alghorithme nous allons dissocie le fonds de l'lement principal ainsi l'alghorithme de detection de forme arrivera parfaitement a visualiser la piéce. 

#### 2.1.1 Lecture

OpenCV analyse les image en couleurs sous la forme BGR (Blue, Green, Red), on utilise la fonction `imread` qui a ete concu pour charger les images initialement et on l'enregistre dans une variable, ainsi notre image et maintenant enregistre dans une matrice qui contient l'ensemble des pixel. Visuellement, l'image originale et l'image stockée en mémoire sont similaires. Mais la facon dont elle sont enregistrer different. 

Une matrice est un tableau de nombres rangés en lignes et en colonnes. Une matrice de taille $m \times n$ avec $m$ lignes et $n$ colonnes.

Dans notre cas $n = 3$ pour les trois couleurs qui ont une valeurs qui varie de 0 a 255, et $m$ au nombres de pixel de l'image.

$$
I = \begin{pmatrix}
B_1 & G_1 & R_1 \\
B_2 & G_2 & R_2 \\
\vdots & \vdots & \vdots \\
B_m & G_m & R_m
\end{pmatrix}
$$

Ainsi on a le code suivant, le -1 corresponds au seconds arguement de la fonction qui determine comment charger l'image dans notre cas on ne souhaite pas la modifier donc cela corresponds donc a _IMREAD_UNCHANGED = -1_


```python
image = cv2.imread('.../Metal.JPEG', -1)
```

<img width="335" height="548" alt="Copie de Image initial" src="https://github.com/user-attachments/assets/1c41cb4b-4dba-4e3b-9085-44533e15e171" />

#### 2.1.2 Niveaux de gris

Notre objectif est de séparer la pièce du fond. Ici, les pièces sont en métal gris sur un fond blanc : la couleur n'apporte rien, seule la luminosité les distingue. De plus, la méthode d'Otsu utilisée à l'étape suivante exige une image à un seul canal. Cette methode presente aussi c'est limite deux couleurs très différentes peuvent donner le même gris. Si l'objet et le fond ont la même luminosité mais des couleurs différentes, cette étape fait perdre l'information utile. Il est ainsi possible que cette methode ne fonctionne pas lors de sa mise en place sur la maquette.

On utilise la fonction cvtColor qui prends deux argument en premier temps l'image au format BGR et le code de conversion `COLOR_BGR2GRAY`. Qui nous permet d'indiquer que l'on a une image BGR et que l'on souahite convertir en un seul canal. Et on enregistre le tous dans une variable `gray`

```python
gray = cv2.cvtColor(image, cv2.COLOR_BGR2GRAY)
```

<img width="345" height="613" alt="Copie de Copie de Image initial" src="https://github.com/user-attachments/assets/afa2db42-8d12-4066-829a-1333442d2ff3" />

#### 2.1.3 Seuillage

C'est etape est essentiel grace a un alghortihme qui va determiner a partir d'un seuil si un pixel appartient a la piece ou a l'arriere plans. Pour determiner ce seuil on utilise la methode d'Otsu; on part de l'image en monochrome avec laquelle on crée un histogramme du niveaux de gris par rapport au nombre de pixel ainsi cela nous permet d'avoir une repartition, grace a Otsu on determine un seuil. Si la valeurs de notre pixel est superieur a celle du seuil le pixel est blanc ou noir et inversement. Ainsi on obtient un seuil variable qui depends de l'image analyse. 

L'objectif est que ce seuille se placent exactement entre deux pics (trait rouge) ainsi on aura un seuil correct entre les pixel claire et sombre.

<img width="640" height="480" alt="Figure_1" src="https://github.com/user-attachments/assets/7cc9f001-0cc9-4f16-893e-7f34890894c6" />

On utilise ainsi la fonction suivante `threshold` qui prends plusieurs arguments

- `gray` - L'image en monochrome
- `0` - Le seuil, on utilise Otsu donc on renseigne 0
- `255` - La couleurs des pixel que l'on voudra afficher
- `cv2.THRESH_BINARY` - C'est le mode il decide de la valeur de sortie par rapport au seuil. Si valeur $pixel > T$ alors $255 (Blanc)$ et inversement $pixel < T$ alors $0 (Noir)$
- `+` - Regroupe les deux fonctions
- `cv2.THRESH_OTSU` - Active le calcul automatique de $T$ avec Otsu

La fonction nous renvoie deux valeurs `ImageBinaire` corresponds a l'image final binaire en noir et blanc, ainsi que `Seuil` le seuil qui a ete determine par Otsu.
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

La variable `contours` est un tuple c'est un conteneur Python qui range plusieurs valeurs dans un ordre précis, et qui ne peut plus être modifié une fois créé. Dans notres cas on stocke des matrices qui contienne les informations suivante 

- $N$ : le nombre de points du contour ;
- $1$ : une dimension imposée par OpenCV, sans utilité pour nous ;
- $2$ : les coordonnées $(x, y)$ d'un point.

#### 2.2.2 Representations des contours

Les coordonnées des contours de notre pieces sont maintenant obtenue neanmoins il encore enregistrer sous la forme de matrice pour les afficher visuelement, on commence par crée une image. Le meilleur moyen de faire cela est crée une matrice de taille identique a celle de l'image initial, on assigne zero pour l'ensemble de la matrice cela nous donne une image noir

- `black_image` - Nom de la variable ou la matrice est enregistre 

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

Nous avons donc notre matrice vierge et l'ensemble des coordonées des points qui correspondent au contour. La derniere etape consiste a ecrire une nouvelle valeurs sur les coordonees des contours. Ainsi on obtiendra une representation du contours.

Les dimensions sont represente de la maniere suivante sur OpenCV :

<img width="348" height="295" alt="Copie de Cospie de Image initial(5)" src="https://github.com/user-attachments/assets/c7a8f852-eb64-424e-bfea-5fe01a94211f" />


- `black_image` - l'image noire créée avec np.zeros_like l'image sur laquelle on dessine
- `contours` - le tuple de matrices de findContours quels contours on dessine
- `-1` - un entier combien on en dessine
- `(0, 255, 0)` - un tuple de 3 valeurs la couleur, en BGR, cela corresponds a des trait vert
- `2` - un entier l'épaisseur du trait, en pixels

```python
cv2.drawContours(black_image, contours, -1, (0, 255, 0), 2)
```

<img width="471" height="666" alt="Copie de Copie de Image initial(4)" src="https://github.com/user-attachments/assets/7a054217-565e-494c-a8d2-4299cbf06f8b" />

#### 2.2.3 Filtrage du bruit

Neamoins l'image comporte des bruits cela peut etre corriger avec des calculs d'aire en specifiant que l'on ne souhaite garder les aires superieur a une certaine valeurs ainsi on supprime tous les probleme precedement detecter 

On determine un seuil d'aire a 8000 cela permet de garder la pieces sont aire est bien plus importante et de supprimer le bruit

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

### 2.3 Encadrement des pieces

#### 2.3.1 Determinations des coordonées

Nous avons precedement determine les coordonees de l'ensemble des points avec la fonction `findContours`, cette detection comportait de nombreux bruit, qui on ete supprime grace a un filtre le resultat de notre detection avec le filtre est donc enregistre dans la variable `grands`.

Pour tracer ce rectangle il nous faut selectionner les points quatre cote du rectangle. On cherche donc $x_{min}$, $x_{max}$, $y_{min}$ et $y_{max}$.

<img width="571" height="465" alt="Copie de Copie de Copie de ImagedadQS initial(3)" src="https://github.com/user-attachments/assets/8f33ae47-f646-4467-a7ef-e815cd766c37" />

Ainsi grace a c'est quatre point on pourra determiner un rectangle autour de la piece. Pour effectuer ce trie on utilise la fonction `boundingRect` qui recupere les valeurs que l'on souahite dans la matrice qui est contenue dans la fonction `grands`.

- `x, y, w, h` - Les 4 points $x_{min}$, $x_{max}$, $y_{min}$ et $y_{max}$.
- `grands` - La variable depuis laquelle on souhaite utiliser les valeurs pour appliquer le trie des valeurs.

```python
x, y, w, h = cv2.boundingRect(grands[0])
```

On a donc les coordonees de tous les points il faut juste tracer le rectangle.

#### 2.3.2 Tracage du rectangle


On a donc les coordonees de tous les points il faut juste tracer le rectangle.Le meilleur moyen est de decomposer en quatre ligne le triangle. Que l'on va dessiner independament. On utilisera la fonction `line` pour tracer les lignes. 

- `image` - Ou l'on souhaite dessiner notre ligne
- `(x, y)` - Le point de depart 
- `(x + w, y)` - Le point d'arriver
- `(255, 0, 0)` - La couleurs du trait
- `5` - L'eppaiseur de notre trait

```python
cv2.line(image, (x, y),         (x + w, y),     (255, 0, 0), 5)  # haut
cv2.line(image, (x + w, y),     (x + w, y + h), (255, 0, 0), 5)  # droite
cv2.line(image, (x + w, y + h), (x, y + h),     (255, 0, 0), 5)  # bas
cv2.line(image, (x, y + h),     (x, y),         (255, 0, 0), 5)  # gauche
```
On obtient ainsi l'image suivante

<img width="469" height="352" alt="Image_screenshot_21 12 2026" src="https://github.com/user-attachments/assets/61c1dda3-cd68-43e9-98eb-13cdb829ab98" />

<img width="469" height="352" alt="Image_screendqsdshot_21 12 2026" src="https://github.com/user-attachments/assets/6adbad8f-9b83-4aa9-8b73-9c0b7503db29" />

On observe que notre rectangle encadre une petit zone et a la plus petit aire du rectangle pour corriger cela on applique un filtre.

#### 2.3.3 Application d'un filtre

On va selectionner la plus grande aire avant de donner a la fonction `boundingRect` ainsi on ne gardera que la plus grande partie qui corresponds a la piece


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


Apres cela on obtient donc un cadre parfait autour de notre piece.

<img width="451" height="763" alt="Copie de Copie de Copie de Ixsmage initial(1)" src="https://github.com/user-attachments/assets/583623b2-fd30-4a2c-9d36-3925e90ed354" />

### 2.4 Idendification de la couleurs

Nous avons maintenant grace au precedent processus parfaitement identifier la piece dans notre environement, il ne reste plus qu'a determine la couleur.

#### 2.4.1 Le dictionnaire

OpenCV utilise le format de couleur BGR (Blue, Green, Red) neamoins l'incoveneint est qu'il integre toute les composante de l'image, en fonction de la luminosite la couleurs detecte peut etre differente, on utilise donc le format HSV (Hue, Saturation, Value) cela permet de decomposer l'image est ainsi d'isoler la couleurs de parametre qui peuvent la perturber comme la luminosite. 

Il est represnete de la maniere suivante : 

<img width="347" height="347" alt="Triangulo_HSV(1)" src="https://github.com/user-attachments/assets/d9c86a48-1289-4cd2-960e-644efb261b89" />

- **Hue** - Corresponds a la teinte de la piece est donc la couleurs c'est ce parametre qui va nous interesse pour la detection

- **Saturation** - correspond à l'intensité de la couleur, c'est-à-dire à son écart avec le gris. Elle varie de 0 à 255 : 0 donne un gris (ou du blanc ou du noir), 255 une couleur pure et vive. Elle permet d'écarter les pixels ternes, dont la teinte n'est pas fiable.

- **Value** - correspond à la luminosité du pixel. Elle varie de 0 à 255 : 0 donne du noir, 255 un pixel à sa luminosité maximale. C'est le seul canal qui change quand l'éclairage varie, ce qui permet de reconnaître une même couleur à l'ombre ou en pleine lumière.

La premiere etape consiste a cree un dictionaire dans notre code qui va corresspondre a de tres nombreuse couleurs.

On declare notre dictionaire `COULEURS` qui va contenir deux informations $(H_{max}, S_{max}, V_{max})$ et $(H_{min}, S_{min}, V_{min})$
C'est la plage de une couleurs qui est compose de 2 tuples d'entier. Le rouge est une exception il contient 2 plages, la teinte etant represente par un angle de 180° le rouge est donc entre le debut et la fin.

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
* `meilleur_nom, meilleur_nb = "inconnue", 0` - Initialise deux variables pour garder en mémoire la meilleure correspondance trouvée jusqu'ici (aucun nom connu et 0 pixel compté par défaut).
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

### 2.5 Essaie avec fonds blanc



## Source
[Tuto OpenCV Python #5- Contours et Détection De forme](https://youtu.be/g2xPdt3lVrw?si=wPPU0bGoBkJb5B1D)

[Tuto OpenCV Python #3- Dessiner (Lignes, Rectangle, Cercle et Texte)](https://youtu.be/VxoeM1ztAOY?si=3n-qxKWPVabdWFya)

[Les tuples](https://courspython.com/tuple.html)

[numpy.zeros_like](https://numpy.org/doc/2.2/reference/generated/numpy.zeros_like.html)

[IMREAD_UNCHANGED = -1](https://docs.opencv.org/4.5.1/d6/d87/imgcodecs_8hpp.html)

[max(..., key=...)](https://docs.python.org/3/builtins/functions.html#max)

[cv2.contourArea)](https://docs.opencv.org/4.13.0/dd/d49/tutorial_py_contour_features.html)

