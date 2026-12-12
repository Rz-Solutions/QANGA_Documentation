# QANGA · Inventaire de L_Persistent_Universe

[Ouvrir l’inventaire interactif](Inventaire.html) · [Cartes](01_Cartes.csv) · [Acteurs directs](03_Persistant_et_sous_niveaux.csv) · [QLEVEL directs](04_QLEVEL_directs.csv) · [Relais](06_Relais.csv) · [Lignes QTrain](07_Lignes_QTrain.csv) · [Archive complète](Exports_CSV.zip)

Le fichier `/Game/Maps/Universe/L_Persistent_Universe` contient **466 entrées d’acteurs**, dont **252 QLEVEL** et **68 téléporteurs**. Les trains se trouvent dans les sous-niveaux. Dans la page interactive, recherchez un nom de l’Outliner, un asset ou un identifiant. Ouvrez la fiche pour copier les coordonnées au format Unreal.

| Périmètre | Cartes | Entrées d’acteurs | QLEVEL | Voies QTrain |
|---|---:|---:|---:|---:|
| Persistant seul | 1 | 466 | 252 | 0 |
| Sous-niveaux directs seuls | 17 | 3 101 | 93 | 336 |
| **Vue par défaut, persistant inclus** | **18** | **3 567** | **345** | **336** |
| Cartes supplémentaires référencées | 168 | 111 269 | 30 502 | 0 |
| **Total des fichiers distincts** | **186** | **114 836** | **30 847** | **336** |

## Les 17 sous-niveaux directs

Le monde déclare 12 niveaux toujours chargés et 5 dynamiques. Aucun ne porte de décalage de niveau explicite. Les coordonnées appartiennent aux acteurs contenus dans chaque carte. La colonne Dossier reprend les noms enregistrés dans Unreal, y compris `Naptune`.

| Sous-niveau | Mode | Dossier | Acteurs | Contenu repérable |
|---|---|---|---:|---|
| `L_ZoneGraph_Merging` | Toujours chargé | Earth | 2 373 | 2 368 ZoneShape et 3 ZoneGraphData |
| `L_Steaming_On_Earth` | Toujours chargé | Earth | 11 | 8 zones de streaming de Yellow Wall et Paris, plus SM_Hangar2 |
| `L_StreamingUnivers` | Toujours chargé | — | 11 | 9 zones planétaires et spatiales |
| `L_GamePlay_Univers` | Toujours chargé | — | 3 | LevelBounds |
| `L_SpawnUnivers` | Toujours chargé | Earth | 2 | WorldSettings et Brush uniquement |
| `L_Mission` | Toujours chargé | Earth/Missions | 65 | 60 QLEVEL, WV_DeliveryArea, WV_DiscoveryArea142, SM_MotoBike |
| `L_WarpUnivers` | Toujours chargé | — | 29 | 8 QLEVEL, 9 points warp, 9 zones de découverte et 1 téléporteur |
| `L_Saturn` | Dynamique | Saturn | 6 | Asteroide_Saturn, SaturnAtmo, QGS_GravityPointActor1 et SaturnGravity |
| `L_Paris` | Dynamique | Earth | 3 | SM_EiffelTpwer |
| `L_Neptune` | Dynamique | Naptune | 5 | NeptuneAtmo et QGS_GravityPointActor1 |
| `L_Univers_Tram` | Toujours chargé | — | 477 | 321 voies et 154 quais QTrain |
| `L_Earth_Relay_Tram` | Dynamique | Earth | 10 | 7 stations custom de Capital et le téléporteur CYWARP |
| `L_Earth_RelayAdd` | Toujours chargé | Earth | 3 | TeleportActor_train |
| `L_Capital_Qtrain` | Toujours chargé | — | 18 | 15 voies locales de Capital et LevelBounds |
| `L_TempAdd_Univers` | Toujours chargé | — | 53 | 25 QLEVEL et 26 téléporteurs |
| `L_Persistent_Creation_Gofawu` | Dynamique (chargé et visible au départ) | Earth | 19 | NPC_Dr David Hex, NPC_Dr Finn Cygnus, 3 boutons de quête, 3 annonces et 9 meshes |
| `L_Persistent_Creation_Zouzixx` | Toujours chargé | Earth | 13 | NPC_Noah Quanta, PlayerStartBP et 9 meshes |

## QLEVEL et relais

