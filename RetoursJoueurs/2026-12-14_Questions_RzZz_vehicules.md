**Véhicules : 4 bugs joueurs depuis le 0.0.25c (14/12)**

Salut RZ, j'ai quatre signalements véhicules depuis le 0.0.25c. Le C++ est lu, mais les maillons qui tranchent sont en BP ou dans les logs. Aucun fichier de ces chaînes n'a changé depuis le 22/11.

**Q1. Moto retournée, impossible à remettre droite, et ça se retourne souvent** (trois joueurs, 10/12 et 13/12, dont un sur le serveur EU)
- Ton redressement du 04/10 est bien en C++ : `CanManuallyRightHovercraft` exige un hover vide, non conduisible, et un contrôleur dehors (`FlyVehicleMovementBPLibrary.cpp:954-1002`) ; `TryManuallyRightHovercraft` le redresse en 4 s max (`:1004-1108`).
- Si le serveur voit le hover droit, le refus est muet (`:1059`). Seuls les refus « non conduisible » ou « sans gravité » sont loggés (`:1031-1058`).
- Dans `HovercraftBase` je vois `HasInteraction`, `InteractServer`, `CanManuallyRightHovercraft`, `TryManuallyRightHovercraft`, mais aussi l'ancien `TL_FlipVehicle` / `Unflip` / `VehicleCanFlip`. `VehicleCanFlip` vaut false sur tous les CDO lus.
- `DerkoMotoCrotte` et `Etlas_PodFury` ont `UseManualCenterOfMass=False`, `HovercraftBase` est à True. Derko a aussi `MaxHoverHeight=-400` contre -130 au parent.
- Questions :
  a. Le joueur a-t-il une invite F sur un hover vide retourné, branchée sur `TryManuallyRightHovercraft` côté serveur ? `VehicleCanFlip` la bloque-t-elle ?
  b. Sur serveur dédié, une fois le pilote sorti, le serveur voit-il bien le hover retourné ? Sinon F ne fait rien et rien n'est loggé.
  c. `UseManualCenterOfMass=False` sur Derko et PodFury, c'est voulu ?
  d. As-tu le log du serveur EU du 13/12 vers 18:15-18:45 UTC (lignes `Hovercraft`) ?
- Ce que ta réponse débloque : savoir si le redressement est inatteignable (rupture) ou juste pas exposé (demande « une touche pour retourner »), et si le centre de masse explique les retournements fréquents.

**Q2. Vaisseau d'assistance du transpondeur de transit** (un joueur le 28/11 : atterrissage chaotique, pas de warp de Djibouti à l'Antarctique, éjecté en vol, puis vers Iclispace le vaisseau ne bouge plus et il ne peut pas sortir ; un autre le trouve buggé le 12/12)
- Le C++ s'arrête à `ProcessEvent("OpenAssistanceFromModule")` sur `QAssistance_Client` (`QModule_GadgetHUD.cpp:2279-2346`) : tout le reste est BP.
- Aucun des 9 assets de `Content/Systems/QAssistance` ne cite `Lib_Warp` ni `WarpManager`. CDO de `QAssistance_ShipBase` : transit planétaire 300000, espace 1200000, approche 75000, atterrissage 10500. Djibouti vers Antarctique = 4389 km.
- Iclispace est une station WARP sans `Transit.Orbital`, donc palier 3 ; le joueur était au palier 2. Le filtre de palier n'est pas dans `QAssistance_ListView` (aucun appel QMOD), seulement dans `QAssistance_Client`.
- `QAssistance_Velkara` utilise `VehicleComponent` / `VehicleSlot` / `VehicleSlotExitPosition`, comme les véhicules.
- Questions :
  a. Le vaisseau d'assistance doit-il warper sur les longues distances, ou c'est un vol direct à ces vitesses ?
  b. Le filtre de palier de `QAssistance_Client` retire-t-il bien Iclispace au palier 2 ? Et quand `GeneratePoint_Space` du Manager sort par `Fail`, que deviennent le vaisseau et le passager ?
  c. Qui sort le passager en vol : `Update_Check_Player_Exit`, `Client_GetOutPlayer` ou `OnExitVolume` ?
  d. La sortie du passager passe-t-elle par `VehicleComponent` / `GetValidExitPosition`, comme la sortie du vaisseau détruit près du sol de mon message précédent ?
- Ce que ta réponse débloque : séparer le voulu (pas de warp) de la panne (éjection, blocage vers Iclispace), et savoir si le blocage est le même bug que la sortie de siège.

**Q3. Transpondeur niveau 2 : pas de liste de destinations hors zone sûre** (même joueur, 28/11 ; il finit par comprendre « 6 km d'un relais et un lieu valide », qu'il trouve vague)
- Hors zone sûre, le C++ appelle `OpenAssistanceFromModule` et n'affiche rien d'autre ; « ASSISTANCE INDISPONIBLE » ne sort que si le contrat BP est cassé (`QModule_GadgetHUD.cpp:2674-2679`).
- `QAssistance_Client` contient « The position is too close to a station. », « The location is invalid », « Assistance Fail », « Price fail », en anglais en dur. CDO : `WS_Planet_ValidDistance=7500`, `Minimal_Planitude=300`, `Maximal_Planitude=1000`, `Debug=True`. Aucune valeur de 6 km.
- Questions :
  a. Quel seuil et depuis quel point pour « too close to a station » ?
  b. Ces refus s'affichent-ils au joueur (popup) ou seulement au log ?
  c. On le traite en demande : refus lisible et traduit (déjà prévu dans `QMODULE_ARCHITECTURE.md` 15.13 point 4) ?
- Ce que ta réponse débloque : dire si la liste vide est un refus normal mal expliqué (demande) ou une panne, et quelles chaînes passer en localisation.

**Q4. Assis dans le tram, impossible de quitter le siège** (fil bug-report du 24/11, reproduit deux fois ; solo ou serveur inconnu)
- Sortie par F : `TryStandPawn` refuse si la capsule ne tient pas à l'`ExitAnchor` (`bRequireExitClear=true`, `QTrainSeatActor.h:57` ; `IsExitClear`, `QTrainSeatActor.cpp:791-861`). Le joueur ne voit rien ; seule trace `LogQTrainSeat: Warning: ... exit blocked by ...` (`:499-504`).
- Sortie par mouvement : le Tick du siège finit la sortie quand ALS n'est plus en `Sitting` (`:341-368`), mais l'assise pose `SetIgnoreMoveInput(true)` (`:736`).
- Ton gel des sièges au-delà de 30 m (20/11) garde toujours le siège occupé (`QTrain_Train.cpp:1460`) : je ne le soupçonne pas. Les 32 sièges de `QTrain_Earth` ne surchargent rien.
- Questions :
  a. As-tu un log avec `LogQTrainSeat` (`exit blocked by`, `failed to forward interaction`) ?
  b. Assis, ALS sort-il de `Sitting` sur une touche de déplacement malgré `SetIgnoreMoveInput(true)` ?
  c. La doc QTrain §7 cite `CompleteExternalStandCleanup`, qui n'existe plus : sur serveur dédié, la sortie passe-t-elle seulement par F et par le Tick ?
  d. Qu'as-tu changé le 19/11 dans `QTrainSeatActor.cpp` ?
- Ce que ta réponse débloque : choisir entre la sortie F refusée en silence et la sortie par mouvement jamais déclenchée, donc quel correctif écrire.
