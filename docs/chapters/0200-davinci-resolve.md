# Tutorial daVinci Resolve 21


!!! note "Note"

    Ce tutoriel daVinci Resolve 21 est spécifique à la création d'animations multimédias d'événements tels que voyage, croisière, mariage, vacances, randonnées, anniversaires en utilisant le logiciel daVinci Resolve.
    Il n'a pour but de présenter toutes les fonctionalités de daVinci Resolve, mais uniquement celles nécessaires à la création d'animations vidéo pour des événements.
    Il est donc recommandé de suivre un cours complet sur daVinci Resolve pour comprendre toutes les fonctionnalités du logiciel.


## Résumé

Ce tutoriel présente la création d’animations multimédias avec **DaVinci Resolve 21** dans Fusion. Il explique notamment la réalisation de titres séquentiels, de titres thématiques animés, de trajets dynamiques sur carte satellite et de génériques de fin défilants.

Le document détaille l’utilisation des nœuds Fusion (`Background`, `Text+`, `Transform`, `Merge`, `Ellipse`, `BSpline`, `Loader`, `Switch`), des connecteurs, des images clés et des courbes d’interpolation. Les animations reposent sur des paramètres temporels tels que `Blend`, `Size`, `Length`, `Displacement` et `Center`, afin de contrôler apparitions, zooms, tracés, déplacements d’icônes et défilement du texte.

Pour les trajets, chaque tronçon est traité comme une composition Fusion indépendante, composée d’un lieu, d’un nom, d’une courbe de déplacement et d’une icône représentant le moyen de transport. Cette approche facilite les modifications et permet de superposer progressivement plusieurs tronçons sur une carte satellite. Enfin, le générique de fin utilise un nœud `Text+` associé à un `Transform` pour assurer un défilement vertical constant grâce à une courbe linéaire dans le Spline Editor.


## The eight pages in DaVinci Resolve

<span style="display: block; margin: 1em 0; width: 100%;"><img src="../assets/images/HomePage_MenuBarBottom.png" alt="HomePage_MenuBarBottom" style="display: block; width: 75%; height: auto;"><br><span>HomePage_MenuBarBottom</span></span>
|Page|Use|
|---|---|
|Media|Import, organize, and tag your footage|
|Cut|Fast, simplified editing for quick turnarounds|
|Edit|Full-featured editing for longer, complex projects|
|Fusion|Node-based visual effects and motion graphics|
|Color|Correct and grade your footage with nodes|
|Fairlight|Mix and clean up audio|
|Home|Home Page daVinci Resolve|
|Deliver|Render and export your finished project|

## Marche à suivre pour créer une animation multimédia

### 1. Créer un projet dans la page `Home`

1. Lancez DaVinci Resolve 21 et vérifiez que la page `Home` est active. La page `Home` affiche les banques de projets, les projets enregistrés et la liste des projets récents.

<span style="display: block; margin: 1em 0; width: 100%;"><img src="../assets/images/HomePage.png" alt="HomePage" style="display: block; width: 75%; height: auto;"><br><span>HomePage</span></span>


2. Dans le panneau `Projects`, cliquez sur `New Project`.

   Saisissez un nom explicite, puis validez. Pour l'exemple de l'animation, utilisez par exemple `Croisiere_Norvege_2026_UHD`.

3. Double-cliquez sur le nouveau projet pour l'ouvrir.

4. Ouvrez les paramètres du projet avant d'importer les médias ou de créer une timeline :

   - cliquez sur l'icône d'engrenage `Project Settings` dans le coin inférieur droit de l'interface:
    
      <span style="display: block; margin: 1em 0; width: 100%;"><img src="../assets/images/ProjectSettingsButton.png" alt="ProjectSettingsButton" style="display: block; width: 75%; height: auto;"><br><span>ProjectSettingsButton</span></span>
   
   - ou utilisez le menu `File / Project Settings`.
    <span style="display: block; margin: 1em 0; width: 100%;"><img src="../assets/images/ProjectSettingsMenuBar.png" alt="ProjectSettingsMenuBar" style="display: block; width: 75%; height: auto;"><br><span>ProjectSettingsMenuBar</span></span>



   Le panneau `Master Settings` s'affiche avec les sections `Timeline Format` et `Video Format`.

<span style="display: block; margin: 1em 0; width: 100%;"><img src="../assets/images/ProjectSettings_MasterSetting.png" alt="ProjectSettings_MasterSetting" style="display: block; width: 75%; height: auto;"><br><span>ProjectSettings_MasterSetting</span></span>

<span style="display: block; margin: 1em 0; width: 100%;"><img src="../assets/images/ProjectSettings_MasterSetting_VideoFormat.png" alt="ProjectSettings_MasterSetting_VideoFormat" style="display: block; width: 75%; height: auto;"><br><span>ProjectSettings_MasterSetting_VideoFormat</span></span>


#### Paramètres UHD recommandés

Configurez les paramètres de résolution et de cadence dans `Master Settings / Timeline Format`.

| Paramètre | Valeur recommandée | Remarque |
|---|---:|---|
| Timeline Resolution | `3840 x 2160 UHD` | Résolution UHD 16:9 |
| Timeline Frame Rate | `25` ou `29.97` | 25 pour les standards européens, 29.97 pour les standards nord-américains |
| Playback Frame Rate | Même valeur que la timeline | Évite les conversions à la lecture |
| Pixel Aspect Ratio | `Square` | Format carré |
| Timeline Interlace Processing | `Progressive` | Adapté aux animations et vidéos numériques |
| Video Monitoring Format | `UHD 3840 x 2160` | Active la surveillance à la bonne résolution |

Si le logiciel propose les fréquences sous une dénomination différente, utilisez la valeur correspondant à l'origine de la vidéo :

- `23.976 fps` pour un contenu cinématographique,
- `25 fps` pour le standard européen,
- `29.97 fps` pour la vidéo américaine ou canadienne,
- `30 fps` pour un contenu 30p,
- `50 fps` ou `59.94 fps` pour une lecture plus fluide ou une diffusion à fréquence élevée.

Une résolution UHD correspond à `3840 x 2160`. Ne pas la confondre avec la résolution DCI `4096 x 2160`, qui n'utilise pas exactement le même format d'image.

#### Paramètres optionnels du projet

Dans les autres sections de `Project Settings`, vérifiez également :

- `Master Settings > Working Format` : sélectionnez UHD comme format de travail lorsque le matériel le permet.
- `Master Settings > Color Science` : utilisez le paramètre proposé par le projet ou la caméra seulement après avoir vérifié les fichiers sources.
- `Color Management > Color Space` : conservez une gestion cohérente des espaces colorimétriques entre les images sources, les nœuds Fusion et le rendu.
- `Image Scaling > Mismatch Resolution Files` : utilisez `Scale full frame with crop` ou `Scale entire frame to fit` selon que la composition doit remplir l'écran ou conserver toute l'image.
- `Capture and Playback > Video Capture and Playback` : configurez le périphérique de monitoring, s'il existe, avec le format UHD.

Cliquez sur `Save` pour enregistrer les paramètres.

#### Vérifications avant de continuer

- Dans l'angle supérieur droit du moniteur, vérifiez que la résolution affiche `3840 x 2160`.
- Vérifiez que la Timeline est progressive et que sa cadence correspond aux choix effectués.
- Évitez de modifier la résolution ou le FrameRate après la création de plusieurs compositions : une modification tardive peut redimensionner les éléments Fusion ou modifier leur durée.
- Conservez le même FrameRate pour tout le projet, notamment pour les rushes, les compositions Fusion et le rendu final.

La création du projet UHD est maintenant terminée. Passez à la création de la bibliothèque multimédia et des bins avant d'importer les fichiers.



---
subtitle: DaVinci Resolve 21 --- Tutoriel pour débutants
title: Création de la bibliothèque multimédia
---

### 2. Création de la bibliothèque multimédia (*Media Pool*)

#### Objectifs du chapitre

À la fin de ce chapitre, vous saurez :

-   organiser les fichiers multimédias de votre projet dans des dossiers
    Windows cohérents ;
-   retrouver ces dossiers dans DaVinci Resolve ;
-   importer automatiquement les médias en conservant la hiérarchie des
    dossiers ;
-   retrouver les médias dans les *Bins* du *Media Pool* ;
-   vérifier que les fichiers importés sont réellement accessibles et
    utilisables dans le projet.

**Résultat attendu :** une bibliothèque multimédia organisée par escale,
puis par type de média, dont la structure dans DaVinci Resolve reproduit
celle des dossiers Windows.

> **Principe important :** le *Media Pool* ne remplace pas les dossiers
> Windows et ne contient pas une seconde copie des fichiers. Il conserve
> des références vers les fichiers sources. Il faut donc conserver les
> fichiers à leur emplacement et éviter de les déplacer ou de les
> renommer après leur importation.

------------------------------------------------------------------------

#### 1. Présentation de la bibliothèque multimédia --- De quoi s'agit-il ?

##### 1.1. Le rôle du *Media Pool*

Le *Media Pool* est la bibliothèque des médias associés au projet
DaVinci Resolve en cours. Il référence notamment :

-   les photographies et autres images fixes ;
-   les clips vidéo, avec ou sans piste audio ;
-   les fichiers audio : musique, ambiances et effets sonores ;
-   les fichiers de narration ou de textes parlés (*Text-to-Speech*, ou
    TTS).

Il permet de retrouver ces éléments et de les utiliser dans les
différentes pages de DaVinci Resolve, notamment *Edit*, *Fusion*,
*Color* et *Fairlight*.

Le *Media Pool* est propre au projet : importer un fichier dans un
projet ne signifie pas qu'il sera automatiquement disponible dans tous
les autres projets.

##### 1.2. Les notions à connaître

|Terme de l'interface|Signification|
|:---|:---|
|**Media Pool**|Bibliothèque des médias référencés par le projet.|
|**Bin**|Dossier logique créé dans le *MediaPool* pour classer les médias.|
|**Sub-Bin**|*Bin* placé à l'intérieur d'un autre *Bin*.|
|**Master**|*Bin* racine du projet. Il existe par défaut et contient l'ensemble de l'arborescence des *Bins*.|
|**Media Storage**|Panneau permettant de parcourir les lecteurs et dossiers du système de fichiers depuis DaVinci Resolve.|
|**File Browser**|Zone d'affichage du contenu du dossier sélectionné dans *MediaStorage*.|
 

Un *Bin* ressemble à un dossier Windows, mais il faut distinguer les deux :
-   un dossier Windows contient réellement les fichiers sur le disque ;
-   un *Bin* organise dans DaVinci Resolve les références vers ces fichiers.

La structure des *Bins* peut reproduire automatiquement la structure des dossiers Windows. C'est cette possibilité que nous allons utiliser.

##### 1.3. Pourquoi organiser les médias par escale et par type ?

Dans un projet de voyage ou de croisière, les médias sont généralement associés à des lieux ou à des étapes du parcours. Les classer d'abord par escale permet de retrouver rapidement tout ce qui concerne un lieu donné.

À l'intérieur de chaque escale, le classement par type de média facilite ensuite la recherche d'une photographie, d'une vidéo, d'un son ou d'une narration.

Nous retenons donc l'organisation suivante :

1.  un dossier principal pour le projet ;
2.  un sous-dossier pour chaque escale ou étape ;
3.  dans chaque escale, des sous-dossiers par type de média.

Cette organisation est simple, lisible et suffisamment évolutive pour le projet.


#### 2. Présentation de la démarche --- Que va-t-on faire et quel résultat souhaite-t-on obtenir ?

##### 2.1. Le processus général

Nous allons préparer les dossiers dans Windows, puis demander à DaVinci Resolve de les importer en créant automatiquement les *Bins* correspondants.

Le processus se déroule dans cet ordre :

``` mermaid
---
config:
  flowchart:
    wrappingWidth: 800
---
flowchart TD
    A["Dossiers multimédias dans Windows"]
    --> B["Vérifier et organiser les fichiers"]
    --> C["Ouvrir DaVinci Resolve et le projet"]
    --> D["Afficher la page Media"]
    --> E["Retrouver le dossier du projet dans Media Storage"]
    --> F["Importer avec Add Folder and SubFolders into Media Pool (Create Bins)"]
    --> G["DaVinci Resolve crée les Bins et Sub-Bins"]
    --> H["Contrôler la présence et l'accessibilité des médias"]
    --> I["Bibliothèque multimédia prête à être utilisée"]
```

##### 2.2 Structure Windows optimale (Windows & Bins DaVinci Resolve) {: #structure-generique }

Cette structure utilise une numérotation à deux chiffres (`01_`, `02_`, etc.) pour forcer le tri chronologique et logique, aussi bien dans l'Explorateur Windows que dans le *Media Pool* de DaVinci Resolve (qui trie par défaut par ordre alphabétique).

```text
NOM_DU_PROJET/ (ex: 2026_Croisiere_Norvege_UHD)
│
├── 00_ADMIN_ET_PROJET/              <-- (Ne pas importer dans Resolve)
│   ├── 01_Documents_Scripts/        <-- Textes des voix off, synopsis, notes
│   ├── 02_Sauvegardes_DRP/          <-- Exports réguliers du projet (.drp)
│   └── 03_Exports_Rendus/           <-- Versions intermédiaires et finales (MP4/MOV)
│
├── 01_SOURCES_PREPROD/              <-- Éléments bruts à nettoyer/préparer avant montage
│   ├── 01_Rushs_Bruts_A_Derusher/   <-- Longues vidéos d'origine à découper
│   ├── 02_Cartes_GPX_Donnees/       <-- Fichiers bruts d'itinéraires, données GPS
│   └── 03_Audio_Brut_A_Nettoyer/    <-- Prises de son brutes à traiter (Fairlight/Audacity)
│
├── 02_COMMUN_GLOBAL/                <-- Éléments transverses à tout le film
│   ├── 01_Habillage_Titres/         <-- Génériques début/fin, modèles Fusion, logos
│   ├── 02_Cartographie_Globale/     <-- Carte d'ensemble du voyage/parcours
│   ├── 03_Audio_Global/
│   │   ├── 01_Musiques_Themes/      <-- Thème principal, générique
│   │   └── 02_SFX_Transitions/      <-- Bruitages récurrents (whoosh, clics, ambiances)
│   └── 04_Overlays_Textures/        <-- Grains film, fuites de lumière, cadres
│
└── 03_CHAPITRES_SEQUENCES/          <-- Le cœur narratif (Escales, Étapes, Moments clés)
    │
    ├── 01_Chapitre_01_[Nom]/        <-- Ex: 01_Introduction_Depart ou 01_Escale_Bergen
    │   ├── 01_Video/                <-- Plans retenus, drones, timelapses
    │   ├── 02_Photos/               <-- Images fixes haute résolution
    │   ├── 03_Animations_Cartes/    <-- Rendus d'itinéraires animés spécifiques à l'étape
    │   └── 04_Audio/
    │       ├── 01_Voix_Off_TTS/     <-- Fichiers MP3/WAV de narration (voix synthétique ou micro)
    │       ├── 02_Musique/          <-- Fond sonore spécifique à ce chapitre
    │       └── 03_SFX_Ambiances/    <-- Sons locaux (vagues, cloches, foule, vent)
    │
    ├── 02_Chapitre_02_[Nom]/        <-- Ex: 02_Jour_En_Mer ou 02_Ceremonie_Mairie
    │   ├── 01_Video/
    │   ├── 02_Photos/
    │   ├── 03_Animations_Cartes/
    │   └── 04_Audio/
    │       ├── 01_Voix_Off_TTS/
    │       ├── 02_Musique/
    │       └── 03_SFX_Ambiances/
    │
    └── 03_Chapitre_03_[Nom]/        <-- Etc.
```