Les 345 placements directs comprennent 184 relais, 131 acteurs `QLevel_Actor_Instance`, 17 `QLevel_WS_Actor_C` et 13 `QLevel_Asteroid_C`. Ils utilisent 114 assets distincts. Chaque ligne conserve le nom affiché, le nom interne, l’asset réellement référencé, son chemin et la position. Par exemple, `Q_L_Stone_Cave_A2` référence `Q_L_Stone_Cave_A1`.

Dans la vue **Toutes les cartes**, 30 502 autres placements apparaissent dans les cartes de camps. Les cartes de la Terre en regroupent 26 894, celles de Mars 2 404 et celles de la Lune 1 204. Chacun des 1 204 placements lunaires propose huit variantes. Un seul acteur est compté à chaque emplacement.

Les 184 identifiants de relais figurent dans les stations des voies. Par exemple, `RelayDjibouti93104` dessert `HLL817`, `PXI049` et `YEY620`. Dans **Relais**, recherchez Djibouti et ouvrez **Voir les voies** pour consulter les deux extrémités de ces trois lignes.

## Réseau QTrain

Les 336 références de voies sont distinctes. Les classes de véhicules configurées sont `QTrain_Earth` sur 269 voies, `QTrain_Warp` sur 52 et `QTrain_Capital` sur 15. Le système peut faire apparaître et déplacer les véhicules pendant la partie. Les positions relevées sont celles des tracés, des quais et des stations.

Les 321 tracés de `L_Univers_Tram` renseignent 201 identifiants de station distincts. Les 154 acteurs de quai portent 129 identifiants de station. Ces deux chiffres décrivent des objets différents. Les 15 voies de `L_Capital_Qtrain` enregistrent un nom de référence et une spline sans identifiants de stations aux extrémités.

### Stations custom de Capital

Les coordonnées de cette note sont arrondies au centimètre. Les exports conservent jusqu’à six décimales en cm. La liaison avec une ligne utilise le couple station et quai enregistré.

| Nom Outliner | Quai | Voie liée | X | Y | Z |
|---|---|---|---:|---:|---:|
| `QTrain_Custom_Station_Capital_A` | A | HYI101 | -43719 | 92938 | 11061 |
| `QTrain_Custom_Station_Capital_B` | B | RGN576 | -44819 | 92938 | 11061 |
| `QTrain_Custom_Station_Capital_C` | C | MDS079 | -48569 | 92938 | 11061 |
| `QTrain_Custom_Station_Capital_D` | D | — | -49719 | 92938 | 11061 |
| `QTrain_Custom_Station_Capital_E` | E | FJS613 | -51369 | 84438 | 11061 |
| `QTrain_Custom_Station_Capital_F` | F | NPC253 | -51369 | 83338 | 11061 |
| `QTrain_Custom_Station_Capital_C2` | wA | EAK832 | 136874 | 65456 | 17285 |

### Voies locales de Capital

| Référence | Début X | Début Y | Début Z | Fin X | Fin Y | Fin Z |
|---|---:|---:|---:|---:|---:|---:|
| `AirportLitchout` | 151555 | 10427 | 23452 | 130675 | 47712 | 21870 |
| `CentilenaCentreSud` | -6327 | 2264 | 12286 | 61605 | 62074 | 15056 |
| `CentreLitchout` | -7827 | 2326 | 12281 | 66046 | -5768 | 16193 |
| `CentreSudComplex` | 193772 | 226964 | 24906 | 13798 | 32593 | 16197 |
| `Complex` | 206099 | 232871 | 24386 | 244053 | 251206 | 38539 |
| `ComplexDecharg` | 195344 | 228603 | 24943 | 67976 | 387826 | 8011 |
| `ComplexTop` | 207752 | 237653 | 24141 | 238247 | 270762 | 63488 |
| `CostaRiveAirport` | 133708 | 47955 | 21875 | 35364 | 112840 | 10494 |
| `CostaRiveCentilena` | 61655 | 68551 | 15059 | 35854 | 110726 | 10494 |
| `CostaRiveCentre` | -6328 | 4840 | 12285 | 28329 | 112201 | 10499 |
| `CostaRiveCentreSud` | 13730 | 34830 | 16192 | 28796 | 110085 | 10495 |
| `CostaRiveEntrySud` | -40013 | 79843 | 9798 | 28068 | 115023 | 10489 |
| `EntrySudPort` | -37845 | -5737 | 10246 | -36404 | 80000 | 9795 |
| `LitchoutComplex` | 71781 | -11471 | 15502 | 269513 | 239539 | 63509 |
| `TraverseCentre` | -60127 | -54241 | 12012 | -9049 | 2298 | 12282 |

