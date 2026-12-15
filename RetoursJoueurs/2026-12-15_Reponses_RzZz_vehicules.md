**Véhicules : réponses aux 4 questions du 14/12 (15/12)**

Réponses à `2026-12-14_Questions_RzZz_vehicules.md`. Chaque point dit ce qui est prouvé (code, graphe ou log lu), ce qui reste une piste, ce qui est corrigé et ce qui est décidé. Les correctifs sont dans le code du projet, pas encore dans un build joueur.

**Q1. Moto retournée impossible à redresser**

Verdict : panne prouvée sur serveur dédié, corrigée. Les retournements fréquents restent inexpliqués.

- a. Oui, l'invite F existe et elle est branchée. `HovercraftBase.HasInteraction` et `InteractServer` passent par `CanManuallyRightHovercraft` puis `TryManuallyRightHovercraft`, avec une seconde chance dans `VehicleBase.InteractServer`. `TL_FlipVehicle` et `Unflip` ne sont plus dans le graphe, et `GetVehicleCanFlip` ne bloque rien.
- b. Le serveur voit bien le hover retourné : il a accepté la demande à chaque fois. La panne est après. Un hover vide est simulé par le client du joueur le plus proche, et le serveur dédié recopie la pose de ce client à chaque tick. Le redressement tournait côté serveur, donc sa rotation était écrasée à chaque tick par la pose du client, toujours à l'envers.
- d. Log du serveur EU lu. Le 13/12 de 18:12 à 18:47 UTC, sur un seul Pod Fury : 19 lignes `manual righting reached its bounded deadline` (toujours retourné au bout des 4 s, alors que la vitesse angulaire est bien à la consigne de 2,5 rad/s) et 5 lignes `rejected while non-driveable ... controllerInVehicle=1` (F appuyé en étant assis).
- Corrigé : le serveur valide toujours la demande, puis la confie au client qui simule la coque, et c'est lui qui redresse. Si c'est le serveur qui simule (solo, hôte, véhicule tenu par le serveur), rien ne change.
- Testé en éditeur avec un serveur dédié : Pod Fury retourné (verticale à -0,75), redressé en 1,8 à 2,6 s, serveur et client finissent tous les deux à plat et au sol. Pas encore vérifié sur le serveur Linux packagé.
- Deux limites voulues, à ne pas classer en bug : un pilote assis ne peut pas redresser (il faut sortir, véhicule vide), et un hover gelé parce que le sol sous lui n'est pas encore chargé refuse la demande.
- c. `UseManualCenterOfMass=False` sur `DerkoMotoCrotte` et `Etlas_PodFury` : on garde. À False, le centre de masse est celui calculé sur la coque. À True, il serait pris sur le composant `CenterOfMass`, qui est à +30 cm chez le parent et à +58,6 cm sur le Pod Fury, donc plus haut. L'activer tel quel rendrait ces motos plus instables, pas moins. Ce réglage n'explique pas les retournements.
- Correction de lecture : `MaxHoverHeight` vaut -200 sur le Pod Fury et -400 sur Derko (-130 au parent).
- Retournements fréquents : aucune cause prouvée. À reproduire nous-mêmes avant d'écrire quoi que ce soit : quelle moto, quel terrain, quelle vitesse, en saut ou au sol.
- Décision : c'était une rupture sur serveur dédié, pas une demande. La « touche pour retourner » existe déjà (F à pied, à côté du véhicule vide), on n'ajoute pas de touche.

**Q2. Vaisseau d'assistance du transpondeur de transit**

Verdict : le blocage vers Iclispace est une panne prouvée dans le graphe, pas corrigée. Pas de warp, c'est voulu. Éjection et atterrissage chaotique : pistes seulement.

