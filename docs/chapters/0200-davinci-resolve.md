# Tutorial daVinci Resolve 21


!!! note Note

    Ce tutoriel daVinci Resolve 21 est spécifique à la création d'animations multimédias d'événements tels que voyage, croisière, mariage, vacances, randonnées, anniversaires en utilisant le logiciel daVinci Resolve.
    Il n'a pour but de présenter toutes les fonctionalités de daVinci Resolve, mais uniquement celles nécessaires à la création d'animations vidéo pour des événements.
    Il est donc recommandé de suivre un cours complet sur daVinci Resolve pour comprendre toutes les fonctionnalités du logiciel.


## Résumé

Ce tutoriel présente la création d’animations multimédias avec **DaVinci Resolve 21** dans Fusion. Il explique notamment la réalisation de titres séquentiels, de titres thématiques animés, de trajets dynamiques sur carte satellite et de génériques de fin défilants.

Le document détaille l’utilisation des nœuds Fusion (`Background`, `Text+`, `Transform`, `Merge`, `Ellipse`, `BSpline`, `Loader`, `Switch`), des connecteurs, des images clés et des courbes d’interpolation. Les animations reposent sur des paramètres temporels tels que `Blend`, `Size`, `Length`, `Displacement` et `Center`, afin de contrôler apparitions, zooms, tracés, déplacements d’icônes et défilement du texte.

Pour les trajets, chaque tronçon est traité comme une composition Fusion indépendante, composée d’un lieu, d’un nom, d’une courbe de déplacement et d’une icône représentant le moyen de transport. Cette approche facilite les modifications et permet de superposer progressivement plusieurs tronçons sur une carte satellite. Enfin, le générique de fin utilise un nœud `Text+` associé à un `Transform` pour assurer un défilement vertical constant grâce à une courbe linéaire dans le Spline Editor.


## Les 8 pages de DaVinci Resolve

<span style="display: block; margin: 1em 0; width: 100%;"><img src="../assets/images/HomePage_MenuBarBottom.png" alt="HomePage_MenuBarBottom" style="display: block; width: 30%; height: auto;"><br><span>HomePage_MenuBarBottom</span></span>
|Page|Use|
|:---|:---|
|Media|Import, organize, and tag your footage|
|Cut|Fast, simplified editing for quick turnarounds|
|Edit|Full-featured editing for longer, complex projects|
|Fusion|Node-based visual effects and motion graphics|
|Color|Correct and grade your footage with nodes|
|Fairlight|Mix and clean up audio|
|Home|Home Page daVinci Resolve|
|Deliver|Render and export your finished project|


---

## Marche à suivre pour création animation multimédia

---

## 1. Création de projet dans page `Home`

1. Lancez DaVinci Resolve 21 et vérifiez que la page `Home` est active. La page `Home` affiche les banques de projets, les projets enregistrés et la liste des projets récents.

<span style="display: block; margin: 1em 0; width: 100%;"><img src="../assets/images/HomePage.png" alt="HomePage" style="display: block; width: 75%; height: auto;"><br><span>HomePage</span></span>


2. Dans le panneau `Projects`, cliquez sur `New Project`.

   Saisissez un nom explicite, puis validez. Pour l'exemple de l'animation, utilisez par exemple `Croisiere_Norvege_2026_UHD`.

3. Double-cliquez sur le nouveau projet pour l'ouvrir.

4. Ouvrez les paramètres du projet avant d'importer les médias ou de créer une timeline :

   - cliquez sur l'icône d'engrenage `Project Settings` dans le coin inférieur droit de l'interface:
    
      <span style="display: block; margin: 1em 0; width: 100%;"><img src="../assets/images/ProjectSettingsButton.png" alt="ProjectSettingsButton" style="display: block; width: 75%; height: auto;"><br><span>ProjectSettingsButton</span></span>
   
   - ou utilisez le menu `File / Project Settings`.
    <span style="display: block; margin: 1em 0; width: 100%;"><img src="../assets/images/ProjectSettingsMenuBar.png" alt="ProjectSettingsMenuBar" style="display: block; width: 50%; height: auto;"><br><span>ProjectSettingsMenuBar</span></span>



   Le panneau `Master Settings` s'affiche avec les sections `Timeline Format` et `Video Format`.

<span style="display: block; margin: 1em 0; width: 100%;"><img src="../assets/images/ProjectSettings_MasterSetting.png" alt="ProjectSettings_MasterSetting" style="display: block; width: 75%; height: auto;"><br><span>ProjectSettings_MasterSetting</span></span>

<span style="display: block; margin: 1em 0; width: 100%;"><img src="../assets/images/ProjectSettings_MasterSetting_VideoFormat.png" alt="ProjectSettings_MasterSetting_VideoFormat" style="display: block; width: 75%; height: auto;"><br><span>ProjectSettings_MasterSetting_VideoFormat</span></span>


### 1.1 Paramètres UHD recommandés

Configurez les paramètres de résolution et de cadence dans `Master Settings / Timeline Format`.

| Paramètre | Valeur recommandée | Remarque |
|:---|:---:|:---|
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

### 1.2 Paramètres optionnels du projet

Dans les autres sections de `Project Settings`, vérifiez également :

- `Master Settings > Working Format` : sélectionnez UHD comme format de travail lorsque le matériel le permet.
- `Master Settings > Color Science` : utilisez le paramètre proposé par le projet ou la caméra seulement après avoir vérifié les fichiers sources.
- `Color Management > Color Space` : conservez une gestion cohérente des espaces colorimétriques entre les images sources, les nœuds Fusion et le rendu.
- `Image Scaling > Mismatch Resolution Files` : utilisez `Scale full frame with crop` ou `Scale entire frame to fit` selon que la composition doit remplir l'écran ou conserver toute l'image.
- `Capture and Playback > Video Capture and Playback` : configurez le périphérique de monitoring, s'il existe, avec le format UHD.

Cliquez sur `Save` pour enregistrer les paramètres.

### 1.3 Vérifications

- Dans l'angle supérieur droit du moniteur, vérifiez que la résolution affiche `3840 x 2160`.
- Vérifiez que la Timeline est progressive et que sa cadence correspond aux choix effectués.
- Évitez de modifier la résolution ou le FrameRate après la création de plusieurs compositions : une modification tardive peut redimensionner les éléments Fusion ou modifier leur durée.
- Conservez le même FrameRate pour tout le projet, notamment pour les rushes, les compositions Fusion et le rendu final.

La création du projet UHD est maintenant terminée. Passez à la création de la bibliothèque multimédia et des bins avant d'importer les fichiers.

---

## 2. Création bibliothèque multimédia (*Media Pool*)

### 2.1 Objectifs

À la fin de ce chapitre, vous saurez :

-   organiser les fichiers multimédias de votre projet dans des dossiers Windows cohérents ;
-   retrouver ces dossiers dans DaVinci Resolve ;
-   importer automatiquement les médias en conservant la hiérarchie des dossiers ;
-   retrouver les médias dans les *Bins* du *Media Pool* ;
-   vérifier que les fichiers importés sont réellement accessibles et utilisables dans le projet.

**Résultat attendu :**
Une bibliothèque multimédia organisée par escale, puis par type de média, dont la structure dans DaVinci Resolve reproduit celle des dossiers Windows.

**Principe important :**
Le *Media Pool* ne remplace pas les dossiers Windows et ne contient pas une seconde copie des fichiers. Il conservedes références vers les fichiers sources. Il faut donc conserver les fichiers à leur emplacement et éviter de les déplacer ou de les renommer après leur importation.

### 2.2 Présentation de labibliothèque multimédia

#### 2.2.1 Rôle du *Media Pool*

Le *Media Pool* est la bibliothèque des médias associés au projet DaVinci Resolve en cours. Il référence notamment :

-   les photographies et autres images fixes ;
-   les clips vidéo, avec ou sans piste audio ;
-   les fichiers audio : musique, ambiances et effets sonores ;
-   les fichiers de narration ou de textes parlés (*Text-to-Speech*, ou TTS).

Il permet de retrouver ces éléments et de les utiliser dans les différentes pages de DaVinci Resolve, notamment *Edit*, *Fusion*, *Color* et *Fairlight*.

Le *Media Pool* est propre au projet : importer un fichier dans un projet ne signifie pas qu'il sera automatiquement disponible dans tous les autres projets.

#### 2.2.2 Notions à connaître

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

#### 2.2.3 Pourquoi organiser les médias par escale et par type ?

Dans un projet de voyage ou de croisière, les médias sont généralement associés à des lieux ou à des étapes du parcours. Les classer d'abord par escale permet de retrouver rapidement tout ce qui concerne un lieu donné.

À l'intérieur de chaque escale, le classement par type de média facilite ensuite la recherche d'une photographie, d'une vidéo, d'un son ou d'une narration.

Nous retenons donc l'organisation suivante :

1.  un dossier principal pour le projet ;
2.  un sous-dossier pour chaque escale ou étape ;
3.  dans chaque escale, des sous-dossiers par type de média.

Cette organisation est simple, lisible et suffisamment évolutive pour le projet.


### 2.3 Présentation de la démarche

#### 2.3.1 Processus général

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

#### 2.3.2 Structure optimale (Windows & Bins DaVinci Resolve)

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

<span style="display: block; margin: 1em 0; width: 100%;"><img src="../assets/images/Multimedia_StructureDossiersWindows.png" alt="Multimedia_StructureDossiersWindows" style="display: block; width: 40%; height: auto;"><br><span>Multimedia_StructureDossiersWindows</span></span>



#### 2.3.3 Adaptation à différents types de projets

L'avantage de la section `03_CHAPITRES_SEQUENCES` est sa modularité totale :

| Type de projet | Exemple de découpage pour `03_CHAPITRES_SEQUENCES` |
| :--- | :--- |
| Croisière / Voyage | `01_Depart`, `02_Escale_1_VilleA`, `03_Navigation`, `04_Escale_2_VilleB`, `05_Retour` |
| Mariage / Anniversaire | `01_Preparatifs`, `02_Ceremonie`, `03_Photos_Groupe`, `04_Vin_Honneur`, `05_Soiree_Gateau` |
| Randonnée / Sport | `01_Briefing_Depart`, `02_Montee_Refuge`, `03_Sommet_Panorama`, `04_Descente_Arrivee` |
| Tutoriel / Documentaire | `01_Introduction_Problematique`, `02_Etape_1_Configuration`, `03_Etape_2_Execution`, `04_Conclusion` |

#### 2.3.4 Bonnes pratiques professionnelles

Pour tirer pleinement parti de cette arborescence une fois dans DaVinci Resolve, voici les réflexes utilisés par les monteurs :

##### A. Importation automatique de l'arborescence

Ne créez pas les Bins à la main. Dans DaVinci Resolve :

A. Ouvrez l'espace de travail **Media** (Média).
B. Dans l'Explorateur de stockage en haut à gauche, naviguez jusqu'à votre dossier projet.
C. Sélectionnez uniquement les dossiers `02_COMMUN_GLOBAL` et `03_CHAPITRES_SEQUENCES` (ignorez `00_ADMIN` et éventuellement `01_SOURCES_PREPROD` si vous ne voulez pas encombrer le projet).
D. Faites un clic droit > **Add Folder and SubFolders into Media Pool (Create Bins)** *(Ajouter le dossier et ses sous-dossiers dans la bibliothèque de médias en créant des chutiers)*.

Marche à suivre détaillée:
1.  Dans le panneau **Media Storage**, repérez le dossier principal du projet (ex. daVinciResolveTutorial).
2. Cliquer sur le champ File Name avec le bouton gauche de la souris pour trier les dossiers par ordre alphabétique descendant.
3. Sélectionnez les dossiers `02_COMMUN_GLOBAL` et `03_CHAPITRES_SEQUENCES` en maintenant la touche `Ctrl` (Windows) enfoncée.
4. Cliquez avec le bouton droit de la souris sur l'un des dossiers sélectionnés pour ouvrir le menu contextuel et sélectionnez **Add Folder and SubFolders into Media Pool (Create Bins)**.
5. Cliquez sur le champ Master avec le bouton gauche de la souris pour trier les Bins par ordre alphabétique descendant.

 
<span style="display: block; margin: 1em 0; width: 100%;"><img src="../assets/images/MediaPool_CreateBinsAutomatically.png" alt="MediaPool_CreateBinsAutomatically" style="display: block; width: 75%; height: auto;"><br><span>MediaPool_CreateBinsAutomatically</span></span>


Marche à suivre détaillée pour trier les Bins par ordre alphabétique descendant :
1. Cliquer avec le bouton droit de la souris sur le champ `Master` pour afficher le menu contextuel.
2. Cliquer `Sort By`
3. Cliquer `Name`
4. Cliquer `Ascending` 

<span style="display: block; margin: 1em 0; width: 100%;"><img src="../assets/images/MediaPool_SortBins.png" alt="MediaPool_SortBins" style="display: block; width: 75%; height: auto;"><br><span>MediaPool_SortBins</span></span>


!!! note "Gestion des dossiers vides" DaVinci Resolve ignore automatiquement les dossiers vides lors de cette opération. Si vous préparez un modèle vierge sur Windows, placez un petit fichier texte factice ou n'importez les chapitres qu'au fur et à mesure de leur remplissage.

##### B. Création d'un Bin virtuel dédié aux Timelines