## Repères dans le persistant et les sous-niveaux

| Nom Outliner | Carte | X | Y | Z |
|---|---|---:|---:|---:|
| `EarthPivot` | `L_Persistent_Universe` | 0 | 0 | -318000000 |
| `EarthScape` | `L_Persistent_Universe` | -1 | 0 | -318000000 |
| `PlayerStart_Spawn` | `L_Persistent_Universe` | -213497173 | -138531590 | -127169781 |
| `CapitalTeleporter` | `L_Persistent_Universe` | -63 | -17396 | 11656 |
| `ComplexTeleporter` | `L_Persistent_Universe` | 242514 | 243623 | 67573 |
| `QLevel_Relay_RelayDjibouti` | `L_Persistent_Universe` | -213464253 | -138583236 | -127174095 |
| `BP_ContractsMachine` | `L_Persistent_Universe` | -213467314 | -138586716 | -127169538 |
| `NPC_V5` | `L_Persistent_Universe` | -213473256 | -138579659 | -127172794 |
| `BP_SanglineSpawner_5` | `L_Persistent_Universe` | -5509591 | -4513984 | -21299 |
| `QAI_GuardPatrolSpawner` | `L_Persistent_Universe` | -213491478 | -138541071 | -127170618 |
| `SM_EiffelTpwer` | `L_Paris` | -27256735 | -1870792 | -1125008 |
| `TeleportActor_train` | `L_Earth_RelayAdd` | -207557555 | -80008774 | -90378127 |
| `NPC_Dr David Hex` | `L_Persistent_Creation_Gofawu` | -213468245 | -138583992 | -127168775 |
| `NPC_Dr Finn Cygnus` | `L_Persistent_Creation_Gofawu` | -213467357 | -138545129 | -127147038 |
| `NPC_Noah Quanta` | `L_Persistent_Creation_Zouzixx` | -206571535 | -147661155 | -126053307 |
| `PlayerStartBP` | `L_Persistent_Creation_Zouzixx` | -206604490 | -140846475 | -120997476 |

### Zones de streaming

Les positions sont les pivots des déclencheurs. Chaque lien avec une carte et son chemin complet figure dans le fichier 02 de l’archive. Une carte peut être appelée par plusieurs zones.

| Déclencheur | Carte source | X | Y | Z | Nombre de cibles |
|---|---|---:|---:|---:|---:|
| `LS_WarpEarth` | `L_Persistent_Universe` | 0 | 0 | 0 | 1 |
| `WS_Level_Planetary` | `L_Persistent_Universe` | 0 | 0 | -318000000 | 1 |
| `SL_YellowWallComplexWelcome` | `L_Steaming_On_Earth` | 194153 | 192737 | 0 | 5 |
| `SL_YellowWallEffects` | `L_Steaming_On_Earth` | 0 | 0 | 63601 | 5 |
| `SL_YellowWallCapital_PI` | `L_Steaming_On_Earth` | 0 | 0 | 0 | 53 |
| `SL_YellowWallTerrain` | `L_Steaming_On_Earth` | 1 | 1 | 0 | 1 |
| `SL_YellowWall_Capital_Details` | `L_Steaming_On_Earth` | 0 | 0 | 0 | 3 |
| `SL_YellowWall_Complex_Chamber` | `L_Steaming_On_Earth` | 226028 | 225687 | -124714 | 2 |
| `SL_YellowWallComplexTower` | `L_Steaming_On_Earth` | 246990 | 255024 | 0 | 2 |
| `LevelStreamingArea` | `L_Steaming_On_Earth` | -27533532 | -1616981 | -1119927 | 1 |
| `LS_Mars` | `L_StreamingUnivers` | -52366702078 | -119079385958 | 97709361233 | 2 |
| `LS_Venus` | `L_StreamingUnivers` | 67592067070 | 75384073517 | -59131691840 | 2 |
| `LS_Moon` | `L_StreamingUnivers` | 534727043 | -1074291826 | 195960260 | 1 |
| `LS_Saturn` | `L_StreamingUnivers` | 979338673265 | -608043607968 | 613708036511 | 1 |
| `LS_ICLISpaceStation` | `L_StreamingUnivers` | -34063248 | -89920666 | 95128661 | 1 |
| `LS_Jupiter` | `L_StreamingUnivers` | -433307423587 | -475635909863 | 370141938465 | 1 |
| `LS_Mercury` | `L_StreamingUnivers` | -114149501704 | 227392062098 | -206855794481 | 2 |
| `LS_Uranus` | `L_StreamingUnivers` | -1228506657570 | -1097472210651 | 833532921095 | 1 |
| `LS_Neptune` | `L_StreamingUnivers` | -252163830399 | -1968167692839 | 1673596139437 | 1 |

