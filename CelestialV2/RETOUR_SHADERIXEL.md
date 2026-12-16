# Shaderixel · Difficultés de création des matériaux et de post-traitement des meshes

**QANGA / Celestial V2 · Retour de production du 15 décembre 2026 · Shaderixel alpha.20261215**

Quatre projets de glace ont échoué pendant `paint3d.ice`. Le message évoquait les données, les UV et le poids d’un PNG. La cause retrouvée dans les quatre fichiers d’entrée était beaucoup plus précise. **Un seul sommet par modèle portait une hauteur de 1,0000001192092896 au lieu de 1.** Une validation indiquant le canal, le sommet et la valeur aurait évité d’examiner les textures 4K et le dépliage UV à l’aveugle.

## Périmètre et priorités

Les formes ont été générées dans MeshStudio, puis reprises avec MeshShade, des scripts et Blender. Dans Shaderixel, j’ai créé les projets de peinture 3D, importé les cartes PBR, contrôlé la projection UV et réglé les matériaux. Les **82 projets** ont été rouverts avec leurs sources 4K, dont **29 glaces et 53 roches**. Les collisions sont hors périmètre.

| Priorité proposée | Gain attendu | Cas de test |
|---|---|---|
| P1 | Isoler une erreur numérique avant de lancer une passe 4K | A13, A16, A19, C12 |
| P1 | Localiser les conflits du masque et les zones étirées après une retouche de forme | C18, A17, F08 |
| P1 | Rendre explicite le réglage de diffusion réellement utilisé pour la glace | C10, C18 |
| P2 | Vérifier les cartes et leurs dépendances après fermeture, déplacement et réouverture | Les 82 projets |

## 1. Échec de la création du masque de glace

### Reproduction minimale

1. Ouvrir un GLB avec son UV0 et les deux cartes PBR intégrées. Conserver les UV et choisir une résolution de 4 096 pixels.
2. Sur une copie du fichier compagnon `.cvmesh`, placer la hauteur normalisée d’un seul sommet à `1.0000001192092896`, le premier nombre `float32` supérieur à 1. Laisser les autres composantes dans leur intervalle.
3. Activer `paint3d.ice` avec `maskSource=cvmesh`, le bon `assetId` et le profil `qanga.ice.v1`. Comparer avec une seconde copie où la même valeur vaut exactement 1.

Le journal du premier lot renvoie `InvalidParameters` avec le message suivant.

> Données hors limites, UV invalides ou PNG supérieur à 32 Mio

Le dépassement vient du fichier fourni à Shaderixel. Le diagnostic ne permettait pas à l’agent de localiser la valeur fautive. Les sauvegardes de A13, A16, A19 et C12 contiennent chacune exactement un dépassement du canal B. Les quatre reprises ont abouti après correction.

Les indices ci-dessous commencent à zéro et correspondent à l’ordre des sommets du fichier `.cvmesh` sauvegardé avant correction. Ils peuvent changer après séparation des sommets aux coutures du GLB.

| Fichier avant correction | Sommets | Indice du sommet fautif | Canal |
|---|---:|---:|---|
| [A13](../../Saved/CV2Laboratory/Pass15/Before/Tools/CelestialV2/MeshSources/IceRidge/SM_CV2_IceRidge_13/SM_CV2_IceRidge_13.cvmesh) | 121 263 | `12018` | B |
| [A16](../../Saved/CV2Laboratory/Pass15/Before/Tools/CelestialV2/MeshSources/IceRidge/SM_CV2_IceRidge_16/SM_CV2_IceRidge_16.cvmesh) | 118 818 | `15354` | B |
| [A19](../../Saved/CV2Laboratory/Pass15/Before/Tools/CelestialV2/MeshSources/IceRidge/SM_CV2_IceRidge_19/SM_CV2_IceRidge_19.cvmesh) | 135 729 | `37269` | B |
| [C12](../../Saved/CV2Laboratory/Pass15/Before/Tools/CelestialV2/MeshSources/IceDebris/SM_CV2_IceDebris_12/SM_CV2_IceDebris_12.cvmesh) | 122 578 | `63685` | B |

**Contournement appliqué.** Avant import, vérifier que les composantes sont finies. Bloquer les valeurs hors de `[-0.000001, 1.000001]`. Pour les seuls petits écarts restants, borner à `[0, 1]` sur copie, recalculer l’empreinte et relancer les éléments concernés. Ce seuil est celui du convertisseur QANGA. Dix fichiers ont reçu ce traitement dans l’ensemble de la passe, dont les quatre échecs constatés.

