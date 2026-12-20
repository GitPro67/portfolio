# Rapport final

**Quels facteurs expliquent l'urbanisation de nouveaux secteurs dans l'agglomération Lausanne-Morges entre 1985 et 2018 ?**

Matteo Alj · Projet individuel de géoinformatique II, UNIL · décembre 2026 · Projet final(mon_projet.ipynb)

## 1. Contexte et objectifs

La loi sur l'aménagement du territoire et le Projet d'agglomération Lausanne-Morges (PALM) visent à freiner l'étalement urbain et à concentrer la construction dans les secteurs déjà bâtis et bien desservis. Dans les 26 communes du PALM, les points de la statistique de la superficie classés en habitat et infrastructure sont passés de 5067 à 6329 entre les relevés 1979–1985 et 2013–2018 (+1262 ha environ, +25 %), surtout aux dépens de l'agriculture (−1275 points).

![Utilisation du sol dans les 26 communes du PALM lors des relevés 1979–1985 et 2013–2018 (statistique de la superficie, points de 100 m).](img/3_utilisation_sol_1985_2018.png)

*Utilisation du sol dans les 26 communes du PALM lors des relevés 1979–1985 et 2013–2018 (statistique de la superficie, points de 100 m).*

**Objectif.** Identifier les facteurs spatiaux qui expliquent pourquoi certains secteurs non bâtis en 1979–1985 se sont urbanisés jusqu'en 2013–2018, et cartographier la probabilité d'urbanisation.

**Plan d'étude.** L'unité d'observation est le point de 100 m de la statistique de la superficie, non bâti et hors plans d'eau en 1979–1985 (8971 points). La variable à expliquer `urbanise` vaut 1 si le point est devenu habitat ou infrastructure en 2013–2018 (1327 points, 14,8 %), sinon 0. Huit variables testent quatre hypothèses :

| | Hypothèse initiale | Variables | Résultat |
|---|---|---|---|
| H1 | proche du bâti existant | `dist_bati_85`, `dens_bati_500` | confirmée, effet le plus fort |
| H2 | proche des routes principales et des gares | `dist_route`, `dist_gare` | confirmée, effet modéré |
| H3 | moins probable si pente ou altitude élevée | `pente`, `altitude` | pente confirmée, altitude contraire |
| H4 | décroît avec la distance au centre et au lac | `dist_centre`, `dist_lac` | lac faible, centre non significatif |

**Hypothèses ajustées.** H3 devient : *à distance égale du bâti et des axes, l'urbanisation a touché les terrains plats, y compris ceux du plateau au nord de Lausanne.* H4 devient : *l'urbanisation ne converge pas vers le centre de Lausanne mais se répartit autour de plusieurs pôles, dont Morges.*

## 2. Méthodologie

### 2.1 Géodonnées

Toutes les données sont ouvertes (licences OFS « OPEN BY ASK » et swisstopo OGD, source obligatoire) et en MN95 (EPSG:2056).