Windows ne contient pas vos timelines, mais votre *Media Pool* en aura besoin. Créez manuellement un Bin racine nommé **`00_TIMELINES`** directement dans Resolve, avec deux sous-bins :

* `01_Timelines_Chapitres` : une timeline de montage par escale/chapitre, plus légère et plus fluide à monter.
* `02_Master_Assemblage` : la timeline finale qui imbrique ou rassemble bout à bout toutes vos timelines de chapitres.

 <span style="display: block; margin: 1em 0; width: 100%;"><img src="../assets/images/MediaPool_TimelinesBins.png" alt="MediaPool_TimelinesBins" style="display: block; width: 75%; height: auto;"><br><span>MediaPool_TimelinesBins</span></span>


##### C. Gestion de la pré-production sans perte de qualité

Si vous avez un rush vidéo de 20 minutes dont vous voulez extraire 5 séquences de 10 secondes :

1. Importez le rush brut dans un Bin temporaire `01_SOURCES_PREPROD`.
2. Ouvrez-le dans le moniteur source, définissez un point d'entrée (`I`) et un point de sortie (`O`).
3. Appuyez sur `Alt + B` (ou clic droit > *Create Subclip*).
4. Nommez le sous-plan et glissez-le directement dans le Bin `01_Video` de l'escale correspondante.

!!! tip "Avantage des sous-plans (Subclips)" Vous n'avez pas créé de nouveaux fichiers lourds sur votre disque dur, et vous conservez la possibilité d'allonger le plan plus tard au montage si nécessaire (poignées / *handles*).

##### D. Convention de nommage des fichiers

Pour éviter toute confusion lors du montage, adoptez une règle de nommage simple avant même d'importer dans Resolve, en particulier pour les voix générées (TTS) :

* `C01_TTS_001_Arrivee_Port.wav` *(Chapitre 01, Voix Off, Séquence 001, sujet)*
* `C01_MAP_001_Trajet_Bateau.mp4` *(Chapitre 01, Animation carte, Séquence 001)*
* `C01_VID_001_Panorama.mp4` *(Chapitre 01, Vidéo, Séquence 001)*

!!! info "Traçabilité des médias" Ainsi, même si un fichier est déplacé par erreur, son nom indique immédiatement à quel chapitre et à quel ordre chronologique il appartient.

##### E. Création d'un "Modèle de projet"

Une fois que vous avez créé cette arborescence vierge sur Windows :

1. Sauvegardez une copie de ce dossier Windows sous le nom `_MODELE_PROJET_VIDEO`. À chaque nouveau projet, il vous suffira de le copier-coller et de le renommer.
2. Dans DaVinci Resolve 21, configurez vos pistes audio par défaut (ex: Piste 1 = Voix Off/TTS, Piste 2 = Ambiances/SFX, Piste 3 = Musique) avec leurs réglages Fairlight (compresseur, égaliseur, ducking), puis exportez ce projet vierge en tant que modèle (`.drp`) dans votre dossier `_MODELE_PROJET_VIDEO`.

### 2.4 Paramétrage par défaut des images fixes et des transitions

Pour une animation constituée d'une succession de photographies, il faut distinguer deux durées :

- la **durée d'affichage de chaque image fixe**, saisie en secondes ;
- la **durée du fondu enchaîné** (*Dissolve* ou *Cross Dissolve*) entre deux images.

Ces valeurs ne sont pas à saisir dans `Master Settings`, `Timeline Format` ou `Video Format` de `Project Settings`. La résolution et la cadence définissent seulement la qualité et le nombre d'images par seconde de la timeline.

#### 2.4.1 Définir les durées par défaut dans les préférences

1. Utiliser le menu `DaVinci Resolve / Preferences`.

<span style="display: block; margin: 1em 0; width: 100%;"><img src="../assets/images/daVinciResolve_Preferences.png" alt="daVinciResolve_Preferences" style="display: block; width: 75%; height: auto;"><br><span>daVinciResolve_Preferences</span></span>

2. Ouvrir l'onglet `User`, puis la rubrique `Editing`, puis la fenêtre `General Settings`.

<span style="display: block; margin: 1em 0; width: 100%;"><img src="../assets/images/MenuBar_DaVinciResolve_Editing-User.png" alt="MenuBar_DaVinciResolve_Editing-User" style="display: block; width: 100%; height: auto;"><br><span>MenuBar_DaVinciResolve_Editing-User</span></span>

3. Dans les contrôles portant sur les médias fixes ou les transitions, saisir :
 
    | Paramètre | Valeur |
    |:---|:---|
    Durée standard d'une image fixe (Standard Still Duration) | 10 secondes |
    Durée standard de transition (Standard Transition Duration) | 2 secondes |

 

!!! warning Durée des images fixes et des transitions

    Sur le timeline pour la piste vidéo, la durée standard d'une image fixe (Standard Still Duration) est représentée entre deux points de montage (double barres vertes).
    
    Par contre, la durée de l'image nécessaire à la création du fondu enchaîné (Cross Dissolve) doit être plus longue d'une demi-durée de transition (Transition Duration) en début et en fin d'image.
    
    Par exemple pour une durée d'image fixe de **10 secondes** et des transitions de **2 secondes**, la durée de l'image nécessaire à la création du fondu enchaîné sera de:

    Demi-durée de transition début (2s/2) : 1s
    \+ Durée image fixe : 10s
    \+ Demi-durée de transition fin (2s/2) : 1s
    **Total: 12 secondes**
    <span style="display: block; margin: 1em 0; width: 100%;"><img src="../assets/images/DaVinciResolve_Preferences-Editing-User.png" alt="DaVinciResolve_Preferences-Editing-User" style="display: block; width: 100%; height: auto;"><br><span>DaVinciResolve_Preferences-Editing-User</span></span>


5. Cliquez sur **Save**.

!!! note "Nom des préférences"

    Selon la langue et la version installée de DaVinci Resolve 21, les champs peuvent être nommés `Standard Still Duration`, `Still Image Duration` ou `Standard Transition Duration`. Leur emplacement reste dans `Preferences / User / Editing / General Settings`.

Ces préférences sont des valeurs globales proposées lors de l'ajout ou du réglage de nouveaux éléments. Les durées déjà présentes sur une timeline ne sont pas toutes automatiquement recalculées après une modification des préférences. Utilisez les préférences sur un projet vierge que vous enregistrez ensuite comme modèle `.drp`.


#### 2.4.2 Appliquer une durée à une image fixe

1. Importez les photographies dans un bin du *Media Pool*.
2. Faites glisser une photographie sur la piste vidéo de la page **Edit**.
3. Cliquez sur l'image dans la timeline.
4. Faites glisser le bord droit de l'image pour atteindre exactement **10 secondes**.
5. Vérifiez la durée dans l'inspecteur **Clip**.

Une autre méthode consiste à sélectionner l'image dans le *Media Pool*, à ouvrir son menu contextuel puis à choisir une commande telle que `Change Clip Duration`. Nommez les images dans l'ordre souhaité pour accélérer leur placement sur la timeline.

#### 2.4.3 Ajouter un Dissolve de 2 secondes

1. Dans la page **Edit**, ouvrez `Effects / Toolbox / Transitions`.
2. Sélectionnez **Cross Dissolve** ou **Dissolve**, selon le nom affiché par votre installation.
3. Faites glisser l'effet sur le raccord entre deux images adjacentes de la timeline.
4. Sélectionnez le Dissolve dans la timeline.
5. Dans l'inspecteur **Effect**, saisissez une durée de **2 secondes**, ou placez exactement la poignée de la transition sur **2 secondes**.
6. Vérifiez qu'une poignée de la transition chevauche la fin de l'image précédente et le début de l'image suivante.

!!! tip "Valeurs appliquées à toutes les transitions"

    Après avoir ajouté les premiers raccords, sélectionnez plusieurs transitions dans la timeline, ouvrez l'inspecteur ou le menu contextuel adapté, puis appliquez la durée de 2 secondes à l'ensemble. Cela évite de modifier chaque transition une à une.

#### 2.4.4 Contrôle du résultat

- Dans l'inspecteur d'une photographie, confirmez une durée de **10 secondes**.
- Dans l'inspecteur de chaque transition, confirmez une durée de **2 secondes**.
- Placez le curseur avant un raccord : l'image est entièrement stable.
- Placez le curseur au milieu du raccord : les deux images sont simultanément visibles, avec une transparence progressive.
- Placez le curseur après le raccord : la nouvelle image est entièrement visible.

!!! warning Project Settings vs Preferences

    Les paramètres de durée ne sont pas des durées liées à `Project Settings`. Ils sont donc applicables à chaque clip ou transition, même si les préférences ont été utilisées pour définir des valeurs standard.

---

## 3. Création titre de l'animation multimédia
Créer le titre de l'animation vidéo apparaissant séquentiellement sur l'écran

### 3.1 Contenu du titre séquentiel

```console
Notre croisière en Norvège 2026

du dimanche 9 au 23 août 2026

Hambourg - Tromso - Molde- Longyearbyen -
Honningsvag - Olden - Stavanger- Hambourg




```
### 3.2 Création de la Composition Fusion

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

### 3.3 Création de l'architecture des nodes
<figure style="margin: 1em 0; width: 100%;">
  <img src="../assets/images/Title_FusionComposition_NodesArchitecture.png" alt="Title_FusionComposition_NodesArchitecture" style="display: block; width: 100%; height: auto;">
  <figcaption>Title_FusionComposition_NodesArchitecture</figcaption>
</figure>

#### 3.3.1 Créer un node
1. Dans la fenêtre Nodes, placer le curseur à la position souhaitée pour le noeud, puis appuyer simultanément sur les touches `Shift + Space` du clavier pour ouvrir la fenêtre de recherche flottante des outils disponibles.
<figure style="margin: 1em 0; width: 100%;">
  <img src="../assets/images/Title_FusionComposition_NodesSearch.png" alt="Title_FusionComposition_NodesSearch" style="display: block; width: 30%; height: auto;">
  <figcaption>Title_FusionComposition_NodesSearch</figcaption>
</figure>

2.  Dans le champ de recherche (en bas de la fenêtre), 1. Saisir tout ou en partie le nom du `tool` souhaité, par exemple `Backgr` pour Background, 2. Sélectionner l'outil (ex. Background(BG)), 3. Appuyer sur le bouton  `Add` pour créer le noeud.
<figure style="margin: 1em 0; width: 100%;">
  <img src="../assets/images/Title_FusionComposition_NodesSelection.png" alt="Title_FusionComposition_NodesSelection" style="display: block; width: 30%; height: auto;">
  <figcaption>Title_FusionComposition_NodesSelection</figcaption>
</figure>

#### 3.3.2 Signification des éléments d'un node
<figure style="margin: 1em 0; width: 100%;">
  <img src="../assets/images/Title_FusionComposition_NodeConnectors.png" alt="Title_FusionComposition_NodeConnectors" style="display: block; width: 30%; height: auto;">
  <figcaption>Title_FusionComposition_NodeConnectors</figcaption>
</figure>

Sur la page Fusion de DaVinci Resolve 21, chaque noeud (node) dispose d'éléments visuels normalisés pour gérer les flux d'images et leur affichage. Voici la signification et l'utilisation exacte de chaque connecteur et indicateur :

##### 3.3.2.1 Triangles Colorés (Les Entrées / Inputs)
Généralement situés à gauche ou sur le dessus du nœud, ils servent à recevoir des flux de données ou d'images :

**Le triangle JAUNE (Background / Arrière-plan)** : Il correspond au fond de votre composition ou à l'élément situé "en dessous". C'est cette entrée principale qui dicte souvent la résolution et la taille de référence du nœud (par exemple dans un nœud Merge).

**Le triangle VERT (Foreground / Premier plan)** : Il reçoit l'élément superposé "par-dessus" l'arrière-plan. Dans un nœud Merge, c'est spécifiquement sur cet élément que s'applique le paramètre d'opacité (Blend).

