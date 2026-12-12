# Noël 2026 : « La Veillée des Relais » (plan chiffré, EN ATTENTE DE VALIDATION)

> 2026-12-11 : la monnaie s'appelle les **Éclats** (décision Benjamin). Économie chiffrée : `NOEL_2026_ECONOMIE_ECLATS.md`.

Rédigé le 2026-12-08. Rien n'est construit. Sortie visée : mise à jour du 15/12, promo le 17/12.
Toutes les mesures ci-dessous ont été faites sur le disque (lecture binaire des .uasset et du C++), éditeur fermé.

## 1. La boucle en une phrase

Les joueurs gagnent des **Éclats** (branchés à une borne autour du sapin de la tour, ou en jouant), et les dépensent auprès du sapin pour ouvrir les cases du calendrier, y compris celles du 1er au 14 décembre. Chaque Éclat dépensé fait aussi grandir le sapin commun du serveur.

## 2. Ce qu'on réutilise (mesuré, aucune brique neuve côté moteur)

| Besoin | Brique existante | Preuve |
|---|---|---|
| Une case = une quête datée | DQS `bIsTimeLimited` + `AvailabilityStartTime/EndTime` (UTC serveur) | `QuestManagerSubsystem.cpp:2271` |
| Payer la case en Éclats | `UNPCDialogueObjective` : `RequiredItems` + `bConsumeItemOnCompletion` | `NPCDialogueObjective.h:93-108` |
| Donner le cadeau | action `A_Rewards` (déjà utilisée par les contrats) | `Content/Systems/QuestSystem/Actions/A_Rewards` |
| Mémoriser les cases ouvertes | persistance DQS (binaire, par port serveur, et en solo) | `DQS_Architecture.md` |
| Stocker les Éclats | **un objet d'inventaire** (déjà persisté en solo et en serveur, visible, empilable) | `InventoryComponent` + `A_Inventory_AddItem` |
| La borne « se brancher » | enfant de `WorldVolume` (`OnEnterVolume`/`OnExitVolume`, côté serveur) | même patron que `WV_SafeArea`, `WV_DeliveryArea` |
| Le sapin commun du serveur | `OptimizedStateComponent` (Int répliqué à la demande) + `PersistentDataComponent` | patron exact de `WorldObjective` |
| Diffuser les Cocos dans l'univers | tables `IR_*` lues par `Item_Random_SpawnerManager` | présent dans environ 170 levels |
| Les cadeaux de Noël existants | 3 tables `IR_*_Cadeau_Noel`, armes NashV2 Noël, bonnet, casque garde, sacs, statue | `Content/Items/Noel/`, `Tools/Item_Random_Tools/Data/Noel/` |

**Conséquence :** aucune modification de C++, de `QangaPlayerState`, de `DefaultGame.ini` ni de réglage projet. Tout est neuf et isolé, donc supprimable d'un bloc après l'événement.

## 2 bis. Le contenu de Noël déjà dans le jeu (inventaire du 2026-12-08)

Aucun dossier nommé « Event » n'a été trouvé dans `Content/` ni dans `Plugins/*/Content` (recherche par nom de dossier). Le contenu de Noël est réparti ainsi :

| Quoi | Où | Détail |
|---|---|---|
| **Les cadeaux** | `Content/Items/Noel/` (12) + `Noel/Ammo/` (6) + `Noel/NashV2/` (8) | Chaque `IS_*_Noel` est une boîte emballée (mesh `_GENERATED/Zouzixx/NOEL/untitled_gift_box_*`) qui pointe l'IDA du vrai objet (ex. `IS_GoldStatue_Noel` donne `IDA_GoldStatue`). Les 8 NashV2 Noël ont été retouchées le 2026-11-15. |
| Objets de Noël propres | `Items/Head/IDA/IDA_Head_Bonnet_Noel`, `IDA_Head_Helmet_Guard_Noel`, `Items/Chest/IDA/IDA_ChestA19_Noel` | bonnet, casque de garde, torse A19 |
| Tables de tirage des cadeaux | `Tools/Item_Random_Tools/Data/Noel/` | `IR_Accessoire_Cadeau_Noel` (12 cadeaux), `IR_NashV2_Cadeau_Noel` (8), `IR_Ammo_Cadeau_Noel` |
| Décor | `_GENERATED/Zouzixx/NOEL/` | sapins (2024 et 2025), guirlandes, boules, boîtes, textes « Merry Christmas » |
| Map de la tour | `_QLevel/.../Relay_Tower/Noel/L_Relay_Planetary_Christmas` + `Q_L_` | sapin, cadeaux, spawners ; plus aucun référent |
| Map du warp | `_QLevel/Universe/Space/Warp/WarpV2/LS_Noel_TopWarp` + `Q_LS_` | spawners de cadeaux ; plus aucun référent |
| Marché du warp | `Maps/DevMap/ConstructionLevel/SpaceWarp/LS_SpaceWarp_Market_Christmas` | map de construction |
| Lobby | `Maps/Lobby/Lobby_Cyborg_Christmas` (+ séquence) | référencé par `L_Lobby` |

