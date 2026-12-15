# QCollec : la machine à Cocos de COLLEC (Noël 2026)

Rédigé le 2026-12-12. Système neuf : plugin C++ `Plugins/QCollec` + contenu `/Game/Items/Noel/CocoMachine` et `/Game/Items/Noel/Cocos`.
Testé en jeu par Benjamin le 2026-12-12 dans L_Dev_Claude (détail au §8).

## 1. Ce que fait le joueur

- Il s'approche de la machine COLLEC et tourne la manivelle (touche d'interaction).
- **Un sachet gratuit toutes les 30 minutes** par joueur. Quand il est prêt, le premier tour est gratuit.
- Sinon, **1 000 Éclats** (Shards en anglais) le sachet, pris dans son sac. Sans assez d'Éclats : refus, message à l'écran.
- La machine donne un **sachet scellé de Coco's** : un vrai objet, qui s'empile, se lâche, s'échange.
- Dans le sac, le menu d'un sachet a un bouton **Open**. Le tirage se fait à l'ouverture, sur le serveur : 1 Coco parmi **28 formes × 6 finitions = 168**.
- Un Coco déjà possédé s'empile sur le même emplacement (x2, x3...) : c'est voulu, ce n'est pas une perte.
- La vitrine montre les 5 Cocos de Noël. Le décor de Noël de la machine (`Deco_*`) se retire d'une case (§5).

Finitions et poids du tirage (sur 10 000) :

| Finition | Poids | Chance |
|---|---|---|
| mate | 6 400 | 64 % |
| nacree | 2 500 | 25 % |
| translucide | 800 | 8 % |
| pailletee | 250 | 2,5 % |
| iris | 45 | 0,45 % |
| or | 5 | 0,05 % |

La finition est tirée d'abord, puis la forme, uniformément parmi les 28. Une finition sans aucun Coco valide sort du tirage.

## 2. Où vit quoi

**C++ (`Plugins/QCollec/Source/QCollec`)**, module Runtime, dépend de `QInventoryIntegration` et `Niagara`. Aucune entrée dans le `.uproject` : plugin projet, actif par défaut.

| Classe | Rôle |
|---|---|
| `UQCollec_Settings` | `UDeveloperSettings`, un seul réglage : `SachetCatalogue` (pointeur souple). Défaut dans le constructeur : `/Game/Items/Noel/CocoMachine/DA_Noel26_CocoCatalogue`. Aucune section dans `DefaultGame.ini`. |
| `UQCollec_Catalogue_DataAsset` | Le catalogue : 168 Cocos (forme, finition, IDA, mesh, matériau), les 6 finitions et leurs poids, objet prix + prix, intervalle gratuit, objet sachet, effet et son d'ouverture, anti-spam d'ouverture (0,4 s). |
| `UQCollec_Vendor_Component` | Le cerveau de la machine posée dans un niveau : réseau, achat, gratuit, écran, animations, décor. |
| `UQCollec_GI_SubSystem` | Mémoire serveur du gratuit : dernière prise par joueur, clé = id persistant du joueur (`ServerAuth_C.GetPlayerId`). Survit à une reconnexion et à un changement de carte, **remise à zéro au redémarrage du serveur** (décision du 2026-12-12 : pas de ligne en base). |
| `UQCollec_World_SubSystem` | Serveur : ajoute un `UQCollec_Player_Component` à chaque PlayerController, sans toucher au Blueprint du contrôleur. Client : précharge le catalogue. |
| `UQCollec_Player_Component` | Ouverture des sachets, de n'importe où (§4). |
| `UQCollec_OpenPack_Widget` | Le bouton Open du menu d'objet (§4). |
| `UQCollec_Screen_Widget` | L'écran de la machine (titre, gratuit, prix, état). |

**Contenu**

