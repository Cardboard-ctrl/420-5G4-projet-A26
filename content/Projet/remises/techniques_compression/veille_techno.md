+++
title = "Veille technologique"
weight = 1
+++

## 1. Premier prompt LLM utilisé

> [!info] Prompt
> Explique, en termes simples, les différents types de compression, leur usage et quelles connaissances sont nécessaires pour comprendre comment créer un simple algorithme de compression.

<hr>

## 2. Réponse du modèle (Gemini Deep Research)

Voici la réponse générée par Gemini :

>[!info] Réponse
>**Comprendre la compression de données et créer un premier algorithme simple est un projet très accessible qui repose sur quelques concepts d'informatique et de théorie de l'information. Voici un aperçu structuré des grands points essentiels.**
>
>**1. Les deux grands types de compression et leurs usages**
>
>a. **Compression sans perte (lossless)**
>
>Elle élimine les redondances pour réduire la taille d'un fichier tout en permettant de le reconstruire à l'identique, au bit près.
>
>* **Techniques clés :** codage par plages (RLE), dictionnaires glissants ou explicites (LZ77, LZW) et codage entropique (Huffman, codage arithmétique, ANS/FSE).
>* **Usages :** texte, code, archives, transfert Web et médias exigeant une fidélité exacte (ZIP, Gzip, Brotli, Zstandard, PNG, FLAC).
>
>b. **Compression avec perte (lossy)**
>
>Elle supprime définitivement les détails peu perceptibles par l'œil ou l'oreille humaine afin d'obtenir des fichiers beaucoup plus légers.
>
>* **Techniques clés :** transformations en fréquences (DCT, MDCT), sous-échantillonnage des couleurs, modèles psychoacoustiques et quantification.
>* **Usages :** photographies (JPEG, WebP, AVIF), musique en streaming (MP3, AAC, Opus) et vidéo (H.264, H.265, AV1).
>
>**2. Connaissances nécessaires pour créer un algorithme simple**
>
>a. **Bases de la théorie de l'information**
>
>Comprendre la notion de redondance, de probabilité des symboles et d'entropie (taille minimale théorique pour représenter une donnée). Connaître l'argument du dénombrement : aucun algorithme sans perte ne peut compresser des données purement aléatoires ou déjà compressées sans risquer d'en allonger d'autres.
>
>b. **Manipulation binaire et flux de bits**
>
>Savoir lire et écrire bit par bit (bitstream) à l'aide d'opérateurs binaires (décalages et masques), car les fichiers sont stockés par octets de 8 bits alors que les codes compressés ont des longueurs variables.
>
>c. **Algorithmique et structures de données**
>
>Tableaux de fréquences ou tables de hachage pour compter les symboles ou indexer des motifs. Arbres binaires et files de priorité (min-heap) pour générer des codes sans préfixe (comme dans Huffman). Fenêtre glissante (tampon circulaire) pour repérer des séquences répétées dans les données récentes (comme dans LZ77).
>
>d. **Formatage d'un fichier compressé**
>
>Concevoir un en-tête permettant au décodeur de reconstruire la table ou l'arbre de décodage. Gérer les bits de bourrage (padding) du dernier octet grâce à un symbole de fin de fichier (PSEUDO_EOF) ou à un compteur de bits.
>
>**3. Étapes pour créer un compresseur simple**
>
>a. **Analyse / Modélisation**
>
>Parcourir le fichier pour compter la fréquence de chaque octet ou détecter les séquences répétées.
>
>b. **Construction du modèle**
>
>Bâtir l'arbre de Huffman ou remplir le dictionnaire / la fenêtre glissante.
>
>c. **Encodage**
>
>Écrire l'en-tête dans le fichier de sortie, puis remplacer chaque donnée par son code binaire court ou sa référence (longueur, distance), et terminer par le marqueur de fin.
>
>d. **Décompression**
>
>Relire l'en-tête pour reconstituer l'arbre ou le dictionnaire à l'identique, puis décoder le flux binaire bit par bit jusqu'à la fin.
>
>**4. Exemple simplifié**
>
>Compresser un fichier texte avec Huffman en Python ou en C : compter combien de fois apparaît chaque caractère, ajouter un marqueur fictif PSEUDO_EOF, construire l'arbre binaire en fusionnant les symboles les plus rares, écrire la table des fréquences en en-tête, puis écrire la suite de 0 et de 1 correspondante octet par octet.
>
>**5. Ressources et outils utiles**
>
>a. **Ressources pédagogiques**
>
>*Data Compression Explained* de Matt Mahoney, les supports de cours *algs4* de Princeton et la bibliothèque éducative Python *Stanford Compression Library*.
>
>b. **Bibliothèques de référence (pour aller plus loin)**
>
>zlib (DEFLATE), zstd (Zstandard) et brotli.
>
>**6. Conclusion**
>
>Créer un premier compresseur sans perte (comme RLE, Huffman ou un LZ77 basique) demande surtout de savoir manipuler des bits et quelques structures de données classiques (arbres, files de priorité, tables de fréquences), avant de combiner ces briques comme le font les formats modernes.

