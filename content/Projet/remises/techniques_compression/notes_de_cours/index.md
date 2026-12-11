+++
title = "Notes de cours"
weight = 2
+++

# Techniques de compression

## 1. Introduction

La compression de données consiste à réduire le nombre de bits nécessaires pour stocker ou transmettre une information en éliminant ses redondances. Elle se divise en deux grandes familles aux objectifs opposés:

1. La compression sans perte (lossless)
2. La compression avec perte (lossy)

La compression sans perte permet de retrouver le fichier d'origine au bit près, alors que la compression avec perte supprime définitivement certains détails peu perceptibles par l'oeil ou l'oreille humaine afin de réduire fortement la taille des fichiers.

Le choix d'un algorithme dépend directement de l'usage visé. On utilise obligatoirement la compression sans perte pour le texte, les archives, les distributions logicielles, les graphiques exigeant une fidélité exacte ou les flux Web de documents (Zip, Gzip, Zstandard, Brotli, PNG, FLAC), car la moindre altération rendrait un fichier inutilisable ou dénaturerait l'original. À l'inverse, la compression avec perte domine la photo (JPEG, WebP, AVIF), la musique en invisible ou inaudible pour économiser beaucoup d'espace et de bande passante.

![comparaison entre la compression lossless / lossy](comparaison_lossless_lossy.png)

Pour comprendre comment créer votre propre algorithme de compression simple, quatre notions fondamentales suffisent. Il faut saisir le lien entre redondance et limite théorique de compression (il est impossible de compresser du hasard pur), savoir manipuler les données bit par bit plutôt qu'octet par octet, maîtriser quelques structures de données classiques (tables de fréquences, arbres binaires, files de priorité ou fenêtres glissantes) et savoir concevoir un petit en-tête accompagné d'un marqueur de fin de fichier.

<hr>

## 2. Techniques lossless (sans perte)

### 2.1. Définition
Méthode de codage qui réduit la taille d'un fichier tout en permettant de reconstituer les données d'origine à l'identique, bit par bit, après décompression.
Un message ordonné (suivant des règles) contient de nombreuses répétitions, tandis qu'une suite purement aléatoire ne présente aucune structure exploitable.

> « Perfect compression looks like random noise » - 3Blue1Brown.

Elle s'appuie sur quatre grandes familles de techniques pour exploiter ces régularités sans modifier un seul bit d'information.

### 2.2. Codage par plage (RLE, Run-Length Encoding)
La technique la plus intuitive est le codage par plages, qui remplace les longues suites d'éléments identiques consécutives par une simple paire indiquant la valeur et son nombre de répétitions (par exemple « 15 zéros et 7 uns »). Bien qu'il soit simple à comprendre et implémenter, le RLE reste toutefois inefficace dès que les données ne contiennent pas de séries répétées, mais il excelle sur des graphiques simples ou des icônes comportant de grands aplats uniformes.

![exemple de codage par plage visuel](RLE_string.png)

![exemple de codage par plage visuel](RLE_image.png)

### 2.3. Méthodes par dictionnaire (LZ77, LZ78, LZW)
Les méthodes par dictionnaire évitent quant à elles de réecrire des mots ou des séquences déjà apparus. Dans LZ77 (Lempel-Ziv 1977), l'algorithme garde en mémoire une « fenêtre glissante » des données récentes et remplace toute répétition par un pointeur indiquant la distance à remonter et la longueur du passage à recopier. Dand LZ78 (Lempel-Ziv 1978) et sa variante LZW (Lempel-Ziv-Welch), l'algorithme construit un dictionnaire explicite des séquences rencontrées et n'écrit que leur numéro d'index. Dans les deux cas, le dictionnaire n'a pas besoin d'être transmis dans le fichier compressé, car le décodeur le reconstruit exactement au même rythme pendant la lecture.

**Quelques sites avec des simulations visuelles du LZ77:**
- https://www.mysimulator.uk/algorithms/2d-lz77-compression/
- https://jannikw.github.io/lempel-ziz/#/steps

### 2.4. Codage entropique (Huffman, codage arithmétique, ANS/FSE)

