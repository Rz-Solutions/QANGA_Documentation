# Noël 2026 : économie des Éclats (taux validé, machine construite le 2026-12-11)

Rédigé le 2026-12-11. La monnaie de l'event s'appelle les **Éclats**. Prix réels lus dans les 358 DataAssets d'objets du jeu (`GameShopPrice`, éditeur ouvert, même jour).

## 1. Les deux réglages

- **Taux de change** : 1 Éclat vaut 10 crédits de boutique. Le prix d'un cadeau en Éclats = son prix boutique divisé par 10. Toute la grille suit ce seul chiffre.

- **Gain à la machine** : environ **110 Éclats par minute, 6 700 par heure** (détail au §2).

## 2. La machine punching-ball

- Un coup toutes les 2,4 s (25 par minute), tant que le joueur reste devant.
- **C'est le serveur qui tire la force du coup**, crédite les Éclats et envoie le résultat au client, qui anime l'aiguille sur cette valeur. Personne ne peut tricher depuis son client.
- Gain par coup : **1 à 6 Éclats** selon la force (l'aiguille), et **K.O. = 30 Éclats** (environ 1 coup sur 33), avec le son et les ampoules du K.O. déjà en place.
- Affichage : la notification d'objet du jeu (`+N Christmas Shard`). Le `+N` sur l'écran du compteur n'est pas fait.

## 3. Les cadeaux de Noël (prix réels du jeu)

| Cadeau | Prix boutique | Éclats | Temps à la machine |
|---|---:|---:|---:|
| Bonnet de Noël | 550 | 55 | 30 s |
| Moustache Noël | 1 400 | 140 | 1 min |
| Casque de garde Noël | 1 000 | 100 | 54 s |
| Torse A19 Noël | 5 000 | 500 | 4 min |
| Sac de ville Noël | 450 | 45 | 24 s |
| Sac sport Noël | 650 | 65 | 35 s |
| Sac camping Noël | 3 500 | 350 | 3 min |
| Sac militaire Noël | 5 000 | 500 | 4 min |
| Sac camouflage Noël | 10 000 | 1 000 | 9 min |
| Rubis Cube Noël | 120 | 12 | 6 s |
| Statue d'or Noël | 6 000 | 600 | 5 min |
| Munitions grenade Noël (x7) | 750 | 75 | 40 s |
| NashV2 Pistolet Noël | 1 000 | 100 | 27 s |
| NashV2 SMG Noël | 2 000 | 200 | 54 s |
| NashV2 Fusil à pompe Noël | 3 000 | 300 | 1 min |
| NashV2 Fusil d'assaut Noël | 5 000 | 500 | 2 min |
| NashV2 Lance-grenades Noël | 15 000 | 1 500 | 7 min |
| NashV2 Lance-roquettes Noël | 18 000 | 1 800 | 8 min |
| NashV2 Sniper Noël | 20 000 | 2 000 | 9 min |

Les Cocos de Collec (validés en jeu par Benjamin le 2026-12-12) : **1 000 Éclats le sachet scellé**, plus 1 sachet gratuit toutes les 30 min. Le Coco est tiré à l'ouverture, parmi 168 (28 formes x 6 finitions). Détail : `Documentation/QCOLLEC_MACHINE_COCOS.md`.

## 4. Les modules (prix réels du jeu)

| Module | Prix boutique | Éclats | Temps à la machine |
|---|---:|---:|---:|
| Transit Transponder | 600 000 | 60 000 | 9.0 h |
| Fleet Recall | 600 000 | 60 000 | 9.0 h |
| Leader Protocol | 600 000 | 60 000 | 9.0 h |
| Construction Matrix | 600 000 | 60 000 | 9.0 h |
| Orbital Thruster | 400 000 | 40 000 | 6.0 h |
| Sentry Turret | 350 000 | 35 000 | 5.2 h |
| Supply Drop | 350 000 | 35 000 | 5.2 h |
| Medical Drone | 350 000 | 35 000 | 5.2 h |
| Strike Beacon | 350 000 | 35 000 | 5.2 h |
| Jump Jacks | 250 000 | 25 000 | 3.7 h |
| Recruiter Network | 250 000 | 25 000 | 3.7 h |
| Long-Range Antenna | 180 000 | 18 000 | 2.7 h |
| Pheromonal Mask | 160 000 | 16 000 | 2.4 h |
| Voss Countermeasures | 160 000 | 16 000 | 2.4 h |
| Leg Servomotors | 150 000 | 15 000 | 2.2 h |
| Second Wind | 150 000 | 15 000 | 2.2 h |
| Extended Digital Bag | 150 000 | 15 000 | 2.2 h |
| Atmospheric Regulator | 150 000 | 15 000 | 2.2 h |
| Optimized Recycler | 150 000 | 15 000 | 2.2 h |
| Extermination Bounty | 150 000 | 15 000 | 2.2 h |
| Anti-Voss Bounty | 150 000 | 15 000 | 2.2 h |
| Reinforced Grip | 150 000 | 15 000 | 2.2 h |
| Negotiator | 150 000 | 15 000 | 2.2 h |
| Nano-Drone Repairer | 150 000 | 15 000 | 2.2 h |
| Nano-Regenerator | 150 000 | 15 000 | 2.2 h |
| Geologist | 150 000 | 15 000 | 2.2 h |
| Gravitational Cushion | 150 000 | 15 000 | 2.2 h |
| Matter Compactor | 150 000 | 15 000 | 2.2 h |
| Hermetic Case | 150 000 | 15 000 | 2.2 h |
| Drone Plating | 150 000 | 15 000 | 2.2 h |
| Kinetic Dampeners | 150 000 | 15 000 | 2.2 h |
| Dimensional Satchel | 100 000 | 10 000 | 90 min |
| Kinetic Recuperator | 100 000 | 10 000 | 90 min |
| Scourge of Machines | 100 000 | 10 000 | 90 min |
| QPD Decoder | 100 000 | 10 000 | 90 min |
| Full Hull | 100 000 | 10 000 | 90 min |
| Bounty Hunter | 100 000 | 10 000 | 90 min |
| Signature Jammer | 100 000 | 10 000 | 90 min |
| Subcutaneous Plating | 100 000 | 10 000 | 90 min |
| Shield Overlay | 50 000 | 5 000 | 45 min |
| Wasp Nest | 50 000 | 5 000 | 45 min |
| Hornet Nest | 50 000 | 5 000 | 45 min |
| Hydroglider | 4 000 | 400 | 4 min |
| Shell Recycler | 2 500 | 250 | 2 min |
| Thermal Chamber | 2 500 | 250 | 2 min |
| Damage Amplifier | 2 500 | 250 | 2 min |
| Wired Reflexes | 2 500 | 250 | 2 min |
| War Fortune | 2 500 | 250 | 2 min |

3 modules d'arme sont à 0 crédit dans le jeu (Chargeur rapide, Canon renforcé, Noyau surcadencé) : à prix fixe si on les donne.

## 5. Ce que ça donne pour un joueur

- 10 minutes devant la machine : environ 1 100 Éclats, soit un sac camouflage (le sniper NashV2 Noël vaut 2 000 depuis le 18/12).
- 1 heure : environ 6 700 Éclats, soit la quasi-totalité des cosmétiques et des armes de Noël.
- Un module moyen (150 000 crédits, 15 000 Éclats) : un peu plus de 2 h. Un module haut de gamme (600 000 crédits) : 9 h, à étaler sur l'event.
- La machine tape toute seule quand on reste devant : un joueur qui laisse tourner la nuit (8 h) gagne environ 54 000 Éclats, presque un module haut de gamme. C'est le levier à régler avec le taux de change.

## 6. Ce qui reste à décider

1. ~~Le calendrier : prix par cadeau ou prix fixe ?~~ Tranché le 2026-12-12 : prix fixe, 250 Éclats par case, 1 000 pour la case 24 (section 10).
2. Quels modules entrent dans les cadeaux.

## 7. Ce qui est construit (2026-12-11)

**L'objet Éclat** (`/Game/Items/Noel/Eclat/`)
- `IDA_Noel26_Eclat` : clé `Noel26Eclat`, pile de 1 000 000, poids 0, prix boutique 0, matière 0, lâchable. Nom et description traduisibles (espace `QItem.Noel26`, clés `Eclat_Name`, `Eclat_Desc`), texte anglais « Christmas Shard ».
- `IS_Noel26_Eclat` : copie du script d'objet des trophées de monstre, avec le mesh de l'Éclat. `SM_Noel26_Eclat` : cristal doré à trois pointes, 9 cm, collision boîte. `T2D_Noel26_Eclat_Icon` : icône 256 px, mêmes réglages que les icônes de trophées.
- Inscrit dans `DA_AllRef`, table `ItemKey:DAItem` (358 vers 359 entrées). Sauvegarde de `DA_AllRef` avant écriture dans `Saved/Backup_DA_AllRef_*_avant_eclat`.
- Source Blender rejouable : `G:\QangaSync\Props\Noel26_Eclat\build_eclat.py` (mesh, FBX et icône).

**La machine** (`BP_PunchingSangline`), par le canal réseau du jeu pour les objets posés dans les niveaux (`OptimizedStateComponent`, le même que les tourelles et les terminaux de véhicules), donc valable aussi dans un sous-niveau QLevel de tour :
1. Le client détecte toujours seul que son joueur est devant (minuterie 0,25 s, point dans la boîte `ZoneJoueur`) et frappe toutes les 2,4 s. Au lieu de tirer la force lui-même, il envoie `PS_Coup` au serveur (`SendOptimizedEventInteraction`).
2. Le serveur (`PS_SV_DemandeCoup`) vérifie que le pion du demandeur est dans la zone (boîte agrandie de 30 % pour l'écart réseau) et qu'au moins 2 s séparent deux coups crédités du même joueur (`PS_DerniersCoups`). Sinon la demande est ignorée.
3. Il tire le coup : K.O. 3 % (palier 20), sinon palier 0 à 18. Gain = 30 sur K.O., sinon 1 à 6 selon le palier. Il crédite par `QINV_GrantRewardItem` (le surplus tombe au sol si le sac est plein), envoie la notification d'objet (`SendToPlayerItemRewardFeedback`), puis diffuse `PSR_<PlayerId>_<palier>` à tous les clients.
4. Chaque client (`PS_CL_ResultatServeur`) ne garde que le résultat de son propre joueur et anime l'aiguille avec la puissance 0,7 + 0,035 x palier : même course qu'avant, K.O. au palier 20 seulement. Les autres joueurs ne déclenchent toujours rien chez toi.
5. Les abonnements sont posés au `BeginPlay`, avant le test « serveur dédié » existant, donc sur les trois rôles. Le reste du `BeginPlay` (physique, minuterie de zone) est inchangé.
6. **Émote de coup de poing (2026-12-12)** : à chaque frappe, `PS_FrappeAuto` fait jouer au pion local une émote du jeu par `BPI_Set_EmoteByRef` (le chemin des émotes : jouée tout de suite chez soi, `SV_EmoteId` puis `MC_EmoteId` pour les autres joueurs). Alternance jab gauche / cross droit (`PS_PoingDroit`). L'envoi de `PS_Coup` est retardé jusqu'à l'impact du poing (0,39 s gauche, 0,46 s droite) puis annulé si la minuterie de frappe a été coupée entre-temps (joueur sorti de la zone). Si le pion n'est pas un personnage (`Cast To ALS_Character_BPI` raté), l'envoi part comme avant.
   - Émotes `EM_Noel26_Punch_Gauche` / `_Droite` (`/Game/Items/Noel/PunchingSangline/Emote/`) : copies de `EM_Knuckle_Knife_Attack1`, cachées de la roue (`HiddenEmote`), haut du corps, interdites en vol et à la nage, IDs `Noel26PunchGauche` / `Noel26PunchDroite`, vitesses 1,2 et 1,5. Inscrites dans `DA_AllRef.Emotes` (20 vers 22, les 20 anciennes intactes).
   - Montages `AM_Noel26_Punch_Gauche` / `_Droite` : `NinjaLeftJab` et `NinjaRightCross` (pack CloseCombat, en place), slot `Emote`, **sans aucune notify**. Le montage de mêlée existant `AM_Punch_Repaired` porte la notify de dégâts `AN_MeleeAttackEvent` : il n'est volontairement pas utilisé, l'émote ne frappe personne.

Rythme obtenu : 4,3 Éclats par coup en moyenne, environ 107 par minute, 6 450 par heure.

**Vérifié** : compilation sans erreur ; câblage relu nœud par nœud ; PIE solo dans `L_Dev_Claude` : composant d'état enregistré auprès du gestionnaire, aiguille qui bouge alors que le client ne tire plus rien lui-même, aucune erreur runtime nouvelle.
**Pas vérifié** : la quantité d'Éclats dans le sac (pas lisible par le pont), PIE à deux joueurs (serveur d'écoute + client), serveur dédié, build packagée.
**Reste** :
- traduction française du nom (« Éclat de Noël ») à la prochaine collecte de localisation ;
- cuisson : `IS_Noel26_Eclat` n'est référencé que par un pointeur souple, comme les autres scripts d'objets qui passent par la graine EasyCook. Relancer `EasyCook.Scan` puis `SaveSeed` avant le cook, sinon l'objet n'aura pas d'acteur en build ;
- `+N` sur l'écran du compteur (optionnel).

## 8. La boutique des Éclats (construite le 2026-12-11, achat validé en jeu par Benjamin)

Copie de la machine à disques (`BP_Shop_MatterTank`), **les originaux ne sont pas touchés** (empreintes md5 vérifiées avant/après). Tout est dans `/Game/Items/Noel/Boutique/` :

| Asset | Rôle |
|---|---|
| `BP_Noel26_Boutique` | copie de `BP_Shop` + l'habillage MatterTank, couleurs de Noël (`MI_PS_Rouge/Creme/Laiton` de la machine punching-ball) |
| `PUW_Noel26_Boutique` | enfant de `PUW_Shop` : même écran, achat en Éclats |
| `MDR_Noel26_Eclats` | taux fixe 0,1 : un prix affiché = prix en crédits ÷ 10 (arrondi au-dessus) |
| `MI_Noel26_Boutique_Affiche` + `T_Noel26_Boutique_Affiche` | affiche de Noël bilingue, même mise en page que l'affiche Recycling |

**Articles (20)** : les 3 vrais objets de Noël (bonnet, casque de garde, plastron A19) et les objets de base des cadeaux (moustache, 5 sacs, Rubis Cube, statue d'or, munitions de grenade, 7 armes Nash V2). Les « cadeaux de Noël » du jeu sont des paquets qui emballent ces objets de base.

**Article 20 (ajouté le 2026-12-17) : la carte du Milan Édition Noël** (`IDA_MilanNoelCard`, achat `NB_19`), **35 000 Éclats** (100 000 à l'origine, baissé par Benjamin le 2026-12-18). Ajoutée à la fin de la liste : les 19 premiers articles gardent leur index. C'est le seul gros objectif des Éclats, environ 5 h au punching-ball ou 2 h à la cage. Son `GameShopPrice` vaut 350 000 parce que l'écran affiche ce prix divisé par 10 (`MDR_Noel26_Eclats`) : ce n'est pas un prix en crédits. Aucun marchand ne la vend en crédits, et le garage n'a pas de prix pour `Milan_Noel` (il ne s'obtient que par la carte).

**Articles 21 à 24 et skins Nash (2026-12-18, validé par Benjamin)** : les 7 NashV2 de base (index 12 à 18) sont remplacées à la même place par leur version Christmas (`/Game/Items/Noel/NashV2Skin/*/IDA_*_SkinNoel`), au double du prix de l'arme d'origine : pistolet 100, SMG 200, fusil à pompe 300, fusil d'assaut 500, lance-grenades 1 500, lance-roquettes 1 800, sniper 2 000 Éclats. Ajoutés à la fin : mitrailleuse Christmas (`NB_20`, 800), bonnet d'elfe (`NB_21`, 45), bois de renne (`NB_22`, 45), barbe (`NB_23`, 140). Les index 0 à 19 (Milan compris) n'ont pas bougé. Backups : `Saved/Claude/Backups/Noel26_BoutiqueCalendrier_20261218_1910`. **Pas vérifié en jeu.**

**Revente bloquée** : la carte porte le UseTag `NoResale`, comme les modules portent `QModule`. Ce tag est ajouté à la liste d'exclusion de rachat des parents `BP_Shop` (`ExcludeItemTagsBuying`) et `NPC_Shop` (`ExcludeShopBuyItemTags`), et de `BP_Noel26_Boutique`. Les 21 enfants l'héritent : une liste de type Set se sauve en différence avec le parent, ce qui a été vérifié sur disque. La carte du Milan normal n'est pas touchée. Script : `G:\QangaSync\Ships\Milan\export_qanga\milan_noel_boutique.py`, backups dans `Saved/Milan_avant_boutique_20261217`.
**Pas vérifié en jeu** : achat de la carte à la boutique, prix affiché exact, refus de rachat chez un marchand, échange au terminal.

**Le circuit d'un achat** :
1. Le joueur clique un article. L'écran (surcharge de `ShopItemSelected`) compte ses Éclats dans son sac. S'il en manque : son d'erreur + sous-titre « Not enough Christmas Shards. ». Sinon il envoie `NB_<index>` au serveur par l'`OptimizedStateComponent` de la machine.
2. Le serveur (`Noel26_SV_Achat`) vérifie : le joueur est dans le volume `Box` (×1,2), l'index existe, il recalcule le prix et recompte les Éclats.
3. Il retire les Éclats pile par pile (`QINV_ConsumeBagItems`, atomique), puis donne l'objet (`QINV_GrantRewardItem`, posé au sol si le sac est plein) et envoie la notification d'objet.
4. L'achat en crédits du jeu est fermé pour cette machine : `ShopContainsItemSelling` rend toujours faux, donc le C++ refuse tout achat en crédits. Rien ne se revend (tag d'achat `Noel26_AucunRachat`, onglet Vente masqué).

**Affichage** : le solde et les prix sont réécrits en « N Shards » (`Noel26_MajLibelles`) à l'ouverture, à chaque mise à jour du sac, des crédits et des taux.

**Vérifié** : les 3 Blueprints compilent sans erreur ; PIE lancé sans erreur liée à la boutique ; originaux identiques (md5).
**Pas vérifié** : deux joueurs, serveur dédié, build packagée.
**Reste** : traduction française de `Shards`, `Shard Exchange` et du message (`QItem.Noel26`), couverture cook EasyCook, choix des modules à vendre (§6).

**Écran de veille (2026-12-11)** : quand l'écran 3D est éteint, un écran noir au logo QANGA remplace le capot rouge visible dans le creux d'écran.
- Composant `Ecran_Veille` (plan moteur, `MI_Ecran_Veille`, sans collision ni overlap, sans ombre), posé 1,5 cm derrière le plan de l'UI, à la taille exacte du creux de `SM_Storage_1` (63,4 x 37,5 cm, mesurée sur les sommets du mesh).
- `Enable3dUi` le masque juste après l'affichage du widget, `Disabled3dUi` le réaffiche juste après son masquage : les deux ne sont jamais visibles ensemble. Événements locaux : un autre joueur qui utilise la machine ne change rien chez soi.
- Assets partagés pour la suite : `/Game/Resources/Pubs/_screen/T_Ecran_Veille` (2048 x 1024, logo QANGA 2025) et `MI_Ecran_Veille` (copie de `MI_Tuto_08`, même matériau d'écran LCD que les affiches).
- Validé en jeu par Benjamin sur la boutique, après repositionnement à la main du plan (il fait de même dans chaque machine).
- Posé ensuite sur les 6 machines d'origine (accord de Benjamin), même câblage : `BP_Shop`, `BP_ContractsMachine`, `BP_Intranet_Terminal` (masqué après le `SetVisibility` du widget) ; `BP_Storage`, `BP_TutoMachine`, `FollowerSpawner` (masqué après le `Set Widget`, ces trois-là laissant le composant widget visible). Les enfants en héritent ; `BP_Shop_MatterTank`, `BP_Module_Machine` et `BP_Reseller_Machine` déplacent leur widget, donc leur écran est à recaler par le composant hérité. Copies des 6 originaux avant écriture : scratchpad de session `bak_veille_orig`.
- Non couvert : `BP_TerminalVehicleSpawner` (autre mécanisme d'écran, `SetTerminalOpenState`).

## 9. La cage du dompteur (construite le 2026-12-12, pas encore testée en jeu)

`BP_Noel26_CageDompteur` (`/Game/Items/Noel/CageDompteur/`), posé dans `L_Dev_Claude` (acteur `QNOEL26_CD_CageDompteur`). Wagon de cirque avec une Sangline Sand Digger en bonnet dans la cage, une grille, une jauge à aiguille et un podium devant. Réservée aux joueurs de **niveau 5 et plus** (`CD_NiveauMin`, passé de 20 à 5 à la demande de Benjamin le 2026-12-12 ; réglable cage par cage, la variable est modifiable sur chaque exemplaire posé).

**Le circuit** (même canal réseau que la punching-ball, `OptimizedStateComponent`) :
1. Le client détecte seul que son joueur est sur le podium (minuterie 0,25 s, point dans la boîte `ZoneJoueur`). Tant qu'il y reste, le Sand Digger charge toutes les 3 s (`CD_Charge`) : animation `Attack_01`, il avance de 15 cm en pivotant vers le joueur, son `MS_SandDigger_Attaque`.
2. À l'impact (0,62 s), la grille tremble (`CD_Secousse`, son `MetalClang_002`), et le pion local joue l'émote de garde `EM_Noel26_Garde` (copie de l'émote de coup de poing, montage `AM_Noel26_Garde` tiré de `NinjaBlockHit`, cachée de la roue, interdite en vol et à la nage, inscrite dans `DA_AllRef.Emotes`, 22 vers 23). Le client envoie alors `CD_Coup` au serveur.
3. Le serveur (`CD_SV_Demande`) vérifie que le pion est dans la zone agrandie de 30 %, qu'au moins 2,5 s séparent deux charges payées du même joueur (`CD_DernieresCharges`) et que son niveau atteint `CD_NiveauMin`. Le niveau se lit sur le **PlayerState** (`Lib_Level.GetLevelByActor`, comme `VehicleBase` et le succès `REACH_LVL_20`) : le pion n'a pas la stat du joueur. Sinon rien n'est payé.
4. Il tire le palier : **dompté** 3 % (palier 20, 75 Éclats), sinon palier 0 à 18, gain 5 à 19 Éclats. Crédit par `QINV_GrantRewardItem`, notification d'objet, puis diffusion `CDR_<PlayerId>_<palier>`.
5. Chaque client (`CD_CL_Resultat`) ne garde que son propre résultat : l'aiguille monte au palier puis redescend. Sur « dompté », le Sand Digger encaisse (animation `Hit`, son `SFX_Noel_GiftOpen`). Les autres joueurs ne déclenchent rien chez toi.
6. **Niveau insuffisant (2026-12-12)** : avant de lancer les charges, le client lit son propre niveau (même lecture, sur son PlayerState, comme le véhicule avant de laisser conduire). Sous `CD_NiveauMin`, le Sand Digger ne charge pas et un sous-titre de 4 s s'affiche (`Lib_Subtitle.SetSubtitleMessage`, le canal du message « Required level to drive » des véhicules) : `CD_TexteNiveau` suivi du niveau, une fois par montée sur le podium (`CD_AvisNiveau`, remis à faux quand le joueur descend). Texte traduisible : espace `Noel26.Cage`, clé `LevelRequired`, anglais « Required level to tame the Sangline: ».
7. Le serveur dédié coupe le Tick de l'acteur ; l'animation (aiguille, grille, élan) ne tourne que chez les clients, et le Tick ne calcule rien quand tout est au repos.
8. Le bonnet est accroché à l'os `head` du Sand Digger au `BeginPlay` (le socket d'un composant ne se règle pas par script dans le Blueprint).

Rythme proposé : 14 Éclats par charge en moyenne, environ 280 par minute, **16 700 par heure, soit 2,6 fois la punching-ball**. Gains à valider par Benjamin.

**Vérifié** : collisions (3 enveloppes convexes) ; 16 matériaux en copie des instances du jeu ; durée du montage après rechargement (0,3 s) ; compilation sans erreur après rechargement du paquet ; paramètre `PC_Requesting` câblé (3 liens) ; pose à la place exacte des acteurs de test, carte sauvée.
**Pas vérifié** : tout le comportement en jeu (charge, garde, paiement, aiguille, bonnet sur la tête), deux joueurs, serveur dédié, build packagée.
**Reste** : un vrai matériau de sable (le sable utilise `MI_CD_Creme`) ; l'écran du pupitre (`MI_CD_NoirLaque`) ; la traduction française du sous-titre (« Niveau requis pour dompter la Sangline : ») à la prochaine collecte de localisation ; la graine EasyCook avant le cook.

## 10. Le calendrier de l'Avent (construit les 12 et 13/12/2026, pas encore testé en jeu)

`BP_Noel26_Calendrier` (`/Game/Items/Noel/Calendrier/`) : une armoire de foire « ADVENT LOCKERS, Halden Amusement Co. » à 24 casiers en laiton (la case 24 est une double porte « Christmas Eve »). Modèle `G:\QangaSync\Props\Noel26_Calendrier\`. Tag `QL_ExcludeMerge`.

**Les règles** (validées par Benjamin le 2026-12-12) :
- 250 Éclats par case, 1 000 pour la case 24 (`CAL_Prix`).
- **La case du jour est offerte** (Benjamin, 2026-12-12) : la case N est gratuite le N décembre, de 05:00 UTC au lendemain 05:00 UTC. Passé ce créneau, la rattraper coûte son prix. Construit le 2026-12-13 : la fonction pure `CAL_PrixDuJour(Numero)` rend 0 pendant le créneau, sinon `CAL_Prix[N-1]`. Le client s'en sert pour son refus anticipé. Le serveur la lit une seule fois par demande et la garde dans `CAL_PrixServeur` : la comparaison, le débit et le remboursement utilisent donc la même valeur, même si la demande tombe pile à 05:00. À prix nul, `CAL_PrendreEclats` rend Ok sans rien consommer et le remboursement est sauté (la quête est quand même abandonnée). Le message « pas assez » garde le prix de rattrapage.
- La case N s'ouvre le N décembre à 05:00 UTC (`CAL_Annee`, `CAL_HeureUTC`). Le calendrier ferme le 6 janvier 2027 à 23:59 UTC.
- Une case par joueur, une seule fois. La trace est une quête DQS terminée : `Q_NOEL26_D01` à `D24` (persistance DQS, rien de neuf à sauvegarder).

**La grille des cadeaux** (`CAL_Cadeaux`, `CAL_Quantites`, `CAL_Bonus`) :

| Case | Cadeau |
|---|---|
| 1 | Bonnet de Noël |
| 2 | 64 balles 9x19 mm |
| 3, 7, 11, 14, 17 | 1 sachet Coco's |
| 20 | Bonnet d'elfe (était 1 sachet Coco's jusqu'au 18/12) |
| 4 | Moustache |
| 5 | Sac à dos City |
| 6 | 120 balles de fusil |
| 8 | Coffre A19 de Noël |
| 9 | Module Surcouche de bouclier |
| 10 | Rubis Cube |
| 12 | Module Nid de guêpes |
| 13 | Sac à dos Camo |
| 15 | Module Second souffle |
| 16 | 40 balles de sniper |
| 18 | Casque de garde de Noël |
| 19 | Module Vérins de saut |
| 21 | Bois de renne (était le sac à dos militaire jusqu'au 18/12) |
| 22 | Module Drone médical |
| 23 | Barbe + 2 sachets Coco's en bonus (était 2 sachets jusqu'au 18/12) |
| 24 | Statue en or + 3 sachets Coco's |

Grille validée par Benjamin le 2026-12-12 : les 5 armes NashV2, déjà vendues au comptoir des Éclats, sont remplacées par 5 modules. Chacun a un lecteur de stat hors affichage dans le code, aucun n'est marqué non sorti (`UnreleasedModuleTags` vide), tous sont inscrits dans `DA_AllRef` et rangés dans `/Game/Items/QModuleCyborg` (toujours cuit). Écrite dans `CAL_Cadeaux` le 2026-12-13 (quantité 1, relue sur le Blueprint). Tous les cadeaux sont inscrits dans `DA_AllRef` (vérifié). Aucun objet neuf.

**Le circuit** (même canal réseau que la punching-ball et la cage, `OptimizedStateComponent`) :
1. Le client détecte seul que son joueur est devant le meuble (minuterie 0,25 s, point dans la boîte `ZoneJoueur`). À l'arrivée, il demande l'état de ses cases (`CAL_Etat`) et affiche le sous-titre d'accueil (ou « fermé » après le 6 janvier).
2. Clic sur une porte (`Interactive_StaticMesh`, `Id` = numéro) : le client refuse lui-même si c'est trop tôt, déjà ouvert ou s'il manque des Éclats (sous-titre de 4 s), sinon il envoie `CAL_O_<N>`.
3. Le serveur (`CAL_SV_Demande`) revérifie tout : numéro 1 à 24, 0,5 s entre deux demandes du même joueur, zone agrandie de 30 %, date, case pas déjà ouverte, Éclats suffisants. Il attribue la quête, consomme les Éclats, termine la quête, puis donne le cadeau (`QINV_GrantRewardItem` + notification d'objet). Si la quête ne se termine pas, il rend les Éclats et abandonne la quête.
4. Il diffuse `CALO_<PlayerId>_<N>` ; seul le client concerné ouvre la porte (0,4 s) et montre le cadeau dans la niche pendant 3 s. Les autres joueurs ne déclenchent rien chez toi. L'état des portes ouvertes est propre à chaque joueur.
5. Le serveur dédié ne fait que le serveur : aucune minuterie, aucune porte, aucun Tick.

**Textes** : espace `Noel26.Calendrier` (Welcome, NotYet, AlreadyOpened, NotEnough, Closed ; Welcome réécrit le 2026-12-13 : « le casier du jour est offert, un casier manqué coûte {P} Éclats de Noël (le 24 : {Q}) », traduit en FR et ES et compilé le 2026-12-14) et string tables `ST_Quest_Q_NOEL26_Dnn` ; traduits en français et en espagnol le 2026-12-12, puis le 2026-12-14 dans les 8 autres langues (de, it, pt, pt-BR, ru, ja, zh, hi), avec la monnaie (nom, description, « pas assez »), le comptoir et le sous-titre de la cage : 59 textes par langue, compilés. Les sachets Coco's restent en anglais (textes de Collec).

**Le meuble** : 31 maillages Nanite dans `/Game/Items/Noel/Calendrier/` (corps, 24 portes, cadeau, 5 décors), réimportés en v2 le 2026-12-13 par la session du meuble (mêmes noms, mêmes charnières). Collisions : 6 enveloppes sur le corps, une par porte. 16 matériaux `MI_CAL_*` en copie des instances de la cage. Chaque porte pivote sur sa charnière (`Charniere_nn`), ouverture à 100° de Yaw vers l'extérieur. Façade côté +Y local : la zone joueur est devant.

**Vérifié** (2026-12-12) : 24 quêtes exportées dans `RuntimeQuests.bin` (52 quêtes, Q001, Q006, Q028 toujours présentes) ; Blueprint compilé, 0 erreur critique ; 24 portes avec leur maillage et leur numéro ; les 19 cadeaux inscrits dans `DA_AllRef` ; textes FR et ES présents dans les `Game.locres` compilés.
**Vérifié** (2026-12-13) : quêtes réexportées depuis leurs fichiers sources (52 quêtes ; les 24 `ST_Quest_Q_NOEL26_Dnn` sont liées dans le `.bin`, plus aucun « Advent calendar: day N » en dur, Q001 à Q028 toujours là, aucun identifiant perdu) ; grille aux 5 modules et case du jour offerte dans le Blueprint, relecture des liens, 0 erreur critique.
**Pas vérifié** : tout le comportement en jeu (Benjamin le teste lui-même), le sens d'ouverture des portes à l'écran, la case du jour offerte en jeu, deux joueurs, la reconnexion, le serveur dédié, la build packagée.
**Reste** :
1. Relancer Optimise sur `L_Relay_Planetary_Christmas` (Benjamin) et regarder l'emplacement en jeu. Le calendrier y est posé depuis le 2026-12-14 en (-690, 1100, -438.04), yaw -90.2 comme la cage, dos au même mur (x -720), à 2 m au sud de la cage, façade vers +X. Il n'y a que lui de plus dans la carte (201 puis 202 acteurs) et il hérite du tag `QL_ExcludeMerge`. Je n'ai pas pu vérifier les murs et le sol du niveau bas : aucune des deux cartes de la tour lues ne les contient.
2. Valider par un cook complet que les 24 `ST_Quest_Q_NOEL26_Dnn` sont bien cuites : le 2026-12-14, `/Game/Systems/QuestSystem/StringTables` (les 52 tables de quêtes, atteintes seulement par `RuntimeQuests.bin`) a été ajouté à `DirectoriesToAlwaysCook` dans `DefaultGame.ini`, sur décision de Benjamin, après le plantage du rescan EasyCook (signalé à RzZz).
3. `L_Dev_Claude` fait planter la carte graphique (Lumen, ombres hors écran) : signalé à RzZz le 2026-12-12, aucun réglage de rendu touché.
