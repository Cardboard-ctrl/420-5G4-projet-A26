+++
title = "Atelier"
weight = 3
+++

# Créer un algorithme de compression RLE

## Objectif d’atelier

L’objectif de cet atelier est d’apprendre à :
- créer un projet C++ dans un environnement reproductible (Docker + Dev Containers),
- compiler et exécuter un programme de compression **RLE (Run-Length Encoding)** simple,
- comprendre le fonctionnement de la compression sans perte basée sur les répétitions consécutives,
- modifier et compléter le code pour gérer les limites de compteur, les fichiers binaires et les cas où RLE devient inefficace.

À la fin de l’atelier, une version corrigée du projet d’exercices sera fournie.

<hr>

## Scénario pédagogique

Pour cet atelier, on va utiliser un dépôt GitHub contenant la base du projet.
Le but n’est pas de réécrire toute l’application, mais de comprendre :
1. comment l’encodeur compte les octets identiques consécutifs ;
2. comment le décodeur reconstruit le flux d’origine à partir de paires `(compteur, octet)` ;
3. comment lire et écrire des fichiers binaires en C++ et gérer les cas limites (`255`, suites sans répétitions, fin de fichier).

Vous allez donc :
- forker le dépôt pour pouvoir le modifier librement,
- utiliser un conteneur Docker pour garantir que tout fonctionne,
- compiler et exécuter le programme de test,
- effectuer des exercices guidés.

<hr>

## Étape 1 : Récupération du projet GitHub

Pour commencer, faites un fork de l'atelier de départ :

**https://github.com/Cardboard-ctrl/rle_compression**

Cela vous permet d’avoir votre propre copie modifiable.

<hr>

## Étape 2 : Installation et configuration (Docker + VS Code)

Nous allons utiliser **Dev Containers** afin d’avoir un environnement Linux complet avec `g++` et `cmake` sans rien installer sur votre machine hôte.

### 2.1 Ouvrir le dossier dans un conteneur

Dans VS Code :
1. Appuyez sur `CTRL + P` sur Linux
2. Tapez : `Dev Containers: Open Folder in Container`

![alt text](devcontainers.png)

3. VS Code va construire l’image Docker automatiquement.

Vous pouvez aussi utiliser **« Rebuild and Reopen in Container »** si le conteneur existe déjà.

### Dockerfile utilisé

Le projet utilise le `Dockerfile` suivant :
```dockerfile
FROM ubuntu:22.04

# Installer les outils de compilation C++
RUN apt-get update && apt-get install -y \
    build-essential \
    cmake \
    git \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /workspace

# Copier les fichiers du projet
COPY . .

# Compiler le projet
RUN cmake -B build -S . && cmake --build build
```

Ce `Dockerfile` installe toutes les dépendances nécessaires : `g++`, `make`, `cmake` et `git`.

<hr>

## Étape 3 : Compilation du projet

Une fois dans le Dev Container, exécutez les commandes suivantes :
```bash
cd /workspace

cmake -B build -S .

cmake --build build

./build/rle_tool
```

Si tout fonctionne, le programme exécute les tests de base et affiche l’aide d’utilisation :
```text
Tests unitaires RLE : OK
Usage : ./build/rle_tool <c|d> <entree> <sortie>
...
```

<hr>

## Exercices

### Exercice 1 : Implémenter l’encodeur et le décodeur RLE en mémoire

#### Exécution
Toutes les fonctionnalités de cet exercice doivent être implémentées dans `src/rle.cpp`.
Après compilation, vous pouvez lancer les tests avec :
```bash
cmake --build build && ./build/rle_tool
```

#### Objectif
Compléter l’encodage et le décodage RLE sur un vecteur d’octets (`std::vector<uint8_t>`) en respectant la limite d’un compteur sur `8 bits` (`1` à `255`).

#### Contexte initial
Le squelette de `src/rle.cpp` contient la structure des fonctions, mais la boucle d’encodage et la validation du flux compressé sont incomplètes.

#### Tâches à réaliser

