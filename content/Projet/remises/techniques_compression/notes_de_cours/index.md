+++
title = "Notes de cours"
weight = 2
+++

# Techniques de compression

## 1. Introduction

La compression de données consiste à réduire le nombre de bits nécessaires pour stocker ou transmettre une information en éliminant ses redondances. Elle se divise en deux grandes familles aux objectifs opposés:

1. La compression sans perte (lossless)
2. La compression avec perte (lossy)

![comparaison entre la compression lossless / lossy](comparaison_lossless_lossy.png)

La compression sans perte permet de retrouver le fichier d'origine au bit près, alors que la compression avec perte supprime définitivement certains détails peu perceptibles par l'oeil ou l'oreille humaine afin de réduire fortement la taille des fichiers.

Le choix d'un algorithme dépend directement de l'usage visé. On utilise obligatoirement la compression sans perte pour le texte, les archives, les distributions logicielles, les graphiques exigeant une fidélité exacte ou les flux Web de documents (Zip, Gzip, Zstandard, Brotli, PNG, FLAC), car la moindre altération rendrait un fichier inutilisable ou dénaturerait l'original. À l'inverse, la compression avec perte domine la photo (JPEG, WebP, AVIF), la musique en invisible ou inaudible pour économiser beaucoup d'espace et de bande passante.

Pour comprendre comment créer votre propre algorithme de compression simple, quatre notions fondamentales suffisent. Il faut saisir le lien entre redondance et limite théorique de compression (il est impossible de compresser du hasard pur), savoir manipuler les données bit par bit plutôt qu'octet par octet, maîtriser quelques structures de données classiques (tables de fréquences, arbres binaires, files de priorité ou fenêtres glissantes) et savoir concevoir un petit en-tête accompagné d'un marqueur de fin de fichier.

<hr>

## 2. Techniques lossless (sans perte)

### 2.1. Définition



### 2.2. Codage par plage (RLE, Run-Length Encoding)

### 2.3. Méthodes par dictionnaire (LZ77, LZ78, LZW)

### 2.4. Codage entropique (Huffman, codage arithmétique, ANS/FSE)

### 2.5. Les transformations préalables (Delta, BWT)

<hr>
 
## 3. Techniques lossy (avec perte) (moins en détails)

### 3.1. Définition

### 3.2. Les 3 étapes de la compression avec perte

**1. Transformation mathématique**

**2. Quantification**

**3. Compression lossless**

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