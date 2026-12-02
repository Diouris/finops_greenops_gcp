# FinOps × GreenOps : relier coûts cloud et empreinte carbone sur Google Cloud

Projet réalisé en alternance Data Analyst par **Selma Diouri**.

## Le problème

Google Cloud fournit deux exports sur les mêmes projets :

- **FinOps** (facturation) : coût et usage par SKU, c'est-à-dire par référence de prix (une instance N2, un go de stockage, un million de requêtes...).
- **GreenOps** (Carbon Footprint) : émissions de CO2e des scopes 1, 2 et 3 par service et par région, **sans le détail SKU**.

Les deux n'ont pas la même granularité. La question du projet : **peut-on les relier pour savoir quels services émettent le plus par dollar dépensé, et où un changement de région réduirait l'empreinte carbone ?**

Périmètre : 653 projets, 12 mois (année 2025), 2 006 SKUs, 284 864 lignes de facturation et 444 480 lignes d'émissions après nettoyage.

## Résultats principaux

- **La dépense est très concentrée** : Compute Engine porte près de 60 % du coût, et 10 SKUs sur 2 006 en portent environ 40 %.
- **La région compte énormément** : à service constant, l'intensité carbone (kgCO2e par dollar) varie jusqu'à un facteur 15 d'une région à l'autre (Cloud Monitoring, régions avec au moins 50 $ de dépense).
- **Le label « faibles émissions » de Google ne suffit pas** : us-central1, labellisée, est la région la plus intensive pour Cloud Monitoring.
- **Pistes de migration** : −54 % d'intensité carbone pour Cloud Filestore (europe-west3 vers europe-west9) et −48 % pour BigQuery (europe-west1 vers europe-west9).
- **Ce qui n'a pas marché** :
  - Le clustering des projets obtient un excellent score de silhouette (0,90) mais sépare 652 projets d'un côté et 1 seul de l'autre : un bon score ne garantit pas une segmentation utile.
  - L'estimation du carbone au niveau SKU produit des écarts de plus de 100 000 entre régions, un artefact de la méthode de répartition.

La synthèse complète est dans [`finops_greenops_portfolio.pdf`](finops_greenops_portfolio.pdf).

## Démarche

```
1  Anonymisation
   ↓
2a Préparation FinOps            2b Nettoyage GreenOps
   ↓                                ↓
3b Clustering    3c Usage par unité      3a Zoom Cloud Logging
   ↓
4a Préparation de la jointure
   ↓
4b Jointure 1 (maille SKU)       4c Jointure 2 (maille service × région)
   ↓                                ↓
5  Top 15 et Pareto              6  Référentiel des régions GCP
7a Intensité carbone par SKU     7b Intensité carbone par service et région
```

| Notebook | Rôle |
|---|---|
| `1_anonymisation_fichiers` | Pseudonymise les identifiants, bruite les montants, bloque l'export en cas de fuite |
| `2a_traitement_finops` | Prépare l'export de facturation et la matrice projet × service |
| `2b_traitement_greenops` | Nettoie l'export carbone, suit l'évolution des émissions par scope |
| `3a_cloudlog_analysis_greenops` | Compare l'évolution carbone de Cloud Logging au total |
| `3b_clustering_finops` | Teste ACP, t-SNE, UMAP, clustering hiérarchique et k-means sur les projets |
| `3c_df_finops_analyse_par_unite` | Décrit la distribution de l'usage pour chacune des 4 unités |
| `4a_preparation_jointure_greenops_finops` | Vérifie les clés de jointure, détecte les SKUs GPU |
| `4b_jointure_1` | Jointure en gardant le détail SKU |
| `4c_jointure_2` | Jointure après agrégation de FinOps à la maille GreenOps |
| `5_top15_finops` | Classements et Pareto par SKU, projet et service |
| `6_gcp_cloud_regions` | Référentiel des régions et de leur label « faibles émissions » |
| `7a_intensite_carbone_localisation` | Répartit le carbone entre SKUs au prorata du coût |
| `7b_intensite_carbone_localisation` | Mesure l'intensité carbone par service et par région |

## Choix méthodologiques