##### 2.3 Adaptation à différents types de projets {: #adaptation-projets }

L'avantage de la section `03_CHAPITRES_SEQUENCES` est sa modularité totale :

| Type de projet | Exemple de découpage pour `03_CHAPITRES_SEQUENCES` |
| :--- | :--- |
| Croisière / Voyage | `01_Depart`, `02_Escale_1_VilleA`, `03_Navigation`, `04_Escale_2_VilleB`, `05_Retour` |
| Mariage / Anniversaire | `01_Preparatifs`, `02_Ceremonie`, `03_Photos_Groupe`, `04_Vin_Honneur`, `05_Soiree_Gateau` |
| Randonnée / Sport | `01_Briefing_Depart`, `02_Montee_Refuge`, `03_Sommet_Panorama`, `04_Descente_Arrivee` |
| Tutoriel / Documentaire | `01_Introduction_Problematique`, `02_Etape_1_Configuration`, `03_Etape_2_Execution`, `04_Conclusion` |

##### 2.4 Bonnes pratiques professionnelles dans DaVinci Resolve 21 {: #bonnes-pratiques }

Pour tirer pleinement parti de cette arborescence une fois dans DaVinci Resolve, voici les réflexes utilisés par les monteurs :

###### A. Importation automatique de l'arborescence

Ne créez pas les Bins à la main. Dans DaVinci Resolve :

1. Ouvrez l'espace de travail **Media** (Média).
2. Dans l'Explorateur de stockage en haut à gauche, naviguez jusqu'à votre dossier projet.
3. Sélectionnez uniquement les dossiers `02_COMMUN_GLOBAL` et `03_CHAPITRES_SEQUENCES` (ignorez `00_ADMIN` et éventuellement `01_SOURCES_PREPROD` si vous ne voulez pas encombrer le projet).
4. Faites un clic droit > **Add Folder and SubFolders into Media Pool (Create Bins)** *(Ajouter le dossier et ses sous-dossiers dans la bibliothèque de médias en créant des chutiers)*.

!!! note "Gestion des dossiers vides" DaVinci Resolve ignore automatiquement les dossiers vides lors de cette opération. Si vous préparez un modèle vierge sur Windows, placez un petit fichier texte factice ou n'importez les chapitres qu'au fur et à mesure de leur remplissage.

###### B. Création d'un Bin virtuel dédié aux Timelines

Windows ne contient pas vos timelines, mais votre *Media Pool* en aura besoin. Créez manuellement un Bin racine nommé **`00_TIMELINES`** directement dans Resolve, avec deux sous-bins :

* `01_Timelines_Chapitres` : une timeline de montage par escale/chapitre, plus légère et plus fluide à monter.
* `02_Master_Assemblage` : la timeline finale qui imbrique ou rassemble bout à bout toutes vos timelines de chapitres.

###### C. Gestion de la pré-production (`01_SOURCES_PREPROD`) sans perte de qualité

Si vous avez un rush vidéo de 20 minutes dont vous voulez extraire 5 séquences de 10 secondes :

1. Importez le rush brut dans un Bin temporaire `01_SOURCES_PREPROD`.
2. Ouvrez-le dans le moniteur source, définissez un point d'entrée (`I`) et un point de sortie (`O`).
3. Appuyez sur `Alt + B` (ou clic droit > *Create Subclip*).
4. Nommez le sous-plan et glissez-le directement dans le Bin `01_Video` de l'escale correspondante.

!!! tip "Avantage des sous-plans (Subclips)" Vous n'avez pas créé de nouveaux fichiers lourds sur votre disque dur, et vous conservez la possibilité d'allonger le plan plus tard au montage si nécessaire (poignées / *handles*).

###### D. Convention de nommage des fichiers (crucial pour les TTS et animations)

Pour éviter toute confusion lors du montage, adoptez une règle de nommage simple avant même d'importer dans Resolve, en particulier pour les voix générées (TTS) :

* `C01_TTS_001_Arrivee_Port.wav` *(Chapitre 01, Voix Off, Séquence 001, sujet)*
* `C01_MAP_001_Trajet_Bateau.mp4` *(Chapitre 01, Animation carte, Séquence 001)*
* `C01_VID_001_Panorama.mp4` *(Chapitre 01, Vidéo, Séquence 001)*

!!! info "Traçabilité des médias" Ainsi, même si un fichier est déplacé par erreur, son nom indique immédiatement à quel chapitre et à quel ordre chronologique il appartient.

###### E. Création d'un "Modèle de projet" (Template)

Une fois que vous avez créé cette arborescence vierge sur Windows :

1. Sauvegardez une copie de ce dossier Windows sous le nom `_MODELE_PROJET_VIDEO`. À chaque nouveau projet, il vous suffira de le copier-coller et de le renommer.
2. Dans DaVinci Resolve 21, configurez vos pistes audio par défaut (ex: Piste 1 = Voix Off/TTS, Piste 2 = Ambiances/SFX, Piste 3 = Musique) avec leurs réglages Fairlight (compresseur, égaliseur, ducking), puis exportez ce projet vierge en tant que modèle (`.drp`) dans votre dossier `_MODELE_PROJET_VIDEO`.


L'exemple ci-dessous reprend une croisière comportant plusieurs escales.
Adaptez les noms des escales à votre propre projet.

``` text
Croisiere_Norvege/
│
├── 01_Hamburg/
│   ├── Images/
│   ├── Videos/
│   ├── Audio/
│   └── TTS/
│
├── 02_Molde/
│   ├── Images/
│   ├── Videos/
│   ├── Audio/
│   └── TTS/
│
├── 03_Tromso/
│   ├── Images/
│   ├── Videos/
│   ├── Audio/
│   └── TTS/
│
├── 04_Longyearbyen/
│   ├── Images/
│   ├── Videos/
│   ├── Audio/
│   └── TTS/
│
├── 05_Honningsvag/
│   ├── Images/
│   ├── Videos/
│   ├── Audio/
│   └── TTS/
│
├── 06_Olden/
│   ├── Images/
│   ├── Videos/
│   ├── Audio/
│   └── TTS/
│
├── 07_Stavanger/
│   ├── Images/
│   ├── Videos/
│   ├── Audio/
│   └── TTS/
│
└── 08_Hamburg_Retour/
    ├── Images/
    ├── Videos/
    ├── Audio/
    └── TTS/
```

Les préfixes numériques permettent de conserver l'ordre chronologique
des escales, même si les noms ne sont pas classés alphabétiquement.

**À propos des catégories :**

-   `Images` : photographies, cartes fixes, illustrations et autres
    images.
-   `Videos` : clips vidéo, qu'ils contiennent ou non du son.
-   `Audio` : musiques de fond, ambiances et effets sonores.
-   `TTS` : fichiers audio produits à partir des textes de narration.

Il n'est pas nécessaire de créer un dossier par extension de fichier. Le
classement par usage est plus simple à maintenir.

##### 2.3. Résultat attendu dans DaVinci Resolve

Après l'importation, l'arborescence des *Bins* doit reprendre celle des
dossiers Windows :

``` text
Master
└── Croisiere_Norvege
    ├── 01_Hamburg
    │   ├── Images
    │   ├── Videos
    │   ├── Audio
    │   └── TTS
    ├── 02_Molde
    │   ├── Images
    │   ├── Videos
    │   ├── Audio
    │   └── TTS
    ├── 03_Tromso
    │   ├── Images
    │   ├── Videos
    │   ├── Audio
    │   └── TTS
    └── ...
```

Les noms des fichiers et les médias affichés dans chaque *Bin* doivent
correspondre aux fichiers présents dans le dossier Windows associé.

> **Capture d'écran à insérer --- résultat attendu :** page *Media* de
> DaVinci Resolve, avec l'arborescence des *Bins* visible à gauche et le
> contenu d'un *Bin* `Images` affiché à droite. Annoter le *Bin*
> sélectionné et quelques vignettes de médias.

------------------------------------------------------------------------

#### 3. Réalisation --- Comment procéder concrètement ?

##### 3.1. Étape 1 --- Préparer les dossiers et les fichiers dans Windows

###### Objectif

Disposer d'une arborescence complète et stable avant de lancer
l'importation dans DaVinci Resolve.

###### Opérations

1.  Ouvrir l'Explorateur de fichiers Windows.
2.  Créer, sur le disque choisi pour le projet, un dossier principal,
    par exemple `Croisiere_Norvege`.
3.  À l'intérieur de ce dossier, créer un sous-dossier pour chaque
    escale.
4.  Dans chaque dossier d'escale, créer les quatre sous-dossiers :
    -   `Images`
    -   `Videos`
    -   `Audio`
    -   `TTS`
5.  Copier ou déplacer les médias dans le sous-dossier correspondant.
6.  Vérifier que les fichiers sont présents et que les noms sont
    suffisamment explicites.

Exemple de chemin complet :

``` text
D:\Projets\Croisiere_Norvege\02_Molde\Images\Vue_fjord_01.jpg
```

Le chemin réel dépend de l'emplacement choisi sur votre ordinateur.
L'exemple `D:\Projets\...` n'est pas une valeur obligatoire.

###### Conseils de classement

-   Utiliser des noms de dossiers courts, explicites et cohérents.
-   Numéroter les escales dans l'ordre du voyage.
-   Éviter de multiplier les niveaux de sous-dossiers sans nécessité.
-   Éviter les doublons portant des noms ambigus tels que `image.jpg`,
    `image_finale.jpg` ou `image_finale2.jpg`.
-   Conserver une copie de sauvegarde des médias originaux.

###### Contrôle de l'étape 1

Avant d'ouvrir DaVinci Resolve, vérifier dans l'Explorateur Windows :

  -----------------------------------------------------------------------
  Point à contrôler                   Résultat attendu
  ----------------------------------- -----------------------------------
  Le dossier principal du projet      `Croisiere_Norvege` est présent à
  existe                              l'emplacement prévu.

  Les dossiers d'escale existent      Chaque escale du projet possède son
                                      dossier.

  Les sous-dossiers de médias         `Images`, `Videos`, `Audio` et
  existent                            `TTS` sont présents selon les
                                      besoins.

  Les fichiers sont classés           Chaque fichier se trouve dans le
                                      dossier correspondant à son usage
                                      et à son escale.

  Les fichiers sont lisibles          Un échantillon de photos, vidéos et
                                      fichiers audio peut être ouvert
                                      depuis Windows.
  -----------------------------------------------------------------------

**Ne pas poursuivre si cette vérification révèle des erreurs de
classement ou des fichiers absents.** Il est plus facile de corriger
l'arborescence avant l'importation.

##### 3.2. Étape 2 --- Ouvrir le projet DaVinci Resolve

###### Objectif

Ouvrir le projet dans lequel la bibliothèque multimédia doit être créée.

###### Opérations

1.  Démarrer DaVinci Resolve 21.
2.  Dans le *Project Manager*, ouvrir le projet concerné en
    double-cliquant sur sa vignette.
3.  Attendre que le projet soit complètement chargé.

Si le projet n'a pas encore été créé, il faut d'abord le créer et
l'enregistrer. La création et le paramétrage du projet relèvent du
chapitre consacré à la préparation du projet ; ils ne sont pas détaillés
ici.

###### Contrôle de l'étape 2

-   Le nom du projet attendu apparaît dans l'interface.
-   Le projet est ouvert et aucune fenêtre de chargement n'est encore
    affichée.
-   Le projet n'est pas un autre projet déjà ouvert par erreur.

**Résultat intermédiaire attendu :** le projet DaVinci Resolve dans
lequel les médias seront référencés est ouvert.

##### 3.3. Étape 3 --- Afficher la page *Media*

###### Objectif

Accéder à l'espace de travail conçu pour parcourir les fichiers et gérer
leur importation.

###### Opérations

1.  Repérer la barre de navigation des pages en bas de la fenêtre
    DaVinci Resolve.
2.  Cliquer sur **Media**.
3.  Attendre l'affichage de la page.

La page *Media* présente plusieurs zones. Pour cette opération, les deux
zones essentielles sont :

-   **Media Storage** : permet de parcourir les lecteurs et dossiers
    Windows ;
-   **Media Pool** : affiche les médias importés et leur classement dans
    les *Bins*.

Selon la disposition de l'interface et la taille de la fenêtre, les
panneaux peuvent être plus ou moins larges. Si un panneau n'est pas
visible, vérifier les commandes d'affichage des panneaux de la page
*Media* avant de poursuivre.

> **Capture d'écran à insérer --- page Media :** annoter la zone
> `Media Storage`, la zone de navigation des dossiers, le `Media Pool`,
> la liste des `Bins` et la zone d'affichage des médias importés.

###### Contrôle de l'étape 3

Vérifier que :

-   la page **Media** est sélectionnée ;
-   le panneau **Media Storage** est visible ;
-   le panneau **Media Pool** est visible ;
-   la liste des *Bins* du projet est accessible.

Le *Media Pool* contient normalement au minimum le *Bin* `Master`.

**Résultat intermédiaire attendu :** l'espace de travail permettant de
parcourir les dossiers Windows et d'importer les médias est prêt.

##### 3.4. Étape 4 --- Retrouver le dossier principal dans *Media Storage*

###### Objectif

Afficher dans DaVinci Resolve le dossier Windows qui contient toute
l'arborescence multimédia du projet.

###### Opérations

1.  Dans le panneau **Media Storage**, parcourir l'arborescence des
    lecteurs et dossiers.
2.  Développer le lecteur sur lequel le dossier du projet est
    enregistré.
3.  Parcourir les dossiers jusqu'à retrouver `Croisiere_Norvege`.
4.  Sélectionner le dossier principal afin de vérifier son contenu dans
    la zone de navigation associée.

Selon la disposition de la page, la navigation peut se faire dans une
arborescence ou dans une zone de navigation affichant le contenu du
dossier sélectionné.

###### Contrôle de l'étape 4

-   Le bon lecteur Windows est affiché.
-   Le dossier `Croisiere_Norvege` est visible.
-   Son contenu correspond à l'arborescence préparée à l'étape 1.
-   Les dossiers d'escale sont accessibles.

**Attention :** voir un dossier dans *Media Storage* ne signifie pas que
ses fichiers sont déjà importés dans le *Media Pool*. À ce stade, nous
avons seulement localisé les fichiers sources.

##### 3.5. Étape 5 --- Importer l'arborescence en créant automatiquement les *Bins*

###### Objectif

Importer les médias et reproduire dans le *Media Pool* la hiérarchie des
dossiers Windows.

###### Commande à utiliser

La commande à utiliser est :

**`Add Folder and SubFolders into Media Pool (Create Bins)`**

Elle ajoute les médias trouvés dans le dossier sélectionné et ses
sous-dossiers, en créant des *Bins* qui reprennent la structure des
dossiers.

###### Opérations

1.  Dans **Media Storage**, repérer le dossier principal
    `Croisiere_Norvege`.
2.  Faire un clic droit sur ce dossier.
3.  Dans le menu contextuel, sélectionner **Add Folder and SubFolders
    into Media Pool (Create Bins)**.
4.  Laisser DaVinci Resolve effectuer l'importation. Le temps nécessaire
    dépend du nombre de fichiers, de leur taille et de leur emplacement.
5.  Une fois l'opération terminée, examiner la liste des *Bins* dans le
    *Media Pool*.