**Comment l'event s'allume (deux canaux mesurés) :**
- **Lobby** : `Config/DefaultGame.ini` lignes 266 à 270 (`Random_Lobby`, `Default_Lobby`, `+Lobby_Levels`). Aujourd'hui, le lobby de Noël n'est pas dans la liste. L'allumer = y ajouter sa ligne (modification de `.ini` : avec ton accord).
- **Tour et warp** : en imbriquant leur QLevel dans la tour ou le warp. Les deux QLevel de Noël n'ont plus de référent : ils ont été retirés après l'event 2025.

## 3. Les lots (fichier par fichier)

Tout est d'abord construit en duplicata sous `/Game/Developers/Claude/Noel2026/` et testé dans `L_Dev_Claude`, puis déplacé vers `/Game/Events/Noel2026/` sur ton accord.

**Lot 1 : la monnaie (0,5 j)**
- `IDA_Noel26_Eclat` + `IS_Noel26_Eclat` : empilable (999), poids 0, `GameShopPrice = 0` (revente à 0, pas de trou d'économie).
- Inscription dans `DA_AllRef.ItemKey:DAItem` (sinon l'objet disparaît au rechargement, piège connu).

**Lot 2 : la borne de veille (1 j)**
- `WV_Noel26_Borne` (enfant de `WorldVolume`) : à l'entrée, le serveur ajoute le joueur à une liste ; à la sortie, il l'enlève.
- **Un seul timer par borne** (60 s), pas un par joueur : à chaque tic, chaque joueur branché reçoit 1 Éclat, plus un bonus selon le nombre de joueurs branchés sur la tour (plafonné). Coût serveur : quelques ajouts d'inventaire par minute.
- Habillage : câble lumineux et prise posés au sol autour du sapin, son de branchement.
- En solo, même borne, taux de base.

**Lot 3 : le sapin commun (1 j)**
- `BP_Noel26_Sapin` : compteur Int répliqué par `OptimizedStateComponent` (clé = position du sapin), sauvegardé par `PersistentDataComponent` comme `WorldObjective`.
- 5 paliers visuels côté client (guirlandes, boules, étoile, neige, feu d'artifice), déclenchés par `BindToInt` : aucun poll.
- C'est aussi le PNJ du calendrier : on lui « parle » pour ouvrir une case.

**Lot 4 : le calendrier (1,5 j)**
- 24 quêtes DQS `Q_NOEL26_D01` à `D24` (méthode du skill `qanga-quests`).
- Case N : disponible à partir du jour N, et jusqu'au 6 janvier. Les cases 1 à 14 sont donc toutes ouvertes dès la sortie.
- Objectif : apporter K Éclats au sapin (consommées). Action : `A_Rewards` avec le cadeau du jour.
- **Quête du jour** (récurrente, 24 h) : une petite tâche dans la tour (trouver le cadeau caché du jour, livrer un colis, réparer une guirlande) qui donne exactement K Éclats. Le jour même, la case est donc « gratuite » pour qui joue un peu.

**Lot 5 : les récompenses (0,5 j de données)**
- Grille de 24 cases à valider (proposition en annexe) : objets de Noël existants, munitions et armes Noël, un Coco tous les 3 ou 4 jours, un skin exclusif en case 24.

**Lot 6 : les Cocos de Collec (1,5 j)**
- Source : `F:\collec-tim\site\public\atelier\cocos\modeles\` : 21 `.glb` d'environ 450 Ko, avec leur couleur dans `matieres.mjs`.
- V1 : 21 objets « figurine » (catégorie trophée, comme `IS_GoldStatue`), une seule matière, couleur officielle de chaque collection.
- Injection rare dans les tables `IR_*` existantes (intérieurs, villes, tours) et dans le calendrier.

**Lot 7 : la disposition dans les tours (1,5 j)**
- Constat : le QLevel `Q_L_Relay_Planetary_Christmas` (décor + 3 tables de cadeaux) n'est plus référencé par aucun level ; il date du 17/12/2025, et les intérieurs des tours ont été refaits entre le 11 et le 14/11/2026.
- Nouveau QLevel `Q_L_Relay_Noel26` construit sur l'intérieur ACTUEL, imbriqué (`AQLevel_Actor_Instance`) dans la tour, comme les intérieurs le sont déjà. Il porte le sapin, les bornes, le PNJ et le cadeau caché.
- Rappel QLevel : c'est 100 % client côté visuel, mais le serveur dédié stream aussi le level et y spawn les acteurs, donc borne, sapin et quêtes vivent dans ce sous-level et sont gérés par le serveur.

**Lot 8 : textes (0,5 j)** : FR, EN, ES par la localisation (String Table), aucun texte en dur.

Total estimé : environ 9 jours de travail. **Ça ne tient pas pour le 15/12 sans couper.** Proposition de découpe :
- **Pour le 15/12** : lots 1, 2, 3, 4, 5, 7 sur **une** tour de référence, Cocos limités au calendrier (7 Cocos).
- **Patch suivant** : les 14 Cocos restants dans les spawners, puis les autres tours.

## 4. Vérification prévue (ce que je prouve, ce qui reste à toi ou RzZz)

- **Je prouve** : tests QATS d'inscription (les objets sont dans `DA_AllRef`, les 24 quêtes se chargent, aucune clé de texte brute) ; PIE solo ; PIE à 2 joueurs (serveur d'écoute + client) : borne, paiement d'une case, sapin vu par les deux, reconnexion.
- **Reste à RzZz** : serveur dédié, cook et build packagée (cibles Qanga et QangaServer).

## 5. Risques identifiés

1. **Inventaire plein** : un Éclat donné par la borne pourrait être perdu. Parade : poids 0 et pile de 999, à vérifier en PIE.
2. **Heure d'ouverture** : DQS compare à l'UTC du serveur. Une case « du 16 » ouverte à 00:00 UTC s'ouvre à 1h en France. À trancher.
3. **Activation de l'event 2025** : voir 2 bis. Lobby par `DefaultGame.ini` ; tour et warp par imbrication de leur QLevel, aujourd'hui retirée (`__ExternalActors__` non fouillé). Si un autre interrupteur existait (date, CVar), je ne l'ai pas trouvé.
4. **Tirage des tables `IR_*`** : je n'ai pas encore vérifié si leurs poids sont respectés (la dette « tirage uniforme » concerne `DA_Loot`, pas forcément `Item_Random`). À mesurer avant de doser la rareté des Cocos.
5. **Farm d'Éclats par comptes secondaires** sur serveur : acceptable (c'est l'objectif de présence), le bonus de groupe est plafonné.

## 6. Décisions à prendre (avant toute construction)

1. Tour de référence pour le 15/12 : EarthICLABRelayA, Sky, Sangline ou Cyborg ?
2. Heure d'ouverture quotidienne des cases (UTC) ?
3. Valeurs de départ : K = 30 Éclats par case, borne = 1 par minute (+ 10 % par joueur branché, plafond + 100 %) ? Une case de retard coûte alors 30 min seul, 15 min à plusieurs.
4. La découpe 15/12 / patch suivant ci-dessus te va ?

## Annexe : grille de récompenses proposée (à valider)

| Case | Cadeau | Case | Cadeau |
|---|---|---|---|
| 1 | Bonnet de Noël | 13 | Sac camouflage Noël |
| 2 | Munitions pistolet Noël | 14 | Coco |
| 3 | Coco | 15 | NashV2 Pistolet Noël |
| 4 | Moustache Noël | 16 | Munitions sniper Noël |
| 5 | Sac de ville Noël | 17 | Coco |
| 6 | Munitions fusil Noël | 18 | Casque de garde Noël |
| 7 | Coco | 19 | NashV2 Fusil d'assaut Noël |
| 8 | Torse A19 Noël | 20 | Coco |
| 9 | NashV2 SMG Noël | 21 | Sac militaire Noël |
| 10 | Rubis Cube Noël | 22 | NashV2 Sniper Noël |
| 11 | Coco | 23 | Coco rare |
| 12 | Disque 5000 Noël | 24 | Skin exclusif 2026 + statue d'or Noël |
