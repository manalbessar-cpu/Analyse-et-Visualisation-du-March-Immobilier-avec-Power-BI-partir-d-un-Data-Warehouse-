````markdown
# 🏠 Analyse et Visualisation du Marché Immobilier avec Power BI

## 📌 Description du Projet

Ce projet consiste à exploiter les données du **Data Warehouse immobilier marocain** afin de construire des tableaux de bord interactifs avec **Power BI** pour analyser le marché immobilier marocain à partir des données issues de **Avito.ma**.

Le projet se concentre uniquement sur le schéma :

```text
bi_schema
````

Le schéma :

```text
ml_schema
```

est réservé au Machine Learning et n’a pas été utilisé dans cette analyse.

---

# 🎯 Objectifs du Projet

* Connecter Power BI au Data Warehouse
* Exploiter uniquement le BI Schema
* Nettoyer et transformer les données avec Power Query
* Créer des KPIs avec DAX
* Construire des dashboards interactifs
* Fournir des insights décisionnels sur le marché immobilier marocain

---

# 🏗️ Architecture Utilisée

## Data Warehouse

Le Data Warehouse est organisé en deux couches :

| Schéma    | Description                                        |
| --------- | -------------------------------------------------- |
| bi_schema | Couche décisionnelle pour la Business Intelligence |
| ml_schema | One Big Table (OBT) destinée au Machine Learning   |

Ce projet utilise uniquement :

```text
bi_schema
```

---

# 🛠️ Technologies Utilisées

* Microsoft Power BI
* Power Query
* DAX (Data Analysis Expressions)
* Data Warehouse SQL

---

# 🔄 Préparation des Données

Les transformations suivantes ont été réalisées avec Power Query :

* Vérification des types de données
* Nettoyage des valeurs nulles
* Filtrage des valeurs aberrantes
* Optimisation du modèle
* Création de colonnes calculées

## Exemple

### Prix par m²

```DAX
prix_m2 = price / surface
```

---

# 📊 KPIs Créés avec DAX

## Nombre total d’annonces

```DAX
Nombre_Total_Annonces = COUNTROWS(fact_annonce)
```

## Prix moyen

```DAX
Prix_Moyen = AVERAGE(fact_annonce[price])
```

## Prix moyen par m²

```DAX
Prix_Moyen_m² = AVERAGE(fact_annonce[prix_m2])
```

## Surface moyenne

```DAX
Surface_Moyenne = AVERAGE(fact_annonce[surface])
```

## Prix médian

```DAX
Prix_Median = MEDIAN(fact_annonce[price])
```

---

# 📈 Dashboards Réalisés

# 📊 Dashboard 1 — Vue Globale du Marché

## Contenu

* Nombre total d’annonces
* Prix moyen du marché
* Répartition des annonces par ville
* Analyse globale des prix
* Filtres dynamiques

## Visualisations utilisées

* KPI Cards
* Bar Chart
* Pie Chart
* Scatter Plot
* Slicers

---

# 📊 Dashboard 2 — Analyse des Prix

## Contenu

* Distribution des prix
* Prix moyen par ville
* Prix moyen par m²
* Relation entre prix et surface

## Visualisations utilisées

* Histogramme
* Bar Chart
* Scatter Chart
* KPI Cards

---

# 📊 Dashboard 3 — Analyse Géographique

## Contenu

* Répartition géographique des annonces
* Carte interactive des villes
* Classement des villes les plus actives
* Analyse spatiale des prix

## Visualisations utilisées

* Map Visual
* Bar Chart
* KPI Cards
* Slicers

---

# 📊 Dashboard 4 — Analyse des Surfaces

> Le schéma BI ne contenant pas de données temporelles exploitables, une analyse des tendances temporelles n’a pas pu être réalisée.
> Cette partie a donc été remplacée par une analyse des surfaces immobilières.

## Contenu

* Surface moyenne
* Distribution des surfaces
* Prix selon la surface
* Comparaison des segments immobiliers

## Visualisations utilisées

* Histogramme
* Scatter Plot
* Bar Chart
* KPI Cards

---

# 🎛️ Filtres Dynamiques

Les dashboards intègrent plusieurs filtres interactifs :

* Ville
* Prix
* Surface
* Quartier

Tous les graphiques réagissent dynamiquement aux filtres sélectionnés.

---

# 📌 Principaux Insights

* Casablanca possède le plus grand nombre d’annonces
* Marrakech présente un prix moyen au m² élevé
* Les grandes surfaces ont généralement un prix/m² plus faible
* Certaines villes possèdent peu d’offres mais des prix élevés
* Le marché immobilier est fortement concentré dans les grandes villes marocaines

---

# ✅ Résultats du Projet

Ce projet a permis de :

* Transformer les données du Data Warehouse en dashboards interactifs
* Faciliter l’analyse du marché immobilier marocain
* Identifier les villes les plus actives et les zones les plus chères
* Produire des indicateurs décisionnels exploitables

---

# 📂 Livrables

* Fichier Power BI (.pbix)
* Documentation technique
* Rapport d’analyse
* Présentation PowerPoint

---

# 👩‍💻 Réalisé par

**Manal Bessar**

Projet Data Analyst — Analyse du Marché Immobilier Marocain avec Power BI