- `/Game/Items/Noel/CocoMachine` : `BP_Noel26_CocoMachine`, `DA_Noel26_CocoCatalogue`, les meshes de la machine (corps, manivelle, spirale, trappe, verre, 5 pièces de décor `SM_CocoMachine_Deco_*`) et `Materiaux/MI_CM_*` (instances du jeu réglées « neuf »).
- `/Game/Items/Noel/Cocos` : `Items/` (168 `IDA_Coco_<Forme>_<Finition>` + `IDA_CocoSachet`), `Scripts/` (les `IS_` correspondants), `Meshes/` (28 formes + le sachet), `Materiaux/` (dont `MI_Coco_Sachet_Film`, le film irisé du sachet), `Icones/` (169).
- Clés d'objet : `Coco_<Forme>_<Finition>` (ex. `Coco_Galerie_Mate`) et `CocoSachet`.

## 3. Le réseau de la machine

Les acteurs de niveau QLevel ne sont pas répliqués : le seul canal est le **`OptimizedStateComponent`** de la machine (même schéma que `BP_PunchingSangline`).

- client vers serveur, par `Lib_OptimizedState.SendOptimizedEventInteraction` : `CM_Tourner` (tourner la manivelle), `CM_Etat` (demander mon minuteur gratuit) ;
- serveur vers clients, par la fonction `ServerMulticastEvent` du composant, reçu par son dispatcher `OnServerMulticastEvent` :
  - `CMR_<PlayerId>_<code>` : résultat ; code = index catalogue + 1, + 1000 si c'était le gratuit ;
  - `CMS_<PlayerId>_<secondes>` : minuteur gratuit (0 = prêt) ;
  - `CME_<PlayerId>_<code>` : refus.
- Chaque client ne garde que les messages de son joueur : le tour d'un autre joueur ne change rien chez vous.

Côté serveur, l'anti-spam passe avant toute réponse (chaque réponse est un multicast vers tous les clients) : 2 s minimum entre deux `CM_Tourner` du même joueur, refus compris, et 1 s entre deux `CM_Etat`. Puis, à chaque `CM_Tourner` accepté :
1. le pion doit être dans la zone `ZoneJoueur`, avec une marge réseau (× 1,3) ;
2. l'id persistant (`ServerAuth.GetPlayerId`) doit être prêt, sinon refus « MACHINE JAMMED » : aucun autre id ne sert de clé au gratuit ;
3. gratuit d'abord s'il est prêt, sinon le prix est retiré du sac de façon atomique ;
4. le sachet est donné ; il tombe aux pieds si le sac est plein ; notification de récompense habituelle.

Côté client : la zone joueur est un test « point dans boîte » sur un minuteur de 0,25 s (**jamais d'événement d'overlap**). L'écran, la manivelle, la spirale, la trappe et la chute du sachet ne vivent que sur le client. La vitrine qui tourne et les ampoules qui clignotent ne s'animent que pour un joueur local à moins de 25 m.

## 4. L'ouverture d'un sachet

- `PUW_ItemActions` contient deux widgets ajoutés : `W_Button_OpenCocoPack` (un `W_Button` comme les autres, texte « Open ») et `QCollec_OpenPack` (le `UQCollec_OpenPack_Widget`, invisible).
- Le widget lit `ItemInstance.ItemDataAsset` du popup et ne montre le bouton que si c'est le sachet du catalogue.
- Au clic, il appelle `QCOLLEC_RequestOpenSachet`, puis ferme le popup comme Cancel : il déclenche le `OnReleased` de `W_Button_cancel`.
- Serveur (`ServerOpenSachet`) : anti-spam 0,4 s, réserve et retire **un** sachet du sac du joueur (atomique), tire le Coco, le donne, notification de récompense.
  - Si le don échoue, le sachet est rendu.
- Client propriétaire seulement (`ClientSachetOpened`) : confettis et son à l'ouverture.

## 5. Réglages

Sur le composant `QCollec_Vendor` du BP ou de l'exemplaire posé :
- `bDecorNoel` : décoché après l'event, les composants `Deco_*` disparaissent, collision comprise ;
- `TurnSeconds`, `CrankTurns`, `SpiralDegrees`, `HatchOpenDegrees`, `PrizeShowSeconds`, `IdleAnimationRange` : animations ;
- les sons, l'effet du prix et la police de l'écran.

