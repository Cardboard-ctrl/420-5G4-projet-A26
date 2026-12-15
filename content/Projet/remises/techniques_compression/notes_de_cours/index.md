+++
title = "Notes de cours"
weight = 2
+++

# Techniques de compression

## 1. Introduction

La compression de données consiste à réduire le nombre de bits nécessaires pour stocker ou transmettre une information en éliminant ses redondances (ex: utiliser ZIP pour compresser des fichiers à remettre pour un cours). Elle se divise en deux grandes familles aux objectifs opposés:

1. La compression sans perte (lossless)
2. La compression avec perte (lossy)

La compression sans perte permet de retrouver le fichier d'origine exactement comme il était, alors que la compression avec perte supprime définitivement certains détails peu perceptibles par l'oeil ou l'oreille humaine afin de réduire fortement la taille des fichiers.

Le choix d'un algorithme dépend directement de l'usage visé. On utilise obligatoirement la compression sans perte pour le texte, les archives, les distributions logicielles, les graphiques exigeant une fidélité exacte ou les flux Web de documents (Zip, Gzip, Zstandard, Brotli, PNG, FLAC), car la moindre altération rendrait un fichier inutilisable ou dénaturerait l'original. À l'inverse, la compression avec perte domine la photo (JPEG, WebP, AVIF), la musique en invisible ou inaudible pour économiser beaucoup d'espace et de bande passante.

![comparaison entre la compression lossless / lossy](comparaison_lossless_lossy.png)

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
- https://jannikw.github.io/lempel-ziv/#/steps

### 2.4. Codage entropique (Huffman, codage arithmétique, ANS/FSE)

Le codage entropique s'attaque directement à la fréquence des symboles individuels. Le codage de Huffman construit des codes binaires de longueur variable garantis « sans préfixe » (aucun code ne constitue le début d'un autre code, _prefix free_), ce qui évite toute ambiguité à la lecture. Sa limite tient au fait qu'il utilise au minimum 1 bit entier par symbole. Pour dépasser cette contrainte, le codage arithmétique (ou sa variante sur entiers, le _range coding_) représente tout le message par un sous-intervalle numérique entre 0 et 1, atteignant des fractions de bit par symbole proches de la limite théorique. Freiné historiquement par des brevets et une vitesse d'exécution moindre (environ plus de 4x plus lent que Huffman sur des données génériques selon Fabian Giesen), le codage arithmétique laisse aujourd'hui souvent place aux systèmes numériques asymétriques (ANS, et sa variante FSE), conçus par Jarek Duda pour réunir l'efficacité de compression du codage arithmétique et la vitesse de Huffman.

