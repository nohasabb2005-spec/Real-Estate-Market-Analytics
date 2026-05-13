# 🏠 Analyse du Marché Immobilier au Maroc avec Power BI

## 📌 Description du Projet

Ce projet consiste à analyser le marché immobilier marocain à l’aide de Microsoft Power BI.  
L’objectif est de transformer des données immobilières en tableaux de bord interactifs permettant d’explorer :

- les prix immobiliers,
- les tendances du marché,
- la répartition géographique,
- les indicateurs clés de performance (KPI).

Le projet utilise plusieurs visualisations interactives afin d’aider à la prise de décision et à l’analyse du marché immobilier.

---

# 🛠️ Outils Utilisés

- Microsoft Power BI
- Power Query
- DAX
- Excel / CSV
- Data Visualization

---

# 📊 Dashboards Réalisés

## 📍 Dashboard 1 — Vue Globale du Marché

- Nombre total d’annonces
- Prix moyen du marché
- Surface moyenne
- Prix par surface
- Répartition des annonces par ville
- Évolution temporelle des annonces
- Filtres interactifs (ville, année)

---

## 💰 Dashboard 2 — Analyse des Prix Immobiliers

- Prix maximum
- Prix minimum
- Prix médian
- Prix moyen
- Distribution des prix
- Prix moyen par ville
- Prix moyen par quartier
- Prix moyen par étage
- Prix moyen par chambres
- Évolution des prix selon les années

---

## 🌍 Dashboard 3 — Analyse Géographique

- Carte interactive des prix
- Répartition des annonces par ville
- Prix moyen par ville
- Nombre total de villes
- Nombre de quartiers
- Filtres dynamiques

---

## 📈 Dashboard 4 — Analyse des Tendances du Marché Immobilier

- Prix moyen actuel
- Croissance des prix
- Nombre d’annonces
- Prix moyen par m²
- Évolution du prix/m²
- Dynamique des classements immobiliers
- Tendance des prix selon le nombre de pièces

---

# 🧩 Modélisation des données (Star Schema)

## 📊 Table de faits

### Fact_Annonce
Table centrale contenant les mesures du marché immobilier :

- Prix
- Surface
- Prix par m²
- ID Temps
- ID Localisation
- ID Caractéristiques

👉 Représente les annonces immobilières.

---

## 📚 Tables de dimensions

### Dim_Localisations
- ID Localisation
- Ville
- Quartier

---

### Dim_Temps
- ID Temps
- Année


---

### Dim_Caracteristiques
- ID Caractéristiques
- Nombre de chambres
- Étage


---

## 🔗 Relations

- Fact_Annonce → Dim_Localisations (Many-to-One)
- Fact_Annonce → Dim_Temps (Many-to-One)
- Fact_Annonce → Dim_Caracteristiques (Many-to-One)

---

## 🎯 Avantages du modèle

- Meilleure performance Power BI
- Analyse rapide et flexible
- Réduction de la redondance
- Structure optimisée pour les dashboards
- Facilité d’utilisation des filtres (slicers)

---

# 📌 Fonctionnalités

- Visualisations interactives  
- KPI dynamiques  
- Filtres et slicers  
- Analyse temporelle  
- Analyse géographique  
- Analyse comparative  
- Dashboard professionnel Power BI  

---

# 📂 Structure du Projet
│
├── immobilier.pbix
│
├── images/
│ ├── dashboard1.png
│ ├── dashboard2.png
│ ├── dashboard3.png
│ └── dashboard4.png
│
├── README.md