Dans `DA_Noel26_CocoCatalogue` :
- `Price` : 1 000 ;
- `PriceItemDataAsset` : `IDA_Noel26_Eclat` ;
- `FreeIntervalSeconds` : 1 800 ;
- les poids des finitions.

## 6. Contrats par nom (à ne pas renommer)

Le C++ trouve ces éléments **par leur nom**. Un renommage ne casse pas la compilation, il éteint la fonction en silence (un warning `LogQCollec` au mieux).

- composants du BP machine : `ZoneJoueur`, `Manivelle` (le `Interactive_StaticMesh` du jeu, son dispatcher `ClientInteractReceived`), `Spirale`, `Trappe`, `CocoSortie`, `Ecran`, `OptimizedStateComponent`, préfixes `Deco_` et `Vitrine_`, emplacements de matériau `PS_Ampoule_A` à `D` ;
- `/Game/Systems/OptimizedState/Lib_OptimizedState.Lib_OptimizedState_C` et sa fonction `SendOptimizedEventInteraction` ; sur le `OptimizedStateComponent`, la fonction `ServerMulticastEvent` et les dispatchers `ServerReceiveEvent` et `OnServerMulticastEvent` ;
- l'id persistant du joueur : composant `ServerAuth_C` du PlayerState, fonction `GetPlayerId` (même source que la persistance QModule) ;
- dans `PUW_ItemActions` : `W_Button_OpenCocoPack`, `W_Button_cancel`, leur dispatcher `OnReleased`, la variable `ItemInstance` ; sur l'instance d'objet, la propriété `ItemDataAsset` ;
- paramètres d'ampoule de `M_Emissive_Master` : `Facing Intensity (cd/m2)`, `Edge Intensity (cd/m2)`, `NoLumenIntensity (cd/m2)`.
- tag d'acteur `QL_ExcludeMerge` dans les Class Defaults du BP machine (ajouté le 12/12 à 14:42 par la session Cage du dompteur, sauvegarde `Saved/Claude/Backup_QLTag_20261212/`). Sans lui, l'Optimise de QLevel détruit la machine dans un sous-niveau QLevel et la remplace par des meshes statiques ISM dans le `*_LOptimised` : plus de manivelle, plus d'écran. Après avoir posé ou modifié la machine dans un sous-niveau, relancer l'Optimise.

## 7. Inscriptions et originaux touchés

| Asset d'origine | Changement | Sauvegarde avant écriture |
|---|---|---|
| `DA_AllRef` (`ItemKey:DAItem`) | + 169 clés (168 Cocos + `CocoSachet`), sans quoi un sachet ou un Coco disparaît au lâcher ou au rechargement | `Saved/Backup_DA_AllRef_20261212_avant_cocos`, `..._avant_sachet` |
| `PUW_ItemActions` | + `W_Button_OpenCocoPack` et `QCollec_OpenPack` | `Saved/Backup_PUW_ItemActions_20261212_avant_sachet` |
| `L_Dev_Claude` | machine posée près de la boutique des Éclats (acteur `QNOEL26_CocoMachine`) | `Saved/Claude/patch_QCollec/L_Dev_Claude_avant_machine.umap` |

## 8. Ce qui est vérifié

En jeu par Benjamin, le 2026-12-12, dans L_Dev_Claude (PIE à deux mondes) :
- sachet gratuit, puis minuteur de 30 min à l'écran ;
- achat à 1 000 Éclats ;
- ouverture depuis le sac : un Coco par sachet. Le log et la sauvegarde du sac concordent : 4 ouvertures, 4 Cocos, dont un doublon empilé ;
- animations : « tout semble fonctionner ».

Pas encore vérifié :
- lâcher puis recharger un sachet et un Coco ;
- `bDecorNoel` décoché ;
- refus faute d'Éclats ;
- serveur dédié et vrai multijoueur ;
- build cuite.

Deux bugs trouvés et corrigés pendant ce test (C++ recompilé, éditeur seulement) :
- **la manivelle n'envoyait rien.** Le paramètre `OptimizedStateComponent` de `SendOptimizedEventInteraction` est passé par référence. Il compile en `CPF_OutParm | CPF_ReferenceParm`, et le code le sautait comme une sortie. Résultat : « signature changed » à chaque tour.
- **crash de l'éditeur au clic sur Open.** `GetMulticastDelegate` attend l'adresse de la valeur du dispatcher, pas l'objet qui le porte. Le moteur lisait l'en-tête du bouton comme une liste de délégués : mémoire corrompue, puis crash au dessin de l'UI.