**Le triangle BLEU (Effect Mask / Masque d'effet)** : Il sert à brancher un masque de découpe (comme une ellipse, un polygone ou une BSpline) pour restreindre l'action de l'effet ou de la fusion à une zone spécifique de l'image.

##### 3.3.2.2 Carré Gris (La Sortie / Output)**
Situé sur le côté droit du nœud, ce carré (souvent gris ou blanc) représente l'unique sortie principale du nœud. 
C'est à partir de ce carré que vous tirez une connexion pour l'envoyer vers l'entrée d'un autre nœud ou vers le nœud final MediaOut.

##### 3.3.2.3 Deux Petits Points en bas à gauche (Indicateurs de Viewer)**
Ces deux points situés tout en bas à gauche de chaque nœud sont des témoins et des raccourcis d'affichage pour les deux moniteurs de prévisualisation (Viewers) situés en haut de l'écran :

**Le point de gauche** : Il s'illumine en blanc lorsque le nœud est affiché dans le Viewer de gauche. Vous pouvez l'y envoyer en sélectionnant le nœud et en appuyant sur la touche 1 du clavier.

**Le point de droite** : Il s'illumine en blanc lorsque le nœud est affiché dans le Viewer de droite. Vous pouvez l'y envoyer en appuyant sur la touche 2.

**Utilisation** : Cliquer directement sur l'un de ces points ou utiliser les touches 1 et 2 permet de comparer instantanément deux étapes de votre chaîne de traitement (par exemple, voir vos rushes bruts à gauche et le résultat final du Merge à droite). Si aucun point n'est allumé, le nœud n'est visible dans aucun des deux écrans.

##### 3.3.2.4 Vue d'ensemble des éléments d'un node

| Connecteur     | Nom               | Signification                                  |
| :------------- | :---------------- | :--------------------------------------------- |
| Triangle jaune | Background        | Couche inférieure                             |
| Triangle vert  | Foreground        | Couche supérieure                              |
| Triangle bleu  | Effect Mask       | Masque de découpe (ellipse, polygone, BSpline) |
| Carré gris     | Output            | Unique sortie principale du noeud.             |
| 2 points       | Viewer Indicators | Point gauche / droit = viewer gauche / droit   |

#### Création Node Background1
1.  Dans la fenêtre Nodes, sélectionner le noeud nouvellement ajouté, par exemple `Background1`. Le noeud sélectionné devient encadré de rouge.
<figure style="margin: 1em 0; width: 100%;">
  <img src="../assets/images/Title_FusionComposition_NodeBackground.png" alt="Title_FusionComposition_NodeBackground" style="display: block; width: 50%; height: auto;">
  <figcaption>Title_FusionComposition_NodeBackground</figcaption>
</figure>

2.  Dans la barre de menu en haut de l'écran, activer l'`Inspector` en cliquant sur le bouton correspondant (voir flèche rouge)
<figure style="margin: 1em 0; width: 100%;">
  <img src="../assets/images/Title_FusionComposition_NodesInspector.png" alt="Title_FusionComposition_NodesInspector" style="display: block; width: 50%; height: auto;">
  <figcaption>Title_FusionComposition_NodesInspector</figcaption>
</figure>

Le Background du titre est noir, par conséquent il faut placer les curseurs des couleurs `Red`, `Green` et `Blue` à zéro soit en glissant le curseur tout à gauche, soit en saisissant la valeur `0.0` dans la fenêtre à droite.

Le curseur `Alpha` doit être positionné au maximum (valeur `1.0`) pour que le fond d'écran soit totalement opaque. Une valeur 0.0 signifie que le fond d'écran est transparent.

| Alpha |   Fond d'écran   |
| :---: | :--------------: |
|  0.0  |   Transparent    |
|  0.5  | Semi-transparent |
|  1.0  |      Opaque      |

#### Création Node Text1
1. Dans la fenêtre Nodes, placer le curseur à la position souhaitée pour le noeud, puis appuyer simultanément sur les touches `Shift + Space` du clavier pour ouvrir la fenêtre de recherche flottante des outils disponibles.

2. Pour créer le node `Text+` : Entrer `Text` dans le champ de recherche, puis sélectionner l'outil `Text+`, puis appuyer sur le bouton  `Add` pour créer le noeud.
Le node est automatiquement nommé `Text1`, mais pour des compositions complexes, il est préférable de renommer le node avec un nom significatif, par exemple `TitelText`
3. Dans l'Inspector, modifier les paramètres des groupes (menu icons) suivants:

**Groupe Text**
Le groupe `Text` permet principalement de rédiger le texte, sa couleur et sa taille.
 
<figure style="margin: 1em 0; width: 100%;">
  <img src="../assets/images/Titel_FusionComposition_NodeText_Text.png" alt="Titel_FusionComposition_NodeText_Text" style="display: block; width: 50%; height: auto;">
  <figcaption>Titel_FusionComposition_NodeText_Text</figcaption>
</figure>

1. Dans le champ `Text`, entrer la première ligne du titre (ex: `Croisière Norvège 2026`)
2. Sélectionner la couleur du texte (ex: `White` / blanc)
3. Régler le curseur du paramètre `Size `pour que la taille des caractères corresponde à la taille souhaitée (ex. `0.0998`)

**Groupe Layout**
Le groupe `Layout` permet principalement de positionner le texte sur l'écran.

<figure style="margin: 1em 0; width: 100%;">
  <img src="../assets/images/Titel_FusionComposition_Text1_Layout.png" alt="Titel_FusionComposition_Text1_Layout" style="display: block; width: 50%; height: auto;">
  <figcaption>Titel_FusionComposition_Text1_Layout</figcaption>
</figure>

Dans les champ `Center X / Y`, positionner le centre du texte (X: axe horizontal / Y: axe vertical) pour qu'il soit affiché comme première ligne du titre:
1. Paramètre X: 0.5 (centre horizontal)
2. Paramètre Y: 0.785794 (hauteur verticale)

#### Création Node Merge1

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
  <img src="../assets/images/Titel_FusionComposition_Node-Merge.png" alt="Titel_FusionComposition_Node-Merge" style="display: block; width: 50%; height: auto;">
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
  <img src="../assets/images/Titel_FusionComposition_Merge_Blend-Increase-Beging.png" alt="Titel_FusionComposition_Merge_Blend-Increase-Beging" style="display: block; width: 50%; height: auto;">
  <figcaption>Titel_FusionComposition_Merge_Blend-Increase-Beging</figcaption>
</figure>

2. Contrôler que le curseur du contrôle `Blend` soit à la position 0.0 (opacité texte = 0 % / le texte n'apparaît pas)
<figure style="margin: 1em 0; width: 100%;">
  <img src="../assets/images/Titel_FusionComposition_Merge_Blend-Increase-0.png" alt="Titel_FusionComposition_Merge_Blend-Increase-0" style="display: block; width: 75%; height: auto;">
  <figcaption>Titel_FusionComposition_Merge_Blend-Increase-0</figcaption>
</figure>

3. Lancer l'enregistreur du contrôle Blend en cliquant sur le losange qui devient rouge (Keyframe créé, enregistreur transition activé)
<figure style="margin: 1em 0; width: 100%;">
  <img src="../assets/images/Titel_FusionComposition_Merge_Blend_Increase-Register.png" alt="Titel_FusionComposition_Merge_Blend_Increase-Register" style="display: block; width: 50%; height: auto;">
  <figcaption>Titel_FusionComposition_Merge_Blend_Increase-Register</figcaption>
</figure>

4. Déplacer le curseur de la Timeline à la fin de l'animation d'augmentation du Blend, ce qui correspond à la `Frame 96.0` (2s début + 2s animation = 4s x 24 fps = 96).
<figure style="margin: 1em 0; width: 100%;">
  <img src="../assets/images/Titel_FusionComposition_Merge_Blend-Increase-EndFrame.png" alt="Titel_FusionComposition_Merge_Blend-Increase-EndFrame" style="display: block; width: 50%; height: auto;">
  <figcaption>Titel_FusionComposition_Merge_Blend-Increase-EndFrame</figcaption>
</figure>

5. Le losange rouge s'éteint automatiquement lorsque l'on déplace le curseur de la Timeframe et une flèche à gauche indique qu'une Keyframe précède dans la timeline
<figure style="margin: 1em 0; width: 100%;">
  <img src="../assets/images/Titel_FusionComposition_Merge_Blend-Increase-End-Mark.png" alt="Titel_FusionComposition_Merge_Blend-Increase-End-Mark" style="display: block; width: 50%; height: auto;">
  <figcaption>Titel_FusionComposition_Merge_Blend-Increase-End-Mark</figcaption>
</figure>

6. Placer le curseur du contrôle Blend au maximum (1.0) pour que le texte apparaisse 100% opaque sur l'écran
<figure style="margin: 1em 0; width: 100%;">
  <img src="../assets/images/Titel_FusionComposition_Merge_Blend-Increase-Max.png" alt="Titel_FusionComposition_Merge_Blend-Increase-Max" style="display: block; width: 50%; height: auto;">
  <figcaption>Titel_FusionComposition_Merge_Blend-Increase-Max</figcaption>
</figure>

7. Cliquer sur le bouton `Spline` du menu en haut de l'écran pour activer le `Spline Viewer`
<figure style="margin: 1em 0; width: 100%;">
  <img src="../assets/images/Titell_FusionComposition_Merge_Blend-Spline-Viewer.png" alt="Titell_FusionComposition_Merge_Blend-Spline-Viewer" style="display: block; width: 50%; height: auto;">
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


## 4. Créeation titre de thème animé
Pour présenter un nouveau thème dans une animation (ex. Nouvelle escale dans une croisière), il est intéressant de trouver une image sybolisant le thème et de superposer un titre qui apparaît 2 secondes après l'apparition de l'image, puis grandit, se stabilise, puis disparaît 2 secondes avant la fin de la séquence. L'aspect dynamique du titre qui grandit attire l'attention du spectateur sur le nouveau thème qui sera visionné.

### 4.1 Pistes pour créer un titre de thème
La création du titre de thème requière 2 pistes:
- Piste V1 pour l'affichage de l'image représentant le thème (Background)
- Piste V2 pour la superposition du titre de thème (Superposition)

#### 4.1.1 Piste V1 (Image de thème)
Dans la fenêtre d'édition (Outil `Edit` dans la barre de menu inférieure):

1. Placer l'image du thème sur la piste V1.

!!! note Apparition du titre de thème

    En règle générale, le titre de thème apparaît pendant 12 secondes, dont 2 secondes pour apparaître, 4 secondes pour le zoom, 4 secondes de stabilité, puis 2 secondes pour disparaître. L'image paraît 2 secondes avant et après la disparition du titre, soit 4 secondes de plus que le titre, à savoir 16 secondes.


|01|02|03|04|05|06|07|08|09|10|11|12|13|14|15|16|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
|||titre|**titre**|**titRE**|**tiTRE**|**tITRE**|**TITRE**|**TITRE**|**TITRE**|**TITRE**|**TITRE**|**TITRE**|TITRE|||

Sur la timeline de la fenêtre d'édition, fixer la durée de diffusion de l'image à **16 secondes**.

2. Positionner le curseur de la Timeline au début de l'image de la piste V1
3. Placer une composition Fusion (`Effects / Fusion Composition`) sur la piste V2 et veiller à ce qu'elle débute à la position du curseur de la Timeline.
4. Cliquer sur la composition Fusion et allonger sa durée à l'aide de la souris pour qu'elle corresponde à la durée de l'image de base de la piste V1
5. Dans la barre de menu inférieure, cliquer sur l'outil `Fusion` pour faire apparaître la fenêtre de composition à l'écran.

#### 4.1.2 Piste V2 (Fusion Composition)
##### 4.1.2.1 Séquencement animation du titre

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

##### 4.1.2.2 Schéma des nodes

En utilisant la combinaison de touches `SHIFT+SPACE` dans la fenêtre `Nodes`, ajouter et connecter les Nodes en respectant le code couleur des triangles pour créer le schéma ci-dessous:

<figure style="margin: 1em 0; width: 100%;">
  <img src="../assets/images/ThemaTitle_SchemaNodes.png" alt="ThemaTitle_SchemaNodes" style="display: block; width: 100%; height: auto;">
  <figcaption>ThemaTitle_SchemaNodes</figcaption>
</figure>

##### 4.1.2.3 Node Background1
Le node `Background` sert à créer un fond pour la composition Fusion. Ce fond doit être transparent pour être superposé à l'image du thème.

<figure style="margin: 1em 0; width: 100%;">
  <img src="../assets/images/ThemaTitle_NodeBackground.png" alt="ThemaTitle_NodeBackground" style="display: block; width: 50%; height: auto;">
  <figcaption>ThemaTitle_NodeBackground</figcaption>
</figure>

|Control|Value|Explanation|
|:---|:---:|:---|
|Red|0.0|Red RGB value must be 0.0 for transparent color|
|Green|0.0|Green RGB value must be 0.0 for transparent color|
|Blue|0.0|Blue RGB value must be 0.0 for transparent color|
|Alpha|0.0|Alpha channel value must be 0.0 for transparent color|

##### 4.1.2.4 Node Text1
Le note `Text` sert à créer le texte du thème (ex. Escale à Molde)

<figure style="margin: 1em 0; width: 100%;">
  <img src="../assets/images/ThemaTitle_NodeText.png" alt="ThemaTitle_NodeText" style="display: block; width: 50%; height: auto;">
  <figcaption>ThemaTitle_NodeText</figcaption>
</figure>

|Control|Value|Explanation|
|:---|:---|:---|
|Text|Thema Title|Enter the thema title to appear on the background image|
|Font|Arial|Select the title Font to be applied|
|Style|Bold|Select the text style to be applid: bold, italic|
|Color|White|Select the title color to be applied|
|Size|0.12|Select the title character size|

##### 4.1.2.5 Node Transform1
Le node Transform sert à zoomer progressivement sur le titre du thème entre la quatrième et la huitième seconde (4 secondes de zoom).

<figure style="margin: 1em 0; width: 100%;">
  <img src="../assets/images/ThemeTitle_NodeTransform_Size.png" alt="ThemeTitle_NodeTransform_Size" style="display: block; width: 75%; height: auto;">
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
  <img src="../assets/images/ThemaTitle_Transform_Size-MenuSpline.png" alt="ThemaTitle_Transform_Size-MenuSpline" style="display: block; width: 50%; height: auto;">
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

##### 4.1.2.6 Node Merge1
Le node `Merge1` sert à afficher progressivement, à l'aide du contrôle `Blend`, le titre du thème, de la deuxième seconde (Titre 100% transparent) à la dixième seconde (Titre 100% opaque)

<figure style="margin: 1em 0; width: 100%;">
  <img src="../assets/images/ThemaTitle_Node-Merge.png" alt="ThemaTitle_Node-Merge" style="display: block; width: 75%; height: auto;">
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

## 5. Création trajet progressif sur carte satellite
Créer un trajet qui s'affiche dynamiquement sur une carte satellite et qui représente le parcours effectué par un moyen de transport tel que voiture, avion, bateau, train, vélo, moto ou à pied. Les noms et lieux de passage sont affichés dynamiquement le long du trajet. Une icône correspondant au moyen de transport est également affichée et suit le trajet sur la carte.

Il existe plusieurs outils pour créer des trajets dynamiques, tels que:
- Google Map Pro Track
- Kurviger
- TrailReplay
- **daVinci Resolve / Effect / Fusion composition**

Pour ce document consacré à daVinci Resolve, seul l'outil Fusion Composition sera présenté. Les autres outils seront présentés dans des documents correspondants.

### 5.1 Principes de base pour la création de trajets progressifs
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

### 5.2 Timeline standard d'un tronçon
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

### 5.3 Marche à suivre pour créer un tronçon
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


### 5.4 Schéma Nodes principaux pour création tronçon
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


### 5.5 Timeline pour apparition éléments du tronçon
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


### 5.6 Création groupe de nodes pour carte satellite
Ce groupe sert de couche de base dans la composition Fusion pour aider à dessiner la trace d'un tronçon. Une fois la trace dessinée, la carte est éteinte à l'aide du node `Switch`.
Le groupe comprend 3 Nodes:
- Node Loader pour charger la carte satellite
- Node Background pour afficher un fond transparent
- Node Switch pour commuter entre carte satellite et fond transparent

<figure style="margin: 1em 0; width: 100%;">
  <img src="../assets/images/Track_NodesSchema_Group-SatelliteMap.png" alt="Track_NodesSchema_Group-SatelliteMap" style="display: block; width: 75%; height: auto;">
  <figcaption>Track_NodesSchema_Group-SatelliteMap</figcaption>
</figure>

#### 5.6.1 Marche à suivre pour création Node Loader avec carte satellite
1. Dans la fenêtre Nodes, cliquer sur `SHIFT+SPACE` pour lister les Nodes disponibles, puis chercher *Loader* et cliquer sur l'outil `Loader (LD)` pour créer un Node `Loader` permettant de charger le fichier image (.png) contenant la carte satellite
2. Une fenêtre du `File Explorer Windows` s'ouvre automatiquement et permet de sélectionner le répertoire et le fichier image contenant la carte satellite (ex. `Croisière_Norvege-2026_Itineraire.png`)
3. Cliquer le bouton `Open` pour créer le Node `Loader` qui est nommé automatiquement du nom du fichier (ex. Croisière_Norvege-2026_Itineraire)

<figure style="margin: 1em 0; width: 100%;">
  <img src="../assets/images/Track_SchemaNodes-Loader.png" alt="Track_SchemaNodes-Loader" style="display: block; width: 100%; height: auto;">
  <figcaption>Track_SchemaNodes-Loader</figcaption>
</figure>

4. La fenêtre `Inspector` permet de contrôler le fichier contenant l'image chargée par le Node Loader (ex. `C:\Data\daVinciResolve\CroisiereNorvege\Croisiere_Norvege-2026.png`)

<figure style="margin: 1em 0; width: 100%;">
  <img src="../assets/images/Track_SchemaNodes-Inspector-Loader.png" alt="Track_SchemaNodes-Inspector-Loader" style="display: block; width: 75%; height: auto;">
  <figcaption>Track_SchemaNodes-Inspector-Loader</figcaption>
</figure>



#### 5.6.2 Création du Node Background transparent
Le Node `Background` affiche un fond transparent pour n'afficher que la trace du tronçon avec le nom et la position du lieu.

1. Dans la fenêtre `Nodes`, cliquer `SHIFT+SPACE` pour afficher les Nodes disponibles, puis chercher le Node `Background`, puis cliquer sur `Add` pour ajouter ce Node.
2. Dans la fenêtre `Inspector`, saisir les valeurs suivantes pour les contrôles:
   
|Contrôle|Valeur|Explication|
|---|---|---|
|Red|0.0|Aucun signal rouge|
|Green|0.0|Aucun signal vert|
|Blue|0.0|Aucun signal bleu|
|Alpha|0.0|Fond transparent|

#### 5.6.3 Création du Node Switch pour commutation carte ou fond transparent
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

### 5.7 Création du groupe Nom de lieu
Le groupe Nom de lieu affiche dynamiquement le nom du lieu de départ, passage ou arrivée.

Le groupe Texte comprend 2 Nodes:
- Node `Text+` pour afficher le texte du lieu de passage
- Node `Merge` pour afficher dynamiquement le nom à l'aide du contrôle Blend

<figure style="margin: 1em 0; width: 100%;">
  <img src="../assets/images/Track_NodesSchema_GroupPlaceName.png" alt="Track_NodesSchema_GroupPlaceName" style="display: block; width: 50%; height: auto;">
  <figcaption>Track_NodesSchema_GroupPlaceName</figcaption>
</figure>


#### 5.7.1 Création du Node Text+ (Hambourg)
Le Node Text+ sert à afficher le nom du lieu traversé à l'aide d'un texte qui apparaît progressivement sur la carte satellite

1. Dans la fenêtre `Nodes`, cliquer `SHIFT+SPACE` pour afficher les Nodes disponibles, puis chercher le Node `Text+`, puis cliquere sur `Add` pour ajouter ce Node.
2. Dans la fenêtre `Inspector`:
<figure style="margin: 1em 0; width: 100%;">
  <img src="../assets/images/Track_SchemaNodes-Text-Inspector.png" alt="Track_SchemaNodes-Text-Inspector" style="display: block; width: 50%; height: auto;">
  <figcaption>Track_SchemaNodes-Text-Inspector</figcaption>
</figure>

|Ref.|Control|Explication|
|---:|---|---|
|1|Text|Ajouter le nom du lieu|
|2|Font|Sélectionner le Font et la mise en relief du texte|
|3|Color|Choisir la couleur du texte (ex. white)|
|4|Size|Sélectionner la taille du texte (ex. 0.02)|


3. Dans la fenêtre `Nodes`, sélectionner le Node `Text1`, cliquer le bouton droit de la souris et cliquer sur l'option `Rename` `[F2]` pour renommer le Node selon le format *NodeName_PlaceName* (ex. Text_Hambourg) pour le distinguer dans la fenêtre des Node des prochains Nodes Text+ des autres lieux de passage.


#### 5.7.2 Création du Node Merge (Merge_Text_Hambourg)
Le Node Merge sert à afficher progressivement le nom du lieu traversé à l'aide du contrôle `Blend` du Node Merge

1. Dans la fenêtre `Nodes`, cliquer `SHIFT+SPACE` pour afficher les Nodes disponibles, puis chercher le Node `Merge`, puis cliquere sur `Add` pour ajouter ce Node.
2. Dans la fenêtre `Inspector`

<figure style="margin: 1em 0; width: 100%;">
  <img src="../assets/images/Track_SchemaNodes-Merge-Inspector.png" alt="Track_SchemaNodes-Merge-Inspector" style="display: block; width: 50%; height: auto;">
  <figcaption>Track_SchemaNodes-Merge-Inspector</figcaption>
</figure>

3. Paramétrer le contrôle Blend pour que le texte apparaisse progressivement à l'écran (Blend dev0.0 à 1.0)

### 5.8 Création du groupe Position de lieu
Le groupe Position de lieu sert à afficher dynamiquement le lieu de départ, passage ou arrivée à l'aide d'un cercle rouge.

Le groupe Position de lieu comprend 3 Nodes:
- Node `Ellipse` pour dessiner une figure géométrique (cercle) comme masque
- Node `Background` rouge pour que le masque du cercle apparaîsse en rouge
- Node `Merge` pour afficher dynamiquement la figure géométrique à l'aide du contrôle Blend

<figure style="margin: 1em 0; width: 100%;">
  <img src="../assets/images/Track_NodesSchema_Group-PlacePosition.png" alt="Track_NodesSchema_Group-PlacePosition" style="display: block; width: 50%; height: auto;">
  <figcaption>Track_NodesSchema_Group-PlacePosition</figcaption>
</figure>


#### 5.8.1 Création du Node Ellipse pour afficher position de lieu
Le Node `Ellipse` sert à créer un cercle rouge pour indiquer la position d'un lieu en début de tronçon.

1. Dans la fenêtre `Nodes`, cliquer `SHIFT+SPACE` pour afficher les Nodes disponibles, puis chercher le Node `Ellipse`, puis cliquer sur `Add` pour ajouter ce Node.
2. Dans la fenêtre `Inspector`:

<figure style="margin: 1em 0; width: 100%;">
  <img src="../assets/images/Track_SchemaNodes_Ellipse.png" alt="Track_SchemaNodes_Ellipse" style="display: block; width: 75%; height: auto;">
  <figcaption>Track_SchemaNodes_Ellipse</figcaption>
</figure>

1. Vérifier que le contrôle Solid est coché pour que la forme pleine et non pas le contour de la forme soit affichée
2. Déplacer le curseur pour régler la largeur du cercle (Width)
3. Déplacer le curseur pour régler la hauteur du cercle (Height)
4. Dans la fenêtre Viewer affichant la carte satellite, déplacer le pointeur sur la position du lieu à marquer sur la carte (voir ci-dessous comment positioner le pointeur sur la carte satellite)

#### 5.8.2 Déplacement pointeur node Ellipse ou Text+ dans le Viewer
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

#### 5.8.3 Création du Node Merge (Ellipse)
Le Node Merge sert à afficher progressivement la position du lieu traversé (cercle rouge) à l'aide du contrôle `Blend` du Node Merge

1. Dans la fenêtre `Nodes`, cliquer `SHIFT+SPACE` pour afficher les Nodes disponibles, puis chercher le Node `Merge`, puis cliquere sur `Add` pour ajouter ce Node.
2. Dans la fenêtre `Inspector`

<figure style="margin: 1em 0; width: 100%;">
  <img src="../assets/images/Track_SchemaNodes-Merge-Inspector.png" alt="Track_SchemaNodes-Merge-Inspector" style="display: block; width: 75%; height: auto;">
  <figcaption>Track_SchemaNodes-Merge-Inspector</figcaption>
</figure>

3. Paramétrer le contrôle Blend pour que le texte apparaisse progressivement à l'écran (Blend dev0.0 à 1.0)

### 5.9 Création du groupe Tracé
Le groupe Tracé sert à afficher dynamiquement le tracé entre deux lieux de départ, passage ou arrivée à l'aide d'une courbe rouge.

Le groupe Tracé comprend 3 Nodes:
- Node `BSpline` pour afficher dynamiquement le tracé en courbe de Bézier comme masque
- Node `Background` rouge pour afficher le masque sur fond rouge
- Node `Merge` pour afficher le tracé à l'aide du contrôle `Blend`

<figure style="margin: 1em 0; width: 100%;">
  <img src="../assets/images/Track_NodesSchema_Group-Track.png" alt="Track_NodesSchema_Group-Track" style="display: block; width: 50%; height: auto;">
  <figcaption>Track_NodesSchema_Group-Track</figcaption>
</figure>



#### 5.9.1Création du node BSpline
Le node BSpline affiche une courbe rouge représentant le tracé d'une tronçon. La sortie du Node BSpline sert de masque d'entrée pour le Node Background qui lui sert de fond pour la couleur de la courbe.

1. Dans la fenêtre `Nodes`, cliquer `SHIFT+SPACE` pour afficher les Nodes disponibles, puis chercher le Node `BSpline`, puis cliquer sur `Add` pour ajouter ce Node.
2. Dans la fenêtre `Inspector`:

<figure style="margin: 1em 0; width: 50%;">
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
  <img src="../assets/images/Track_NodesSchema_BSpline-Animation.png" alt="Track_NodesSchema_BSpline-Animation" style="display: block; width: 75%; height: auto;">
  <figcaption>Track_NodesSchema_BSpline-Animation</figcaption>
</figure>

#### 5.9.2 Création du Node Merge (BSpline)
Le Node Merge sert à superposer le nom du lieu traversé.

1. Dans la fenêtre `Nodes`, cliquer `SHIFT+SPACE` pour afficher les Nodes disponibles, puis chercher le Node `Merge`, puis cliquere sur `Add` pour ajouter ce Node.
2. Dans la fenêtre `Inspector`, le contrôle `Blend` doit rester à la valeur `1.0` et aucune Keyframe ne doit être enregistrée, car l'animation du tracé se fait avec le contrôle `Length` du Node `BSpline`, et non pas avec le contrôle` Blend` du Node `Merge`.
<figure style="margin: 1em 0; width: 100%;">
  <img src="../assets/images/Track_NodesSchema_Ellipse-Merge.png" alt="Track_NodesSchema_Ellipse-Merge" style="display: block; width: 100%; height: auto;">
  <figcaption>Track_NodesSchema_Ellipse-Merge</figcaption>
</figure>


### 5.10Création du groupe Animation de l'icône (Shape Animation)
Le groupe Shape Animation sert à déplacer dynamiquement l'icône du moyen de transport le long du tronçon. Pour le tracé de l'icône, on utilise la même courbe que celle créée pour le tracé (node BSpline du tronçon)

<figure style="margin: 1em 0; width: 100%;">
  <img src="../assets/images/Track_NodesLayout_Part2.png" alt="Track_NodesLayout_Part2" style="display: block; width: 100%; height: auto;">
  <figcaption>Track_NodesLayout_Part2</figcaption>
</figure>

#### 5.10.1 Principe de création d'animation d'icône

Le node BSpline publie la courbe (BSpline) à l'aide du contrôle `Click here for Shape Animation` et la rend accessible aux autres noeuds pouvant l'utiliser comme Path Modifier

Le node `Transform` définit à l'aide du contrôle `Center` de l'icône du node `Transform` un chemin (Path) comme courbe pour le déplacement de l'icône, puis connecte ce chemin à la BSpline publiée précédemment à l'aide du contrôle `Click here for Shape Animation`

<figure style="margin: 1em 0; width: 100%;">
  <img src="../assets/images/Track_NodesSchema_IconAnimationPrinciples.png" alt="Track_NodesSchema_IconAnimationPrinciples" style="display: block; width: 100%; height: auto;">
  <figcaption>Track_NodesSchema_IconAnimationPrinciples</figcaption>
</figure>

#### 5.10.2 Création du node Loader pour charger l'icône
Le Node `Loader` sert à charger un fichier contenant une image dans le clip vidéo et qui correspond à l'entrée MediaIn.

1. Dans la fenêtre `Nodes`, cliquer `SHIFT+SPACE` pour afficher les Nodes disponibles, puis chercher le Node `Loader`, puis cliquer sur `Add` pour ajouter ce Node.
2. Dans la fenêtre `Filename`, saisir le nom du fichier contenant l'image de l'icône du moyen de transport (par ex. cruise_ship_tbg.png / 512px x 512px)

#### 5.10.3 Création du node Background
L'icône du moyen de transport utilisée a en général une dimension de 512px x 512px. Pour pouvoir déplacer cette icône sur toute la surface de la carte satellite (3840px x 2160px), le fichier de l'icône devrait avoir la même taille. Raison pour laquelle un Background transparent de taille 3840px x 2160 px doit être créé et mergé à l'image de l'icône.

1. Dans la fenêtre `Nodes`, cliquer `SHIFT+SPACE` pour afficher les Nodes disponibles, puis chercher le Node `Background`, puis cliquer sur `Add` pour ajouter ce Node.
2. Dans la fenêtre Inspector, saisir les valeurs suivantes pour les contrôlels suivants:

|Node|Contrôle|Valeur|Explication|
|---|---|---|---|
|Background|Red|0.0|Canal Rouge aucun signal|
|Background|Green|0.0|Canal Vert aucun signal|
|Background|Blue|0.0|Canal Bleu aucun signal|
|Background|Alpha|0.0|Canal Alpha transparent|


#### 5.10.4 Création du node Merge (Loader - Background)
Ce node `Merge` sert à combiner l'image de l'icône du moyen de transport au Background transparent afin que l'icône puisse être déplacée sur toute la surface de la vidéo.

1. Dans la fenêtre `Nodes`, cliquer `SHIFT+SPACE` pour afficher les Nodes disponibles, puis chercher le Node `Merge`, puis cliquer sur `Add` pour ajouter ce Node.
2. Connecter la sortie du node `Loader` (cruise_ship_tbg.png) sur l'entrée Foreground (flèche verte) du node `Merge`.
3. Connecter la sortie du node `Background` sur l'entrée Background (flèche jaune) du node `Merge`.
4. Dans la fenêtre `Inspector`, laisser les contrôles à leur valeur par défaut.

#### 5.10.5 Création du node Transform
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


#### 5.10.6 Création du Node Merge (Transform)
Le Node Merge sert à superposer l'icône sur le tracé de l'animation.

1. Dans la fenêtre `Nodes`, cliquer `SHIFT+SPACE` pour afficher les Nodes disponibles, puis chercher le Node `Merge`, puis cliquere sur `Add` pour ajouter ce Node.
2. Dans la fenêtre `Inspector`, le contrôle `Blend` doit rester à la valeur `1.0` et aucune Keyframe ne doit être enregistrée, car l'animation du tracé de l'icône se fait avec le contrôle `Displacement` du Path Qualifier du Node `Transform`, et non pas avec le contrôle` Blend` du Node `Merge`.

<figure style="margin: 1em 0; width: 100%;">
  <img src="../assets/images/Track_NodesSchema_Ellipse-Merge.png" alt="Track_NodesSchema_Ellipse-Merge" style="display: block; width: 100%; height: auto;">
  <figcaption>Track_NodesSchema_Ellipse-Merge</figcaption>
</figure>


## 6. Création générique de fin
Créer un texte déroulant contenant le générique de fin pour une animation.

### 6.1 Préparation du nœud de texte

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

### 6.2 Animation du défilement (Scroll)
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

### 6.3 Réglage vitesse (Vitesse constante)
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

### 6.4 Text Template for End Credits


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
## 7. Création pistes audio narration et fond sonore
Les pistes audio sont créées dans la page `Fairlight` de DaVinci Resolve 21. La piste audio de narration est créée à partir d'un fichier audio généré par un outil de synthèse vocale (*Text-to-Speech*) ClipChamp de Microsoft. La piste audio de fond sonore est créée à partir d'un fichier audio libre de droits.

|Piste audio|Objectif|Outil de création|Contenu|
|---|---|---|---|
|A1|Narration|ClipChamp TTS|Narration du texte de l'animation|
|A2|Fond sonore|Fichier audio libre de droits|Musique de fond|

### 7.1 Création piste audio de narration
La marche à suivre pour créer la piste audio de narration avec l'outil ClipChamp TTS est décrite dans le chapitre **ClipChamp TTS**.

Les voix de synthèse naturelles disponibles dans ClipChamp TTS proviennent de la **Librairie Azure** de Microsoft. La voix masculine et très radiophonique de **Jorge** a été sélectionnée pour la narration de l'animation.

Les fichiers audio générés par ClipChamp TTS sont au format `M4A` et peuvent ainsi directement être importés dans la page Fairlight de DaVinci Resolve 21.

!!! info Fichiers audio .M4A

     Les fichiers audio M4A exportés par Microsoft Clipchamp sont des fichiers audio au format **MPEG-4**. Ils sont particulièrement adaptés aux voix de synthèse vocale (Text-to-Speech), aux commentaires narratifs et aux bandes-son destinées au montage vidéo.


La piste audio de narration est ensuite synchronisée avec la piste vidéo de l'animation.

Pour transformer la voix de Jorge et lui donner ce côté chaleureux, présent et enthousiaste indispensable pour le récit d'une animation, il faut passer par la page **Fairlight** (l'onglet avec la note de musique en bas).

<span style="display: block; margin: 1em 0; width: 100%;"><img src="../assets/images/FairlightPage_Button.png" alt="FairlightPage_Button" style="display: block; width: 25%; height: auto;"><br><span>FairlightPage_Button</span></span>

#### 7.1.1 Préparation page Fairlight

Préparer la page Fairlight pour le traitement de la piste audio de narration et du fond sonore:

<span style="display: block; margin: 1em 0; width: 100%;"><img src="../assets/images/FairlightPage_MixerTool.png" alt="FairlightPage_MixerTool" style="display: block; width: 75%; height: auto;"><br><span>FairlightPage_MixerTool</span></span>

- a) Cliquer sur le bouton `Fairlight` pour afficher la page Fairlight
- b) Cliquer sur le bouton `Mixer` pour afficher le mélangeur audio (Mixer).
- c) Cliquer sur le bouton `A1` pour sélectionner la piste audio de narration (A1)
- d) Le Mixer contient par défaut l'effet `Dynamics` avec un compresseur intégré.
- e) Le Mixer contient par défaut `Equalizer (EQ)` pour égaliser la piste audio de narration (A1)
- f) Le Mixer contient par défaut le champ `Effects` pour sélectionner et ajouter des effets audio à la piste audio de narration (A1), par exemple un De-Esser pour réduire les consonnes sifflantes (s, t, x) de la voix de synthèse. Pour ajouter un effet audio, cliquer sur le bouton `+` pour ouvrir le menu des effets, puis sélectionner l'effet désiré.