##### A. Encodage avec plafond à `MAX_COMPTEUR` (`255`)
Dans `rle_encoder()`, complétez la logique qui incrémente `compteur` ou émet la paire `(compteur, symbole_courant)` :
```cpp
constexpr uint8_t MAX_COMPTEUR = 255;

std::vector<uint8_t> rle_encoder(const std::vector<uint8_t>& donnees) {
    std::vector<uint8_t> sortie;
    if (donnees.empty()) {
        return sortie;
    }

    uint8_t symbole_courant = donnees[0];
    uint8_t compteur = 1;

    for (size_t i = 1; i < donnees.size(); ++i) {
        // À compléter : vérifier si l'octet est identique et si compteur < MAX_COMPTEUR
        if (/* votre condition ici */) {
            ++compteur;
        } else {
            sortie.push_back(compteur);
            sortie.push_back(symbole_courant);
            symbole_courant = donnees[i];
            compteur = 1;
        }
    }

    // À compléter : écrire la dernière paire en fin de flux
    return sortie;
}
```

##### B. Décodage symétrique et vérification de la taille
Dans `rle_decoder()`, vérifiez que le flux contient un nombre pair d’octets et reconstruisez les données :
```cpp
std::vector<uint8_t> rle_decoder(const std::vector<uint8_t>& compresse) {
    // À compléter : lever std::invalid_argument si compresse.size() est impair
    if (/* votre condition ici */) {
        throw std::invalid_argument("Flux RLE invalide : nombre d'octets impair.");
    }

    std::vector<uint8_t> sortie;
    for (size_t i = 0; i < compresse.size(); i += 2) {
        uint8_t compteur = compresse[i];
        uint8_t symbole = compresse[i + 1];
        // À compléter : insérer 'compteur' fois 'symbole' dans 'sortie'
    }
    return sortie;
}
```

<hr>

### Exercice 2 : Compresser et décompresser un vrai fichier binaire

#### Exécution
Toutes les fonctionnalités de cet exercice doivent être implémentées dans `src/main.cpp`.

#### Objectif
Transformer le programme de test en un outil en ligne de commande capable de lire un fichier d’entrée, appliquer RLE et écrire un fichier de sortie.

#### Tâches à réaliser

##### 1. Lecture et écriture en mode binaire
Complétez `lire_fichier()` et `ecrire_fichier()` avec `std::ios::binary` :
```cpp
std::vector<uint8_t> lire_fichier(const std::string& chemin) {
    std::ifstream fichier(chemin, std::ios::binary | std::ios::ate);
    if (!fichier) {
        throw std::runtime_error("Impossible d'ouvrir le fichier en lecture : " + chemin);
    }

    std::streamsize taille = fichier.tellg();
    fichier.seekg(0, std::ios::beg);

    std::vector<uint8_t> donnees(static_cast<size_t>(taille));
    // À compléter : lire 'taille' octets dans donnees.data()
    return donnees;
}
```

##### 2. Gestion des arguments en ligne de commande
Dans `main(int argc, char* argv[])`, gérez les modes `c` (compresser) et `d` (décompresser) :
```cpp
std::string mode = argv[1];
std::string entree = argv[2];
std::string sortie = argv[3];

auto octets = lire_fichier(entree);
std::vector<uint8_t> resultat;

// À compléter : appeler rle_encoder si mode == "c" ou rle_decoder si mode == "d"
```

##### 3. Mesurer l’effet « gonflement » et la recompression
Testez votre outil sur :
1. un fichier contenant de longues suites répétitives (ex. `300` octets `'A'`) ;
2. un fichier sans répétitions (ex. `"ABCDEFGH"`) ;
3. un fichier déjà compressé en RLE (`passe 2`) pour observer l’absence de gain.

<hr>

## Récapitulatif des commandes importantes

| Action | Commande | Description |
| :--- | :--- | :--- |
| Compilation | `cmake --build build` | Recompile après modifications |
| Exécution | `./build/rle_tool` | Lance les tests ou l'outil CLI |
| Nettoyage | `rm -rf build && mkdir build` | Recommence la compilation à zéro |
| Débogage | `cmake -B build -S . -DCMAKE_BUILD_TYPE=Debug` | Compile avec symboles de débogage |

## Corrigé
https://github.com/Cardboard-ctrl/rle_compression/tree/exercices_corrige