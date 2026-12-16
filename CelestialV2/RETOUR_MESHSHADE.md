# MeshShade · Difficultés de création et de post-traitement des roches et des glaces

**QANGA / Celestial V2 · Retour de production du 15 décembre 2026 · MeshShade 0.14.0**

Sur F08, une table saline de 97 cm de haut, la topologie était valide. Une coupe au centre ne traversait pourtant que **2 cm de matière**. La forme était fermée, mais son appui ressemblait à une coque. C’est le cas que je traiterais en premier pour améliorer la création de meshes organiques dans MeshShade.

## Ce que couvre ce retour

MeshStudio a généré les formes initiales sur Colab. MeshShade a servi à diagnostiquer les GLB, corriger l’orientation, créer les documents texturés et les réexporter. J’ai utilisé des scripts de sculpture et Blender pour certaines reprises de volume, les vérifications indépendantes et la mesure d’épaisseur. Les problèmes de forme observés à l’entrée ne peuvent donc pas être attribués à MeshShade.

Le lot comprend **82 variantes, 20 113 596 triangles et deux cartes PBR 4K par variante**. Les 82 documents finaux ont été rouverts. Sur leur géométrie soudée, chacun présente une composante fermée et orientée, sans bord ouvert ni auto-intersection détectée. Ces résultats portent sur la passe de production. Les difficultés ci-dessous expliquent le travail nécessaire pour y parvenir.

| Priorité proposée | Amélioration pour la production | Cas à rejouer |
|---|---|---|
| P1 | Mesurer et reprendre localement une coque, une assise ou un sillon en préservant la silhouette | F08, D11, F12 |
| P1 | Corriger les triangles UV effondrés et contrôler le transfert de texture après sculpture | C18, A17 |
| P1 | Identifier les nouvelles intersections dès la prévisualisation d’une retouche | B19, B15 |
| P2 | Regrouper les résultats de topologie, d’orientation et de contrôle PBR en un rapport de lot | C10, C18 |

## 1. Créer une forme pleine sans effacer les fractures

**Difficulté.** Une gorge naturelle, une assise creuse et une perforation accidentelle peuvent produire des silhouettes similaires. Les 82 GLB reçus avaient déjà zéro bord ouvert après soudure exacte. Le nombre de bords ouverts ne permettait donc pas de décider quelle partie reprendre. Même un volume fermé de caractéristique d’Euler 2 peut être très mince.

**Méthode utilisée.** J’ai mesuré les intersections d’une verticale au centre du modèle avec la surface. Les valeurs ci-dessous additionnent les segments situés dans le solide. Cette coupe témoin donne une mesure locale. L’épaisseur minimale du mesh peut être différente. J’ai ensuite repris les zones utiles par déformation progressive des sommets et lissage local, en gardant la connectivité et les UV.

| Modèle | Avant | Après | Point de vigilance |
|---|---:|---:|---|
| D11 · Dôme sombre | 0,52 cm | 30,78 cm | Enlever le col artificiel au sommet sans aplatir le dôme |
| D16 · Nodule à cupule | 0,19 cm | 11,90 cm | Conserver la dépression latérale, encore discrète en vue de face |
| F08 · Table saline | 2,00 cm | 85,31 cm | Garder le débord de la table. Le pied final reste plus massif que la cible |
| F12 · Pli en auge | 2,04 cm | 58,14 cm | Consolider le dessous en conservant le pli du dessus |

**Évolution souhaitée.** Permettre de tracer des coupes et de peindre une zone à consolider, une zone à protéger et la direction de mesure. Afficher l’épaisseur locale en centimètres, les rayons qui n’ont pas rencontré de seconde face et les zones déplacées. Une carte d’épaisseur seule reste ambiguë sur une lame de glace volontairement mince.

Le SDK de cette passe propose déjà `mesh.sculpt`, `mesh.transform_vertices` et `mesh.reconstruct_volume`. La reconstruction volumique génère une copie sans texture. `mesh.transfer_attributes` conserve l’UV0 de la cible. Il reste donc à gérer la continuité de l’atlas d’origine. Pour de petites corrections, un mode à connectivité inchangée éviterait cette étape.

**Test de réception.** Sur F08, protéger le plateau et reprendre seulement l’assise. Comparer les coupes, le contour protégé et le dessous. Si la connectivité est conservée, vérifier que les indices et les UV par coin restent identiques. Si elle change, indiquer les attributs à reprojeter avant de valider.

## 2. Séparer les coutures UV, les faces inversées et les ouvertures

Sur C18, les résultats diffèrent fortement selon que l’on considère les indices du GLB ou les positions coïncidentes. Le GLB peut dupliquer les sommets aux coutures.

| C18 · 236 990 triangles | Bords ouverts | Composantes | Conflits d’orientation | Triangles d’aire UV nulle |
|---|---:|---:|---:|---:|
| Indices bruts | 40 044 | 3 170 | 0 | 17 |
| Positions soudées à tolérance nulle | 0 | 1 | 6 | 17 |
| Après correction de deux faces | 0 | 1 | 0 | 17 |
| Après reprise UV et réouverture | 0 | 1 | 0 | 0 |

**Ce qui fonctionne.** `mesh.analyze_topology` fournit déjà `raw` et `welded`. Avec `mesh.repair_orientation` en prévisualisation, puis en application sur copie, deux retournements ont résolu les six conflits de C18. Sur C10, deux retournements ont résolu quatre conflits. Les normales personnalisées et le signe du volume méritent un contrôle séparé.