!!! warning Désactiver les autres outils de Fairlight

     Pour éviter que les autres outils de Fairlight (Meters, Metadata, Inspector) ne cachent partiellementl'affichage du Mixer, il est conseillé de les désactiver en cliquant sur le bouton correspondant dans la barre d'outils de Fairlight.




#### 7.1.2 Chaîne de traitement
Voici la chaîne de traitement pas à pas à appliquer directement sur toute la piste audio des commentaires (dans l'inspecteur du mélangeur/mixer de la piste, et non sur un clip individuel, pour garder une cohérence parfaite).

##### Étape 1 : Le De-Esser (Nettoyage subtil)
Avant d'augmenter le dynamisme de la voix, il faut s'assurer que les consonnes sifflantes (s, t, x) ne deviennent pas agressives, un défaut fréquent des voix de synthèse.

**Marche à suivre :**
Aller dans le Mixer (Mélangeur) à droite. Sur la piste A1, dans le contrôle `Effects` (1), cliquer sur la `flèche vers le bas` (2) pour ouvrir le menu des effets, puis cliquer sur `Restauration` (3), puis finalementcliquer sur le bouton `De-Esser` (4).

<span style="display: block; margin: 1em 0; width: 50%;"><img src="../assets/images/FairlightPage_De-esser.png" alt="FairlightPage_De-esser" style="display: block; width: 75%; height: auto;"><br><span>FairlightPage_De-esser</span></span>

**Réglages :**
Laissez le préréglage par défaut ou ajustez la fréquence autour de 5000 - 6000 Hz. Réduisez le seuil (Threshold) très légèrement pour que l'effet n'agisse que lorsque Jorge prononce un "S" un peu trop aigu.

|Paramètre|	Réglage proposé|Explications|
|---------|-----------------|------------|
|Frequency|	6 000 Hz|Définit la fréquence centrale ciblée par le De-Esser. La plage de 5 000 à 6 000 Hz constitue un bon point de départ pour atténuer les consonnes sifflantes (« s », « z »). Ajuster si nécessaire en écoutant les sifflantes isolées.|
|Range|	Narrow Band|Limite l'action du traitement à une bande de fréquences étroite autour de la fréquence sélectionnée. Permet de préserver davantage le timbre naturel de la voix.|
|Amount|	25 %|Définit l'intensité de la réduction des sifflantes. Une valeur modérée permet d'atténuer les sons trop agressifs sans rendre les consonnes artificiellement ternes.|
|Reaction Time|	Medium|Définit la rapidité de réaction du De-Esser. Le mode Medium constitue un compromis entre rapidité de détection et naturel du traitement.|
|Listen to Ess Only|	Désactivé en utilisation normale|Permet d'écouter uniquement les composantes détectées comme sifflantes. À activer temporairement pendant le réglage pour vérifier que le traitement cible bien les sons indésirables. À désactiver ensuite pour retrouver l'écoute normale de la voix.|

<span style="display: block; margin: 1em 0; width: 100%;"><img src="../assets/images/FairlightPage_De-esser-Jorge.png" alt="FairlightPage_De-esser-Jorge" style="display: block; width: 75%; height: auto;"><br><span>FairlightPage_De-esser-Jorge</span></span>

##### Étape 2 : Equalizer (EQ)
Corriger les fréquences indésirables et améliorer la clarté de la voix pour donner de la présence et de la chaleur.

**Marche à suivre :**
Double-cliquer sur le bouton `EQ` pour ouvrir l'égaliseur graphique. Ajuster les bandes de fréquences selon les besoins pour obtenir une voix plus naturelle et agréable à écouter.

<span style="display: block; margin: 1em 0; width: 100%;"><img src="../assets/images/FairlightPage_Equalizer.png" alt="FairlightPage_Equalizer" style="display: block; width: 50%; height: auto;"><br><span>FairlightPage_Equalizer</span></span>



**Réglages :**
Privilégier une égalisation douce, sans accentuation excessive des aigus.

|Bande|Fréquence|Gain|Objectif|
|---|---|---|---|
|Low Cut|75 Hz|—|Supprimer les très basses fréquences inutiles|
|Low|160 Hz|+1,5 dB|Donner de la rondeur|
|Low-Mid|300 Hz|-1 dB|Limiter une éventuelle coloration sourde|
|High-Mid|3 kHz|+0,5 dB|Améliorer légèrement la présence|
|High|10 kHz|0 dB|Préserver les aigus naturels|

<span style="display: block; margin: 1em 0; width: 100%;"><img src="../assets/images/FairlightPage_EQ-Jorge.png" alt="FairlightPage_EQ-Jorge" style="display: block; width: 75%; height: auto;"><br><span>FairlightPage_EQ-Jorge</span></span>


##### Étape 3 : Compressor
Stabiliser la voix. L'objectif est d'obtenir environ 1 à 3 dB de réduction de gain sur les passages les plus forts.

**Marche à suivre :**

1. Double-cliquer sur le bouton `Dynamics` pour ouvrir le compresseur intégré.
 
    <span style="display: block; margin: 1em 0; width: 100%;"><img src="../assets/images/FairlightPage_Dynamics-Compressor.png" alt="FairlightPage_Dynamics-Compressor" style="display: block; width: 50%; height: auto;"><br><span>FairlightPage_Dynamics-Compressor</span></span>
 
 

2. Ajuster les paramètres pour réduire la dynamique de la voix et obtenir un niveau sonore plus constant (voir Réglages ci-dessous).

3. Enregistrer les paramètres du compresseur pour une utilisation future sur d'autres voix de synthèse en cliquant sur le bouton `Store Profile` et en donnant un nom au profil.
 
    <span style="display: block; margin: 1em 0; width: 100%;"><img src="../assets/images/FairlightPage_Compressor-StoreProfile.png" alt="FairlightPage_Compressor-StoreProfile" style="display: block; width: 75%; height: auto;"><br><span>FairlightPage_Compressor-StoreProfile</span></span> 



**Réglages**

|Paramètre|Valeur conseillée|Explications
|---------|------------------|-------------|
|Compressor|Activé||
|Threshold|-24 dB|Niveau à partir duquel la compression commence|
|Ratio|2:1|Intensité de la compression|
|Knee|50|Progressivité de la compression autour du seuil|
|Mix|100|Mélange entre signal compressé et signal original|
|Attack|20 ms|Temps nécessaire pour appliquer la compression|
|Hold|0 ms|Durée pendant laquelle la réduction reste maintenue avant le relâchement|
|Release|120 ms|Temps nécessaire pour revenir au niveau normal|
|Sidechain|Off|Active le déclenchement par un signal externe|
|Make Up|0 dB|Compensation du niveau après compression|

<span style="display: block; margin: 1em 0; width: 100%;"><img src="../assets/images/FairlightPage_Compressor.png" alt="FairlightPage_Compressor" style="display: block; width: 100%; height: auto;"><br><span>FairlightPage_Compressor</span></span>

### 7.2 Création piste audio de fond sonore

Le fond sonore est créé dans la page **Fairlight** de DaVinci Resolve 21. La piste audio de fond sonore est créée à partir d'un fichier audio libre de droits.

Le volume de la piste audio de fond sonore est ajusté pour rester en arrière-plan et ne pas concurrencer la narration TTS. Lorsque la narration commence, le volume de la piste audio de fond sonore est abaissé pour permettre à la voix TTS d'être clairement entendue. Pendant les passages sans narration, le volume de la piste audio de fond sonore peut être légèrement augmenté pour maintenir l'ambiance sonore.

Cet abaissement du volume pendant la narration est réalisé à l'aide de la fonction de contrôle du volume automatique.

#### 7.2.1 Genres de musique adaptés aux animations

Le choix de la musique dépend du sujet de l'animation, du rythme des images, de l'ambiance recherchée et de la présence éventuelle d'un texte parlé (voix TTS).

Lorsque la musique accompagne une narration, privilégier une musique **instrumentale, discrète et peu chargée mélodiquement**. Elle doit créer une ambiance et renforcer l'émotion sans détourner l'attention du spectateur.

Voici les principaux genres musicaux utilisables.

- **Ambient cinématique et drone** : nappes sonores amples, piano ou cordes discrets, sans rythme marqué. Convient aux paysages, aux vues de mer, aux montagnes et aux séquences contemplatives.
- **Musique néoclassique** : piano minimaliste, violoncelle et cordes douces. Convient aux séquences émotionnelles, aux souvenirs, aux mariages et aux moments importants.
- **Folk acoustique et musique du monde** : guitare, mandoline ou instruments traditionnels. Évoque le voyage, les découvertes locales et les traditions culturelles.
- **Musique celtique** : flûte, harpe, violon et instruments traditionnels. Convient aux paysages naturels, aux régions nordiques, à l'Irlande et à l'Écosse.
- **Lofi et chillhop** : rythme doux, son moderne et décontracté. Adapté aux carnets de voyage, aux montages contemporains et aux séquences urbaines.
- **Jazz lounge, bossa nova et swing léger** : atmosphère élégante et détendue. Convient aux paquebots, aux villes, aux restaurants et aux réceptions.
- **Blues acoustique et country** : guitare, harmonica et rythmes modérés. Convient aux voyages sur la route, aux paysages américains et aux séquences évoquant la liberté.
- **Musique méditative et relaxante** : nappes douces, piano lent, sons atmosphériques. Convient aux paysages naturels, aux couchers de soleil et aux séquences de détente.
- **Musique électronique atmosphérique** : synthétiseurs, textures électroniques et rythmes légers. Adaptée aux animations modernes, urbaines, technologiques ou futuristes.
- **Pop instrumentale, funk et disco** : rythme entraînant et ambiance positive. Convient aux anniversaires, aux fêtes et aux montages dynamiques.
- **Orchestral cinématique et musique d'aventure** : cordes, cuivres et percussions. Donne de l'ampleur aux découvertes, aux explorations, aux arrivées et aux séquences finales.

**Quelques recommandations :**

- En présence d'un texte parlé, éviter les chansons avec paroles. Les voix chantées entrent en concurrence avec la narration.
- Préférer les morceaux dont la mélodie reste relativement discrète et répétitive.
- Éviter les musiques avec des percussions trop présentes ou des changements brutaux de rythme.
- Adapter l'énergie musicale au rythme des images : une séquence contemplative appelle une musique calme, tandis qu'une séquence dynamique peut supporter une musique plus rythmée.
- Ne pas hésiter à changer de musique entre les grandes parties de l'animation pour accompagner les changements d'ambiance.

#### 7.2.2 Sources de musique et vérification des licences

Les plateformes suivantes proposent des musiques gratuites ou accessibles avec une licence utilisable dans des projets vidéo.

!!! warning Attention

    « libre de droits » ne signifie pas nécessairement « libre de toute restriction ». Chaque morceau possède des conditions d'utilisation qu'il faut vérifier avant de l'intégrer à une animation.



**Plateformes recommandées**

- [Bibliothèque audio YouTube](https://www.youtube.com/audiolibrary) — accessible depuis YouTube Studio. Catalogue de musiques et d'effets sonores. Les filtres permettent de rechercher par genre, ambiance, durée, tempo et présence de paroles. Certaines pistes nécessitent une attribution, d'autres non. Consulter [l'aide officielle de YouTube](https://support.google.com/youtube/answer/3376882?hl=fr).
- [Pixabay Music](https://pixabay.com/music/) — catalogue de musiques téléchargeables gratuitement. L'attribution n'est généralement pas obligatoire. La licence Pixabay autorise notamment l'utilisation et la modification des contenus dans des créations, sous réserve de ses restrictions. Consulter la [licence Pixabay](https://pixabay.com/service/license-summary/).
- [Mixkit Music](https://mixkit.co/free-stock-music/) — catalogue de musiques gratuites destinées notamment aux projets vidéo. Aucune attribution n'est normalement nécessaire pour les pistes sous licence gratuite. Certaines utilisations, notamment les jeux vidéo et la diffusion télévisée ou radiophonique, sont exclues. Consulter la [licence Mixkit](https://mixkit.co/license/).
- [Scott Buckley](https://www.scottbuckley.com.au/library/) — bibliothèque spécialisée dans la musique cinématique, orchestrale et émotionnelle. Les morceaux sont généralement proposés sous licence Creative Commons CC BY 4.0. L'utilisation est gratuite, y compris commerciale, mais nécessite de créditer l'auteur. Consulter les [conditions d'utilisation](https://www.scottbuckley.com.au/library/using-this-music/).
- [Incompetech](https://incompetech.com/music/) — bibliothèque de Kevin MacLeod proposant de nombreux genres : orchestral, aventure, jazz, ambiance, suspense, etc. Une partie des morceaux est disponible gratuitement sous licence Creative Commons avec attribution. Une licence payante existe également pour les utilisations sans attribution. Consulter les [conditions de licence](https://web.incompetech.com/music/royalty-free/licenses/).
- [Free Music Archive](https://freemusicarchive.org/) — catalogue de musique indépendante avec filtres de recherche par genre, durée et licence. Les morceaux possèdent des licences différentes. Privilégier les licences autorisant explicitement l'intégration dans une vidéo. Éviter notamment les licences ND (NoDerivatives), qui interdisent l'intégration de la musique dans une œuvre vidéo dérivée, ainsi que les licences NC (NonCommercial) pour les projets commerciaux. Consulter le [guide des licences](https://freemusicarchive.org/License_Guide).

**À retenir concernant les licences :**

- CC BY : utilisation autorisée, y compris commerciale, avec attribution de l'auteur.
- CC BY-SA : attribution obligatoire et partage sous les mêmes conditions de la création dérivée.
- CC BY-NC : utilisation non commerciale uniquement.
- CC BY-ND : pas d'adaptation ni d'intégration dans une œuvre vidéo dérivée.
- Licence Pixabay ou Mixkit : respecter les conditions spécifiques de chaque plateforme.
- Licence gratuite YouTube : vérifier les conditions propres à la piste et à son utilisation.

Pour un débutant, les plateformes à privilégier sont **Pixabay Music, Mixkit et la Bibliothèque audio YouTube**. Elles permettent de trouver rapidement des morceaux sans devoir systématiquement rédiger une attribution.

!!! tip Conseil

    Conserver une copie de la fiche du morceau, de sa licence et de son éventuelle attribution dans le dossier du projet. Cela permettra de retrouver les informations nécessaires plusieurs mois après le téléchargement.


#### 7.2.3 Recherche et sélection de musique

La majorité des catalogues proposent des moteurs de recherche dans lesquels on saisit des mots-clés. Il est préférable d'effectuer les recherches en anglais : les catalogues musicaux sont généralement mieux indexés avec des termes anglais.

La démarche suivante permet de trouver rapidement une musique adaptée.

**Étape 1 : déterminer l'ambiance recherchée**

Identifier d'abord l'ambiance que l'on souhaite créer :

- Calme et contemplative : `calm`, `peaceful`, `relaxing`.
- Émotionnelle : `emotional`, `inspiring`, `romantic`.
- Dynamique : `upbeat`, `energetic`, `motivational`.
- Mystérieuse : `mysterious`, `suspense`, `dark`.
- Élégante : `elegant`, `lounge`, `sophisticated`.
- Aventureuse : `adventure`, `epic`, `exploration`.

**Étape 2 : préciser le genre musical**

Associer l'ambiance à un genre musical :

- `ambient`, `cinematic`, `orchestral`
- `acoustic folk`, `world music`, `celtic`
- `lofi`, `chillhop`, `downtempo`
- `jazz lounge`, `bossa nova`, `swing`
- `neoclassical piano`, `romantic piano`
- `electronic ambient`, `synthwave`
- `country`, `acoustic blues`
- `meditation`, `nature ambient`

**Étape 3 : ajouter des précisions pour la narration**

Pour obtenir des résultats mieux adaptés à une musique de fond sous un texte parlé, ajouter les termes suivants :

- `instrumental` : musique sans paroles.
- `background music` : musique de fond.
- `soft` : musique douce.
- `subtle` : musique discrète.
- `minimal` : composition minimaliste.
- `gentle` : ambiance douce.
- `no vocals` : sans voix chantée.

Exemples de recherches complètes :

- `calm cinematic ambient instrumental`
- `soft acoustic folk background music`
- `gentle piano no vocals`
- `peaceful nature ambient background`
- `subtle orchestral instrumental`

**Étape 4 : utiliser les filtres de recherche**

Lorsque la plateforme le permet, utiliser les filtres suivants :

| Filtre | Recommandation |
| --- | --- |
| Genre | Choisir le genre musical souhaité |
| Mood / Ambiance | Calme, émotionnel, joyeux, épique, etc. |
| Vocals | Instrumental ou No vocals |
| Duration | Choisir une durée adaptée au montage |
| Tempo / BPM | Lent ou modéré pour une narration calme |
| License | Vérifier les conditions d'utilisation |

**Étape 5 : écouter et comparer les résultats**

Écouter les morceaux avant de les télécharger. Ne pas se fier uniquement au titre ou à la description.

Vérifier particulièrement :

- La musique correspond-elle à l'ambiance des images ?
- La mélodie est-elle suffisamment discrète ?
- Les percussions sont-elles trop présentes ?
- Le morceau comporte-t-il des variations de volume importantes ?
- Peut-on facilement l'utiliser pendant une narration ?

Télécharger deux ou trois morceaux intéressants permet de les comparer directement dans DaVinci Resolve.

#### 7.2.4 Durée des morceaux et adaptation au montage

Les morceaux proposés par les bibliothèques musicales sont souvent relativement courts, généralement entre une et cinq minutes.

Il n'est pas nécessaire de trouver une musique dont la durée correspond exactement à celle de l'animation.

Plusieurs solutions sont possibles :

- **Utiliser plusieurs morceaux** : choisir des musiques différentes pour accompagner les grandes parties de l'animation.
- **Répéter un morceau** : placer une deuxième occurrence du même morceau à la suite de la première, en utilisant un fondu pour masquer le raccord.
- **Prolonger une séquence musicale** : répéter une partie du morceau lorsque sa structure musicale permet une transition naturelle.
- **Terminer progressivement** : utiliser un fondu de sortie pour terminer la musique sans coupure brutale.

Dans tous les cas, vérifier que la licence autorise le montage et la modification de la piste musicale.

#### 7.2.5 Synthèse : animation, musique et recherches

| Genre d'animation | Genres musicaux recommandés | Sources de musique | Mots-clés à rechercher |
| --- | --- | --- | --- |
| Croisière et paysages maritimes | Ambient cinématique, drone doux, jazz lounge, bossa nova | [YouTube Audio Library](https://www.youtube.com/audiolibrary), [Pixabay](https://pixabay.com/music/), [Scott Buckley](https://www.scottbuckley.com.au/library/) | `ocean ambient instrumental`, `cinematic seascape`, `soft lounge jazz`, `bossa nova instrumental` |
| Voyage et carnet de route | Folk acoustique, musique du monde, lofi, country | [Pixabay](https://pixabay.com/music/), [Mixkit](https://mixkit.co/free-stock-music/), [Incompetech](https://incompetech.com/music/) | `travel acoustic instrumental`, `world folk instrumental`, `lofi travel background`, `country road trip` |
| Randonnée et nature | Folk acoustique léger, ambient, piano, musique celtique | [YouTube Audio Library](https://www.youtube.com/audiolibrary), [Pixabay](https://pixabay.com/music/), [Scott Buckley](https://www.scottbuckley.com.au/library/) | `hiking acoustic instrumental`, `nature ambient`, `mountain cinematic calm`, `celtic landscape` |
| Découverte de villes et visites culturelles | Jazz lounge, musique du monde, bossa nova, folk local | [Pixabay](https://pixabay.com/music/), [Mixkit](https://mixkit.co/free-stock-music/), [Free Music Archive](https://freemusicarchive.org/) | `city travel background`, `world music instrumental`, `urban jazz lounge`, `cultural documentary` |
| Anniversaire | Pop instrumentale, funk, disco, swing enjoué | [Mixkit](https://mixkit.co/free-stock-music/), [Pixabay](https://pixabay.com/music/), [YouTube Audio Library](https://www.youtube.com/audiolibrary) | `birthday upbeat instrumental`, `happy funk`, `celebration swing`, `disco instrumental` |
| Mariage et souvenirs | Piano néoclassique, guitare acoustique, cordes romantiques | [Scott Buckley](https://www.scottbuckley.com.au/library/), [Pixabay](https://pixabay.com/music/), [Incompetech](https://incompetech.com/music/) | `wedding romantic piano`, `acoustic love instrumental`, `gentle strings`, `emotional piano` |
| Célébration et final | Orchestral cinématique, pop-rock, musique festive | [Scott Buckley](https://www.scottbuckley.com.au/library/), [YouTube Audio Library](https://www.youtube.com/audiolibrary), [Mixkit](https://mixkit.co/free-stock-music/) | `uplifting cinematic`, `triumphant orchestral`, `celebration instrumental`, `inspiring finale` |
| Aventure et exploration | Orchestral d'aventure, cinématique, percussions légères | [Scott Buckley](https://www.scottbuckley.com.au/library/), [Incompetech](https://incompetech.com/music/), [Pixabay](https://pixabay.com/music/) | `adventure cinematic instrumental`, `epic exploration`, `journey orchestral` |
| Animation technologique et futuriste | Ambient électronique, synthwave, musique électronique atmosphérique | [Mixkit](https://mixkit.co/free-stock-music/), [Pixabay](https://pixabay.com/music/), [Free Music Archive](https://freemusicarchive.org/) | `futuristic ambient`, `technology background`, `electronic cinematic`, `minimal synth` |


#### 7.7.6 Activation Ducking automatique dans Fairlight
Le Ducking (ou Audio Ducking) permet de diminuer automatiquement le volume d'une piste audio lorsqu'un signal sonore est détecté sur une autre piste.

Dans le montage audio, le principe est le suivant :
- Piste A1 – Narration TTS : voix générée avec Clipchamp (Jorge).
- Piste A2 – Fond musical : musique d'ambiance.
- Résultat souhaité : lorsque Jorge parle, le volume de A2 diminue automatiquement. Lorsque la narration s'arrête, la musique retrouve progressivement son niveau sonore initial.

!!! tip Le plugin Ducker ne se trouve pas dans la liste habituelle des Effects

    Le Ducker se trouve dans une catégorie particulière : Track FX (effets de piste). Il ne figure donc pas dans la liste habituelle des effets audio (Fairlight FX / Effects).

**Etape 1 :** Ajouter le Ducker à la piste de fond sonore

Marche à suivre:
- a) Dans l'angle supérieur droit du Mixer, cliquez sur le menu représenté par les trois petits points (⋮).
- b) Sélectionner `Visible Track FX` pour ouvrir la fenêtre des effets de piste.
- c) Cliquer l'option `Ducker`

<span style="display: block; margin: 1em 0; width: 100%;"><img src="../assets/images/FairlightPage_Mixer_TrackFX-Ducker.png" alt="FairlightPage_Mixer_TrackFX-Ducker" style="display: block; width: 75%; height: auto;"><br><span>FairlightPage_Mixer_TrackFX-Ducker</span></span>

- d) Le menu Track FX apparaît dans la liste des effets de piste.
- e) Cliquer la piste A2 pour la sélectionner, puis cliquer sur le bouton `Ducker`.

<span style="display: block; margin: 1em 0; width: 100%;"><img src="../assets/images/FairlightPage_Mixer-TrackFX-Menu.png" alt="FairlightPage_Mixer-TrackFX-Menu" style="display: block; width: 75%; height: auto;"><br><span>FairlightPage_Mixer-TrackFX-Menu</span></span>


-f) Placer la souris sur le bouton Ducker, puis cliquer l'option `Enable` pour activer le Ducking automatique (le point devient rouge = enabled).

<span style="display: block; margin: 1em 0; width: 100%;"><img src="../assets/images/FairlightPage_Mixer_Ducer-Enable.png" alt="FairlightPage_Mixer_Ducer-Enable" style="display: block; width: 75%; height: auto;"><br><span>FairlightPage_Mixer_Ducer-Enable</span></span>

- g) Cliquer sur le bouton `Controls` pour ouvrir les paramètres du Ducker.

<span style="display: block; margin: 1em 0; width: 100%;"><img src="../assets/images/FairlightPage_Mixer_Ducker-Controls.png" alt="FairlightPage_Mixer_Ducker-Controls" style="display: block; width: 75%; height: auto;"><br><span>FairlightPage_Mixer_Ducker-Controls</span></span>


**Étape 2 :** Définir la piste source

Dans la fenêtre du Ducker :
1. Repérez le paramètre Source.
2. Ouvrez la liste déroulante.
3. Sélectionnez la piste A1 – Narration. Vous indiquez ainsi à DaVinci Resolve que le niveau sonore de A1 doit commander l'atténuation de A2.

!!! tip Narrations sur plusieurs pistes

    Si plusieurs pistes contiennent des narrations, il est également possible de sélectionner plusieurs sources.



**Étape 5 :** – Régler l'atténuation de la musique
Le Ducker propose plusieurs paramètres permettant de contrôler son comportement.

Pour une animation documentaire, il est recommandé de commencer avec les réglages suivants, puis de les affiner à l'écoute.

|Paramètre|Valeur de départ|Fonction|
|---------|---------|---------|
|Duck Level|-12 dB	|Réduction du niveau de la musique pendant la narration|
|Recovery|500 ms	|Temps de retour progressif de la musique|
|Attack|50 ms environ	|Rapidité de réaction à l'arrivée de la voix|
|Release|500 ms environ	|Progressivité de la remontée du volume|

Les noms et la disponibilité des commandes peuvent varier selon le plug-in et son interface. Les valeurs ci-dessus sont des points de départ, pas des valeurs universelles.

<span style="display: block; margin: 1em 0; width: 100%;"><img src="../assets/images/FairlightPage_Mixer_Ducker_ControlParameters.png" alt="FairlightPage_Mixer_Ducker_ControlParameters" style="display: block; width: 100%; height: auto;"><br><span>FairlightPage_Mixer_Ducker_ControlParameters</span></span>

#### 7.2.7 Équilibrage fond sonore avec narration TTS

La musique de fond doit accompagner la narration et l'animation sans prendre le dessus.

C'est un point essentiel : une musique trop forte fatigue le spectateur et rend le texte parlé plus difficile à comprendre.

**Principes de réglage :**

1. La voix TTS constitue l'élément sonore principal. Elle doit rester parfaitement intelligible.
2. La musique doit être suffisamment faible pour être perçue comme une ambiance sonore et non comme le sujet principal.
3. Lorsque la narration commence, la musique doit être abaissée si nécessaire.
4. Pendant les séquences sans narration, le volume musical peut être légèrement augmenté.
5. Les changements de musique doivent être accompagnés de fondus d'entrée et de sortie pour éviter les transitions brutales.

**Réglage initial conseillé :**

Pour commencer le mixage dans DaVinci Resolve, on peut utiliser les niveaux suivants comme points de départ, à ajuster à l'écoute :

- Voix TTS : viser des crêtes généralement comprises entre -6 et -3 dBFS.
- Musique de fond : commencer environ 18 à 25 dB en dessous du niveau de la voix.
- Pendant les passages sans narration : augmenter éventuellement la musique de quelques décibels, sans provoquer de rupture de volume.

Ces valeurs sont indicatives. Le résultat dépend du morceau, de son intensité et du niveau d'enregistrement de la voix.

**Utilisation des fondus :**

- Fondu d'entrée (Fade In) : la musique apparaît progressivement au début de l'animation.
- Fondu de sortie (Fade Out) : la musique disparaît progressivement à la fin d'une séquence.
- Baisse du volume pendant la narration : utiliser des images clés (Keyframes) pour réduire progressivement le niveau musical lorsque la voix commence, puis le rétablir lorsque la narration se termine.

Dans DaVinci Resolve, ces réglages peuvent être effectués directement sur la piste audio de la timeline ou dans la page Fairlight.

**Contrôle final :**

Écouter l'animation avec un casque ou des haut-parleurs, à un volume d'écoute normal.

Vérifier les points suivants :

- La narration reste-t-elle parfaitement compréhensible ?
- La musique accompagne-t-elle les images sans attirer excessivement l'attention ?
- Les transitions entre les morceaux sont-elles naturelles ?
- Les changements de volume sont-ils progressifs ?
- Le son reste-t-il agréable pendant toute la durée de l'animation ?

Le bon équilibre est obtenu lorsque le spectateur perçoit la musique, ressent l'ambiance qu'elle crée, mais peut suivre la narration sans effort.


## 8. Exportation finale pour Smart TV (UHD et FHD)

Ce chapitre explique comment exporter une animation multimédia (*Titre*, *Contenu* et *Générique de fin*) depuis **DaVinci Resolve 21** en deux fichiers distincts destinés à deux types de Smart TV :
- **UHD (3840 × 2160) / 35'000-45'000 kb/s** : `CroisièreNorvège2026_UHD`
- **FHD (1920 × 1080) / 8'000-16'000 kb/s** : `CroisièreNorvège2026_FHD`

!!! note Note de compatibilité

    Pour une lecture fiable sur clé USB ou lecteur multimédia de Smart TV, privilégier le conteneur **MP4** avec **AAC (48 kHz)** côté audio, et adapter le codec vidéo (**H.264** pour une compatibilité maximale, ou **H.265 / HEVC** si le téléviseur UHD le gère nativement). Sur la version gratuite de DaVinci Resolve 21, l'exportation reste plafonnée en UHD (3840 × 2160) ; la version Studio est requise au-delà.


### 8.1 Vue d'ensemble des paramètres cibles

Les valeurs ci-dessous visent une image et un son de bonne qualité, tout en restant adaptés à la lecture sur une Smart TV. Les noms de certains contrôles peuvent varier légèrement selon la version de DaVinci Resolve et l'encodeur choisi.

<table style="width: 100%; table-layout: fixed;">
  <colgroup>
    <col style="width: 10%;">
    <col style="width: 10%;">
    <col style="width: 10%;">
    <col style="width: 70%;">
  </colgroup>
  <thead>
    <tr>
      <th>Paramètre</th>
      <th>Export UHD</th>
      <th>Export FHD</th>
      <th>À quoi sert ce paramètre / conseil</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>Export Video</strong></td>
      <td>Activé</td>
      <td>Activé</td>
      <td>Inclut l'image dans le fichier. Laissez cette case cochée pour créer la vidéo.</td>
    </tr>
    <tr>
      <td><strong>Format / conteneur</strong></td>
      <td>MP4</td>
      <td>MP4</td>
      <td>Le conteneur rassemble la vidéo et le son dans un même fichier. MP4 est largement accepté par les téléviseurs et lecteurs multimédias.</td>
    </tr>
    <tr>
      <td><strong>Codec vidéo</strong></td>
      <td>H.265 / HEVC si la TV UHD le prend en charge ; sinon H.264</td>
      <td>H.264</td>
      <td>Le codec compresse l'image. H.264 est le choix le plus compatible ; H.265 produit souvent un fichier plus léger à qualité comparable, mais doit être pris en charge par le téléviseur.</td>
    </tr>
    <tr>
      <td><strong>Encoder</strong></td>
      <td><code>Native</code></td>
      <td><code>Native</code></td>
      <td>Choisit le moteur d'encodage. <code>Native</code> est un choix simple et fiable ; un encodeur matériel peut aller plus vite, mais sa disponibilité et ses résultats dépendent de l'ordinateur.</td>
    </tr>
    <tr>
      <td><strong>Résolution</strong></td>
      <td>3840 × 2160 (Ultra HD)</td>
      <td>1920 × 1080 (Full HD)</td>
      <td>Définit le nombre de pixels de l'image. Choisissez la définition visée sans dépasser celle de la timeline pour éviter un agrandissement artificiel.</td>
    </tr>
    <tr>
      <td><strong>Fréquence d'images (Frame Rate)</strong></td>
      <td>Même valeur que la timeline (ex. 24, 25 ou 30 ips)</td>
      <td>Même valeur que la timeline</td>
      <td>Indique le nombre d'images affichées par seconde. La conserver évite une conversion qui peut rendre les mouvements irréguliers. La capture de l'opération UHD montre 24 ips.</td>
    </tr>
    <tr>
      <td><strong>Encoding Profile</strong></td>
      <td><code>High</code> pour H.264 ; profil par défaut / <code>Main</code> pour H.265 si proposé</td>
      <td><code>High</code> pour H.264</td>
      <td>Le profil détermine des outils de compression et de décodage. <code>High</code> convient à une vidéo H.264 de bonne qualité ; pour H.265, choisissez le profil proposé par l'encodeur et compatible avec la TV.</td>
    </tr>
    <tr>
      <td><strong>Keyframes</strong></td>
      <td><code>Automatic</code></td>
      <td><code>Automatic</code></td>
      <td>Les images clés permettent au lecteur de reprendre l'image complète à intervalles réguliers. Le réglage automatique convient à un export standard.</td>
    </tr>
    <tr>
      <td><strong>Frame Reordering</strong></td>
      <td>Laisser désactivé, comme dans la capture, sauf besoin de compatibilité vérifié</td>
      <td>Laisser désactivé, comme dans la capture, sauf besoin de compatibilité vérifié</td>
      <td>Autorise la réorganisation de certaines images pour améliorer la compression. Ce réglage n'est pas nécessaire pour obtenir une bonne qualité ; testez la lecture avant de le modifier.</td>
    </tr>
    <tr>
      <td><strong>Preset</strong></td>
      <td><code>Balanced</code> (ou <code>Quality</code> si disponible et si le temps de rendu le permet)</td>
      <td><code>Balanced</code> (ou <code>Quality</code> si disponible)</td>
      <td>Équilibre la vitesse de rendu et l'efficacité de compression. Un réglage plus orienté qualité peut prendre plus de temps ; il ne remplace pas un débit adapté.</td>
    </tr>
    <tr>
      <td><strong>Rate Control</strong></td>
      <td><code>Variable Bitrate</code> (VBR)</td>
      <td><code>Variable Bitrate</code> (VBR)</td>
      <td>Le débit variable attribue davantage de données aux scènes complexes et moins aux scènes simples, ce qui aide à garder une bonne qualité sans gonfler inutilement le fichier.</td>
    </tr>
    <tr>
      <td><strong>Bit Rate (kb/s)</strong></td>
      <td><strong>35 000–45 000</strong> à 24–30 ips ; <strong>53 000–68 000</strong> à 50–60 ips. La capture utilise <strong>35 000 kb/s</strong> à 24 ips.</td>
      <td><strong>8 000–16 000</strong> à 24–30 ips ; <strong>12 000–24 000</strong> à 50–60 ips.</td>
      <td>Le débit vidéo influe sur les détails et la taille du fichier. Prenez une valeur dans la plage correspondant à la cadence ; une valeur plus élevée augmente surtout la taille et n'ajoute pas de détail absent de la source.</td>
    </tr>
    <tr>
      <td><strong>Export Audio</strong></td>
      <td>Activé</td>
      <td>Activé</td>
      <td>Inclut le son dans le fichier. Vérifiez que cette case est cochée, sinon le MP4 sera muet.</td>
    </tr>
    <tr>
      <td><strong>Codec audio / débit</strong></td>
      <td>AAC, <strong>320 kb/s</strong></td>
      <td>AAC, <strong>320 kb/s</strong></td>
      <td>AAC est courant dans les fichiers MP4. 320 kb/s en stéréo est une valeur élevée adaptée à une bonne qualité audio.</td>
    </tr>
    <tr>
      <td><strong>Sample Rate</strong></td>
      <td><strong>48 kHz</strong></td>
      <td><strong>48 kHz</strong></td>
      <td>Nombre d'échantillons audio par seconde. 48 kHz est la valeur standard de la vidéo ; gardez-la identique au mixage du projet.</td>
    </tr>
    <tr>
      <td><strong>Output Track 1</strong></td>
      <td><code>Bus 1 (Stereo)</code> et case activée</td>
      <td><code>Bus 1 (Stereo)</code> et case activée</td>
      <td>Sélectionne le mixage à exporter. <code>Stereo</code> conserve deux canaux gauche/droite ; activez la piste pour inclure le mixage principal.</td>
    </tr>
    <tr>
      <td><strong>Audio Normalization</strong></td>
      <td>Activée selon l'opération : <code>Normalize to standard</code>, <code>Sample Peak Program</code>, cible <strong>−9 dBFS</strong></td>
      <td>Garder les mêmes réglages que pour l'UHD</td>
      <td>La normalisation ajuste le niveau global, elle n'améliore pas le mixage. La cible −9 dBFS laisse une marge sous le niveau maximal ; contrôlez le son après export et évitez de normaliser une seconde fois un mixage déjà finalisé.</td>
    </tr>
    <tr>
      <td><strong>Type de fichier / nom / dossier</strong></td>
      <td><code>Single Clip</code> ; CroisièreNorvège2026_UHD ; dossier de destination choisi</td>
      <td><code>Single Clip</code> ; CroisièreNorvège2026_FHD ; dossier de destination choisi</td>
      <td><code>Single Clip</code> crée un seul fichier pour toute la timeline. Utilisez des noms et chemins différents pour ne pas écraser l'autre version ; Resolve ajoute l'extension <code>.mp4</code>.</td>
    </tr>
    <tr>
      <td><strong>Plage de rendu</strong></td>
      <td><code>Entire Timeline</code> pour le fichier final</td>
      <td><code>Entire Timeline</code> pour le fichier final</td>
      <td>Exporte toute la timeline, du début du titre à la fin du générique. <code>In/Out Range</code> sert seulement à tester une partie du montage.</td>
    </tr>
  </tbody>
</table>


!!! tip À retenir

    Garder la fréquence d'images de la timeline et commencer par le débit indiqué pour la définition et votre cadence. Les réglages de codec, de profil et de débit doivent aussi être pris en charge par la Smart TV ; en cas de doute, exportez en H.264 puis testez le fichier sur le téléviseur.


### 8.2 Opération 1 — Ouvrir la page Deliver

La page Deliver centralise le format, le codec, la résolution, l'audio et la file d'attente de rendu. Elle permet aussi de vérifier la timeline pour éviter d'exporter un brouillon ou une version incomplète.

**Marche à suivre :**
<span style="display: block; margin: 1em 0; width: 100%;"><img src="../assets/images/DeliverPage_Overview.png" alt="DeliverPage_Overview" style="display: block; width: 100%; height: auto;"><br><span>DeliverPage_Overview</span></span>

1. Cliquez sur l'icône **Deliver** (icône de fusée) dans la barre inférieure de DaVinci Resolve 21.
2. L'interface affiche les **Render Settings** à gauche
3. La timeline est visible au centre, avec la durée totale de l'animation.
4. La **Render Queue** est à droite avec la durée totale attendue.


### 8.3 Opération 2 — Définir la plage de rendu (Entire Timeline vs In/Out)

Confirmer que l'export couvre l'intégralité de la timeline (ou une plage marquée `I` / `O` pour un test).

**Marche à suivre :**
<span style="display: block; margin: 1em 0; width: 100%;"><img src="../assets/images/DeliverPage_RenderSettings.png" alt="DeliverPage_RenderSettings" style="display: block; width: 75%; height: auto;"><br><span>DeliverPage_RenderSettings</span></span>

  1. Dans la zone **Render Settings**, repérez l'option de plage de rendu.
  2. Sélectionnez **Entire Timeline** pour l'export final (ou **In/Out Range** uniquement si vous validez un extrait).


### 8.4 Opération 3 — Configurer et ajouter à la file l'export UHD (`CroisièreNorvège2026_UHD`)

Paramétrer l'export natif UHD puis l'ajouter à la **Render Queue** sans lancer le rendu immédiatement.

L'export natif UHD permet de conserver la résolution native 3840 × 2160 préserve la netteté des cartes, textes et transitions sur la Smart TV UHD.

**Marche à suivre :**
 
1. Dans l'onglet `File Name` :
- saisir (1a) le nom `CroisièreNorvège2026_UHD`
- choisir / Browse (1b) le dossier de destination
- choisir (1c) `Single Clip`
  
<span style="display: block; margin: 1em 0; width: 100%;"><img src="../assets/images/DeliverPage_Filename.png" alt="DeliverPage_Filename" style="display: block; width: 75%; height: auto;"><br><span>DeliverPage_Filename</span></span>



2. Dans l'onglet **Video** :

|Ref.|Contrôle|Valeur|Explication|
|:---:|:---|:---|:---|
|c)|Resolution|3840 × 2160|Résolution vidéo|
|d)|Frame Rate|Timeline Frame Rate|Fréquence d'images|
|e)|Encoding Profile|High|Profil d'encodage|
|f)|Keyframes|Automatic|Images clés|
|g)|Preset|Quality|Préréglage|
|h)|Rate Control|Variable Bitrate (VBR)|Contrôle du débit|
|i)|Bitrate|35–45 Mb/s à 24–30 ips|Débit vidéo|

<span style="display: block; margin: 1em 0; width: 100%;"><img src="../assets/images/DeliverPage_VideoSettings.png" alt="DeliverPage_VideoSettings" style="display: block; width: 75%; height: auto;"><br><span>DeliverPage_VideoSettings</span></span>


3. Dans l'onglet **Audio** :
 
|Ref.|Contrôle|Valeur|Explication|
|---|---|---|---|
|a)|Codec|AAC|Format d'export audio|
|b)|Track Data Rate|320 kb/s|Débit audio|
|c)|Sampling Rate|48 kHz|Fréquence d'échantillonnage|
|d)|Output Track 1|Bus 1 (Stereo)|Canalisation audio|
|e)|Audio Normalization|Normalize Audio Coché / Normalize to Standard|Activer l'export audio|
|f)|Standard|Sample Peak Program|Niveau de normalisation audio|
|g)|Target Level|-9 dBFS|Niveau de normalisation audio|
|h)|Output Track 1|Bus 1 (Stereo)|Canalisation audio|