> **Capture d'écran à insérer --- commande d'importation :** montrer le
> clic droit sur le dossier principal dans `Media Storage`, avec la
> commande `Add Folder and SubFolders into Media Pool (Create Bins)`
> encadrée.

###### Pourquoi cette commande plutôt qu'une autre ?

Les commandes d'importation proches par leur nom n'ont pas le même
résultat :

  -----------------------------------------------------------------------
  Commande                            Résultat
  ----------------------------------- -----------------------------------
  **Add Folder into Media Pool**      Ajoute les médias du dossier
                                      sélectionné. Les sous-dossiers ne
                                      sont pas parcourus.

  **Add Folder and SubFolders into    Ajoute les médias du dossier et de
  Media Pool**                        ses sous-dossiers, mais les médias
                                      sont regroupés dans le *Bin*
                                      sélectionné : la hiérarchie n'est
                                      pas reproduite sous forme de
                                      *Bins*.

  **Add Folder and SubFolders into    Ajoute les médias et crée des
  Media Pool (Create Bins)**          *Bins* correspondant à la
                                      hiérarchie des dossiers.
  -----------------------------------------------------------------------

C'est la troisième commande qui correspond à notre objectif.

###### Contrôle de l'étape 5

Dans le *Media Pool* :

1.  Développer le *Bin* racine créé pour le dossier du projet.
2.  Vérifier que les dossiers d'escale apparaissent comme des *Bins*.
3.  Développer un *Bin* d'escale.
4.  Vérifier que ses sous-*Bins* `Images`, `Videos`, `Audio` et `TTS`
    apparaissent.
5.  Sélectionner un *Bin* contenant des médias et vérifier que les
    vignettes ou les noms de fichiers apparaissent dans la zone de
    contenu.

**Résultat intermédiaire attendu :** l'arborescence du *Media Pool*
reproduit celle des dossiers Windows et les médias sont visibles dans
les *Bins* correspondants.

> **Point de vigilance :** si la commande est lancée sur un dossier
> d'escale plutôt que sur le dossier principal, seule cette partie de
> l'arborescence sera importée. Pour obtenir une bibliothèque complète,
> lancer l'importation sur le dossier racine qui contient toutes les
> escales.

##### 3.6. Étape 6 --- Vérifier les médias dans les *Bins*

###### Objectif

S'assurer que l'importation ne s'est pas limitée à la création des
*Bins* et que les fichiers sont bien référencés dans le *Media Pool*.

###### Opérations

Effectuer les contrôles suivants sur plusieurs escales et plusieurs
types de médias.

1.  Dans la liste des *Bins*, sélectionner `Images` d'une escale.
2.  Vérifier que les photographies attendues apparaissent dans la zone
    de contenu.
3.  Sélectionner `Videos` et vérifier la présence des clips vidéo.
4.  Sélectionner `Audio` et vérifier la présence des musiques et effets
    sonores.
5.  Sélectionner `TTS` et vérifier la présence des fichiers de
    narration.
6.  Répéter ces contrôles sur les autres escales.

Pour les dossiers contenant de nombreux fichiers, comparer quelques noms
de fichiers représentatifs avec ceux visibles dans l'Explorateur
Windows. Pour un contrôle exhaustif, comparer le contenu de chaque
dossier source avec le contenu du *Bin* correspondant.

###### Contrôle de l'étape 6

  -----------------------------------------------------------------------
  Type de média           Contrôle à effectuer    Résultat attendu
  ----------------------- ----------------------- -----------------------
  Images                  Sélectionner le *Bin*   Les vignettes des
                          `Images`                photographies sont
                                                  visibles.

  Vidéos                  Sélectionner le *Bin*   Les clips vidéo sont
                          `Videos`                visibles.

  Audio                   Sélectionner le *Bin*   Les fichiers audio sont
                          `Audio`                 visibles.

  TTS                     Sélectionner le *Bin*   Les fichiers de
                          `TTS`                   narration sont
                                                  visibles.
  -----------------------------------------------------------------------

**Ne pas confondre deux situations :**

-   le dossier existe dans l'arborescence des *Bins* ;
-   le dossier contient effectivement les médias attendus.

Un *Bin* peut être visible tout en étant vide. La seule présence de son
nom ne suffit donc pas à valider l'importation.

##### 3.7. Étape 7 --- Tester l'accès à quelques médias

###### Objectif

Vérifier que les médias ne sont pas seulement listés, mais qu'ils sont
effectivement accessibles depuis DaVinci Resolve.

###### Opérations

Effectuer un test représentatif :

1.  Dans un *Bin* `Images`, double-cliquer sur une photographie ou la
    sélectionner pour l'afficher dans le visualiseur disponible.
2.  Dans un *Bin* `Videos`, sélectionner un clip et vérifier qu'une
    image s'affiche dans le visualiseur. Si nécessaire, lancer sa
    lecture.
3.  Dans un *Bin* `Audio`, sélectionner un fichier audio et vérifier que
    DaVinci Resolve le reconnaît comme un média audio.
4.  Dans un *Bin* `TTS`, sélectionner un fichier de narration et
    vérifier qu'il est reconnu et accessible.

Les possibilités d'aperçu varient selon le type de média et la zone de
l'interface utilisée. Le but de ce test n'est pas encore de monter les
médias dans une *Timeline*, mais de vérifier qu'ils sont lisibles depuis
le projet.

###### Contrôle de l'étape 7

-   Une photographie s'affiche correctement.
-   Un clip vidéo peut être prévisualisé.
-   Les fichiers audio et TTS sont reconnus comme des médias audio.
-   Aucun média testé n'est signalé comme manquant ou hors ligne (*Media
    Offline*).

Si un média ne peut pas être lu, ne pas considérer la bibliothèque comme
validée avant d'avoir identifié la cause.

------------------------------------------------------------------------

#### 4. Contrôle et validation --- Comment vérifier que le résultat final est correct ?

Cette dernière phase permet de vérifier l'ensemble de la bibliothèque
avant de passer au chapitre suivant, consacré à l'utilisation des médias
dans le montage et l'animation.

##### 4.1. Liste de contrôle finale

Cocher chaque point après vérification.

-   [ ] Le dossier principal du projet existe dans Windows à
    l'emplacement prévu.
-   [ ] Les dossiers des différentes escales sont présents.
-   [ ] Les sous-dossiers de catégories (`Images`, `Videos`, `Audio`,
    `TTS`) sont organisés correctement.
-   [ ] Les fichiers sources sont présents dans les dossiers Windows
    attendus.
-   [ ] Le bon projet DaVinci Resolve est ouvert.
-   [ ] La page `Media` est accessible.
-   [ ] Le dossier principal a été importé avec
    `Add Folder and SubFolders into Media Pool (Create Bins)`.
-   [ ] Les *Bins* des escales apparaissent dans le *Media Pool*.
-   [ ] Les sous-*Bins* de catégories apparaissent sous les escales
    correspondantes.
-   [ ] Les photographies sont visibles dans les *Bins* `Images`.
-   [ ] Les clips vidéo sont visibles dans les *Bins* `Videos`.
-   [ ] Les fichiers audio sont visibles dans les *Bins* `Audio`.
-   [ ] Les fichiers de narration sont visibles dans les *Bins* `TTS`.
-   [ ] Des médias représentatifs de chaque catégorie ont été
    prévisualisés ou testés.
-   [ ] Aucun média testé n'est signalé comme `Media Offline`.

##### 4.2. Anomalies possibles et corrections

  ----------------------------------------------------------------------------------------------------------------------------------
  Anomalie constatée      Cause possible                                Vérification ou correction
  ----------------------- --------------------------------------------- ------------------------------------------------------------
  Le dossier Windows est  L'importation n'a pas été effectuée ou la     Refaire l'importation avec
  visible dans            mauvaise commande a été utilisée.             `Add Folder and SubFolders into Media Pool (Create Bins)`.
  `Media Storage`, mais                                                 
  aucun média n'apparaît                                                
  dans le *Media Pool*.                                                 

  Les médias apparaissent La commande                                   Vérifier la commande utilisée. Pour reproduire
  tous dans un seul       `Add Folder and SubFolders into Media Pool` a l'arborescence, importer le dossier racine avec l'option
  *Bin*.                  été utilisée sans l'option `Create Bins`.     `Create Bins`.

  Certains *Bins* sont    Le dossier Windows correspondant est vide ou  Comparer le contenu du dossier Windows et celui du *Bin*.
  présents, mais ne       les fichiers n'ont pas été importés.          
  contiennent aucun                                                     
  média.                                                                

  Une escale ou une       Le dossier correspondant n'existait pas au    Vérifier l'arborescence Windows et relancer l'importation
  catégorie est absente.  moment de l'importation, ou l'importation a   depuis le dossier racine approprié.
                          été lancée à partir d'un niveau trop bas.     

  Un média est signalé    Le fichier a été déplacé, renommé, supprimé   Vérifier le chemin du fichier dans Windows, reconnecter le
  `Media Offline` ou ne   ou le lecteur qui le contient n'est plus      lecteur si nécessaire, puis rétablir le lien vers le média
  peut pas être lu.       accessible.                                   dans DaVinci Resolve.

  Les médias d'une        Les fichiers étaient mal classés dans Windows Corriger d'abord le classement source et vérifier ensuite
  catégorie sont classés  avant l'importation.                          les références dans le *Media Pool*.
  dans le mauvais *Bin*.                                                
  ----------------------------------------------------------------------------------------------------------------------------------

###### Attention aux déplacements et renommages après importation

DaVinci Resolve référence les fichiers à leur emplacement sur le disque.
Si un fichier est déplacé, renommé ou supprimé dans Windows après son
importation, le projet peut ne plus le retrouver.

Pour éviter ce problème :

-   finaliser autant que possible l'arborescence Windows avant
    l'importation ;
-   conserver les dossiers et fichiers à leur emplacement après
    importation ;
-   éviter de renommer les dossiers d'escale ou les fichiers sans raison
    ;
-   si une réorganisation est indispensable, vérifier ensuite les liens
    des médias dans DaVinci Resolve.

##### 4.3. Enregistrer le projet et prévoir une sauvegarde

L'importation des médias modifie le contenu du projet. Il faut donc
enregistrer le projet après cette opération.

1.  Utiliser `File > Save Project` ou le raccourci `Ctrl + S`.
2.  Vérifier que le projet est enregistré.
3.  Conserver une sauvegarde des dossiers multimédias Windows.
4.  Prévoir également une sauvegarde du projet DaVinci Resolve selon la
    méthode de sauvegarde retenue pour le projet.

**Important :** enregistrer le projet DaVinci Resolve ne réalise pas une
copie de sauvegarde de tous les fichiers multimédias sources. Le projet
et les médias doivent être sauvegardés séparément.

##### 4.4. Critère de validation du chapitre

Le chapitre est terminé lorsque les quatre conditions suivantes sont
remplies :

1.  **Structure Windows correcte :** les fichiers sources sont classés
    par escale et par type de média.
2.  **Structure DaVinci Resolve correcte :** les *Bins* et sous-*Bins*
    reproduisent cette organisation.
3.  **Médias accessibles :** les fichiers apparaissent dans les *Bins*
    correspondants et des médias représentatifs peuvent être
    prévisualisés.
4.  **Projet sauvegardé :** le projet DaVinci Resolve est enregistré et
    les médias sources disposent d'une sauvegarde.

Si l'une de ces conditions n'est pas remplie, corriger l'anomalie avant
de passer à la suite du tutoriel.

------------------------------------------------------------------------

#### 5. Conseils pratiques pour la suite du projet

-   Continuer à classer les nouveaux médias dans le dossier Windows de
    l'escale et de la catégorie correspondantes.
-   Après l'ajout de nouveaux fichiers, vérifier qu'ils sont également
    présents dans le *Media Pool*. La présence d'un nouveau fichier dans
    Windows ne signifie pas qu'il est automatiquement référencé dans le
    projet.
-   Garder une structure simple : escale, puis type de média. Éviter de
    créer des niveaux de *Bins* supplémentaires sans besoin concret.
-   Ne pas commencer le montage tant que les médias indispensables au
    chapitre concerné ne sont pas accessibles dans le *Media Pool*.

------------------------------------------------------------------------

#### 6. Références et remarques de réalisation du tutoriel

La procédure d'importation et les distinctions entre les commandes
`Add Folder into Media Pool`,
`Add Folder and SubFolders into Media Pool` et
`Add Folder and SubFolders into Media Pool (Create Bins)` sont conformes
à la documentation de référence DaVinci Resolve 21.

