# **Projet JO Neo4J**
ALVAREZ Océane 

# Description du projet : 

Ce projet de l'UE "Gestion de données" a pour objectif de construire un graphe de connaissances (*Knowledge Graph*) sous `Neo4J` à partir de données relatives aux Jeux Olympiques.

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
├── code
│   └── script.sql
├── data
│   └── script_depart.sql
├── Projet_M2_BD.pdf
├── README.md
└── report
    └── ALVAREZ_Oceane_BD_report.pdf
```

# Outils utilisés :
.