**Amélioration demandée.** Ajouter une validation en lecture seule et distinguer les motifs d’échec dans la réponse du SDK. Un diagnostic exploitable doit donner le fichier, le nom du canal, l’indice du sommet, le minimum, le maximum, le nombre de valeurs invalides et la tolérance appliquée. Une correction des écarts d’arrondi doit rester explicite et traçable.

**Test de réception.** L’écart d’un pas doit être localisé. La correction sur copie doit conserver les autres canaux et les UV. Une valeur de 1,05, une valeur non finie, des UV hors domaine et une image trop volumineuse doivent produire des diagnostics distincts. La reprise du lot doit laisser les projets déjà valides intacts.

[Échecs enregistrés](../../Saved/CV2Laboratory/Pass15/Main/jobs.jsonl) · [Contrôle des valeurs](../../Saved/CV2Laboratory/Pass15/publish.py) · [Reprises](../../Saved/CV2Laboratory/Pass15/Finishes/jobs.jsonl) · [A13 rouvert](../../Saved/CV2Laboratory/Pass15/edit/A13/sxreload.json)

## 2. Contrôler la projection après avoir modifié la géométrie

**Difficulté.** Une correction de volume change la longueur et la pente des faces. L’UV0 peut rester strictement identique alors que la texture s’étire sur la nouvelle forme. Sur F08 et F12, les stries de l’atlas devenaient trop verticales sur les parois reprises. J’ai réduit le poids de cet atlas dans les instances Unreal et laissé davantage apparaître le détail triplanaire. Cette correction visuelle ne répare pas l’UV0.

### Distinguer les deux mesures de recouvrement

| Contrôle | Résultat observé | Interprétation |
|---|---:|---|
| `analyze.overlaps` à 2 048 px | 511 recouvrements sur 79 des 82 modèles | Diagnostic raster de l’UV0 sur le lot complet |
| `maskProfile.conflictingTexels` à 4 096 px | 496 sur 267 576 581 texels couverts | Projection des données des 29 glaces, soit environ 0,00019 % |
| C18 | 10 à 2K et 34 à 4K | Exemple pour retrouver les faces responsables aux deux résolutions |
| A17 | 8 à 2K et 45 à 4K | Plus grand nombre de conflits de masque 4K du lot |

Les deux totaux portent sur des populations et des opérations différentes. On ne peut pas les soustraire pour mesurer un progrès. Un conflit sur une arête de glace très visible peut compter davantage qu’une zone plus large sous le modèle.

**Choix de production.** `overlapPolicy=first` conserve la première face rencontrée sur les texels litigieux. Le rapport le signale. L’image de diagnostic 2K existe déjà. Pour la diffusion dans Unreal, le matériau lit directement l’épaisseur par sommet. Le conflit de projection reste pertinent pour l’aperçu et les retouches de texture.

**Évolution souhaitée.** Depuis un texel en conflit à 4K, sélectionner les deux faces de la surface, comparer leurs valeurs d’épaisseur et isoler leur îlot UV. Ajouter un affichage de la variation de densité avant/après sculpture et un aperçu à 2K de la même zone. Lors d’une reprise, préparer une reprojection locale avec `paint3d.reproject` et présenter les zones manquées, les recouvrements et les changements hors sélection avant de valider.

**Test de réception.** Sur C18, retrouver les 34 texels du rapport 4K et leurs faces. Sur F08, afficher côte à côte une vue de dessous et une vue de flanc, avec damier et éclairage fixes. Vérifier qu’une reprise localisée préserve les zones protégées.

[Carte UV 2K de C18](../../Saved/CV2Laboratory/Pass15/Finishes/C18/01-analyze/diagnostic.png) · [Rapport C18](../../Saved/CV2Laboratory/Pass15/Finishes/C18/report.json) · [Dessous de F08](../../Saved/CV2Laboratory/Pass15/Finishes/F08/view-001.png)

## 3. Créer une glace lisible entre Shaderixel et Unreal

Le principal risque visuel était de produire une roche blanche ou du plastique bleu. Pour différencier une tranche fine, un cœur plus dense et une surface givrée, il fallait conserver les données d’épaisseur à chaque retouche du mesh.

### Contrat de données utilisé

