**Mort, butin, respawn : réponses aux 3 questions du 14/12 (15/12)**

Réponses à `2026-12-14_Questions_RzZz_mort_butin_respawn.md`. Aucune de ces trois pannes n'a de cause prouvée : les logs ne contiennent rien sur elles. Je donne donc ce qui est écarté, les pistes qui restent, et l'observation qui tranche. Ces observations sont à faire nous-mêmes en reproduction, on ne les demande pas aux joueurs.

**Logs lus**

- Les deux serveurs EU, du 08/12 04:00 UTC au 14/12 15:36 UTC.
- Aucun joueur connecté le 08/12 sur aucun des deux (premières connexions le 09/12). Les signalements datés du 08/12 ne viennent donc pas de ces serveurs à cette date : solo, autre serveur, ou date décalée.
- 0 ligne `Pickup '`, 0 ligne `optimized-state key`, 0 ligne `Checkpoint` sur toute la période.

**Q1. Butin de mort visible mais F ne fait rien**

Verdict : pas de cause prouvée. Les deux endroits où la chaîne pouvait s'arrêter sans rien dire écrivent maintenant au log.

- a. Logs lus, voir plus haut : rien le 13/12 vers 18h UTC, et personne en ligne le 08/12.
- Correction de lecture : `RequesterOptimizedState.cpp:460-463` n'est pas sur le chemin réel. Les composants en jeu sont des Blueprints. Le chemin est `ItemScriptBase.InteractClient`, `Lib_OptimizedState.SendOptimizedActorInteraction`, le Blueprint `RequesterOptimizedState.SV_OptimizedInteractServer` (recherche de la clé dans `OptimizedStateManager`), `InteractServer`, `ServerTryPickItem`, puis `QINV_PickItem`.
- c. `InteractClient` ne bloque F que si l'inventaire est plein, et dans ce cas le joueur voit « Inventory Full! ». Sinon il envoie la demande au serveur et joue le son de ramassage tout de suite, côté client. `InteractServer` n'appelle pas `PickItem` directement : il passe par `ServerTryPickItem`, donc `QINV_PickItem`.
- b. Pas testé en jeu. Un inventaire pas prêt est un refus loggé (`Pickup ...`), et il n'y en a aucun le 13/12. Cette piste n'est pas soutenue par les logs.
- Trois pistes restantes. 1, le serveur ne retrouve pas la clé de l'objet (entrée écrasée ou retirée de la table) : c'était un arrêt muet. 2, `QINV_PickItem` s'arrête parce qu'une demande est déjà en attente pour cet objet et que sa réponse n'est jamais arrivée : c'était aussi un arrêt muet. 3, F n'atteint jamais l'objet côté client.
- Corrigé pour le diagnostic : la piste 1 écrit maintenant `Server NOT FOUND Bool req: Location ..., id ...` au log du serveur. La piste 2 écrit un refus `Pickup` dès que la demande en attente a plus de 2 s. Compilé, pas encore déclenché en test.
- Ce qui tranche : en appuyant sur F sur le butin, entend-on le son de ramassage. Pas de son : le client n'a rien envoyé, piste 3. Son mais pas d'objet : le serveur a reçu la demande, et son log dira maintenant laquelle des pistes 1 ou 2.

**Q2. Vaisseau détruit près du sol, pilote coincé mort sans respawn**

Verdict : tes deux hypothèses sont écartées. Il reste une piste, pas prouvée.

- a. Les passagers sont tués par `ServerKill`, origine Environmental. L'allégeance n'est jamais consultée sur ce chemin. Le correctif du 22/11 sur `SharedAllegiance` n'empêche donc pas la mort du pilote.
- b. Oui. Si `GetValidExitPosition` ne trouve aucune sortie, la mort puis le respawn se déroulent quand même. Une sortie de siège ratée près du sol ne bloque pas la chaîne.
- Piste restante : la possession. `RespawnCharacter` détruit le pion quand il n'est pas contrôlé par un joueur, et la reprise de contrôle du personnage ne se fait que par `ControllerVehicleComponent.ExitVehicle`. Si le PlayerController est resté sur l'épave au moment du respawn, le personnage est détruit au lieu d'être relancé et le joueur reste sur l'épave.
- Ce qui tranche : après le délai de respawn, le PlayerController est-il encore sur l'épave, et le pion du pilote a-t-il disparu.
- Décision : pas de correctif à l'aveugle sur la mort et le respawn. À reproduire d'abord (vaisseau détruit au ras du sol, pilote à bord), le log du 08/12 n'existe pas.

**Q3. Respawn au point de départ au lieu du checkpoint de Djibouti**

Verdict : la piste « écrasé par une clé globale » est écartée. La perte est à l'écriture, à la persistance ou à la lecture, pas encore départagées.

- a. À la mort, `RespawnCharacter` lit d'abord `CheckpointT` dans le DataObject du PlayerState. `RespawnLocation` du game mode ne sert que de repli quand ce checkpoint est vide.
- b. Non. Dans les quêtes exportées, seule Q008 (tutoriel) utilise `SetRespawnLocationKey`.
- c. Oui, côté serveur, par la même recherche de clé que le ramassage d'objets. Deux points faibles : cette recherche pouvait échouer sans rien dire (elle écrit maintenant au log, voir Q1), et `BP_CheckpointBase` affiche « Personal Respawn Point Established » sans condition, même quand rien n'a été écrit.
- d. Non. Rien n'indique que ce fil ait été repris depuis le 15/11.
- Trois pistes : jamais écrit (clé introuvable, ou DataObject pas prêt), pas conservé après une reconnexion ou un redémarrage du serveur, ou lecture ratée à la mort.
- Ce qui tranche : poser le checkpoint puis mourir tout de suite, sans se déconnecter. Si le respawn est bon, refaire avec une reconnexion entre les deux. Mauvais dès le premier essai : écriture ou lecture, et le log du serveur dira si la clé manquait. Mauvais seulement après reconnexion : persistance.
- Décision : le message de confirmation ne doit s'afficher que si l'écriture a réussi. C'est un graphe de ton côté (`BP_CheckpointBase`), je n'y ai pas touché.

**Ce qui est changé dans le projet**

- Log serveur quand une interaction sur un objet posé ne retrouve pas sa clé.
- Refus de ramassage loggé quand une demande d'objet reste sans réponse plus de 2 s.
