# Projet – Qualité des données : Architecture Bronze / Silver / Gold

## Présentation

Ce projet a été réalisé dans le cadre d'un exercice de Data Science portant sur la qualité des données.

L'objectif est de mettre en œuvre une architecture **Bronze / Silver / Gold** à partir du jeu de données **Customer Personality Analysis** afin de préparer des données fiables pour l'analyse décisionnelle.

---

## Objectifs du projet

- Découvrir un jeu de données brut (Bronze)
- Réaliser un audit de qualité des données
- Nettoyer les données (Silver)
- Produire des indicateurs métiers (Gold)
- Documenter les traitements réalisés

---

## Structure du projet

```
qualite_donnees_bronze_silver_gold/

├── data/
│   ├── bronze/
│   │   └── marketing_campaign.csv
│   │
│   ├── silver/
│   │   └── customer_silver.csv
│   │
│   └── gold/
│       ├── gold_indicateurs.csv
│       ├── gold_education.csv
│       ├── gold_achats.csv
│       └── gold_segments.csv
│
├── notebooks/
│   └── qualite_donnees.ipynb
│
├── rapports/
│   └── Rapport_Qualite.docx
│
├── requirements.txt
└── README.md
```

---

## Étapes réalisées

### Couche Bronze

- Import du jeu de données
- Analyse de la structure
- Identification des colonnes
- Audit de qualité

### Couche Silver

- Suppression des doublons
- Traitement des valeurs manquantes
- Conversion des dates
- Détection et traitement des valeurs aberrantes

### Couche Gold

Création d'indicateurs métiers :

- Nombre total de clients
- Revenu moyen
- Répartition par niveau d'éducation
- Montant moyen des achats par catégorie
- Répartition des clients par situation familiale

---

## Technologies utilisées

- Python 3
- Pandas
- NumPy
- Google Colab
- Visual Studio Code

---

## Jeu de données

Customer Personality Analysis

Source :
https://www.kaggle.com/datasets/imakash3011/customer-personality-analysis

---

## Auteur

Sheryne NOURINE & Basma BELARBI