Le codage entropique s'attaque directement à la fréquence des symboles individuels. Le codage de Huffman construit des codes binaires de longueur variable garantis « sans préfixe » (aucun code ne constitue le début d'un autre code, _prefix free_), ce qui évite toute ambiguité à la lecture. Sa limite tient au fait qu'il utilise au minimum 1 bit entier par symbole. Pour dépasser cette contrainte, le codage arithmétique (ou sa variante sur entiers, le _range coding_) représente tout le message par un sous-intervalle numérique entre 0 et 1, atteignant des fractions de bit par symbole proches de la limite théorique. Freiné historiquement par des brevets et une vitesse d'exécution moindre (environ plus de 4x plus lent que Huffman sur des données génériques selon Fabian Giesen), le codage arithmétique laisse aujourd'hui souvent place aux systèmes numériques asymétriques (ANS, et sa variante FSE), conçus par Jarek Duda pour réunir l'efficacité de compression du codage arithmétique et la vitesse de Huffman.

![exemple de l'arbre de Huffman](huffman_encoding.png)


#### Pour une visualisation de de l'entropie H, regardez cette vidéo
>[!info]- How to invent entropy | 3Blue1Brown
> <iframe width="850" height="500" src="https://www.youtube-nocookie.com/embed/l6DKRf-fAAM" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>

### 2.5. Les transformations préalables (Delta, BWT)

Les transformations préalables préparent les données sans encore les rétrécir, afin de les rendre plus faciles à compresser. Le codage différentiel (Delta) stocke uniquement l'écart entre une valeur et la précédente, ce qui est très efficace sur des pixels voisins qui changent peu. La transformée de Burrows-Wheeler (**BWT**), utilisée notamment dans bzip2, réorganise de manière réversible les caractères d'un bloc pour regrouper les lettres identiques côte à côte, préparant un terrain idéal pour un passage ultérieur de RLE.

#### Exemple du codage delta

- Données brutes : [100, 102, 107, 110, 108]
- Delta : Garde la première valeur (100), puis chaque écart avec la précédente (+2, +5, +3, -2) -> [100, 2, 5, 3, -2]

#### Exemple de la transformée de Burrows-Wheeler

![exemple de l'utilisation de la transformée de Burrows-Wheeler](bwt_exemple.png)

<hr>
 
## 3. Techniques lossy (avec perte)

### 3.1. Définition
Méthode de codage qui réduit la taille d'un fichier plus qu'une technique lossless en sacrifiant certaines informations jugées peu perceptibles ou secondaires. produisant une approximation du fichier original après décompression.

### 3.2. Les 3 étapes de la compression avec perte
Cette méthode n'est pas utilisée pour du texte, mais plutôt pour des images, vidéos ou de l'audio, où nous pouvons nous permettre de perdre certaines données invisibles ou presque à l'oeil humain. Pour ce faire, il faut passer par quelques étapes supplémentaires par rapport à la compression lossless :

1. **Transformation mathématique**

D'abord, une transformation mathématique (comme la DCT en image ou la MDCT en audio) convertit les valeurs brutes en fréquences : d'un côté les grandes tendances lentes (aplats de couleur, sons graves stables), de l'autre les détails fins et rapides (bruit, contours net, harmoniques aigues).

![exemple de DCT](DCT_exemple.png)

>[!tip]- Exemple avec matrice du DCT
![exemple d'un output de DCT](DCT_exemple2.png)

2. **Quantification**

Ensuite, on divise l'amplitude des hautes fréquences par de grands nombres et on arrondit à l'entier le plus proche, ce qui transforme beaucoup de détails mineux en zéros.

>[!info]- Vidéo qui explique la quantification visuellement (partie JPEG)
><iframe width="850" height="500" src="https://www.youtube.com/embed/9uqG8qsrdQo?start=435" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>

3. **Compression lossless**

Enfin, cette suite remplie de zéros est compactée proprement par un aglorithme sans perte (RLE et Huffman).

<hr>

## 4. Dans quoi est-ce utilisé ?

### 4.1. Fichiers généraux

### 4.2. Images

### 4.3. Audio

### 4.4. Vidéo

<hr>

## Sources

- [La compression de fichier, c'est simple, en fait | overfl0w](https://youtu.be/Z4sYZrKuL_E)
- [Jusqu’où je peux compresser cette image ? (ft. le PDG de VLC et Théorus) | madroz](https://youtu.be/9uqG8qsrdQo)
- [Playlist : Compression is Intelligence | 3Blue1Brown](https://youtube.com/playlist?list=PLQjjvQ4fxJo8)
- [An In-Depth Exploration of Data Compression Algorithms | Medium](https://medium.com/@rajat01221/an-in-depth-exploration-of-data-compression-algorithms-c409ec43f1e5)
- [Data Compression Explained | Matt Mahoney](https://mattmahoney.net/dc/dce.html)
- [The ryg blog](https://fgiesen.wordpress.com/2014/02/02/rans-notes/)