| Canal du profil `qanga.ice.v1` | Donnée linéaire |
|---|---|
| R | Courbure avec une valeur neutre de 0,5 |
| G | Composante Z de la normale locale, ramenée dans [0, 1] |
| B | Hauteur normalisée |
| A | Racine carrée du rapport entre l’épaisseur et la plus grande dimension |

Blender estime l’épaisseur avec cinq rayons par sommet. La formule d’encodage est `A = sqrt(épaisseur_cm / spanCm)`. Au décodage, `épaisseur_cm = A × A × spanCm × Scale`. Le profil de cette passe suppose une échelle uniforme. Sur C18, avec `spanCm = 127` et `Scale = 1`, un alpha de 0,5 correspond à **31,75 cm**. L’alpha est une donnée physique et la surface reste opaque.

Les 82 projets rouverts indiquaient `color0 = missing`. La recette utilisait le compagnon `.cvmesh`. Après une modification de forme, il faut actualiser ce compagnon et le rattacher au bon GLB. Afficher l’identifiant, l’empreinte de géométrie, l’unité, l’échelle et la plage d’épaisseur décodée permettrait de repérer une ancienne version dès l’import.

### Deux jeux de paramètres dans une même recette

| Modèle | `ice.DepthCm` | `finish.depthCm` | `ice.ScatterStrength` | `finish.scatter` |
|---|---:|---:|---:|---:|
| A13 | 27 | 27 | 0,66 | 0,52 |
| C10 | 4,14 | 8 | 0,73 | 0,52 |
| C18 | 9,20 | 8 | 0,73 | 0,52 |

J’ai combiné un réglage général de finition et un profil de glace adapté au modèle. **Les 15 éclats de glace ont deux valeurs de profondeur différentes** dans les recettes de cette passe. Ces champs peuvent avoir des rôles distincts. Les mesures ne démontrent ni un écrasement de paramètre ni une erreur du moteur.

Le champ `preview` indique `opaque_ice_raster_approximation`. Pour juger la diffusion sous la surface, j’ai comparé dans Unreal deux rendus pris avec la même caméra et les mêmes lumières, en annulant temporairement la diffusion sur l’un des deux.

**Évolution souhaitée.** Exposer dans `paint3d.info` la valeur effective et l’origine de chaque contribution pour le mode de rendu actif. Proposer des vues isolées de l’épaisseur en centimètres, du givre, de la rugosité et de la diffusion. Sur C18, vérifier le décodage de 31,75 cm et montrer l’effet de chaque réglage séparément, puis répéter après réouverture.

[Recette C18](../../Saved/CV2Laboratory/Pass15/Finishes/C18/recipe.json) · [État C18 après réouverture](../../Saved/CV2Laboratory/Pass15/edit/C18/sxreload.json) · [Aperçu Shaderixel](../../Saved/CV2Laboratory/Pass15/Finishes/C18/view-000.png)

## 4. Éviter les faux diagnostics lors de la réouverture

Sur les 82 projets rouverts, `embedded[0].baseColor` vaut `false` alors que `sources.baseColor.source` indique `embedded`. Un agent qui ne lit que le premier champ pourrait relancer un import inutile. Les deux champs peuvent décrire des étapes différentes du cycle de vie du document.

**Contrôle qui a fonctionné.** Rouvrir le `.sx3d` dans un processus neuf, comparer le nom et le nombre de triangles, puis vérifier les entrées `sources.baseColor` et `sources.metalRough`, leurs dimensions et leurs espaces de couleur. La couleur est en sRGB et les données de rugosité et de métal sont linéaires. Les sources restent en 4K. Dans Unreal, un biais de mip de +1 donne une cible de 2K dans le profil testé.

**Test de portabilité proposé.** Copier un projet et ses dépendances dans un autre dossier, rendre les chemins initiaux indisponibles pour le test et rouvrir dans un processus vierge. Distinguer clairement les données stockées dans le document, les fichiers utiles uniquement pour refaire le traitement et les ressources réellement manquantes. La recette et le champ `sources.masks.source` conservent des chemins absolus dans les traces de cette passe. La réouverture locale ne suffit pas à démontrer la portabilité.

[Script de réouverture](../../Saved/CV2Laboratory/Pass15/reload.py) · [Résultats des 82 modèles](../../Saved/CV2Laboratory/Pass15/cards.json) · [Retour sur la géométrie dans MeshShade](RETOUR_MESHSHADE.md)

Les liens de diagnostic sont relatifs au dossier local `Saved/CV2Laboratory/Pass15`. Les exemples et les mesures sont reproduits ici pour garder le document exploitable après archivage.