**Ce qui manque dans le flux de travail.** J’ai dû croiser plusieurs rapports avant de choisir la bonne intervention. Une synthèse par zone pourrait afficher les arêtes concernées, les coutures, les faces à retourner et les UV à reprendre séparément. Sur C18, l’action proposée doit retourner les faces 236988 et 236989 et laisser les coutures intactes. Un remplissage automatique des 40 044 arêtes brutes endommagerait le modèle.

[Diagnostic initial de C18](../../Saved/CV2Laboratory/Pass15/native/C18/before.json) · [Deux faces retournées](../../Saved/CV2Laboratory/Pass15/native/C18/orientation.json) · [Contrôle final](../../Saved/CV2Laboratory/Pass15/edit/C18/final.json)

## 3. Réparer l’UV0 après création ou sculpture

**Constat mesuré.** 77 modèles sur 82 contenaient au total **1 129 triangles d’aire UV nulle**, dont 104 sur A17, 17 sur C18 et 8 sur C10. Le retournement des faces ne résout pas ce problème.

**Contournement.** Le convertisseur local a repéré les triangles UV effondrés et redistribué leurs trois coins autour du centre UV, sur une très petite surface. L’aire nulle a disparu. Cette solution peut encore produire une densité trop faible, un recouvrement raster ou un étirement visible sur une paroi modifiée. Sur F08 et F12, il a fallu réduire la contribution de l’atlas dans le matériau Unreal.

**Évolution souhaitée.** Proposer une réparation locale avec espace libre vérifié, marge exprimée en texels à la résolution de travail et aperçu en damier avant/après. Sur une géométrie sculptée, classer les îlots par variation de densité et d’étirement. Signaler les faces pour lesquelles une reprojection est nécessaire.

**Critère de réussite.** Sur A17, éliminer les 104 triangles UV dégénérés sans déplacer les autres îlots. Comparer les recouvrements à 2K et à 4K avant publication. Le champ `uv_overlap_pairs` vaut `null` dans les 82 rapports de cette passe, car le calcul facultatif `uv_overlaps` n’a pas été demandé. Cela signifie « non mesuré ». Les résultats raster sont détaillés dans le [retour Shaderixel](RETOUR_SHADERIXEL.md).

## 4. Repérer les défauts introduits par une déformation

Les imports de B15 et D08 présentaient chacun une auto-intersection détectée, F17 en présentait deux. À l’inverse, B19 arrivait sans auto-intersection. Un essai de sculpture de B19 a ensuite produit **794 paires de triangles à examiner** dans le contrôle Blender. L’essai a été rejeté sur copie. Une déformation moins agressive a ramené le nombre de paires à zéro, tout en conservant les 233 596 triangles.

**Besoin pour le mode interactif et le SDK.** À chaque prévisualisation, distinguer les défauts existants des défauts introduits par la retouche. Renvoyer les paires et leur position, sélectionner la zone fautive puis proposer une réduction locale du déplacement. Afficher en même temps la référence, la vue courante et le dessous. Sur C15, la séparation des quatre plaques s’est améliorée, mais les chants restent trop arrondis.

[Essai B19 rejeté](../../Saved/CV2Laboratory/Pass15/TrialBlender.log) · [Contrôle de la reprise](../../Saved/CV2Laboratory/Pass15/Trial2Blender.log) · [B19 avant](../../Saved/CV2Laboratory/Pass15/MoreB19/B19/view-000.png) · [B19 après](../../Saved/CV2Laboratory/Pass15/Crust/B19/view-000.png)

## 5. Conserver les matériaux lors de la création du document

Une première méthode produisait un document de travail neutre et un essai de réexport avait perdu les deux images embarquées. **La passe finale a conservé les deux cartes sur les 82 modèles** en important le GLB texturé dans MeshShade, puis en sauvegardant le document avec son dossier `.assets`. Ce problème historique ne doit donc pas être présenté comme un échec systématique de la version testée.

Le test de non-régression à intégrer au traitement par lot est court.

1. Importer le GLB texturé et enregistrer le `.meshshade` avec ses ressources.
2. Vider la scène, rouvrir le document et vérifier `textures_ready` ainsi que les chemins résolus.
3. Réexporter un GLB temporaire. Vérifier les liaisons `baseColorTexture` et `metallicRoughnessTexture`, les deux images de 4 096 × 4 096 pixels et le nombre de triangles.
4. Signaler toute ressource manquante par nom de modèle et chemin. Conserver la dernière version valide tant que le contrôle échoue.

Les scripts de cette passe vérifient la présence, la taille et les liaisons des cartes. Une comparaison du contenu décodé compléterait ce test pour détecter une inversion de canaux ou une dérive de couleur.

[Script de réouverture et réexport](../../Saved/CV2Laboratory/Pass15/edits.py) · [Mesures des 82 variantes](../../Saved/CV2Laboratory/Pass15/cards.json) · [Planche de contrôle](../../Saved/CV2Laboratory/Pass15/QA/Last0.jpg)

Les liens de diagnostic sont relatifs au dossier local `Saved/CV2Laboratory/Pass15`. Toutes les valeurs utiles aux tests figurent aussi dans ce document.