- Fait qui change la lecture du signalement : l'assistance ne tourne pas sur serveur dédié. Le Manager est posé sur `QangaGameState` avec `Disabled_On_Server=True`, les logs EU ne montrent que `Disabled on server` et `Start client for : 0`. Le vol du 28/11 était donc en solo. Sur serveur, chaque demande est refusée avec « Assistance is not available », et ce refus était invisible depuis le module (voir Q3).
- Le vaisseau qui arrive est `QAssistance_Valrifle` : pas de siège, seulement une rampe et une cabine où le joueur reste debout. Ce n'est pas `QAssistance_Velkara`.
- a. Pas de warp, vol direct. 3 km/s en transit planétaire, soit environ 26 à 28 minutes pour Djibouti vers l'Antarctique (4389 km). Décision : on ne branche pas le warp sur ce vaisseau. Un trajet de cette durée est à traiter comme une demande de réglage (vitesse de transit ou limite de distance), pas comme une panne.
- b. Il n'y a aucun filtre de palier, ni dans `QAssistance_ListView` ni dans `QAssistance_Client`. Les points 2 à 4 de `QMODULE_ARCHITECTURE.md` 15.13 n'ont jamais été faits. Iclispace est donc proposé au palier 2.
- b, suite. Blocage vers Iclispace, prouvé à la lecture de `QAssistance_ShipBase` : pour une station hors planète, `Set_Target_Station` ne renseigne que `Trajectory_Target_Landing`. En phase 5 le vaisseau vise alors son propre point de posé, ne quitte jamais cette phase, et la rampe reste fermée jusqu'au retrait automatique à 30 minutes. Les 6 stations `Transit.Orbital` devraient geler pareil (déduit du graphe, pas lancé).
- b, fin. `GeneratePoint_Space` n'est pas en cause : il sert à choisir où le vaisseau apparaît, hors de la vue des joueurs, avant qu'il existe. S'il échoue après ses essais, `Find_OutPlayer_Visibility` rend un échec et il n'y a ni vaisseau ni passager à ce moment. Je n'ai pas suivi cet échec jusqu'au message affiché.
- c. Aucun des trois n'éjecte le passager. `Update_Check_Player_Exit` ne fait que relancer le délai de départ quand la cabine est vide. `OnExitVolume` appelle `Get_PlayerExit`, qui note seulement que le joueur est sorti du volume. `Client_GetOutPlayer` est un événement vide. Le joueur est donc sorti physiquement de la cabine. Pistes : la base mobile perdue à 3 km/s, ou le joueur encore hors de la cabine quand la rampe se ferme.
- d. Non. La sortie ne passe ni par `VehicleComponent` ni par `GetValidExitPosition`, puisqu'il n'y a pas de siège. Ce n'est pas le même bug que la sortie du vaisseau détruit.
- Atterrissage chaotique : piste seulement, un cap dégénéré dans `Update_Ship_Rotate` à l'approche du posé.
- Décisions : pas de warp. L'assistance reste coupée sur serveur dédié pour l'instant, et le module le dit maintenant au joueur. Tant que `Set_Target_Station` n'est pas réparé, les destinations hors planète doivent être retirées de la liste quand le départ se fait depuis une planète. Ce sont des graphes de ton côté, je n'y ai pas touché.

**Q3. Transpondeur niveau 2 : pas de liste de destinations**

Verdict : refus normal qui n'était jamais montré au joueur. Corrigé pour l'affichage.

- a. « The position is too close to a station. » : le joueur est à moins de 5,15 km d'une station (`Data_Bound` 5000 m plus 150 m), distance mesurée entre le joueur et la station. « The location is invalid » : le point est à plus de 75 m au-dessus du terrain. Aucune valeur de 6 km n'existe, le joueur a deviné à peu près.
- b. Rien ne s'affichait. Ouvert depuis le module, le refus partait dans `Return_Valid_Target` et personne ne l'écoutait : ni popup, ni log.
- Corrigé : le module écoute cette réponse et affiche le message du refus au réticule. Testé en solo près d'une station : « The position is too close to a station. » s'affiche bien. Sur serveur dédié, le refus « Assistance is not available » emprunte le même chemin (lu dans le graphe, pas lancé sur un serveur).
- Les chaînes ne sont pas en dur : ce sont des textes localisables, déjà traduits. Rien à passer en localisation.
- c. Oui, demande, et la partie « refus lisible » est faite. Restent de 15.13 : le filtre de palier, le plancher de prix et le popup « Price fail ».

**Q4. Assis dans le tram, impossible de quitter le siège**

Verdict : aucune cause prouvée, rien de corrigé.

- a. Aucun log. Les quatre logs EU du 08/12 au 14/12 n'ont aucune ligne `LogQTrainSeat`, et le signalement est du 24/11, hors de cette période.
- b. Pas vérifié en jeu. Dans le code, le siège consomme les entrées de déplacement pour maintenir l'assise. Avant/arrière passe par un ajout de mouvement forcé, gauche/droite non. Il est donc possible que Z ou S fasse lever le joueur et pas Q ou D.
- c. Oui. `CompleteExternalStandCleanup` n'existe plus, la sortie passe par F (`TryStandPawn`) ou par le Tick du siège. Les sections 4 et 7 de la doc QTrain sont périmées. À noter : la sortie par le Tick ne vérifie pas que la sortie est dégagée, contrairement à F.
- d. Rien le 19/11. Le seul changement de la période est du 20/11 : la boîte d'interaction du siège est désactivée quand elle n'est pas utile (`bInteractionBodyNeeded`). Tu as raison de ne pas le soupçonner, il ne touche pas à la sortie.
- Quatre pistes : A, le client ne vise jamais son propre siège (pas d'invite F, aucun log). B, le serveur refuse la validation de visée (ligne `[ServerValidationDiag]`). C, la sortie est bloquée (`LogQTrainSeat ... exit blocked by`). D, la sortie par Z/S est mangée par le siège.
- Ce qui tranche, à reproduire nous-mêmes en solo puis sur serveur : assis dans le tram, l'invite F est-elle affichée, et Z ou S fait-il lever le personnage. Pas d'invite : piste A. Invite présente mais F sans effet : B ou C, et le log dit lequel.
- Décision : pas de correctif tant que cette observation n'est pas faite, pour ne pas corriger au hasard.

**Ce qui reste à vérifier**

- Redressement du hover sur le serveur Linux packagé, avec la vraie touche F.
- Refus de l'assistance affiché sur un serveur dédié.