- **Deux jointures.** La jointure 1 garde le détail SKU mais recopie l'empreinte carbone d'un service sur chacun de ses SKUs. La jointure 2 agrège FinOps au niveau de GreenOps : on perd le SKU, mais chaque ligne porte une empreinte unique. Les mesures d'intensité reposent sur la jointure 2.
- **Seuil de 1 centime.** Seules les lignes dont le coût atteint 0,01 $ sont gardées pour calculer une intensité. En dessous, diviser le carbone par un coût quasi nul produit des valeurs absurdes. On mesure donc l'intensité de la dépense réelle ; le carbone des usages quasi gratuits sort du calcul.
- **Intensité globale plutôt que moyenne.** L'intensité retenue est le carbone total divisé par le coût total sur la période, pour que chaque mois pèse selon sa dépense réelle.
- **Usage analysé unité par unité.** L'usage s'exprime en octets, secondes, requêtes ou octets × secondes : ces grandeurs ne s'additionnent jamais entre elles.
- **Scope 2 location-based.** C'est la variante qui dépend du mix électrique de la région, donc celle sur laquelle un changement de région agit.

## Données et anonymisation

Les données brutes ne sont pas publiées. Les notebooks tournent sur une version anonymisée produite par le notebook `1` :

- identifiants de projets et de comptes de facturation remplacés par des pseudonymes (seul le suffixe d'environnement, comme `prd` ou `dev`, est conservé) ;
- coûts, usages et émissions multipliés par un bruit aléatoire de ±30 % par ligne, puis par un facteur global secret, commun à toutes les valeurs ;
- contrôles bloquants avant l'export : le notebook s'arrête si un vrai identifiant subsiste ou si les totaux restent trop proches des vrais.

**Les montants absolus (en dollars et en kgCO2e) ne correspondent donc pas à la réalité.** Les ratios (intensités, parts en %, classements) sont conservés et restent interprétables.

## Limites

- GreenOps ne fournit pas les émissions par SKU : toute attribution du carbone à un SKU est une estimation par répartition.
- Le coût catalogue n'est pas proportionnel à l'usage (remises, engagements de capacité) : le dollar reste un dénominateur imparfait pour une intensité carbone.
- Certains projets GreenOps hors périmètre sont rattachés à un compte de facturation qui porte deux noms, ce qui duplique leurs lignes. Vérifié : aucun des 653 projets analysés n'est concerné.
- Les intensités calculées sur de très faibles dépenses (quelques dollars) sont du bruit et sont écartées des conclusions.

## Utilisation de l'IA

**Pendant le projet, en entreprise**
- Assistant IA interne de l'entreprise : aide au débogage ponctuel du code Python.

**Pour la préparation à la publication, avec Claude (Anthropic)**
- **Relecture du code**, qui a fait ressortir des erreurs que j'ai ensuite validées et corrigées :
  - anonymisation incomplète (des cellules repartaient des données brutes) ;
  - jointure qui dupliquait des lignes dans `7b` ;
  - variable erronée dans `3c` ;
  - colonne de clusters issue du dernier tour d'une boucle de test dans `3b`.
- **Lisibilité** : rédaction des explications markdown, renommage des variables, regroupement des imports.

**Ce qui relève de mon travail** : la problématique, l'extraction et la compréhension des données, le choix des deux jointures et des indicateurs, les choix de méthode (comme le seuil de 1 centime), les analyses et leur interprétation.

## Lancer le projet

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Les données anonymisées sont fournies compressées (limite de taille de GitHub). Les décompresser sur place :

```bash
cd data && unzip '*.zip' && cd ..
cd analyses/7a_sku_carbon_intensity && unzip df_merged_carbon_intensity.csv.zip && cd ../..
```

Puis exécuter les notebooks dans l'ordre de leur numéro **à partir de `2a`**, depuis la racine du dépôt. Les résultats intermédiaires sont déjà fournis dans `analyses/`.

Le notebook `1` est publié pour documenter la méthode d'anonymisation : il ne peut pas être relancé, car il lit les exports bruts, qui ne sont pas publiés.

## Stack

Python · pandas · NumPy · SciPy · matplotlib · scikit-learn · UMAP · Faker