-   [DaVinci Resolve 21 Reference Manual --- Adding and Organizing Media
    with the Media
    Pool](https://documents.blackmagicdesign.com/UserManuals/DaVinciResolveReferenceManual.pdf)
-   [DaVinci Resolve 21 --- Adding and Organizing Media with the Media
    Pool](https://docs.imaster.org/davinci-resolve-21-manual/part-3-ingest-and-organize-media/ch.-17-adding-and-organizing-media-with-the-media-pool)

##### Captures d'écran à réaliser pour la version publiée

Les captures suivantes sont à réaliser dans l'environnement DaVinci
Resolve 21 utilisé pour le tutoriel. Les emplacements ci-dessous sont
des indications de production éditoriale ; ils ne représentent pas des
captures déjà intégrées.

1.  **Arborescence Windows** : dossier principal, escales et
    sous-dossiers de catégories.
2.  **Page Media** : repérage des panneaux `Media Storage` et
    `Media Pool`.
3.  **Navigation dans Media Storage** : dossier principal du projet
    sélectionné.
4.  **Menu contextuel d'importation** : commande
    `Add Folder and SubFolders into Media Pool (Create Bins)` mise en
    évidence.
5.  **Résultat de l'importation** : arborescence des *Bins* et
    sous-*Bins*.
6.  **Contenu d'un Bin Images** : vignettes des photographies importées.
7.  **Contenu d'un Bin Videos** : vignettes des clips vidéo importés.
8.  **Contrôle des médias** : exemple de prévisualisation d'une image et
    d'un clip vidéo.

Chaque capture devra comporter des annotations discrètes et lisibles :
numéro de l'étape, zone de l'interface concernée et commande à utiliser.





## ____________Création de la bibliothèque multimédia___________________________________________________

Avant d’importer les documents dans la timeline, préparez une structure commune pour les fichiers sources et la bibliothèque multimédia de DaVinci Resolve.

Dans cet exemple, les images, vidéos, sons, textes lus par synthèse vocale (TTS) et sous-titres sont rangés dans un dossier projet structuré par escale. Par exemple :

```text
Croisiere_Norvege_2026/
├── 01_Hambourg/
│   ├── Images/
│   ├── Videos/
│   ├── Sons/
│   └── TTS/
├── 02_Tromso/
│   ├── Images/
│   ├── Videos/
│   ├── Sons/
│   └── TTS/
├── 03_Molde/
│   ├── Images/
│   ├── Videos/
│   ├── Sons/
│   └── TTS/
└── 99_Generiques/
    ├── Images/
    ├── Videos/
    ├── Sons/
    └── TTS/
```

Cette organisation facilite les sauvegardes, les échanges de fichiers et la recherche sur le disque. Elle doit être créée une première fois sur l’ordinateur, avant l’importation dans DaVinci Resolve.

### Choisir entre dossier source complet et bibliothèque à plat

DaVinci Resolve propose des dossiers virtuels appelés **Bins** dans son Media Pool. Les Bins organisent les fichiers dans le projet, mais ne modifient pas leur emplacement sur le disque. Les modifications effectuées dans les Bins ne déplacent, ne copient et ne renomme donc pas les fichiers sources.

Vous pouvez suivre deux méthodes :

| Méthode | Avantages | Inconvénients | Recommandation |
|---|---|---|---|
| Importer toute l’arborescence | La structure des escales reste visible immédiatement | Les dossiers peuvent devenir nombreux et mélanger les types de médias | Adaptée aux projets dont chaque escale possède une organisation complexe |
| Importer tous les documents dans une même bibliothèque, puis créer des Bins | Une vue centrale à plat, facile à filtrer et à rechercher | La correspondance avec les dossiers physiques doit être maintenue | Recommandée pour les petits projets ou lorsque les fichiers sont nombreux |

Pour une animation organisée par escales, la première option est généralement la plus claire : conservez dans le Media Pool une structure reprenant les escales, puis créez à l’intérieur des sous-Bins `Images`, `Vidéos`, `Sons` et `TTS` si nécessaire.

Si vous choisissez l’import à plat, n’utilisez pas uniquement les noms de fichiers. Renommez les éléments importants avec un préfixe explicite, par exemple `02_Tromso_Panorama01`, `02_Tromso_TTS_Accueil` ou `02_Tromso_AmbianceMer`, puis créez des Bins correspondant aux escales. Cette méthode permet notamment de retrouver rapidement les documents depuis la barre de recherche du Media Pool.

!!! tip "Conseil"

    Pour cet tutoriel, nous recommandons de conserver les dossiers physiques par escale. Dans DaVinci Resolve, nous reproduirons ensuite cette même organisation avec des Bins afin que les chemins sur le disque et la présentation dans le projet restent faciles à comparer.

### Ouvrir la bibliothèque multimédia

1. Lancez le projet créé à l’étape précédente.
2. Cliquez sur la page `Media` dans la barre de pages située en bas de l’écran.
3. Dans le panneau supérieur gauche, vérifiez que la section `Media Storage` affiche les emplacements contenant les médias.
4. Si le dossier racine du projet n’apparaît pas, cliquez avec le bouton droit dans `Media Storage`, puis utilisez `Add Folder` pour ajouter son dossier parent.

Le panneau central affiche les documents détectés sur les disques. Le Media Pool, situé généralement à droite, représente la bibliothèque multimédia du projet DaVinci Resolve. Ce sont les éléments présents dans le Media Pool, et non tous les fichiers visibles dans `Media Storage`, qui peuvent être utilisés dans les timelines.

### Importer les médias par glisser-déposer

1. Dans `Media Storage`, sélectionnez le dossier racine de l’animation, par exemple `Croisiere_Norvege_2026`.
2. Faites glisser chaque dossier d’escale vers le panneau `Media Pool`.
3. Choisissez `Add Folders and Clips` si cette option est proposée afin d’importer également les sous-dossiers.

Une autre méthode consiste à sélectionner les dossiers ou les fichiers dans `Media Storage`, puis à utiliser `Open` ou à les faire glisser directement dans le Media Pool.

Les documents sont alors référencés dans DaVinci Resolve. Ils ne sont pas dupliqués automatiquement. Ne déplacez pas les fichiers sur le disque après l’importation : un média déplacé ou renommé dans l’explorateur Windows devra être lié à nouveau dans DaVinci Resolve.

### Créer une structure avec des Bins

Pour créer un dossier virtuel dans le Media Pool :

1. Faites un clic droit dans une zone vide du Media Pool.
2. Sélectionnez `Add Bin`.
3. Nommez le Bin avec un nom explicite, par exemple `01 - Hambourg`.
4. Ajoutez les sous-Bins `Images`, `Vidéos`, `Sons`, `TTS` et `Composition` si vous souhaitez séparer les types de documents.
5. Faites glisser les clips importés depuis le Media Pool ou les sous-dossiers vers les Bins correspondants.

Une structure recommandée pour l’exemple serait :

```text
Media Pool
├── 00 - Commun
│   ├── Images
│   ├── Sons
│   ├── TTS
│   └── Compositions
├── 01 - Hambourg
│   ├── Images
│   ├── Vidéos
│   ├── Sons
│   └── TTS
├── 02 - Tromso
│   ├── Images
│   ├── Vidéos
│   ├── Sons
│   └── TTS
└── 99 - Generiques
    ├── Images
    ├── Sons
    └── TTS
```

Les noms doivent rester courts, identiques à ceux du dossier physique et numérotés dans l’ordre de l’animation. Cette numérotation garantit que les escales restent dans l’ordre chronologique même si elles sont triées ou affichées dans des listes différentes.

### Définir les informations utiles des médias

Dans le Media Pool, ouvrez au besoin la vue en liste à l’aide du bouton correspondant dans la barre d’outils. Vous pouvez afficher ou masquer des colonnes telles que `Clip Name`, `Duration`, `Frame Rate`, `Resolution`, `Audio`, `Start TC` et `Comments`.

Avant de commencer le montage :

- vérifiez la résolution des images et des vidéos ;
- vérifiez la cadence des vidéos, par exemple `25 fps` ou `29.97 fps` ;
- vérifiez que les fichiers son sont présents en stéréo ou en mono ;
- vérifiez la durée des fichiers TTS ;
- ajoutez les fichiers modifiés dans les formats originaux lorsque plusieurs versions d’une même voix ou d’un même son existent ;
- utilisez une convention de nommage stable : `escale_type_numéro_description`.

Exemple :

```text
02_Tromso_Image_01_Port.tiff
02_Tromso_Video_01_BateauVersQuai.mp4
02_Tromso_Son_01_AmbiancePort.wav
02_Tromso_TTS_01_ArriveeAuPort.wav
```

La même convention peut être utilisée dans les noms des dossiers physiques et des Bins. Elle évite les doublons tels que `final`, `final2` ou `vraifinal`.

### Utiliser les propriétés des clips

Sélectionnez un clip dans le Media Pool, puis cliquez avec le bouton droit et choisissez `Clip Attributes` pour consulter ou modifier :

- la cadence du clip ;
- les pistes audio ;
- le type d’espace colorimétrique ;
- les informations de flux audio ;
- les métadonnées disponibles.

Pour les fichiers TTS, vérifiez notamment que les pistes et la durée sont correctes. Pour les vidéos, vérifiez que les dimensions correspondent à la résolution du projet ou que le redimensionnement du fichier est accepté.

Modifiez les paramètres uniquement lorsque la source nécessite cette correction. Le format du projet UHD reste géré séparément dans `Project Settings`.

### Vérifier la bibliothèque avant le montage

Avant de créer les timelines, vérifiez les points suivants :

- tous les fichiers nécessaires sont présents dans le Media Pool ;
- les fichiers utilisés apparaissent dans le bon Bin ;
- les noms de fichiers permettent de reconnaître leur escale et leur rôle ;
- aucune erreur de lien n’est signalée ;
- les vidéos et les sons portent des noms sans espaces ambigus lorsque cela est possible ;
- les fichiers TTS sont enregistrés dans un format compatible, par exemple WAV ou AIFF ;
- les modifications ultérieures sont effectuées sur une copie ou dans un dossier contrôlé, afin de ne pas perdre la source originale.

Une bibliothèque bien structurée permet de retrouver les médias rapidement, sans modifier le contenu du disque. Une fois les Bins vérifiés, passez à la création des timelines et à l’import des clips dans les pistes vidéo et audio.

## Creation du titre de l'animation multimédia
Créer le titre de l'animation vidéo apparaissant séquentiellement sur l'écran

### Contenu du titre séquentiel

```console
Notre croisière en Norvège 2026

du dimanche 9 au 23 août 2026

Hambourg - Tromso - Molde- Longyearbyen -
Honningsvag - Olden - Stavanger- Hambourg




```
### Création de la Composition Fusion

1. Ouvrir le menu `Effects` en cliquant sur le `Bouton magique` dans la barre de menu supérieure
<figure style="margin: 1em 0; width: 100%;">
  <img src="../assets/images/Titel_FusionComposition_OpenEffectsMenu.png" alt="Titel_FusionComposition_OpenEffectsMenu" style="display: block; width: 75%; height: auto;">
  <figcaption>Titel_FusionComposition_OpenEffectsMenu</figcaption>
</figure>

2. Dans le menu `Effects`, ouvrir le répertoire `Toolbox`, puis sélectionner l'outil `Effects`

<figure style="margin: 1em 0; width: 100%;">
  <img src="../assets/images/Titel_FusionComposition_EffectMenu_Effect.png" alt="Titel_FusionComposition_EffectMenu_Effect" style="display: block; width: 75%; height: auto;">
  <figcaption>Titel_FusionComposition_EffectMenu_Effect</figcaption>
</figure>

3. Dans le groupe `Effects`, cliquer sur bouton `Fusion Composition`
<figure style="margin: 1em 0; width: 100%;">
  <img src="../assets/images/Titel_FusionComposition_Effect_FusionComposition.png" alt="Titel_FusionComposition_Effect_FusionComposition" style="display: block; width: 75%; height: auto;">
  <figcaption>Titel_FusionComposition_Effect_FusionComposition</figcaption>
</figure>

4. Déplacer le curseur rouge de la Timeline sur le temps correspondant au début souhaité de la composition (dans l'exemple: 01:00:33:16 correspondant à 33 secondes, 16ième frame).

<figure style="margin: 1em 0; width: 100%;">
  <img src="../assets/images/Titel_FusionComposition_TimelineStart.png" alt="Titel_FusionComposition_TimelineStart" style="display: block; width: 75%; height: auto;">
  <figcaption>Titel_FusionComposition_TimelineStart</figcaption>
</figure>

5. Déplacer le bouton Fusion Composition sur une piste Video de la Timeline (dans l'exemple: Piste V2) et positionner le début de la composition sur la ligne du curseur rouge de la timeline
<figure style="margin: 1em 0; width: 100%;">
  <img src="../assets/images/Titel_FusionComposition_DragToBegin.png" alt="Titel_FusionComposition_DragToBegin" style="display: block; width: 75%; height: auto;">
  <figcaption>Titel_FusionComposition_DragToBegin</figcaption>
</figure>

6. Etendre dans la Timeline le côté droit du rectangle `Fusion Composition` jusqu'au temps correspondant à la fin souhaitée de la composition
<figure style="margin: 1em 0; width: 100%;">
  <img src="../assets/images/Titel_FusionComposition_CompositionEnd.png" alt="Titel_FusionComposition_CompositionEnd" style="display: block; width: 75%; height: auto;">
  <figcaption>Titel_FusionComposition_CompositionEnd</figcaption>
</figure>

7. Ouvrir la composition Fusion en cliquant sur le bouton `Effect` dans la barre de menu en bas de l'écran
<figure style="margin: 1em 0; width: 100%;">
  <img src="../assets/images/Title_FusionComposition_Open-Composition.png" alt="Title_FusionComposition_Open-Composition" style="display: block; width: 75%; height: auto;">
  <figcaption>Title_FusionComposition_Open-Composition</figcaption>
</figure>

La fenêtre Nodes contient par défaut le node `MediaOut1` qui représente la sortie de la composition qui sera affichée dans la piste sélectionnée pour la composition
<figure style="margin: 1em 0; width: 100%;">
  <img src="../assets/images/Title_FusionComposition_NodeMediaOut.png" alt="Title_FusionComposition_NodeMediaOut" style="display: block; width: 75%; height: auto;">
  <figcaption>Title_FusionComposition_NodeMediaOut</figcaption>
</figure>

### Créer l'architecture des nodes pour la création de la page de titre
<figure style="margin: 1em 0; width: 100%;">
  <img src="../assets/images/Title_FusionComposition_NodesArchitecture.png" alt="Title_FusionComposition_NodesArchitecture" style="display: block; width: 100%; height: auto;">
  <figcaption>Title_FusionComposition_NodesArchitecture</figcaption>
</figure>

#### Créer un node
1. Dans la fenêtre Nodes, placer le curseur à la position souhaitée pour le noeud, puis appuyer simultanément sur les touches `Shift + Space` du clavier pour ouvrir la fenêtre de recherche flottante des outils disponibles.
<figure style="margin: 1em 0; width: 100%;">
  <img src="../assets/images/Title_FusionComposition_NodesSearch.png" alt="Title_FusionComposition_NodesSearch" style="display: block; width: 75%; height: auto;">
  <figcaption>Title_FusionComposition_NodesSearch</figcaption>
</figure>

2.  Dans le champ de recherche (en bas de la fenêtre), 1. Saisir tout ou en partie le nom du `tool` souhaité, par exemple `Backgr` pour Background, 2. Sélectionner l'outil (ex. Background(BG)), 3. Appuyer sur le bouton  `Add` pour créer le noeud.
<figure style="margin: 1em 0; width: 100%;">
  <img src="../assets/images/Title_FusionComposition_NodesSelection.png" alt="Title_FusionComposition_NodesSelection" style="display: block; width: 75%; height: auto;">
  <figcaption>Title_FusionComposition_NodesSelection</figcaption>
</figure>

#### Signification des éléments d'un node
<figure style="margin: 1em 0; width: 100%;">
  <img src="../assets/images/Title_FusionComposition_NodeConnectors.png" alt="Title_FusionComposition_NodeConnectors" style="display: block; width: 75%; height: auto;">
  <figcaption>Title_FusionComposition_NodeConnectors</figcaption>
</figure>

Sur la page Fusion de DaVinci Resolve 21, chaque noeud (node) dispose d'éléments visuels normalisés pour gérer les flux d'images et leur affichage. Voici la signification et l'utilisation exacte de chaque connecteur et indicateur :

##### Les Triangles Colorés (Les Entrées / Inputs)
Généralement situés à gauche ou sur le dessus du nœud, ils servent à recevoir des flux de données ou d'images :

**Le triangle JAUNE (Background / Arrière-plan)** : Il correspond au fond de votre composition ou à l'élément situé "en dessous". C'est cette entrée principale qui dicte souvent la résolution et la taille de référence du nœud (par exemple dans un nœud Merge).

**Le triangle VERT (Foreground / Premier plan)** : Il reçoit l'élément superposé "par-dessus" l'arrière-plan. Dans un nœud Merge, c'est spécifiquement sur cet élément que s'applique le paramètre d'opacité (Blend).

**Le triangle BLEU (Effect Mask / Masque d'effet)** : Il sert à brancher un masque de découpe (comme une ellipse, un polygone ou une BSpline) pour restreindre l'action de l'effet ou de la fusion à une zone spécifique de l'image.

##### Le Carré Gris (La Sortie / Output)**
Situé sur le côté droit du nœud, ce carré (souvent gris ou blanc) représente l'unique sortie principale du nœud. 
C'est à partir de ce carré que vous tirez une connexion pour l'envoyer vers l'entrée d'un autre nœud ou vers le nœud final MediaOut.

##### Les 2 Petits Points en bas à gauche (Indicateurs de Viewer)**
Ces deux points situés tout en bas à gauche de chaque nœud sont des témoins et des raccourcis d'affichage pour les deux moniteurs de prévisualisation (Viewers) situés en haut de l'écran :

**Le point de gauche** : Il s'illumine en blanc lorsque le nœud est affiché dans le Viewer de gauche. Vous pouvez l'y envoyer en sélectionnant le nœud et en appuyant sur la touche 1 du clavier.

**Le point de droite** : Il s'illumine en blanc lorsque le nœud est affiché dans le Viewer de droite. Vous pouvez l'y envoyer en appuyant sur la touche 2.

**Utilisation** : Cliquer directement sur l'un de ces points ou utiliser les touches 1 et 2 permet de comparer instantanément deux étapes de votre chaîne de traitement (par exemple, voir vos rushes bruts à gauche et le résultat final du Merge à droite). Si aucun point n'est allumé, le nœud n'est visible dans aucun des deux écrans.

##### Vue d'ensemble des éléments d'un node**

| Connecteur     | Nom               | Signification                                  |
| :------------- | :---------------- | :--------------------------------------------- |
| Triangle jaune | Background        | Couche inférieure                             |
| Triangle vert  | Foreground        | Couche supérieure                              |
| Triangle bleu  | Effect Mask       | Masque de découpe (ellipse, polygone, BSpline) |
| Carré gris     | Output            | Unique sortie principale du noeud.             |
| 2 points       | Viewer Indicators | Point gauche / droit = viewer gauche / droit   |

#### Créer le Node Background1
1.  Dans la fenêtre Nodes, sélectionner le noeud nouvellement ajouté, par exemple `Background1`. Le noeud sélectionné devient encadré de rouge.
<figure style="margin: 1em 0; width: 100%;">
  <img src="../assets/images/Title_FusionComposition_NodeBackground.png" alt="Title_FusionComposition_NodeBackground" style="display: block; width: 75%; height: auto;">
  <figcaption>Title_FusionComposition_NodeBackground</figcaption>
</figure>

2.  Dans la barre de menu en haut de l'écran, activer l'`Inspector` en cliquant sur le bouton correspondant (voir flèche rouge)
<figure style="margin: 1em 0; width: 100%;">
  <img src="../assets/images/Title_FusionComposition_NodesInspector.png" alt="Title_FusionComposition_NodesInspector" style="display: block; width: 75%; height: auto;">
  <figcaption>Title_FusionComposition_NodesInspector</figcaption>
</figure>

Le Background du titre est noir, par conséquent il faut placer les curseurs des couleurs `Red`, `Green` et `Blue` à zéro soit en glissant le curseur tout à gauche, soit en saisissant la valeur `0.0` dans la fenêtre à droite.

Le curseur `Alpha` doit être positionné au maximum (valeur `1.0`) pour que le fond d'écran soit totalement opaque. Une valeur 0.0 signifie que le fond d'écran est transparent.

| Alpha |   Fond d'écran   |
| :---: | :--------------: |
|  0.0  |   Transparent    |
|  0.5  | Semi-transparent |
|  1.0  |      Opaque      |

#### Créer le Node Text1
1. Dans la fenêtre Nodes, placer le curseur à la position souhaitée pour le noeud, puis appuyer simultanément sur les touches `Shift + Space` du clavier pour ouvrir la fenêtre de recherche flottante des outils disponibles.

2. Pour créer le node `Text+` : Entrer `Text` dans le champ de recherche, puis sélectionner l'outil `Text+`, puis appuyer sur le bouton  `Add` pour créer le noeud.
Le node est automatiquement nommé `Text1`, mais pour des compositions complexes, il est préférable de renommer le node avec un nom significatif, par exemple `TitelText`
3. Dans l'Inspector, modifier les paramètres des groupes (menu icons) suivants:

**Groupe Text**
Le groupe `Text` permet principalement de rédiger le texte, sa couleur et sa taille.
 
<figure style="margin: 1em 0; width: 100%;">
  <img src="../assets/images/Titel_FusionComposition_NodeText_Text.png" alt="Titel_FusionComposition_NodeText_Text" style="display: block; width: 75%; height: auto;">
  <figcaption>Titel_FusionComposition_NodeText_Text</figcaption>
</figure>

1. Dans le champ `Text`, entrer la première ligne du titre (ex: `Croisière Norvège 2026`)
2. Sélectionner la couleur du texte (ex: `White` / blanc)
3. Régler le curseur du paramètre `Size `pour que la taille des caractères corresponde à la taille souhaitée (ex. `0.0998`)

**Groupe Layout**
Le groupe `Layout` permet principalement de positionner le texte sur l'écran.

<figure style="margin: 1em 0; width: 100%;">
  <img src="../assets/images/Titel_FusionComposition_Text1_Layout.png" alt="Titel_FusionComposition_Text1_Layout" style="display: block; width: 75%; height: auto;">
  <figcaption>Titel_FusionComposition_Text1_Layout</figcaption>
</figure>

Dans les champ `Center X / Y`, positionner le centre du texte (X: axe horizontal / Y: axe vertical) pour qu'il soit affiché comme première ligne du titre:
1. Paramètre X: 0.5 (centre horizontal)
2. Paramètre Y: 0.785794 (hauteur verticale)

#### Créer le Node Merge1

Le node Merge permet de superposer la sortie du node `Background` (background noir) connecté sur son triangle jaune (Input couche inférieure) à la sortie du node `Text1` connecté sur son triangle vert (Input couche supérieure). Il permet également de faire apparaître le texte à un moment précis de l'animation.

Pour créer le node `Merge`:

1. Dans la fenêtre Nodes, placer le curseur à la position souhaitée pour le noeud, puis appuyer simultanément sur les touches `Shift + Space` du clavier pour ouvrir la fenêtre de recherche flottante des outils disponibles.

2. Pour créer le node `Merge` : Entrer `Merge` dans le champ de recherche, puis sélectionner l'outil `Merge`, puis appuyer sur le bouton  `Add` pour créer le noeud.
Le node est automatiquement nommé `Merge1`, mais pour des compositions complexes, il est préférable de renommer le node avec un nom significatif, par exemple `TextAnimation1`

3. Dans l'Inspector, modifier les paramètres des groupes (menu icons) suivants:

**Groupe Merge**
Dans le  groupe Merge, seul le paramètre `Blend` est utilisé pour faire apparaître le texte à un moment précis de l'animation.
Le principe consiste à configurer le paramètre Blend dans la Timeline pour que le texte n'apparaisse qu'à un temps donné:

| Timeline [s] | Blend [0-1] | Explication                |
| ------------ | ----------- | -------------------------- |
| 00:05:00     | 0.0         | Le texte n'est pas affiché |
| 00:15:00     | 1.0         | Le texte est affiché       |


<figure style="margin: 1em 0; width: 100%;">
  <img src="../assets/images/Titel_FusionComposition_Node-Merge.png" alt="Titel_FusionComposition_Node-Merge" style="display: block; width: 75%; height: auto;">
  <figcaption>Titel_FusionComposition_Node-Merge</figcaption>
</figure>

**Utilisation de la Timeline dans Fusion Composition**
<figure style="margin: 1em 0; width: 100%;">
  <img src="../assets/images/Titel_FusionComposition_Merge-Timeline.png" alt="Titel_FusionComposition_Merge-Timeline" style="display: block; width: 75%; height: auto;">
  <figcaption>Titel_FusionComposition_Merge-Timeline</figcaption>
</figure>

| No  | Designation              | Description                                    |
| --- | ------------------------ | ---------------------------------------------- |
| 1   | Begin Frame Number       | No de frame au début de la composition         |
| 2   | End Frame Number         | No de frame à la fin de la composition         |
| 3   | Current Frame Number     | No de frace actuelle du curseur de la Timeline |
| 4   | Merge Begin Frame Number | (1) No de frame au début du Merge                  |
| 5   | Merge End Frame Number   | (2) No de frame à la fin du merge |

(1) Le texte apparaît en transparence au point 4
(Blend = 0.0 -> Affichage transparent)
(2) Le texte apparaît en pleine saturation au point 5
(Blend = 1.0 -> Affichage opaque)

**Control Transition Recording Principles**
Si la valeur d'un contrôle (ex: Blend) doit changer dans le temps, par exemplek le contrôle Blend doit passer en 2 secondes de 0.0 (texte transparent) à 1.0 (texte opaque), il faut utiliser l'enregistreur de transitions symbolisé par des losanges en regard de la valeur d'un contrôle.

Si le losange d'un contrôle (ex. Blend) est cliqué:

- le losange s'allume et devient rouge `⧫`
- la frame pointée par le curseur de la timeline devient une `Keyframe`;
- l'enregistreur de transition est activé;
- la valeur du contrôle est enregistrée dans la Keyframe (ex. `Keyframe 48 : Blend = 0.0`)

Dès que le curseur de la timeline est déplacé dans les frames suivante (ex. Frame 49):
- le losange s'éteint `⬨` ;
- l'enregistreur de transition reste actif;
- un signe `❰` apparaît à gauche du losange`⬨` (`❰⬨`) indiquant qu'une Keyframe se trouve précédemment dans la timeline

Dès que la valeur du contrôle est modifiée manuellement (ex. Blend = 1.0):

- le losange s'allume `⧫`;
- la frame pointée par le curseur de la timeline devient une `Keyframe`
- l'enregistreur de transition est désactivé
- la valeur du contrôle est enregistrée dans la Keyframe (ex. `Keyframe 96 : Blend = 1.0`)
- les valeurs du contrôle pour les frames intermédiaires (entre 2 Keyframes) sont interpôlés automatiquement

La fonction enregistrement de transition fonctionne selon le principe suivant:

| Frame | Kframe | Blend |⬨⧫| Record |                                              Comments                                               |
| :---: | :---: | :---: | :---: | :---: | :--- |
|  46   |        |  0.0  |  ⬨   |   N    |                                      Default value Blend = 0.0                                      |
|  47   |        |  0.0  |  ⬨   |   N    |                                      Default value Blend = 0.0                                      |
|  48   |   48   |  **0.0**  |  ⧫   |   Y    |       ⬨clicked, Keyframe created, Recording started, Blend value stored, transition started        |
|  49   |        |  *0.02*  | ❰⬨  |   Y    |                       Recording active, Blend value automatically linear interpoled                        |
|  50   |        |  *0.04*  | ❰⬨  |   Y    |                       Recording active, Blend value automatically linear interpoled                        |
|  ...  |        |  *...*  | ❰⬨  |   Y    |                       Recording active, Blend value automatically linear interpoled                        |
|  95   |        |  *0.98*  | ❰⬨  |   Y    |                       Recording active, Blend value automatically linear interpoled                        |
|  96   |   96   |  **1.0**  |  ⧫   |   Y    | Blend value modified, Keyframe created, Recording stopped, Blend value stored, transition terminated |
|  97   |        |  1.0  | ❰⬨  |   N    |                                           Keyframe before                                           |
|  98   |        |  1.0  | ❰⬨  |   N    |                                           Keyframe before                                           |
|  ...  |        |  1.0  | ❰⬨  |   N    |                                           Keyframe before                                           |


<figure style="margin: 1em 0; width: 100%;">
  <img src="../assets/images/TransitionRecordingPrinciples.png" alt="TransitionRecordingPrinciples" style="display: block; width: 100%; height: auto;">
  <figcaption>TransitionRecordingPrinciples</figcaption>
</figure>


**Paramétrage du contrôle Blend**
Objectifs:
- Le texte commence à apparaître (Blend = 0.0) 2 secondes après le début de la composition (2 secondes x 24 fps = `Frame 48`)
- Le texte est affiché en pleine saturation (Blend = 1.0) 4 secondes après le début de l'apparition (2 s + 4 s = 6 s x 24 fps = `Frame 144`)

<figure style="margin: 1em 0; width: 100%;">
  <img src="../assets\images\Titel_FusionComposition_Merge-Blend-Principle.png" alt="Titel_FusionComposition_Merge-Blend-Principle" style="display: block; width: 100%; height: auto;">
  <figcaption>Titel_FusionComposition_Merge-Blend-Principle</figcaption>
</figure>

**Marche à suivre pour le setting Blend**
1. Placer le curseur de la Timeline au début de l'animation Blend (le texte commence à apparaître après 2s correspondant à la `Frame 48.0` [2s x 24 fps = 48])
<figure style="margin: 1em 0; width: 100%;">
  <img src="../assets/images/Titel_FusionComposition_Merge_Blend-Increase-Beging.png" alt="Titel_FusionComposition_Merge_Blend-Increase-Beging" style="display: block; width: 75%; height: auto;">
  <figcaption>Titel_FusionComposition_Merge_Blend-Increase-Beging</figcaption>
</figure>

2. Contrôler que le curseur du contrôle `Blend` soit à la position 0.0 (opacité texte = 0 % / le texte n'apparaît pas)
<figure style="margin: 1em 0; width: 100%;">
  <img src="../assets/images/Titel_FusionComposition_Merge_Blend-Increase-0.png" alt="Titel_FusionComposition_Merge_Blend-Increase-0" style="display: block; width: 75%; height: auto;">
  <figcaption>Titel_FusionComposition_Merge_Blend-Increase-0</figcaption>
</figure>

3. Lancer l'enregistreur du contrôle Blend en cliquant sur le losange qui devient rouge (Keyframe créé, enregistreur transition activé)
<figure style="margin: 1em 0; width: 100%;">
  <img src="../assets/images/Titel_FusionComposition_Merge_Blend_Increase-Register.png" alt="Titel_FusionComposition_Merge_Blend_Increase-Register" style="display: block; width: 75%; height: auto;">
  <figcaption>Titel_FusionComposition_Merge_Blend_Increase-Register</figcaption>
</figure>

4. Déplacer le curseur de la Timeline à la fin de l'animation d'augmentation du Blend, ce qui correspond à la `Frame 96.0` (2s début + 2s animation = 4s x 24 fps = 96).
<figure style="margin: 1em 0; width: 100%;">
  <img src="../assets/images/Titel_FusionComposition_Merge_Blend-Increase-EndFrame.png" alt="Titel_FusionComposition_Merge_Blend-Increase-EndFrame" style="display: block; width: 75%; height: auto;">
  <figcaption>Titel_FusionComposition_Merge_Blend-Increase-EndFrame</figcaption>
</figure>

5. Le losange rouge s'éteint automatiquement lorsque l'on déplace le curseur de la Timeframe et une flèche à gauche indique qu'une Keyframe précède dans la timeline
<figure style="margin: 1em 0; width: 100%;">
  <img src="../assets/images/Titel_FusionComposition_Merge_Blend-Increase-End-Mark.png" alt="Titel_FusionComposition_Merge_Blend-Increase-End-Mark" style="display: block; width: 75%; height: auto;">
  <figcaption>Titel_FusionComposition_Merge_Blend-Increase-End-Mark</figcaption>
</figure>

6. Placer le curseur du contrôle Blend au maximum (1.0) pour que le texte apparaisse 100% opaque sur l'écran
<figure style="margin: 1em 0; width: 100%;">
  <img src="../assets/images/Titel_FusionComposition_Merge_Blend-Increase-Max.png" alt="Titel_FusionComposition_Merge_Blend-Increase-Max" style="display: block; width: 75%; height: auto;">
  <figcaption>Titel_FusionComposition_Merge_Blend-Increase-Max</figcaption>
</figure>

7. Cliquer sur le bouton `Spline` du menu en haut de l'écran pour activer le `Spline Viewer`
<figure style="margin: 1em 0; width: 100%;">
  <img src="../assets/images/Titell_FusionComposition_Merge_Blend-Spline-Viewer.png" alt="Titell_FusionComposition_Merge_Blend-Spline-Viewer" style="display: block; width: 75%; height: auto;">
  <figcaption>Titell_FusionComposition_Merge_Blend-Spline-Viewer</figcaption>
</figure>

8. Contrôler dans le Spline Viewer que l'animation du contrôle Blend est configurée correctement et corresponde au graphique ci-dessous.
<figure style="margin: 1em 0; width: 100%;">
  <img src="../assets/images/Titel_FusionComposition_Merge_Blend-SplineCheck.png" alt="Titel_FusionComposition_Merge_Blend-SplineCheck" style="display: block; width: 75%; height: auto;">
  <figcaption>Titel_FusionComposition_Merge_Blend-SplineCheck</figcaption>
</figure>

- Cocher la case Blend pour activer la courbe d'animation
- Le premier point du graphe correspond au début de l'animation (Blend = 0 / Frame = 96
- Le deuxième point du graphe correspond à la fin de l'animation (Blend = 1 / Frame = 96)
- La ligne entre les deux points est une droite correspondant à une interpolation linéaire dans le temps de la valeur du contrôle Blend (le texte va apparaître graduellement à l'écran)


## Creation d'un titre de thème animé
Pour présenter un nouveau thème dans une animation (ex. Nouvelle escale dans une croisière), il est intéressant de trouver une image sybolisant le thème et de superposer un titre qui apparaît 2 secondes après l'apparition de l'image, puis grandit, se stabilise, puis disparaît 2 secondes avant la fin de la séquence. L'aspect dynamique du titre qui grandit attire l'attention du spectateur sur le nouveau thème qui sera visionné.

### Pistes pour créer un titre de thème
La création du titre de thème requière 2 pistes:
- Piste V1 pour l'affichage de l'image représentant le thème (Background)
- Piste V2 pour la superposition du titre de thème (Superposition)

#### Piste V1 (Image de thème)
Dans la fenêtre d'édition (Outil `Edit` dans la barre de menu inférieure):

1. Placer l'image du thème sur la piste V1.

*Note:
En règle générale, le titre de thème apparaît pendant 12 secondes, dont 2 secondes pour apparaître, 4 secondes pour le zoom, 4 secondes de stabilité, puis 2 secondes pour disparaître. L'image paraît 2 secondes avant et après la disparition du titre, soit 4 secondes de plus que le titre, à savoir 16 secondes:*

|01|02|03|04|05|06|07|08|09|10|11|12|13|14|15|16|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
|||titre|**titre**|**titRE**|**tiTRE**|**tITRE**|**TITRE**|**TITRE**|**TITRE**|**TITRE**|**TITRE**|**TITRE**|TITRE|||

Sur la timeline de la fenêtre d'édition, fixer la durée de diffusion de l'image à **16 secondes**.

2. Positionner le curseur de la Timeline au début de l'image de la piste V1
3. Placer une composition Fusion (`Effects / Fusion Composition`) sur la piste V2 et veiller à ce qu'elle débute à la position du curseur de la Timeline.
4. Cliquer sur la composition Fusion et allonger sa durée à l'aide de la souris pour qu'elle corresponde à la durée de l'image de base de la piste V1
5. Dans la barre de menu inférieure, cliquer sur l'outil `Fusion` pour faire apparaître la fenêtre de composition à l'écran.

#### Piste V2 (Fusion Composition)
##### Séquencement d'animation du titre

|Temps[s]|Frame|Contenu|Explications|
|---:|---:|:---|:---|
|0|00|Piste V1: Image thème|Début de l'image thème|
|2|48|Piste V2: Fusion composition / Merge Blend|Keyframe avec Blend = 0.0|
|4|96|Piste V2: Fusion composition / Merge Blend|Keyframe avec Blend = 1.0|
|4|96|Piste V2: Fusion composition / Transpose zoom|Keyframe avec Transpose = 0.0|
|8|192|Piste V2: Fusion composition / Transpose zoom|Keyframe avec Transpose = 1.0|
|12|288|Piste V2: Fusion composition / Merge Blend|Keyframe avec Merge = 1.0|
|14|336|Piste V2: Fusion composition / Merge Blend|Keyframe avec Merge = 0.0|
|16|384|Piste V1: Image thème|Fin de l'image thème|

##### Schéma des nodes

En utilisant la combinaison de touches `SHIFT+SPACE` dans la fenêtre `Nodes`, ajouter et connecter les Nodes en respectant le code couleur des triangles pour créer le schéma ci-dessous:

<figure style="margin: 1em 0; width: 100%;">
  <img src="../assets/images/ThemaTitle_SchemaNodes.png" alt="ThemaTitle_SchemaNodes" style="display: block; width: 100%; height: auto;">
  <figcaption>ThemaTitle_SchemaNodes</figcaption>
</figure>

##### Node Background1
Le node `Background` sert à créer un fond pour la composition Fusion. Ce fond doit être transparent pour être superposé à l'image du thème.

<figure style="margin: 1em 0; width: 100%;">
  <img src="../assets/images/ThemaTitle_NodeBackground.png" alt="ThemaTitle_NodeBackground" style="display: block; width: 75%; height: auto;">
  <figcaption>ThemaTitle_NodeBackground</figcaption>
</figure>

|Control|Value|Explanation|
|:---|:---:|:---|
|Red|0.0|Red RGB value must be 0.0 for transparent color|
|Green|0.0|Green RGB value must be 0.0 for transparent color|
|Blue|0.0|Blue RGB value must be 0.0 for transparent color|
|Alpha|0.0|Alpha channel value must be 0.0 for transparent color|

##### Node Text1
Le note `Text` sert à créer le texte du thème (ex. Escale à Molde)

<figure style="margin: 1em 0; width: 100%;">
  <img src="../assets/images/ThemaTitle_NodeText.png" alt="ThemaTitle_NodeText" style="display: block; width: 75%; height: auto;">
  <figcaption>ThemaTitle_NodeText</figcaption>
</figure>

|Control|Value|Explanation|
|:---|:---|:---|
|Text|Thema Title|Enter the thema title to appear on the background image|
|Font|Arial|Select the title Font to be applied|
|Style|Bold|Select the text style to be applid: bold, italic|
|Color|White|Select the title color to be applied|
|Size|0.12|Select the title character size|

##### Node Transform1
Le node Transform sert à zoomer progressivement sur le titre du thème entre la quatrième et la huitième seconde (4 secondes de zoom).

<figure style="margin: 1em 0; width: 100%;">
  <img src="../assets/images/ThemeTitle_NodeTransform_Size.png" alt="ThemeTitle_NodeTransform_Size" style="display: block; width: 100%; height: auto;">
  <figcaption>ThemeTitle_NodeTransform_Size</figcaption>
</figure>

Utiliser l'enregistreur de transition (losange) du contrôle `Size` pour créer le zoom du titre du thème.

**Paramétrage du contrôle Size**
|Keyframe|Size|Explanation|
|:---:|---:|:---|
|96|0.75|Text size at the beginning of transition|
|192|1.00|Text size at the end of transition|

**Contrôle de la transition avec le Spline Editor**
1. Activer la fenêtre du Spline Editor:
<figure style="margin: 1em 0; width: 100%;">
  <img src="../assets/images/ThemaTitle_Transform_Size-MenuSpline.png" alt="ThemaTitle_Transform_Size-MenuSpline" style="display: block; width: 100%; height: auto;">
  <figcaption>ThemaTitle_Transform_Size-MenuSpline</figcaption>
</figure>

2. Cocher les champs Transform1 et Size pour faire apparaître la courbe de transition du contrôle Size.
3. Contrôler que la courbe de transition ait l'apparence suivante:
<figure style="margin: 1em 0; width: 100%;">
  <img src="../assets/images/ThemaTitle_Transform_Size-Spline-Check.png" alt="ThemaTitle_Transform_Size-Spline-Check" style="display: block; width: 100%; height: auto;">
  <figcaption>ThemaTitle_Transform_Size-Spline-Check</figcaption>
</figure>

|Ref|Parameter|Explanation|
|---|---|---|
|1|Transform/Size|Check both parameters to display Size graph|
|2|Timeline cursor|Place the cursor between frames 96 (4s) and 192 (8s)|
|3|Size begin|Check Size = 0.75 at Frame 96|
|4|Size End|Check Size = 1.00 at Frame 192|

##### Node Merge1
Le node `Merge1` sert à afficher progressivement, à l'aide du contrôle `Blend`, le titre du thème, de la deuxième seconde (Titre 100% transparent) à la dixième seconde (Titre 100% opaque)

<figure style="margin: 1em 0; width: 100%;">
  <img src="../assets/images/ThemaTitle_Node-Merge.png" alt="ThemaTitle_Node-Merge" style="display: block; width: 100%; height: auto;">
  <figcaption>ThemaTitle_Node-Merge</figcaption>
</figure>

Utiliser l'enregistreur de transition (losange) du contrôle `Blend` pour créer l'apparition et la disparition du titre du thème.

**Paramétrage du contrôle Blend**
|Keyframe|Time|Blend|Explanation|
|---:|---:|---:|:---|
|48|2|0.0|Text full transparent at the beginning of first transition|
|96|4|1.0|Text full opaque at the end of first transition|
|288|8|1.0|Text full opaque at the beginning of second transition|
|336|10|0.0|Text full transparent at the end of second transition|

## Créer un trajet progressif sur une carte satellite
Créer un trajet qui s'affiche dynamiquement sur une carte satellite et qui représente le parcours effectué par un moyen de transport tel que voiture, avion, bateau, train, vélo, moto ou à pied. Les noms et lieux de passage sont affichés dynamiquement le long du trajet. Une icône correspondant au moyen de transport est également affichée et suit le trajet sur la carte.

Il existe plusieurs outils pour créer des trajets dynamiques, tels que:
- Google Map Pro Track
- Kurviger
- TrailReplay
- **daVinci Resolve / Effect / Fusion composition**

Pour ce document consacré à daVinci Resolve, seul l'outil Fusion Composition sera présenté. Les autres outils seront présentés dans des documents correspondants.

### Principes de base pour la création de trajets progressifs
- Un trajet est décomposé en tronçons successifs correspondant aux étapes du parcours (ex: un tronçon correspond à la route entre deux lieux pour un trajet en voiture ou au trajet d'une navire entre deux escales)
- Chaque tronçon contient 4 groupes de nodes:
  - une figure géométrique (ellipse) pour afficher le lieu de départ, de passage ou d'arrivée
  - un texte pour afficher le lieu de départ, de passage ou d'arrivée
  - une courbe (ex. courbe de Bézier) pour afficher dynamiquement la trace sur la carte
  - une icône (ex. navire) pour afficher dynamiquement le moyen de transport le long de la trace
- Chaque tronçon est placé sur une piste vidéo propre
- La carte de base du trajet est placée sur une piste vidéo propre
- Le premier tronçon sert de modèle (template) pour les tronçons suivants du fait que les Keyframes sont les mêmes. Seuls les noms (Node Text+) et la trace du tronçon (BSpline) changent
- Chaque tronçon est prolongé temporellement sur sa piste pour se terminer en même temps que le dernier tronçon
- Le trajet final affiché sur écran résulte de la superposition des pistes vidéos de la carte de base et des tronçons
- Le trajet correspond à une suite temporelle de tronçons le long de la timeline

<figure style="margin: 1em 0; width: 100%;">
  <img src="../assets/images/Track_SchemaNodes-Principles.png" alt="Track_SchemaNodes-Principles" style="display: block; width: 100%; height: auto;">
  <figcaption>Track_SchemaNodes-Principles</figcaption>
</figure>

### Timeline standard d'un tronçon
|Time|Key-Frame|Node|Contrôle|Value|Explanation|
|---:|---:|:---|:---|:---|:---|
|01|24|Merge_Text_Molde|Blend|0.0|Text 100% transparent|
|01|24|Merge_Ellipse_Molde|Blend|0.0|Circle 100% transparent|
|03|72|Merge_Text_Molde|Blend|1.0|Text 100% opaque (Transition 2 secondes)|
|03|72|Merge_Ellipse_Molde|Blend|1.0|Circle 100% opaque (Transition 2 secondes)|
|°13|312|BSpline_Molde|Length|0.0|Trace 0%|
|13|312|Transform|Displacement|0.0|Icône moyen de transport en début de trace|
|°°17|408|BSpline_Molde|Length|1.0|Trace 100% (Transition 4 secondes)|
|17|408|Transform|Displacement|1.0|Icône moyen de transport en fin de trace|
|18|432|<none>|n/a|n/a|Fin théorique de la composition Fusion (Durée originale composition 18 secondes / 432 frames)|

*Remarques:
° Le temps entre 3 et 13 secondes (Keyframe 72 à 408) permet d'insérer un texte parlé TTS sur une piste audio pour décrire le lieu de départ et le tronçon parcouru
°° Une fois les compositions Fusion placées sur leur propre Timeline, la fin de chaque tronçon est prolongée jusqu'à la fin du dernier tronçon afin que la trace du tronçon reste affichée jusqu'à la fin de l'animation (sinon, la trace du tronçon précédent disparaît à l'affichage du tronçon suivant)*

### Marche à suivre pour créer un tronçon
- Créer une `Composition Fusion` (Effect / Fusion Composition)
- Placer une carte satellite comme Node `Loader` (MediaIn) dans la fenêtre Nodes
- Placer un node `Background` transparent (Alpha=0)
- Placer un node `Switch` pour commuter entre node `Loader` et `Background` pour allumer / éteindre l'affichage de la carte de base (la carte de base est affichée pour dessiner la trace / la carte de base est éteinte lorsque la trace est dessinée)
- Ajouter un Node `Ellipse` et un Node `Merge` avec le contrôle `Blend` pour afficher dynamiquement une étape / escale (Way Point)
- Ajouter un Node `Text+` et un Node `Merge` avec le contrôle `Blend` pour afficher dynammiquement un nom de lieu
- Ajouter un Node `BSpline` en utilisant le contrôle `Length` pour afficher dynamiquement la trace (Track)
- Publier la courbe BSpline pour pouvoir l'utiliser comme déplacement de l'icône du moyen de transport le long de la trace
- Ajouter un Node `Loader` pour charger l'image du moyen de transport et le combiner avec un node `Background` transparent (alpha = 0) en utilisant un Node `Merge`
- Ajouter un node `Transform` pour dimensioner la taille de l'icône avec le contrôle Size et connecter l'icône sur la trace BSspline publiée précédemmment

*Remarques:*
  *Il est possible de créer tous les Nodes requis pour créer le parcours entier dans une seule et unique composition Fusion, mais la gestion du temps dans la Timeline est compliqué car une petite modification de trajet ou de temps aura des répercussions dans tous les nodes*

  *Il est préférable de décomposer le parcours en tronçons (point de passage, nom du lieu, trajet jusqu'au prochain point de passage) et de créer une composition Fusion par tronçon. Il faut ensuite placer chaque composition Fusion à la suite sur une piste vidéo respective (ex. piste V1 pour la carte satellite de base, piste V2 pour tronçon 1, piste V3 pour tronçon 2). Ainsi une petite modification du tracé ne nécessitera que la modification du tronçon correspondant.*


### Schéma des Nodes principaux pour la création d'un tronçon
La création d'un tronçon du parcours nécessite les Nodes suivants:

|Node|Contenu|Explication|
|---|---|---|
|Loader|Carte satellite|Carte satellite comme fond pour dessiner la trace et positioner le cercle et le nom de lieu|
|Background|Fond transparent|Fond transparent pour afficher la trace en mode production|
|Switch|Input 0 / Input 1|Commutateur Input 0 (carte satellite) / Input 1 (fond tranparent)|
|Text+|Nom du lieu / de l'escale|Nom du lieu qui s'affichera progressivement sur l'écran|
|Ellipse|Red Circle|Position du lieu qui s'affichera progressivement sur l'écran par un point rouge|
|BSpline|Tracé entre 2 lieux|Tracé qui s'affichera dynamiquement entre le lieu actuel et le prochain lieu|
|Loader|Icône du moyen de transport|Icône du moyen de transport qui se déplacera dynamiquement le long de la trace (BSpline)|
|Background|Fond transparent|Fond transparent pour représenter la taille de l'image|
|Transform|Taille et déplacement de l'icône|Taille de l'icône et connexion de l'icône sur la courbe du tracé (BSpline)|

<figure style="margin: 1em 0; width: 100%;">
  <img src="../assets/images/Track_NodesLayout_Part1.png" alt="Track_NodesLayout_Part1" style="display: block; width: 100%; height: auto;">
  <figcaption>Track_NodesLayout_Part1</figcaption>
</figure>

<figure style="margin: 1em 0; width: 100%;">
  <img src="../assets/images/Track_NodesLayout_Part2.png" alt="Track_NodesLayout_Part2" style="display: block; width: 100%; height: auto;">
  <figcaption>Track_NodesLayout_Part2</figcaption>
</figure>


### Timeline pour l'apparition des éléments du tronçon
Chaque tronçon utilise la Timeline suivante:
|Temps|Keyframe|Node|Contrôle|Explications|
|---:|---:|:---|:---|:---|
|01|24|Blend_Text_Hambourg|Blend=0.0|Le texte est 100% transparent|
|01|24|Blend_Ellipse_Hambourg|Blend=0.0|Le cercle rouge est 100% transparent|
|03|72|Blend_Text_Hambourg|Blend=1.0|Le texte est 100% opaque|
|03|72|Blend_Ellipse_Hambourg|Blend=1.0|Le cercle rouge est 100% opaque|
|13|312|BSpline_Hambourg|Length=0.0|La trace rouge n'est pas affichée|
|13|312|Transform|Displacement=0.0|L'icône moyen de transport en position de départ|
|17|408|BSpline_Hambourg|Length=1.0|La trace rouge est entièrement affichée|
|17|408|Transform|Displacement=1.0|L'icône moyen de transport en position d'arrivée'|

<figure style="margin: 1em 0; width: 100%;">
  <img src="../assets/images/Track_Schema_TraceAnimation.png" alt="Track_Schema_TraceAnimation" style="display: block; width: 100%; height: auto;">
  <figcaption>Track_Schema_TraceAnimation</figcaption>
</figure>


### Création du groupe de nodes pour afficher la carte satellite
Ce groupe sert de couche de base dans la composition Fusion pour aider à dessiner la trace d'un tronçon. Une fois la trace dessinée, la carte est éteinte à l'aide du node `Switch`.
Le groupe comprend 3 Nodes:
- Node Loader pour charger la carte satellite
- Node Background pour afficher un fond transparent
- Node Switch pour commuter entre carte satellite et fond transparent

<figure style="margin: 1em 0; width: 100%;">
  <img src="../assets/images/Track_NodesSchema_Group-SatelliteMap.png" alt="Track_NodesSchema_Group-SatelliteMap" style="display: block; width: 100%; height: auto;">
  <figcaption>Track_NodesSchema_Group-SatelliteMap</figcaption>
</figure>

#### Marche à suivre pour créer le Node Loader avec carte satellite
1. Dans la fenêtre Nodes, cliquer sur `SHIFT+SPACE` pour lister les Nodes disponibles, puis chercher *Loader* et cliquer sur l'outil `Loader (LD)` pour créer un Node `Loader` permettant de charger le fichier image (.png) contenant la carte satellite
2. Une fenêtre du `File Explorer Windows` s'ouvre automatiquement et permet de sélectionner le répertoire et le fichier image contenant la carte satellite (ex. `Croisière_Norvege-2026_Itineraire.png`)
3. Cliquer le bouton `Open` pour créer le Node `Loader` qui est nommé automatiquement du nom du fichier (ex. Croisière_Norvege-2026_Itineraire)

<figure style="margin: 1em 0; width: 100%;">
  <img src="../assets/images/Track_SchemaNodes-Loader.png" alt="Track_SchemaNodes-Loader" style="display: block; width: 100%; height: auto;">
  <figcaption>Track_SchemaNodes-Loader</figcaption>
</figure>

4. La fenêtre `Inspector` permet de contrôler le fichier contenant l'image chargée par le Node Loader (ex. `C:\Data\daVinciResolve\CroisiereNorvege\Croisiere_Norvege-2026.png`)

<figure style="margin: 1em 0; width: 100%;">
  <img src="../assets/images/Track_SchemaNodes-Inspector-Loader.png" alt="Track_SchemaNodes-Inspector-Loader" style="display: block; width: 100%; height: auto;">
  <figcaption>Track_SchemaNodes-Inspector-Loader</figcaption>
</figure>



#### Création du Node Background transparent
Le Node `Background` affiche un fond transparent pour n'afficher que la trace du tronçon avec le nom et la position du lieu.

1. Dans la fenêtre `Nodes`, cliquer `SHIFT+SPACE` pour afficher les Nodes disponibles, puis chercher le Node `Background`, puis cliquer sur `Add` pour ajouter ce Node.
2. Dans la fenêtre `Inspector`, saisir les valeurs suivantes pour les contrôles:
   
|Contrôle|Valeur|Explication|
|---|---|---|
|Red|0.0|Aucun signal rouge|
|Green|0.0|Aucun signal vert|
|Blue|0.0|Aucun signal bleu|
|Alpha|0.0|Fond transparent|

#### Création du Node Switch pour la commutation carte ou fond transparent
Le node Switch permet d'afficher soit la carte satellite pour dessiner la trace, soit le fond transparent pour la production. En production, la carte satellite est affichée sur sa propre piste vidéo. Les tronçons sur fond transparent sont superposés sur la carte satellite.

La commutation fonctionne selon les principes suivants:
- Le node `Background` est connecté sur l'entrée 0 (Input0)
- Le node `Loader` (avec carte satellite) est connecté sur l'entrée 1 (Input1)
- La sortie du node `Switch` est branchée sur l'entrée 1 (Input1) pour dessiner le tronçon et placer le lieu et la position du lieu (cercle rouge)
- La sortie du node `Switch` est branchée sur l'entrée 0 (Input0) pour afficher le tronçon, le nom et la position sur fond transparent


<figure style="margin: 1em 0; width: 100%;">
  <img src="../assets/images/Track_SchemaNodes_Switch.png" alt="Track_SchemaNodes_Switch" style="display: block; width: 100%; height: auto;">
  <figcaption>Track_SchemaNodes_Switch</figcaption>
</figure>

1. Cliquer sur `Input1` pour afficher la carte satellite comme fond d'image pour dessiner la trace et positioner le nom de lieu et la position
2. Cliquer sur `Input0` pour afficher un fond transparent en mode production de la vidéo

### Création du groupe Nom de lieu
Le groupe Nom de lieu affiche dynamiquement le nom du lieu de départ, passage ou arrivée.

Le groupe Texte comprend 2 Nodes:
- Node `Text+` pour afficher le texte du lieu de passage
- Node `Merge` pour afficher dynamiquement le nom à l'aide du contrôle Blend

<figure style="margin: 1em 0; width: 100%;">
  <img src="../assets/images/Track_NodesSchema_GroupPlaceName.png" alt="Track_NodesSchema_GroupPlaceName" style="display: block; width: 100%; height: auto;">
  <figcaption>Track_NodesSchema_GroupPlaceName</figcaption>
</figure>


#### Création du Node Text+ (Hambourg)
Le Node Text+ sert à afficher le nom du lieu traversé à l'aide d'un texte qui apparaît progressivement sur la carte satellite

1. Dans la fenêtre `Nodes`, cliquer `SHIFT+SPACE` pour afficher les Nodes disponibles, puis chercher le Node `Text+`, puis cliquere sur `Add` pour ajouter ce Node.
2. Dans la fenêtre `Inspector`:
<figure style="margin: 1em 0; width: 100%;">
  <img src="../assets/images/Track_SchemaNodes-Text-Inspector.png" alt="Track_SchemaNodes-Text-Inspector" style="display: block; width: 100%; height: auto;">
  <figcaption>Track_SchemaNodes-Text-Inspector</figcaption>
</figure>

|Ref.|Control|Explication|
|---:|---|---|
|1|Text|Ajouter le nom du lieu|
|2|Font|Sélectionner le Font et la mise en relief du texte|
|3|Color|Choisir la couleur du texte (ex. white)|
|4|Size|Sélectionner la taille du texte (ex. 0.02)|


3. Dans la fenêtre `Nodes`, sélectionner le Node `Text1`, cliquer le bouton droit de la souris et cliquer sur l'option `Rename` `[F2]` pour renommer le Node selon le format *NodeName_PlaceName* (ex. Text_Hambourg) pour le distinguer dans la fenêtre des Node des prochains Nodes Text+ des autres lieux de passage.


#### Création du Node Merge (Merge_Text_Hambourg)
Le Node Merge sert à afficher progressivement le nom du lieu traversé à l'aide du contrôle `Blend` du Node Merge

1. Dans la fenêtre `Nodes`, cliquer `SHIFT+SPACE` pour afficher les Nodes disponibles, puis chercher le Node `Merge`, puis cliquere sur `Add` pour ajouter ce Node.
2. Dans la fenêtre `Inspector`

<figure style="margin: 1em 0; width: 100%;">
  <img src="../assets/images/Track_SchemaNodes-Merge-Inspector.png" alt="Track_SchemaNodes-Merge-Inspector" style="display: block; width: 100%; height: auto;">
  <figcaption>Track_SchemaNodes-Merge-Inspector</figcaption>
</figure>

3. Paramétrer le contrôle Blend pour que le texte apparaisse progressivement à l'écran (Blend dev0.0 à 1.0)

### Création du groupe Position de lieu
Le groupe Position de lieu sert à afficher dynamiquement le lieu de départ, passage ou arrivée à l'aide d'un cercle rouge.

Le groupe Position de lieu comprend 3 Nodes:
- Node `Ellipse` pour dessiner une figure géométrique (cercle) comme masque
- Node `Background` rouge pour que le masque du cercle apparaîsse en rouge
- Node `Merge` pour afficher dynamiquement la figure géométrique à l'aide du contrôle Blend

<figure style="margin: 1em 0; width: 100%;">
  <img src="../assets/images/Track_NodesSchema_Group-PlacePosition.png" alt="Track_NodesSchema_Group-PlacePosition" style="display: block; width: 100%; height: auto;">
  <figcaption>Track_NodesSchema_Group-PlacePosition</figcaption>
</figure>


#### Création du Node Ellipse pour afficher la position d'un lieu
Le Node `Ellipse` sert à créer un cercle rouge pour indiquer la position d'un lieu en début de tronçon.

1. Dans la fenêtre `Nodes`, cliquer `SHIFT+SPACE` pour afficher les Nodes disponibles, puis chercher le Node `Ellipse`, puis cliquer sur `Add` pour ajouter ce Node.
2. Dans la fenêtre `Inspector`:

<figure style="margin: 1em 0; width: 100%;">
  <img src="../assets/images/Track_SchemaNodes_Ellipse.png" alt="Track_SchemaNodes_Ellipse" style="display: block; width: 100%; height: auto;">
  <figcaption>Track_SchemaNodes_Ellipse</figcaption>
</figure>

1. Vérifier que le contrôle Solid est coché pour que la forme pleine et non pas le contour de la forme soit affichée
2. Déplacer le curseur pour régler la largeur du cercle (Width)
3. Déplacer le curseur pour régler la hauteur du cercle (Height)
4. Dans la fenêtre Viewer affichant la carte satellite, déplacer le pointeur sur la position du lieu à marquer sur la carte (voir ci-dessous comment positioner le pointeur sur la carte satellite)

#### Comment déplacer le pointeur d'un node Ellipse ou Text+ dans le Viewer
Pour positioner un texte ou un cercle correctement, il faut utiliser une fenêtre du viewer, dans laquelle la carte satellite est affichée.

<figure style="margin: 1em 0; width: 100%;">
  <img src="../assets/images/Track_SchemaNodes_Ellipse-Move.png" alt="Track_SchemaNodes_Ellipse-Move" style="display: block; width: 100%; height: auto;">
  <figcaption>Track_SchemaNodes_Ellipse-Move</figcaption>
</figure>

|Objet|Objectif|Réf.|Opération|
|---|---|---|---|
|Carte satellite|Déplacer vers le haut|1|Souris: Roulette vers le haut|
||Déplacer vers le bas|2|Souris: Roulette vers le bas|
||Déplacer vers la gauche|3|Souris: Roulette vers la gauche|
||Déplacer vers la droite|4|Souris: Roulette vers la droite|
||Zoomer / Dézoomer|5|Menu déroulant: Fit / 25% / 50% / 100% / 200%|
|Pointeur de l'objet|Positioner exactement le pointeur|6|Pointeur: déplacer le centre du pointeur indiqué par un cercle rouge vers la position désirée|

#### Création du Node Merge (Ellipse)
Le Node Merge sert à afficher progressivement la position du lieu traversé (cercle rouge) à l'aide du contrôle `Blend` du Node Merge

1. Dans la fenêtre `Nodes`, cliquer `SHIFT+SPACE` pour afficher les Nodes disponibles, puis chercher le Node `Merge`, puis cliquere sur `Add` pour ajouter ce Node.
2. Dans la fenêtre `Inspector`

<figure style="margin: 1em 0; width: 100%;">
  <img src="../assets/images/Track_SchemaNodes-Merge-Inspector.png" alt="Track_SchemaNodes-Merge-Inspector" style="display: block; width: 100%; height: auto;">
  <figcaption>Track_SchemaNodes-Merge-Inspector</figcaption>
</figure>

3. Paramétrer le contrôle Blend pour que le texte apparaisse progressivement à l'écran (Blend dev0.0 à 1.0)

### Création du groupe Tracé
Le groupe Tracé sert à afficher dynamiquement le tracé entre deux lieux de départ, passage ou arrivée à l'aide d'une courbe rouge.

Le groupe Tracé comprend 3 Nodes:
- Node `BSpline` pour afficher dynamiquement le tracé en courbe de Bézier comme masque
- Node `Background` rouge pour afficher le masque sur fond rouge
- Node `Merge` pour afficher le tracé à l'aide du contrôle `Blend`

<figure style="margin: 1em 0; width: 100%;">
  <img src="../assets/images/Track_NodesSchema_Group-Track.png" alt="Track_NodesSchema_Group-Track" style="display: block; width: 100%; height: auto;">
  <figcaption>Track_NodesSchema_Group-Track</figcaption>
</figure>



#### Création du node BSpline
Le node BSpline affiche une courbe rouge représentant le tracé d'une tronçon. La sortie du Node BSpline sert de masque d'entrée pour le Node Background qui lui sert de fond pour la couleur de la courbe.

1. Dans la fenêtre `Nodes`, cliquer `SHIFT+SPACE` pour afficher les Nodes disponibles, puis chercher le Node `BSpline`, puis cliquer sur `Add` pour ajouter ce Node.
2. Dans la fenêtre `Inspector`:

<figure style="margin: 1em 0; width: 100%;">
  <img src="../assets/images/Track_NodesSchema_BSpline.png" alt="Track_NodesSchema_BSpline" style="display: block; width: 100%; height: auto;">
  <figcaption>Track_NodesSchema_BSpline</figcaption>
</figure>

   1. Régler l'épaisseur de la courbe en contrôlant dans le viewer
   2. Activer la courbe solide
   3. L'affichage progressif de la courbe se fait à l'aide du contrôle Length qui définit la portion de la courbe affichée (voir ci-après comment régler cet affichage progressif)
   4. Cliquer sur le losange d'enregistrement d'une keyframe pour annuler l'enregistrement. Remarque importante: la courbe entière ne doit pas se déplacer sur l'image satellite, seuls ses points la constituant seront affichés progressivement.

3. Dans la fenêtre pour l'édition de la courbe (Viewer), dessiner le tracé à l'aide du pointeur représenté par le symble `+` dans le viewer. Le pointeur `+` est automatiquement activé et affiché lors de la création du node `BSpline`

<figure style="margin: 1em 0; width: 100%;">
  <img src="../assets/images/Track_NodesSchema_BSpline_Viewer.png" alt="Track_NodesSchema_BSpline_Viewer" style="display: block; width: 100%; height: auto;">
  <figcaption>Track_NodesSchema_BSpline_Viewer</figcaption>
</figure>


   1. Déplacer le pointeur `+` vers la position du premier point de la courbe (b), puis cliquer sur le bouton gauche de la souris pour enregistrer le premier point.
   2. Le bouton `Click append` (a) est automatiquement activé (le symbole est allumé dans la barre de menu du Viewer BSpline)
   3. Déplacer le pointeur `+` vers la position du deuxième point de la courbe (c), puis cliquer sur le bouton gauche de la souris pour enregistrer ce point. Le bouton `Click append` (a) étant allumé, la courbe est automatiquement prolongée du point précédent vers ce nouveau point.
   4. Répéter l'opération jusqu'au dernier point du tracé de la courbe (d), (e).
   5. Pour enregistrer la courbe (BSpline), cliquer sur le bouton `Insert and modify` (f)
   6. Pour ne plus ajouter de points, mais modifier la position des points existants, cliquer sur le bouton `Modify only` (g), puis déplacer le carré vers la position désirée
   7. Pour enregistrer la courbe complète, cliquer à nouveau sur le bouton `Insert and modify` (f).

Dans l'Inspector:
4. Animer progressivement le tracé en utilisant le contrôle `Length` du Node `BSpline` et la Timeline avec les valeurs suivantes:

|Time|Keyframe|Node|Control|Valeur|Explications|
|---:|---:|:---|:---|---:|:---|
|13|312|BSpline|Length|0.0|Départ du tronçon|
|17|408|BSpline|Length|1.0|Fin du tronçon|

*Remarque:
Contrairement aux nodes `Text+` et `Ellipse` pour lesquels l'animation du nom et de la position du lieu se fait avec le contrôle `Blend` d'un node `Merge`, l'animation d'une courbe se fait avec le contrôle `Length` du node `BSpline`.*


<figure style="margin: 1em 0; width: 100%;">
  <img src="../assets/images/Track_NodesSchema_BSpline-Animation.png" alt="Track_NodesSchema_BSpline-Animation" style="display: block; width: 100%; height: auto;">
  <figcaption>Track_NodesSchema_BSpline-Animation</figcaption>
</figure>

#### Création du Node Merge (BSpline)
Le Node Merge sert à superposer le nom du lieu traversé.

1. Dans la fenêtre `Nodes`, cliquer `SHIFT+SPACE` pour afficher les Nodes disponibles, puis chercher le Node `Merge`, puis cliquere sur `Add` pour ajouter ce Node.
2. Dans la fenêtre `Inspector`, le contrôle `Blend` doit rester à la valeur `1.0` et aucune Keyframe ne doit être enregistrée, car l'animation du tracé se fait avec le contrôle `Length` du Node `BSpline`, et non pas avec le contrôle` Blend` du Node `Merge`.
<figure style="margin: 1em 0; width: 100%;">
  <img src="../assets/images/Track_NodesSchema_Ellipse-Merge.png" alt="Track_NodesSchema_Ellipse-Merge" style="display: block; width: 100%; height: auto;">
  <figcaption>Track_NodesSchema_Ellipse-Merge</figcaption>
</figure>


### Création du groupe Animation de l'icône (Shape Animation)
Le groupe Shape Animation sert à déplacer dynamiquement l'icône du moyen de transport le long du tronçon. Pour le tracé de l'icône, on utilise la même courbe que celle créée pour le tracé (node BSpline du tronçon)

<figure style="margin: 1em 0; width: 100%;">
  <img src="../assets/images/Track_NodesLayout_Part2.png" alt="Track_NodesLayout_Part2" style="display: block; width: 100%; height: auto;">
  <figcaption>Track_NodesLayout_Part2</figcaption>
</figure>

#### Principe de création d'animation d'icône

Le node BSpline publie la courbe (BSpline) à l'aide du contrôle `Click here for Shape Animation` et la rend accessible aux autres noeuds pouvant l'utiliser comme Path Modifier

Le node `Transform` définit à l'aide du contrôle `Center` de l'icône du node `Transform` un chemin (Path) comme courbe pour le déplacement de l'icône, puis connecte ce chemin à la BSpline publiée précédemment à l'aide du contrôle `Click here for Shape Animation`

<figure style="margin: 1em 0; width: 100%;">
  <img src="../assets/images/Track_NodesSchema_IconAnimationPrinciples.png" alt="Track_NodesSchema_IconAnimationPrinciples" style="display: block; width: 100%; height: auto;">
  <figcaption>Track_NodesSchema_IconAnimationPrinciples</figcaption>
</figure>

#### Création du node Loader pour charger l'icône
Le Node `Loader` sert à charger un fichier contenant une image dans le clip vidéo et qui correspond à l'entrée MediaIn.

1. Dans la fenêtre `Nodes`, cliquer `SHIFT+SPACE` pour afficher les Nodes disponibles, puis chercher le Node `Loader`, puis cliquer sur `Add` pour ajouter ce Node.
2. Dans la fenêtre `Filename`, saisir le nom du fichier contenant l'image de l'icône du moyen de transport (par ex. cruise_ship_tbg.png / 512px x 512px)

#### Création du node Background
L'icône du moyen de transport utilisée a en général une dimension de 512px x 512px. Pour pouvoir déplacer cette icône sur toute la surface de la carte satellite (3840px x 2160px), le fichier de l'icône devrait avoir la même taille. Raison pour laquelle un Background transparent de taille 3840px x 2160 px doit être créé et mergé à l'image de l'icône.

1. Dans la fenêtre `Nodes`, cliquer `SHIFT+SPACE` pour afficher les Nodes disponibles, puis chercher le Node `Background`, puis cliquer sur `Add` pour ajouter ce Node.
2. Dans la fenêtre Inspector, saisir les valeurs suivantes pour les contrôlels suivants:

|Node|Contrôle|Valeur|Explication|
|---|---|---|---|
|Background|Red|0.0|Canal Rouge aucun signal|
|Background|Green|0.0|Canal Vert aucun signal|
|Background|Blue|0.0|Canal Bleu aucun signal|
|Background|Alpha|0.0|Canal Alpha transparent|


#### Création du node Merge (Loader - Background)
Ce node `Merge` sert à combiner l'image de l'icône du moyen de transport au Background transparent afin que l'icône puisse être déplacée sur toute la surface de la vidéo.

1. Dans la fenêtre `Nodes`, cliquer `SHIFT+SPACE` pour afficher les Nodes disponibles, puis chercher le Node `Merge`, puis cliquer sur `Add` pour ajouter ce Node.
2. Connecter la sortie du node `Loader` (cruise_ship_tbg.png) sur l'entrée Foreground (flèche verte) du node `Merge`.
3. Connecter la sortie du node `Background` sur l'entrée Background (flèche jaune) du node `Merge`.
4. Dans la fenêtre `Inspector`, laisser les contrôles à leur valeur par défaut.

#### Création du node Transform
Le node `Transform` sert à 3 opérations:
- Fixer la taille de l'icône à l'aide du contrôle `Size`
- Définir une source pour le chemin de l'icône (Qualifier: Path) à l'aide du contrôle `Center` X/Y
- Connecter le chemin de l'icône sur la courbe BSpline du tracé à l'aide du contrôle `ConnectTo`
- Indiquer dans la Timeline quand le déplacement de l'icône le long du chemin doit se faire à l'aide du contrôle Displacement du Qualifier Path du Node Transform.

**Action importante:**
Pour que l'icône puisse suivre le chemin du tracé, la courbe produite par le node BSpline (pour afficher progressivement le tracé) doit être rendue accessible au node Transform en publiant celle-ci (Publish).

Voir chapitre Principe de création d'animation d'icône:

<figure style="margin: 1em 0; width: 100%;">
  <img src="../assets/images/Track_NodesSchema_BSplinePublishPrinciple.png" alt="Track_NodesSchema_BSplinePublishPrinciple" style="display: block; width: 100%; height: auto;">
  <figcaption>Track_NodesSchema_BSplinePublishPrinciple</figcaption>
</figure>


Le paramétrage du Node Transform se fait selon la démarche suivante:

<figure style="margin: 1em 0; width: 100%;">
  <img src="../assets/images/Track_NodesSchema_Transform-Parameter.png" alt="Track_NodesSchema_Transform-Parameter" style="display: block; width: 100%; height: auto;">
  <figcaption>Track_NodesSchema_Transform-Parameter</figcaption>
</figure>


#### Création du Node Merge (Transform)
Le Node Merge sert à superposer l'icône sur le tracé de l'animation.

1. Dans la fenêtre `Nodes`, cliquer `SHIFT+SPACE` pour afficher les Nodes disponibles, puis chercher le Node `Merge`, puis cliquere sur `Add` pour ajouter ce Node.
2. Dans la fenêtre `Inspector`, le contrôle `Blend` doit rester à la valeur `1.0` et aucune Keyframe ne doit être enregistrée, car l'animation du tracé de l'icône se fait avec le contrôle `Displacement` du Path Qualifier du Node `Transform`, et non pas avec le contrôle` Blend` du Node `Merge`.

<figure style="margin: 1em 0; width: 100%;">
  <img src="../assets/images/Track_NodesSchema_Ellipse-Merge.png" alt="Track_NodesSchema_Ellipse-Merge" style="display: block; width: 100%; height: auto;">
  <figcaption>Track_NodesSchema_Ellipse-Merge</figcaption>
</figure>


## Creation d'un générique de fin
Créer un texte déroulant contenant le générique de fin pour une animation.

### 1. Préparation du nœud de texte

<figure style="margin: 1em 0; width: 100%;">
  <img src="../assets/images/FusionComposition_Generic_Nodes.png" alt="FusionComposition_Generic_Nodes" style="display: block; width: 100%; height: auto;">
  <figcaption>FusionComposition_Generic_Nodes</figcaption>
</figure>
Dans la page Fusion, vous verrez par défaut un nœud nommé MediaOut1 qui représente la sortie visuelle vers votre timeline.

Cliquez sur l'icône Texte (représentée par un grand T) pour ajouter un nœud Text+ dans votre espace de travail.

Sélectionnez ce nœud de texte, puis allez dans l'Inspecteur (à droite) pour coller le texte complet de votre générique (Conception, Navire, Dates, etc.).

<figure style="margin: 1em 0; width: 100%;">
  <img src="../assets/images/FusionComposition_Node_Text+.png" alt="FusionComposition_Node_Text+" style="display: block; width: 75%; height: auto;">
  <figcaption>FusionComposition_Node_Text+</figcaption>
</figure>

Reliez la sortie du nœud de texte à l'entrée jaune de MediaOut1 (ou à la flèche verte d'un nœud Merge si vous superposez ce texte sur un arrière-plan).

### 2. Animation du défilement (Scroll)
Pour faire défiler le texte de bas en haut, nous allons animer sa position (le centre) :

Sélectionnez votre nœud Text+, appuyez sur Shift + Espace, tapez Transform et ajoutez ce nœud à la suite.

<figure style="margin: 1em 0; width: 100%;">
  <img src="../assets/images/FusionComposition_Generic_Node_Transform.png" alt="FusionComposition_Generic_Node_Transform" style="display: block; width: 75%; height: auto;">
  <figcaption>FusionComposition_Generic_Node_Transform</figcaption>
</figure>

Placez-vous au tout début de votre composition (Frame 0).

<figure style="margin: 1em 0; width: 100%;">
  <img src="../assets/images/FusionComposition_Transform_Node_TimelineBegin.png" alt="FusionComposition_Transform_Node_TimelineBegin" style="display: block; width: 50%; height: auto;">
  <figcaption>FusionComposition_Transform_Node_TimelineBegin</figcaption>
</figure>

Sélectionnez le nœud Transform. Dans l'Inspecteur, modifiez la valeur Y du paramètre Center (la position) pour descendre votre texte jusqu'à ce qu'il soit complètement caché en bas de l'écran.

Cliquez sur le petit losange à droite de Center pour créer une image clé (le losange devient rouge).

Avancez votre tête de lecture jusqu'à la fin de votre composition (ex: Frame 600 ou à la fin de votre générique).

<figure style="margin: 1em 0; width: 100%;">
  <img src="../assets/images/FusionComposition_NodeTransform_Timeline-End.png" alt="FusionComposition_NodeTransform_Timeline-End" style="display: block; width: 50%; height: auto;">
  <figcaption>FusionComposition_NodeTransform_Timeline-End</figcaption>
</figure>

Modifiez à nouveau la valeur Y du paramètre Center pour faire remonter tout le texte jusqu'à ce qu'il disparaisse en haut de l'écran. L'image clé de fin s'enregistrera automatiquement.

### 3. Réglage de la vitesse (Vitesse constante)
Pour un générique de fin, il est crucial que le texte défile à une vitesse strictement constante du début à la fin.

Ouvrez l'éditeur Spline situé tout en haut à droite de l'interface Fusion.

<figure style="margin: 1em 0; width: 100%;">
  <img src="../assets/images/FusionComposition_Generic_NodeTransform_SplineEditor.png" alt="FusionComposition_Generic_NodeTransform_SplineEditor" style="display: block; width: 75%; height: auto;">
  <figcaption>FusionComposition_Generic_NodeTransform_SplineEditor</figcaption>
</figure>

Cochez la case à côté de votre nœud Transform pour afficher sa courbe d'animation.

Sélectionnez vos images clés en faisant un rectangle de sélection à la souris.

Appuyez sur la touche Shift + L de votre clavier pour activer le mode Linéaire. Vos points seront reliés par une ligne droite, garantissant un défilement continu sans effet d'accélération au début ni de ralentissement à la fin.

<figure style="margin: 1em 0; width: 100%;">
  <img src="../assets/images/FusionComposition_Generic_NodeTransform_SplineLinearCurve.png" alt="FusionComposition_Generic_NodeTransform_SplineLinearCurve" style="display: block; width: 100%; height: auto;">
  <figcaption>FusionComposition_Generic_NodeTransform_SplineLinearCurve</figcaption>
</figure>

### 4. Text Template for End Credits

```console
Titre
Notre croisière en Norvège 2026 avec le MSC Preziosa

Croisiéristes
Hélène Morand
David Morand

Navire de croisière
MSC Preziosa

Région visitée
Croisière en Norvège

Dates
Du 9 au 23 août 2026

Itinéraire de 14 jours
Départ de Hambourg
Escales :
- Molde
- Tromso
- Longyearbyen
- Honningsvag
- Olden
- Stavanger
Retour à Hambourg

Conception - Réalisation - Production
Jacques Morand

Textes et Narration
Jacques Morand

Sources Images - Vidéos - Audio - Textes
Vidéos et photographies personnelles
Images d'illustration : Pexel
Fond sonore: Libravox
Textes: documentation MSC

Outils de composition
daVinci Resolve 21
ClipChamp TTS
Google Earth
Kurviger
TrailReplay
GPX Studio



Une réalisation de Jacques Morand © 2026.
Vidéo à usage personnel et non commercial.
```

Nouveau paragraphe