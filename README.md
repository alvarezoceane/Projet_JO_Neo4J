# **Projet JO Neo4J**
ALVAREZ Océane 

# Description du projet : 

Ce projet de l'UE "Gestion de données" a pour objectif de construire un graphe de connaissances (*Knowledge Graph*) sous `Neo4J` à partir de données relatives aux Jeux Olympiques.

Le graphe représente les éditions des Jeux, les villes organisatrices, les sports, les disciplines, les épreuves, les athlètes, les pays, les médailles, les tweets associés et les hashtags.

![Image du graphe](rapport/graphe.png)

Le projet s’intéressera aux jeux d’été des éditions de 2008 à 2020 pour éviter une surcharge du graphe.

# Organisation du Git
Ce git s'organise autour de quatre dossiers : 
* Le répertoire `data` où se trouve les données (csv).
* Le dossier `report` où le rapport de l'étude est présent.
* Le dossier `scripts` contenant les deux notebooks de la partie Modélisation et Visualisation. 


# Lancer l'analyse : 

**Remarque** : Les notebooks ont été implémentés sur Google Colab en utilisant les csv stockés sur Google Drive et présents sur ce Git. Si vous souhaitez les réexécuter, il faudra adaptez les chemins des fichiers à votre environnement ou ajouter une cellule sur chaque notebook pour importer directement les scripts disponibles.

Depuis la racine du dépot sous Jupyter notebook, Jupyterlab ou sur Google Colab, lancez les notebook dans l'ordre : 

```
jupyter lab scripts/Importation.ipynb 
jupyter lab scripts/Visualisation.ipynb

```
Packages : `google.colab`, `pandas`, `ast`, `matplotlib`, `matplotlib.pyplot`, `numpy`, `random`, `seaborn`, `neo4j`, `os` et `re`. 


# Architecture du dépôt : 

```
.
├── data
│   ├── Olympic_Athlete_Bio.csv
│   ├── Olympic_Athlete_Event_Results.csv
│   ├── Olympic_Games_Medal_Tally.csv
│   ├── Olympic_Results.csv
│   ├── Olympics_Country.csv
│   └── Olympics_Games.csv
├── PROJET_Neo4J.pdf
├── rapport
│   ├── graphe.png
│   └── Rapport.pdf
├── README.md
└── scripts
    ├── Importation.ipynb
    └── Visualisation.ipynb
```

# Outils utilisés :
Google Drive, Google Colab, Cypher et Neo4J.