<span style="display: block; margin: 1em 0; width: 100%;"><img src="../assets/images/DeliverPage_RenderSettings_Audio.png" alt="DeliverPage_RenderSettings_Audio" style="display: block; width: 75%; height: auto;"><br><span>DeliverPage_RenderSettings_Audio</span></span>

4. Add to Render Queue
 
- Cliquez sur **Add to Render Queue**.

<span style="display: block; margin: 1em 0; width: 100%;"><img src="../assets/images/DeliverPage_RenderSettings_AddToRenderQueue.png" alt="DeliverPage_RenderSettings_AddToRenderQueue" style="display: block; width: 75%; height: auto;"><br><span>DeliverPage_RenderSettings_AddToRenderQueue</span></span>


**Résultat final pour contrôle :**
Une première tâche `CroisièreNorvège2026_UHD` apparaît dans la **Render Queue** avec la mention 3840 × 2160.

<span style="display: block; margin: 1em 0; width: 100%;"><img src="../assets/images/DeliverPage_RenderSettings_JobQueue.png" alt="DeliverPage_RenderSettings_JobQueue" style="display: block; width: 75%; height: auto;"><br><span>DeliverPage_RenderSettings_JobQueue</span></span>

### 8.5 Opération 4 — Configurer et ajouter à la file l'export FHD (`CroisièreNorvège2026_FHD`)