{{% expand title="**Sources utilisées par le modèle**"%}}
- Data Compression Explained - Matt Mahoney, https://mattmahoney.net/dc/dce.html
- 5.5 data compression - Algorithms, https://algs4.cs.princeton.edu/lectures/keynote/55DataCompression.pdf
- How to Convert Photos to JPG/JPEG: Understanding the Format, https://www.capture.hk/en/blog/analogue-media-1/photos-to-jpg-jpeg-486
- Comparison of lossy encoding reconstruction (Wav vs FLAC vs MP3, https://www.reddit.com/r/audiophile/comments/14xetq2/comparison_of_lossy_encoding_reconstruction_wav/
- Understanding Audio Codecs: MP3 vs FLAC vs AAC - ConvertFiles, https://www.convertfiles.com/blog/audio-codecs-mp3-vs-flac-vs-aac
- Image file type and format guide - Media - MDN Web Docs - Mozilla, https://developer.mozilla.org/en-US/docs/Web/Media/Guides/Formats/Image_types
- Lossy Codecs in Mastering: What Streaming Does to Your Audio, https://matlefflerschulman.com/mastering-articles/lossy-codecs-in-mastering-what-streaming-actually-does-to-your-audio
- Understanding Compression Methods: From Arithmetic Coding to, https://itnext.io/understanding-compression-methods-df970a9133c9
- Video codecs explained: H.264, H.265, VP9 and AV1 without, https://miguelacm.es/en/blog/codecs-video-h264-av1
- Stanford CS 106B: Huffman Encoding, https://web.stanford.edu/class/archive/cs/cs106b/cs106b.1176/assnFiles/assign6/huffman-spec.html
- Understanding Huffman Coding: An Efficient Compression Algorithm, https://itsfuad.medium.com/understanding-huffman-coding-an-efficient-compression-algorithm-1f0b6c2df88e
- Data Compression Techniques Overview | PDF | Code - Scribd, https://www.scribd.com/document/635131794/3a
- Data compression, https://matradomski.com/posts/data_compression/
- Data Compression Explained (2012) - Hacker News, https://news.ycombinator.com/item?id=48562662
- LZ77 vs LZ78: Sliding Window, Explicit Dictionary, DEFLATE - 훈지, https://hooninedev.com/en/240701
- Lossless Data Compression via Discrete Latent Transformers and, https://arxiv.org/html/2602.12146v1
- LZ77 and LZ78 Compression - Matt George, https://itsmattgeorge.com/blog/lz77-and-lz78-compression
- Lempel-Ziv Coding | ECExplain, https://ecexplain.in/digital-communication/lempel-ziv-coding-dc
- Data Compression - Algorithms, 4th Edition, https://algs4.cs.princeton.edu/55compression/index.php
- New standards for a faster and more private Internet - Cloudflare Blog, https://blog.cloudflare.com/new-standards/
- Asymmetric numeral systems: entropy coding combining speed of, https://arxiv.org/abs/1311.2540
- Zstd - Wikipedia, https://en.wikipedia.org/wiki/Zstd
- Compression Algorithms Compared: Codecs, Ratios, Tradeoffs, https://cheatsheets.davidveksler.com/compression-algorithms.html
- JPEG - Wikipedia, https://en.wikipedia.org/wiki/JPEG
- Audio Compression Explained: Codecs, Bitrate & Psychoacoustics, https://gotool.app/articles/audio-compression-explained
- Image Compression: Lossy vs. Lossless, DCT & Quantization, https://www.toolonic.com/image-compression
- Comparative Analysis of Modern Formats of Lossy Audio Compression, https://ceur-ws.org/Vol-2654/paper25.pdf
- Toward Joint Image Generation and Compression using ... - arXiv, https://arxiv.org/pdf/1901.07838
- JPEG Optimization Algorithms Review - Fyodor Serzhenko, https://fastcompression.medium.com/jpeg-optimization-algorithms-review-eb2dc1a2e154
- Data compression algorithms explained: lossless and lossy, https://computese.com/revolutionary-data-compression-algorithm/
- RFC 8878: Zstandard Compression and the 'application/zstd' Media, https://www.rfc-editor.org/info/rfc8878/
- Brotli vs. Zstandard (Zstd): A Practical Compression Comparison, https://www.mironsoft.de/en/blog/performance-brotli-vs-zstd-compression-compared
- zstd Decompresses at One Speed - Vivian Voss, https://vivianvoss.net/blog/zstd-one-speed
- I'm a maintainer of zstd, so I'm biased. Brotli dominates HTTP compr, https://news.ycombinator.com/item?id=19678985
- Multimedia: Images - Learn web development | MDN, https://developer.mozilla.org/en-US/docs/Learn_web_development/Extensions/Performance/Multimedia
- 画像ファイルの種類と形式ガイド - ウェブメディア技術 | MDN, https://developer.mozilla.org/ja/docs/Web/Media/Guides/Formats/Image_types
- 图像文件类型与格式指南 - MDN Web Docs, https://developer.mozilla.org/zh-CN/docs/Web/Media/Guides/Formats/Image_types
- Jpegli vs MozJPEG: Which JPEG Encoder to Use in 2026 - Mochify, https://mochify.app/guides/jpeg-in-2026-jpegli
- Guide des types et formats de fichiers d'images - MDN Web Docs, https://developer.mozilla.org/fr/docs/Web/Media/Guides/Formats/Image_types
- Video compression picture types - Wikipedia, https://en.wikipedia.org/wiki/Video_compression_picture_types
- H.264 vs H.265 vs AV1: Comparing Modern Video Codecs, https://www.abhik.ai/articles/h264-vs-h265-vs-av1
- The AV2 Video Standard Has Released (Final v1.0 Specification), https://www.reddit.com/r/linux/comments/1tspqvu/the_av2_video_standard_has_released_final_v10/
- A Comprehensive Review of Software and Hardware Energy ... - arXiv, https://arxiv.org/html/2402.09001v1
- Resources - Data Compression, https://stanforddatacompressionclass.github.io/notes/resources.html
- Principles of Embedded Computing System Design - ReferenceGlobe, https://referenceglobe.com/CollegeLibrary/library_books/20180226061001computers-as-components-principles-of-embedded-computing-system-design-2nd-edition-wayne-wolf-elsevier-2008-%5Bbookspar.com%5D.pdf
- Implementation and Comparison of Parallel LZ77 and LZ78 Algorithms, https://www.cs.cmu.edu/~fuyaoz/courses/15418/report.pdf
- Huffman Howto, https://www.cs.utexas.edu/~scottm/cs314/javacode/A10_Huffman/HuffmanHowTo

{{% /expand %}}

<hr>

## 3. Analyse critique de la réponse

L'IA arrive à énumérer les différentes techniques de compression mais n'explique pas leur fonctionnement. Gemini à donné la définition des deux grands types de compression (lossless et lossy) et leurs usage (texte, photo, etc.) ainsi qu'une liste des connaissances nécessaires pour créer un algorithme de compression simple et les étapes générales pour le faire. Les sources trouvées par l'IA ne sont pas tous réputables ou vérifiables (je ne parle pas japonais) et beaucoup ne sont pas nécessaires.

Une recherche manuelle de documentation officielle, comparé à celle effectuée par l'IA, est moins rapide, mais permet d'avoir des sources plus reconnues et à jour.

Afin de posséder de meilleurs connaissances sur le sujet, il faudrait effectuer plus de recherches (on pourrait tout de même utiliser l'IA pour trouver des sources, mais il faudrait vérifier leur réputation) pour avoir des connaissances plus approfondies. Par exemple, les vidéos youtube données plus bas vont un peu plus profondément dans la théorie de certaines techniques et donnent plusieurs exemples qui sont mieux que la réponse du modèle.

### Source pivot : [Data Compression Explained | Matt Mahoney](https://mattmahoney.net/dc/dce.html)

Cette source fournie pas Gemini reprend la synthèse de l'IA en grande partie, mais pas entièrement, car sa dernière mise à jour était en avril 2013. Elle ne contient donc pas les éléments plus récents comme certains nouveaux algorithmes.

<hr>

## 4. Sources retenues pour les notes de cours

### [La compression de fichier, c'est simple, en fait | overfl0w](https://youtu.be/Z4sYZrKuL_E)
Vulgarisation claire des grands principes de compression de fichiers (redondance, codage, sans perte vs avec perte) pour poser des bases rapides et concrètes.

### [Jusqu’où je peux compresser cette image ? (ft. le PDG de VLC et Théorus) | madroz](https://youtu.be/9uqG8qsrdQo)
Approche visuelle et pratique sur la compression d'image et les codecs (DCT, VMAF, brevets, temps d'encodage, compatibilité) à travers des tests concrets et des échanges avec des experts.

### [Playlist : Compression is Intelligence | 3Blue1Brown](https://youtube.com/playlist?list=PLQjjvQ4fxJo8)
Série très visuelle sur la théorie de l'information de Shannon, l'entropie, les codes préfixes et le lien entre compression, prédiction et apprentissage automatique.

### [An In-Depth Exploration of Data Compression Algorithms | Medium](https://medium.com/@rajat01221/an-in-depth-exploration-of-data-compression-algorithms-c409ec43f1e5)
Vue d'ensemble structurée des principaux algorithmes de compression pour comparer leurs approches et leurs cas d'usage.

### [Data Compression Explained (Matt Mahoney)](https://mattmahoney.net/dc/dce.html)
Référence technique détaillée sur les algorithmes de compression, la modélisation prédictive et le lien entre compression et intelligence.

<hr>

## 5. Article : Understanding Compression Methods

**Lien :** <strong>https://itnext.io/understanding-compression-methods-df970a9133c9</strong>

Cet article sur ITNEXT explique les grands principes et méthodes de compression de données avec des illustrations permettant de mieux suivre. C'est un court article d'environ six minutes de lecture qui explique en grandes lignes certaines techniques de compression de données utilisées aujourd'hui. 

Importance pour mon projet :
Cet article est pertinent pour mon projet, car il montre que les techniques de compression sont toujours un sujet de discussion (article publié août 2024) 

<hr>

## 6. Sources réseaux sociaux / YouTube

>[!info]- Jusqu'où je peux compresser cette image ? | madroz
><iframe width="850" height="500" src="https://www.youtube-nocookie.com/embed/9uqG8qsrdQo" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>

Dans cette vidéo, on comprend une partie importante des mécanismes derrière la compression d'image et des codecs avec des explications visuelles qui aident à la compréhension. La vidéo passe par des tests concrets, des comparaisons visuelles et des discussions avec des experts comme Stéphane, Fabrice Bellard et Jean-Baptiste Kempf. La vidéo est à moitié sérieuse avec quelques blagues. Ce que j’ai trouvé intéressant, c’est que les explications étaient faciles à comprendre même sur des notions comme la luminance, les blocs, les métriques de qualité ou les codecs neuronaux.

>[!info]- How to invent entropy | 3Blue1Brown
> <iframe width="850" height="500" src="https://www.youtube-nocookie.com/embed/l6DKRf-fAAM" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>

Cette vidéo est la première d'une trilogie s'appelant Compression is Intelligence de 3Blue1Brown. Tout comme la vidéo de madroz, tout est expliqué visuellement mais avec un côté plus mathématique (plusieurs formules que je dois admettre ne pas comprendre très bien). Toutefois, elle reste une bonne vidéo pour expliquer la théorie de la compression et l'entropie H. Cette vidéo aborde la théorie de Claude Shannon (il y a un maximum absolu à la compression sans perdre d'information) et le code préfixe (ou codage de Huffman). J'ai bien aimé les graphiques utilisés pour expliquer comment chaque choix de bit découpe l'espace des possibilités, ce qui donnait place à un arbre allant des plus probables possibilités aux moins probables.

<hr>

## 7. Synthèse

Cette veille technologique m'a permis de mieux comprendre les aspects théoriques et techniques liés aux différentes techniques de compression. Les ressources consultées (articles, vidéos) m'ont permis d'en savoir un peu plus sur la compression. Les vidéos youtube sélectionnées sont récentes (moins d'un an depuis la consultation en décembre 2026) et montrent que les algorithmes de compression demeurent un sujet actif, surtout avec l'avancement de l'IA, ce qui donne du contexte et de la pertinence à notre projet.