## 9. Ce qui reste

- **Cuisson** : couverte par la graine EasyCook sauvée le 12/12 à 20:52 (300 références `IS_Coco*`, dossiers `Cocos` et `CocoMachine`, mesure de la session Noël du 14/12). Benjamin a vu les Cocos dans la mise à jour testée sur Steam. La graine reste valable tant qu'elle n'est pas régénérée sans ces dossiers : à revérifier après toute régénération.
- **Pose dans le vrai monde** : 2 machines sont posées dans le relais de Noël. Elles étaient devenues des meshes statiques dans `L_Relay_Planetary_Christmas_LOptimised` faute du tag `QL_ExcludeMerge` (voir §6) : l'Optimise de ce niveau doit être relancé, puis la machine testée en jeu à cet endroit.
- **Traduction** (état au 14/12) :
  - traduits dans les 10 langues et compilés dans les `.locres` (compilation de 01:18) : les 168 noms de Cocos, les 6 descriptions de finition, le nom et la description du sachet (espace `Noel26`) et le bouton « Open » (`QCollec`/`OpenCocoPack`). Sauvegardes d'avant écriture : `Saved/Claude/patch_QCollec/loc_avant_open_20261214/` et `loc_avant_cocos_20261214/` ;
  - **restent en anglais** : les 12 textes de l'écran (`LOCTEXT` C++, espace `QCollec` : `Title`, `FreeReady`, `FreeIn`, `FreeEvery`, `Price`, `NotEnough`, `TooFar`, `Turning`, `GotPack`, `GotNamed`, `Failure`, `CurrencyShards`). `Plugins/QCollec/Source/QCollec/` ne figure pas dans les chemins de collecte (`Config/DefaultEditor.ini` ligne 22 et `Config/Localization/Game_Gather.ini`), donc la collecte ne les voit pas. Le 14/12, Benjamin a refusé d'ajouter ce chemin aux 2 `.ini` ;
  - monnaie : le catalogue garde le texte C++ « Shards », non traduit. Il suffirait de pointer `DA_Noel26_CocoCatalogue.CurrencyName` sur `Noel26`/`Boutique_Unite` (« Shards », déjà traduit, celui de la boutique). Pas fait : le script d'éditeur a été refusé le 14/12.
- **Finitions** (pas faites le 14/12 : scripts d'éditeur refusés, éditeur fermé sur demande de Benjamin) :
  - `CrankClickSound` vide : pas de cliquet. Candidats à écouter : `Scifi_Interface_ButtonA_Click_1_1_Wav` (SF_Meca/UI), `QBuilder_Sound_SwitchShort`, `S_ContractCharge_Lock` ; `Scifi_Mechanism_Clonk_Small_Wav` est déjà le son du lot ;
  - icône du bouton Open : la nouvelle icône est forgée mais **pas importée**. Source : `Tools/IconBuild/QModule/noel_icons.py`, rendu `Tools/IconBuild/QModule/out/T_QUI_OpenCocoPack.png` (sachet déchiré en dents de scie, languette arrachée, Coco dedans ; mesure 31 px, couverture 36 %, dans la cible). À importer dans `/Game/Items/Noel/CocoMachine/` avec les réglages d'icône (TC_EDITOR_ICON, groupe UI, sRGB, mips SIMPLE_AVERAGE), puis à poser sur `W_Button_OpenCocoPack.IconBrush` à la place de `T_QUI_Continue` ;
  - 6 instances `MI_CM_Capsule_<n>_Clair` non utilisées (orphelines, laissées en place).
- **RzZz** : `Plugins/QCollec/Source` lui arrive par Syncthing, non compilé. Il doit recompiler `QangaEditor` avant d'ouvrir un asset qui utilise QCollec. Copie de référence : `Saved/Claude/patch_QCollec/Plugins` (locale).
