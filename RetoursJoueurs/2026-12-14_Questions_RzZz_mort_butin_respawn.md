**Mort, butin, respawn : 3 bugs joueurs depuis le 0.0.25c (14/12)**

Salut RZ, j'ai trois signalements de joueurs depuis le 0.0.25c. Le C++ est lu, mais les maillons qui tranchent sont en BP ou dans le log du serveur. Aucun fichier de ces chaînes n'a changé depuis le 22/11.

**Q1. Butin de mort visible mais F ne fait rien** (deux joueurs, 08/12 et 13/12, à chaque mort)
- Les objets sont posés par `ItemDroppedReplicator`, puis chaque machine spawne son script d'objet au même endroit (`QItemDroppedReplicator.cpp:345-455`). La clé de position est levée au cm près pour rester unique (ton correctif du 11/11, `:276-300`).
- F passe par `SV_OptimizedInteractServer`. Si le serveur ne trouve pas la clé, il fait `return` sans aucun log (`RequesterOptimizedState.cpp:460-463`).
- Les refus de `QINV_PickItem` sont loggés `LogTemp: Warning: Inventory '...' owner '...': Pickup ...` (`QInventoryComponent.cpp:1157-1165`, `:5927-5962`).
- Questions :
  a. As-tu le log du serveur dédié EU du 08/12 vers 17h UTC et du 13/12 vers 18h UTC ? Y voit-on des lignes `Pickup '` ou `optimized-state key` ?
  b. Juste après un respawn, le joueur peut-il ramasser un objet normal (l'inventaire natif est-il prêt, `QInventoryComponent.cpp:5933`) ?
  c. `ItemScriptBase.InteractClient` a-t-il une condition qui bloque F, et `InteractServer` appelle-t-il directement `InventoryComponent.PickItem` ?
- Ce que ta réponse débloque : savoir si la panne vient du serveur qui ne retrouve pas l'objet, de l'inventaire pas prêt après respawn, ou du client, et donc quel correctif écrire.

**Q2. Vaisseau détruit près du sol : le pilote reste coincé dedans, mort, sans respawn** (08/12, il a dû se déconnecter)
- Côté C++, l'état `Destroyed` ne sort pas le pilote (`FlyVehicleMovementComponent.cpp:389-397`) : tout se fait dans `VehicleBase` et `ALS_Base_CharacterBP`.
- `ServerKill` tue toujours, quelle que soit l'allégeance (`QCombatComponent.cpp:1826-1855`, origine Environmental `:1927-1935`).
- Mais des dégâts avec le vaisseau en causeur passent par la permission de combat. Depuis ton correctif du 22/11, même PlayerController = `SharedAllegiance`, refusé (`QCombatPolicy.cpp:295-299`). `DMG_VehicleDestroyed` n'a pas `bBypassCombatPermission` (CDO de `DMG_VehicleDestroyed` et `DMG_Base` lus, défaut false `QCombatTypes.h:27`).
- Questions :
  a. À la destruction, `KillAllPassengers` tue le pilote par `ServerKill`, ou par `ApplyDamage` avec le vaisseau en causeur ?
  b. Ton correctif « le pilote sort du siège avant le drop du sac » : si `GetValidExitPosition` ne trouve aucune sortie libre (vaisseau contre le sol), la chaîne va-t-elle quand même jusqu'au respawn ?
- Ce que ta réponse débloque : choisir entre deux causes, le pilote qui n'est plus tué par l'explosion ou la sortie de siège qui échoue près du sol.

**Q3. Respawn au point de départ au lieu du checkpoint posé dans la tour de Djibouti** (fil du 15/11, tu avais dit « je regarderai »)
- Le respawner est bien dans le niveau chargé par le jeu (`Relay_Tower_Djibouti_Recovery_Room_LOptimised.umap`). `BP_CheckpointBase` écrit dans le DataObject du joueur (noms `SetCheckpoint`, `CheckpointT`, `EncodedTransform`).
- Le game mode n'a qu'une valeur pour tout le serveur : `RespawnLocation` (`BaseGameMode` = `Checkpoint`, surchargé `StartSpawnMulti` sur `Survival_GM`), avec `SavesPlayerPosition=True`.
- Seul DQS l'écrit en C++, par `SetRespawnLocationKey` sans joueur (`QuestManagerSubsystem.cpp:10985-11015`), et seulement via `TeleportAction` (défaut `StartSpawn`, `TeleportAction.cpp:21`). Dans les quêtes éditeur, seule Q008 (tutoriel) l'utilise.
- Questions :
  a. Qui lit le checkpoint du joueur, à la connexion et à la mort, et dans quel ordre face à `SavesPlayerPosition` et à `RespawnLocation` ?
  b. Un contrat ou une quête de l'Univers appelle-t-il `SetRespawnLocationKey` ?
  c. L'écriture de `SetCheckpoint` se fait-elle côté serveur ?
  d. As-tu regardé ce fil depuis le 16/11 ?
- Ce que ta réponse débloque : savoir si le checkpoint est perdu à l'écriture, écrasé par une clé globale, ou ignoré à la lecture.