![exemple de l'arbre de Huffman](huffman_encoding.png)


#### Pour une visualisation de l'entropie H, regardez cette vidéo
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

Ensuite, on divise l'amplitude des hautes fréquences par de grands nombres et on arrondit à l'entier le plus proche, ce qui transforme beaucoup de détails mineurs en zéros.

>[!info]- Vidéo qui explique la quantification visuellement (partie JPEG)
><iframe width="850" height="500" src="https://www.youtube.com/embed/9uqG8qsrdQo?start=435" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>

3. **Compression lossless**

Enfin, cette suite remplie de zéros est compactée proprement par un aglorithme sans perte (RLE et Huffman).

<hr>

## 4. Dans quoi est-ce utilisé ?

Dans la pratique, les logiciels combinent plusieurs techniques de base pour trouver le meilleur équilibre entre taille du fichier, vitesse de traitement et qualité perçue.

### 4.1. Fichiers généraux

Le format le plus courant reste **DEFLATE** (normalisé en 1996 via la RFC 1951), qui associe une variante de LZ77 (avec une fenêtre maximale de 32 Ko) et un codage de Huffman. C'est le moteur interne des archives .zip, de .gz (Gzip) et des images .png.

Pour répondre aux exigences modernes du Web et des serveurs, deux successeurs se sont imposés : **Brotli** (développé par Google) et **Zstandard** ou zstd (créé par Yann Collet chez Meta et normalisé en 2021 sous la RFC 8878. Brotli combine LZ77, Huffman, une modélisation contextuelle et un dictionnaire statique, ce qui le rend particulièrement efficace sur les fichiers Web statiques. Zstandard associe LZ77, Huffman et FSE (une variante d'ANS pour les longueurs et décalages), et permet en plus d'entraîner des dictionnaires personnalisés très performants sur de petits fichiers répétitifs comme des journaux système.

### 4.2. Images

![comparaison entre JPEG et PNG](jpeg_vs_png.png)

Le format **PNG** (sans perte) convient aux captures d'écran, aux diagrammes, au texte ou aux logos nécessitant des contours nets et une transparence alpha. Avant d'appliquer DEFLATE, PNG applique des filtres prédictifs sur les pixels voisins pour accroître les régularités compressibles. Pour des icônes ou des schémas géométriques. le format texte SVG reste souvent préférable, car il décrit des commandes de dessin redimensionnables sans perte de qualité plutôt qu'une grille de pixels.

Le format **JPEG** (avec perte) est conçu pour les photographies aux dégradés continus. Il convertit d'abord les couleurs RGB en luminance (Y, luminosité) et chrominance (Cb et Cr, couleur), puis réduit généralement de moitié la résolution horizontale et verticale de la couleur, économisant jusqu'à 50% des données brutes car l'oeil humain est bien moins sensible aux fins détails de couleur qu'aux variations de luminosité. L'image est ensuite découpée en blocs de 8x8 pixels soumis à la DCT et à la quantification. Contrairement à une idée reçue, même réglé à « 100% », un JPEG standard reste une compression avec perte. À qualité trop basse, des carrés de 8x8 pixels (blocking) et des bandes dans les dégradés deviennent visibles.

Les format modernes **WebP** et **AVIF** gèrent à la fois la compression avec et sans perte, la transparence et l'animation. D'après la documentation MDN citant un comparatif indépendant (CTRL Blog) sur un même ensemble de JPEG, AVIF réduit médianement la taille d'environ 50% contre environ 30% pour WebP à qualité visuelle comparable. En contrepartie. AVIF ne prend pas en charge l'affichage progressif et demande souvent un format de repli via la balise HTML \<picture> pour assurer la compatibilité avec tous les navigateurs.

### 4.3. Audio

Une minute d'audio en qualité CD stéréo non compressée (44,1 kHz, 16 bits, 2 canaux) représente un débit de 1 411 kbit/s, soit environ 10 Mo par minute (et envrion 16 Mo/min en studio 24 bits à 44.1 kHz). Pour archiver sans dégradation, FLAC (ou ALAC chez Apple) réduit la taille d'environ 50% par rapport au WAV tout en restituant un signal strictement identique bit pour bit.

Pour le streaming, MP3, AAC et Opus utilisent des modèles psychoacoustiques : ils retirent les sons sous le seuil d'audition, les fréquences faibles masquées par un son fort voisin (masquage fréquentiel) et les micro-détails cachés juste avant ou après une percussion ou attaque sonore (masquage temporel). Bien que MP3 reste lisible sur presque tous les appareils anciens (environ 1 Mo/min à 128 kbit/s), il est dépassé par AAC (défaut d'Apple Music et de Youtube) et surtout par Opus (standardisé en 2012, utilisé par Youtube Music et WebRTC), qui combine deux modes optimisés respectivement pour la musique et la parole. Selon les contenus musicaux et les comparatifs d'écoute, la transparence perceptive est généralement atteinte autour de 128 à 200 kbit/s en Opus, contre environ 220 à 256 kbit/s en AAC et 250 à 320 kbit/s en MP3.

![représentation visuelle de la compression audio](compression_audio.png)

### 4.4. Vidéo

La vidéo ajoute à la compression spatiale (pour une image) une compression temporelle entre images successives grâce à la prédiction de mouvement. Un flux vidéo alterne des I-frames (images clés complètes, indispensables pour démarrer la lecture ou naviguer dans la barre temporelle), des P-frames (qui ne décrivent que les différences par rapport à une image précédente) et des B-frames (qui s'appuient à la fois sur des images passées et futures pour maximiser le gain de place).

![représentation visuelle de la compression vidéo](compression_video.png)

Bien que H.264 (AVC) reste le codec le plus universellement compatible. les codecs plus récents comme H.265 (HEVC) et AV1 (libre de redevances) abaissent nettement le débit requis, surtout en haute définition et en 4K.

<hr>

## 5. Connaissances nécessaires pour la création d'un algorithme RLE

Pour créer un encodeur et un décodeur RLE (Run-Length Encoding) simple et fonctionnel, les arbres de Huffman, les dictionnaires et etc. ne sont pas nécessaires. Il suffit de connaître les 4 notions suivantes :

### 5.1. Limites théoriques et cas d'usage du RLE

- **Redondances et efficacité** : Le RLE réduit la taille d'un fichier uniquement lorsque des symboles identiques se répètent de façon consécutives (par exemple "AAAAABBB" -> "5A3B").

```cpp
// "AAAAABBB" (8 octets) -> 5,'A', 3,'B' (4 octets)
std::vector<uint8_t> repetitif = {5, 'A', 3, 'B'};
```

- **Limite fondamentale** : Aucun algorithme sans perte ne peut compresser tout les fichiers. Avec un RLE simple, une chaîne sans répétitions (comme "ABCDEF") peut doubler de taille si chaque caractère est encodé avec un compteur ("1A1B1C1D1E1F").

```cpp
// "ABCDEF" (6 octets) -> 1,'A', 1,'B', 1,'C', 1,'D', 1,'E', 1,'F' (12 octets)
std::vector<uint8_t> sans_repetition = {1, 'A', 1, 'B', 1, 'C', 1, 'D', 1, 'E', 1, 'F'};
```

- **Pas de gain en recompression** : Appliquer RLE une seconde fois sur un fichier déjà encodé en RLE n'apporte aucun gain et augment généralement la taille finale.

### 5.2. Manipulation d'octets et limites de compteur

- **Alignement sur l'octet** : Contrairement au codage de Huffman qui produit des codes de longueurs variables, RLE s'implémente naturellement avec des octets entiers (par exemple, un octet pour le compeut et un octet pour la valeur -> "1A").

```cpp
uint8_t compteur = 1; // 8 bits (1 octet)
uint8_t valeur   = static_cast<uint8_t>('A'); // 8 bits (1 octet)
sortie.push_back(compteur);
sortie.push_back(valeur);
```

- **Capacité du compteur** : Un compteur stocké sur un octet non signé (8 bits) peut représenter des valeurs de 1 à 255 (ou de 0 à 254 selon la méthode choisie). Il faut donc découper les répétitions plus longues en plusieurs segments.

```cpp
constexpr uint8_t MAX_COMPTEUR = 255;

if (octet == symbole_courant && compteur < MAX_COMPTEUR) {
    ++compteur; // Max 255
} else {
    sortie.push_back(compteur);
    sortie.push_back(symbole_courant);
    symbole_courant = octet;
    compteur = 1;
}
```

- **Variante avec un octet d'échappement (ou marqueur)** : Pour éviter qu'un RLE simple n'agrandisse les zones sans répétition, ou peut utiliser un octet marqueur ou un indicateur de bloc brut (suite copiée telle quelle) versus bloc répété.

### 5.3. Variables d'état et logique de parcours

- **État minimal en mémoire** : L'algorithme n,exige ni table de fréquences, ni files de priorité, ni fenêtre glissante. Il suffit de suivre le symbole courant, son compteur consécutif et la valeur maximale autorisée pour ce compteur.

- **Parcours séquentiel** : L'encodeur lit l'entrée du début à la fin, incrémente le compteur tant que l'octet suivant est identique au symbole courant (et que la limite de compteur n'est pas atteinte), puis émet la pare (compteur, symbole) dès qu'un octet difféerent apparaît ou que la limite est atteinte.

```cpp
for (size_t i = 1; i < donnees.size(); ++i) {
    if (donnees[i] == symbole_courant && compteur < MAX_COMPTEUR) {
        ++compteur;
    } else {
        sortie.push_back(compteur);
        sortie.push_back(symbole_courant);
        symbole_courant = donnees[i];
        compteur = 1;
    }
}
sortie.push_back(compteur);
sortie.push_back(symbole_courant);
```

- **Décodage symétrique** : Le décodeur lit chaque paire (compteur, symbole) et écrit "compteur" x "symbole" dans le fichier de sortie.

```cpp
for (size_t i = 0; i < compresse.size(); i += 2) {
    uint8_t compteur = compresse[i];
    uint8_t symbole  = compresse[i + 1];
    sortie.insert(sortie.end(), compteur, symbole);
}
```

### 5.4 Format du fichier et fin de flux (EOF)

- **Structure du flux** : un format minimal consiste en une suite de paires (compteur, octet) (ou de triplets si un marqueur est utilisé). Un en-tête optionnel peut indiquer la taille originale des données ou la version du format.

- **Gestion de la fin de fichier** : Comme le RLE fonctionne sur des octets complets, il n'y a pas de bourrage de bits résiduels à gérer en fin de flux. Le décodeur s'arrête naturellement à la fin du fichier compressé (EOF), ou dès qu'il a restitué le nombre exact d'octets attendus si la taille d'origine est enregistrée en en-tête.

```cpp
// Arrêt à la fin du flux d'octets (EOF), sans bourrage de bits
while (i + 1 < compresse.size()) {
    uint8_t compteur = compresse[i];
    uint8_t symbole  = compresse[i + 1];
    sortie.insert(sortie.end(), compteur, symbole);
    i += 2;
}
```

<hr>

## Sources

- [La compression de fichier, c'est simple, en fait | overfl0w](https://youtu.be/Z4sYZrKuL_E)
- [Jusqu’où je peux compresser cette image ? (ft. le PDG de VLC et Théorus) | madroz](https://youtu.be/9uqG8qsrdQo)
- [Playlist : Compression is Intelligence | 3Blue1Brown](https://youtube.com/playlist?list=PLQjjvQ4fxJo8)
- [An In-Depth Exploration of Data Compression Algorithms | Medium](https://medium.com/@rajat01221/an-in-depth-exploration-of-data-compression-algorithms-c409ec43f1e5)
- [Data Compression Explained | Matt Mahoney](https://mattmahoney.net/dc/dce.html)
- [The ryg blog](https://fgiesen.wordpress.com/2014/02/02/rans-notes/)
- [The Difference Between LZ77 and LZ78](https://hooninedev.com/en/240701)
- [zstd](https://en.wikipedia.org/wiki/Zstd)
- [Guide des types et formats de fichiers d'images](https://developer.mozilla.org/fr/docs/Web/Media/Guides/Formats/Image_types)
- [Understanding Audio Codecs: MP3 vs FLAC vs AAC](https://www.convertfiles.com/blog/audio-codecs-mp3-vs-flac-vs-aac)