| Donnée | Fournisseur, téléchargement | Incertitude de mesure | Rôle |
|---|---|---|---|
| [Statistique de la superficie](https://ckan.opendata.swiss/dataset/arealstatistik-zeitreihe-gpkg), points 100 m | OFS, 22.10.2026 | 1 point = 1 ha ; erreur d'échantillonnage à 95 % ≈ ±2√n points | variable à expliquer, bâti 1985 |
| [swissBOUNDARIES3D](https://www.swisstopo.admin.ch/de/landschaftsmodell-swissboundaries3d), communes | swisstopo, 23.10.2026 | ±0,5 m | périmètre |
| [swissTLM3D](https://www.swisstopo.admin.ch/de/landschaftsmodell-swisstlm3d), routes, arrêts, lac | swisstopo, 25.10.2026 (lac 04.11.2026) | 0,2–1,5 m (routes) ; 1–3 m (autres objets) | distances |
| [swissALTIRegio](https://www.swisstopo.admin.ch/de/hoehenmodell-swissaltiregio), MNT 10 m | swisstopo, *[JJ.MM.2026]* | ±1,5 m en altitude (1 σ) | altitude, pente |

### 2.2 Chaîne de pré-traitements

La chaîne, automatisée en Python (section 4 du notebook), compte onze opérations (schéma en annexe) :

1. **Préparation et sélection** : sélection et fusion des 26 communes (234 km², lac compris) ; tampon de 3 km contre les effets de bord ; découpage ; reclassification du bâti (`LU85_4` / `LU18_4` = 1) et de l'eau (`LC85_6` = 60) ; sélection des points non bâtis hors eau ; sélection des routes principales (4980 tronçons), des gares (3157 arrêts ferroviaires de toute la Suisse), de la rive du Léman et de la gare de Lausanne comme centre.
2. **Analyse spatiale** : distances au plus proche voisin, densité de bâti 1985 dans un rayon de 500 m, pente (méthode de Horn).
3. **Superposition** : échantillonnage de l'altitude et de la pente aux points, jointure avec les communes.

Deux choix viennent des contrôles faits dans QGIS : les points situés sur le Léman ont été retirés, car ils donnaient des distances aberrantes ; les gares de toute la Suisse ont été gardées, car la plus proche d'un point en bordure peut se trouver hors du tampon.

### 2.3 Modèle

Le modèle est une **régression logistique** (GLM binomial, `statsmodels`) sur variables standardisées. 30 % des blocs de 1 km × 1 km forment un **jeu de test** (3113 points), qui n'intervient ni dans l'ajustement ni dans les choix du modèle et du seuil. Aucune variable n'est colinéaire (VIF ≤ 3,5 ; ρ max = 0,72 entre altitude et distance au lac). Le modèle avec distances en log(1 + d) (AIC = 3873) a été préféré au modèle brut (AIC = 3884). Le seuil de classification (0,30) maximise le F1 sur l'entraînement, car les classes sont déséquilibrées.

## 3. Résultats

### 3.1 Régression spatialisée

![Probabilité d'urbanisation 1985–2018 prédite pour chaque point non bâti en 1985 (classes en quintiles). Les points cerclés de noir se sont réellement urbanisés.](img/7_carte_probabilite.png)

*Probabilité d'urbanisation 1985–2018 prédite pour chaque point non bâti en 1985 (classes en quintiles). Les points cerclés de noir se sont réellement urbanisés.*

Les probabilités les plus élevées (26–93 %) forment une couronne autour du bâti de 1985, de Morges à Lutry ; les plus faibles (< 2 %) couvrent les forêts du Jorat et les campagnes de l'ouest. Les points réellement urbanisés tombent surtout dans les classes élevées. L'annexe 2 montre, pour chaque secteur, l'hypothèse qui contribue le plus à cette probabilité.

![Coefficients standardisés et intervalles de confiance à 95 % (vert : conforme à l'hypothèse, rouge : contraire, gris : non significatif).](img/5_coefficients.png)

*Coefficients standardisés et intervalles de confiance à 95 % (vert : conforme à l'hypothèse, rouge : contraire, gris : non significatif).*

| Variable (+1 écart-type) | Odds ratio [IC 95 %] | | Variable | Odds ratio [IC 95 %] |
|---|---|---|---|---|
| `dens_bati_500` | 2,51 [2,27–2,76] | | `dist_gare` (log) | 0,91 [0,83–0,99] |
| `dist_bati_85` (log) | 0,51 [0,45–0,58] | | `dist_lac` (log) | 0,90 [0,83–0,98] |
| `pente` | 0,64 [0,59–0,70] | | `altitude` | 1,29 [1,15–1,44] |
| `dist_route` (log) | 0,79 [0,73–0,86] | | `dist_centre` (log) | 1,06 [0,97–1,15] |

**H1.** La proximité et la densité du bâti sont les facteurs les plus forts : une densité plus élevée d'un écart-type multiplie la cote d'urbanisation par 2,5. L'urbanisation a donc surtout prolongé et densifié le tissu existant. **H2.** Les routes principales comptent plus que les gares, dont l'effet est faible mais significatif. **H3.** La pente freine nettement l'urbanisation (−36 % par écart-type). À distances égales, l'altitude la favorise : le plateau au nord de Lausanne s'est davantage urbanisé que les rives, déjà bâties ou protégées. Cet effet reste fragile, car l'altitude est corrélée à la distance au lac. **H4.** La distance au centre de Lausanne n'a pas d'effet propre : l'agglomération est polycentrique.

### 3.2 Évaluation et résidus

Sur le jeu de test, le modèle sépare bien les classes (**AUC = 0,85**). Il retrouve la moitié des points urbanisés (sensibilité 0,51), et 45 % de ses prédictions « urbanisé » sont justes (précision 0,45 ; F1 0,48). Son exactitude (0,875) n'atteint pas celle d'un modèle qui prédirait toujours « non urbanisé » (0,887). Avec 11 % de points urbanisés, l'exactitude n'est donc pas une mesure pertinente.

![Résidus du jeu de test (y − p) : rouge = urbanisation sous-estimée, bleu = surestimée.](img/6_carte_residus.png)

*Résidus du jeu de test (y − p) : rouge = urbanisation sous-estimée, bleu = surestimée.*

Les résidus sont **autocorrélés** (I de Moran = 0,13, p = 0,005). Le modèle sous-estime l'urbanisation à Morges (résidu moyen +0,13), Préverenges (+0,11) et Villars-Sainte-Croix (+0,10), et la surestime à Prilly (−0,12) et Lausanne (−0,06). Ces écarts traduisent des facteurs absents du modèle : zones à bâtir et zones d'activités, espaces verts protégés en ville et rôle de Morges comme second pôle.

### 3.3 Incertitudes

- **Mesure.** Les erreurs de position des vecteurs (0,2–3 m) et du MNT (±1,5 m) sont négligeables devant la maille de 100 m et des distances de plusieurs centaines de mètres. L'incertitude dominante vient de l'échantillonnage de l'OFS : un point représente 1 ha (±50 m), et les 1327 points urbanisés sont connus à ±73 ha près (±2√1327, soit ±5,5 % à 95 %). Les routes et les gares sont celles de 2026 : certaines sont une conséquence de l'urbanisation plutôt que sa cause, ce qui surestime probablement H2.
- **Estimation.** Les coefficients ont leurs IC à 95 % (tableau ci-dessus). Un **bootstrap de 1000 tirages de blocs** donne pour le test : AUC 0,85 [0,81–0,88], F1 0,48 [0,38–0,55], sensibilité 0,51 [0,36–0,64]. Pour chaque point, l'**IC à 95 % de la probabilité** (méthode delta) a une largeur médiane de 0,025 (0,056 au 3e quartile, 0,34 au maximum pour des combinaisons rares). Un IC est retenu plutôt qu'un intervalle de prédiction, qui n'a pas de sens pour une issue binaire (0 ou 1). L'autocorrélation des résidus rend ces intervalles probablement trop étroits.
- **Visualisation.** Les quintiles (seuils 2, 5, 10 et 26 %) font ressortir les contrastes relatifs, mais la classe la plus foncée regroupe des probabilités de 26 à 93 %. Les symboles ponctuels suggèrent une surface continue alors que chaque point représente seulement 1 ha.

![Largeur de l'intervalle de confiance à 95 % de la probabilité prédite et relation avec la probabilité.](img/7_incertitudes.png)

*Largeur de l'intervalle de confiance à 95 % de la probabilité prédite et relation avec la probabilité.*

**Limites.** Les zones d'affectation, absentes du modèle, expliquent sans doute une bonne part des résidus. Les relevés reposent sur des photos d'années différentes selon les secteurs, donc la période étudiée varie d'un secteur à l'autre (environ 30 ans).

## 4. Données et métadonnées

Le projet empaqueté (`alj_matteo_projet.zip`, environ 120 Mo) est téléchargeable ici : **[lien OneDrive à ajouter]**. Il contient `projet.gpkg` (couches classées en groupes `source`, `temp`, `input` et `results`), les rasters `source_mnt.tif`, `mnt_zone.tif` et `pente.tif`, le notebook maître, le README, `requirements.txt`, `environment.yml` et le projet QGIS `projet.qgz` (chemins relatifs).

Il respecte les principes FAIR : il est **trouvable** (lien depuis ce site, métadonnées pour chaque couche : titre, description, unités, source, licence, SCR, auteur, date) et **accessible** (formats ouverts : GeoPackage, GeoTIFF, Jupyter). Il est aussi **interopérable** (EPSG:2056 partout) et **réutilisable** (licences indiquées, notebook ré-exécutable sans les données brutes, graine aléatoire fixe).

## Annexe 1 : schéma de la chaîne de pré-traitements

![Ovales bleus : données sources ; ovales verts : données transformées ; rectangles jaunes : opérations de géotraitement.](img/schema_chaine_pretraitements.png)

*Ovales bleus : données sources ; ovales verts : données transformées ; rectangles jaunes : opérations de géotraitement.*

**Sources des incertitudes de mesure** : OFS, *Statistique de la superficie, erreur d'échantillonnage* ; swisstopo, fiches produit swissBOUNDARIES3D, swissTLM3D et swissALTIRegio.

## Annexe 2 : cartes réalisées dans QGIS

### Carte des facteurs

![Facteur qui augmente le plus la probabilité d'urbanisation de chaque secteur non bâti en 1985 (hypothèses H1 à H4, contributions du modèle), là où cette probabilité atteint 10 %. Points noirs : urbanisation observée. Mise en page QGIS.](img/carte_facteurs_qgis.png)

*Facteur qui augmente le plus la probabilité d'urbanisation de chaque secteur non bâti en 1985 (hypothèses H1 à H4, contributions du modèle), là où cette probabilité atteint 10 %. Points noirs : urbanisation observée. Mise en page QGIS.*

Pour chaque secteur, la contribution d'une variable est son coefficient multiplié par sa valeur standardisée ; les contributions sont additionnées par hypothèse, et la couleur indique celle qui augmente le plus la probabilité. Sur les 3590 secteurs dont la probabilité atteint 10 %, le bâti existant (H1) domine dans 3109 (87 %), le relief (H3) dans 260 (7 %), l'accès aux routes et aux gares (H2) dans 195 (5 %) et la position par rapport au lac et au centre (H4) dans 26 seulement (< 1 %). Le vert du nord-est traduit surtout l'effet positif de l'altitude, contraire à H3. Le jaune n'apparaît que vers Morges et Tolochenaz : ces secteurs sont à la fois proches du lac et éloignés de Lausanne, deux effets qui vont alors dans le même sens. Près de Lausanne, ils se compensent, et le bord du lac, déjà largement bâti en 1985, est dominé par H1. La carte confirme ainsi la place centrale du bâti existant et le caractère polycentrique de l'agglomération.

### Carte de probabilité

![Probabilité d'urbanisation 1985–2018 prédite (classes en quintiles) et urbanisation observée (points noirs), avec les limites et les noms des communes. Mise en page QGIS.](img/carte_probabilite_qgis.png)

*Probabilité d'urbanisation 1985–2018 prédite (classes en quintiles) et urbanisation observée (points noirs), avec les limites et les noms des communes. Mise en page QGIS.*

Même résultat que la carte du § 3.1, avec les noms des communes pour se repérer : les points réellement urbanisés se concentrent dans les deux classes les plus élevées, autour du bâti de 1985.