Adapter uniquement le nom, la résolution et le débit pour créer la déclinaison Full HD, puis l'ajouter à la même file d'attente.

On peut générer les deux versions pour Smart TV en un seul cycle de calcul, avec un fichier plus léger et fluide sur un téléviseur FHD de 1080p.

**Marche à suivre :**
1. Dans **File**, remplacer le nom par `CroisièreNorvège2026_FHD` (vérifiez que le dossier cible est clair).
2. Dans **Video**, passer **Resolution** en **1920 × 1080 HD**, conserver la même fréquence d'images que la timeline, choisir **H.264** (MP4) et ajuster le débit (ex. 8–16 Mb/s à 24–30 ips).
3. Vérifier que **Audio** reste actif en **AAC / 48 kHz**.
4. Cliquer sur **Add to Render Queue**.
  
**Résultat final pour contrôle :**
La **Render Queue** contient **2 tâches distinctes** (`CroisièreNorvège2026_UHD` et `CroisièreNorvège2026_FHD`) avec des chemins de sortie différents.


### 8.6 Opération 5 — Lancer le rendu et contrôler les deux fichiers sur Smart TV

Exécuter **Render All**, puis valider la lecture effective des deux fichiers générés.

Un rendu peut échouer, présenter un décalage audio ou ne pas être reconnu par le décodeur d'une Smart TV donnée.

- **Marche à suivre :**
1. Cliquez sur **Render All** dans la **Render Queue** et attendez la fin des deux encodages.

<span style="display: block; margin: 1em 0; width: 100%;"><img src="../assets/images/DeliverPage_RenderAllpng.png" alt="DeliverPage_RenderAllpng" style="display: block; width: 50%; height: auto;"><br><span>DeliverPage_RenderAllpng</span></span>

2. Ouvrez le dossier de sortie et vérifiez la taille des deux fichiers (`CroisièreNorvège2026_UHD.mp4` et `CroisièreNorvège2026_FHD.mp4`).
3. Lisez chacun sur un lecteur local (début, transition Titre → Contenu, fin du Générique, niveaux audio) puis testez-les sur les deux Smart TV.