### Points warp

| Nom Outliner | Identifiant | X | Y | Z |
|---|---|---:|---:|---:|
| `WarpDoor_Earth` | `WarpEarth12884` | -348680960 | -334122304 | 22519027 |
| `WarpDoor_Mars` | `WarpMars51417` | -52111557523 | -119053074755 | 97569261653 |
| `WarpDoor_Neptune` | `WarpNeptune28021` | -253264180631 | -1965369738848 | 1670649040570 |
| `WarpDoor_Saturn` | `WarpSaturn27243` | 977086634313 | -610997874960 | 617612139628 |
| `WarpDoor_Mercury` | `WarpMercury1910` | -113968977158 | 227334374533 | -206748764081 |
| `WarpDoor_Moon` | `WarpMoon44458` | 503598652 | -987285217 | 186832805 |
| `WarpDoor_Jupiter` | `WarpJupiter28745` | -424912393541 | -477529473672 | 367746534686 |
| `WarpDoor_Uranus` | `WarpUranus35748` | -1232062596761 | -1097195754705 | 833160371500 |
| `WarpPoint_Space_Infected` | `WarpVenus15930` | 67232730638 | 75163631776 | -59427046467 |

## Utiliser les exports

L’[archive CSV](Exports_CSV.zip) contient 15 tables UTF-8 séparées par des points-virgules. Les nombres utilisent la virgule décimale.

| Fichiers | Contenu |
|---|---|
| 01 et 02 | Cartes, chemins Unreal, empreintes SHA-256 et 468 liens de chargement |
| 03 et 15 | Acteurs du périmètre direct et du persistant seul |
| 04 à 06 | Placements QLEVEL directs, tous les placements et correspondances des relais |
| 07 à 09 | Lignes, quais, stations, trams et 11 872 points de contrôle des voies dans l’ordre des splines |
| 10 et 11 | Téléporteurs, warp et 211 acteurs de streaming, dont 36 sans cible explicite enregistrée |
| 12 à 14 | Ensemble des acteurs, totaux par classe et occurrences par asset QLEVEL |

## Portée et vérifications

Relevé réalisé le 12 décembre 2026 à partir des fichiers enregistrés sur disque. Le persistant porte la date du 14 novembre 2026. Aucune carte n’a été modifiée.

- La liste d’acteurs vient de chaque `PersistentLevel`. Le nom d’objet remplace le libellé de l’Outliner quand celui-ci est absent. Les familles facilitent la recherche. La classe Unreal d’origine reste disponible.
- Les 3 567 entrées directes incluent 18 WorldSettings, 18 Brush et 2 scripts de niveau. Il reste 3 529 entrées avec position hors Brush. Les acteurs techniques restent dans les exports. Les composants, instances de végétation et éléments internes à chaque asset QLEVEL ne sont pas décomposés en acteurs supplémentaires.
- L’inventaire suit les listes de streaming du monde et les propriétés `LevelsToStream`, `RandomLevelToStream` et `LevelWhenUnloaded`. Chaque fichier compte une fois, même quand plusieurs zones le référencent. Les cartes alternatives ou de remplacement ne sont pas forcément actives au même moment.
- Les XYZ tiennent compte des rattachements enregistrés. Pour les cartes chargées à la demande, le repère est celui du fichier avant toute transformation d’instance. Les coordonnées d’une carte locale comme Mars peuvent donc différer des positions en jeu. Une racine sans translation explicite est indiquée par « Par défaut ». Les objets sans racine ont des coordonnées vides.
- Les translations des 30 847 QLEVEL concordent avec `LockedTransform` à 0,1 cm près. Les 672 extrémités de voies calculées depuis les splines concordent avec `Arrow_Start` et `Arrow_End` à la même tolérance. Tous les chemins des assets QLEVEL pointent vers des fichiers présents.
