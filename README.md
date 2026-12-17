# Analyse exploratoire des émissions de CO₂ et de la consommation énergétique dans le monde

**Auteur :** Fassar Ndour · Statistiques exploratoires · 17 décembre 2026

**Jeu de données :** co2_energie ([fiche](catalogue/co2_energie/FICHE.md))

## Question

Ce projet vise à étudier les relations entre la consommation énergétique,
les émissions de CO₂ par habitant et les caractéristiques géographiques
et socio-économiques des pays.

Les questions étudiées sont :

1. Existe-t-il une corrélation entre la consommation d'énergie par
   habitant et les émissions de CO₂ par habitant en 2022 ?

2. Comment les émissions de CO₂ par habitant varient-elles selon
   les régions du monde sur la période 1990-2024 ?

3. Existe-t-il une association entre la région géographique
   et le statut de pays moins avancé en 2022 ?

Les questions ont été ajustées au cours de l'analyse exploratoire
afin de correspondre aux analyses réalisées.

## Jeu de données

Le jeu de données `co2_energie` provient d'Our World in Data,
à partir du Global Carbon Budget, du Maddison Project,
d'Ember et de l'Energy Institute.

- **Source :** Our World in Data.
- **Licence :** CC BY 4.0 pour les données d'Our World in Data.
  Les données d'origine restent soumises aux conditions
  de leurs producteurs.
- **Date d'extraction :** 15 décembre 2026.
- **Dimensions initiales :** 7 805 lignes et 19 colonnes.
- **Période étudiée :** 1990-2024.
- **Nombre de pays et territoires :** 223.
- **Unité statistique :** un pays pour une année donnée.

Le jeu de données contient des informations sur les émissions
de CO₂, la consommation énergétique, la population, le PIB,
les régions géographiques et le mix électrique.

Pour les tests statistiques réalisés en 2022, 203 observations
complètes ont été retenues pour le test de Spearman et
222 observations pour le test du khi-deux.
Après la préparation des données, les 7 805 observations
et les 19 variables ont été conservées.

Les valeurs manquantes ont été prises en compte
en fonction des variables étudiées et des analyses réalisées.

## Reproduire l'analyse

```bash
git clone https://github.com/fassar-coumba/stats-exploratoires-ndour.git
cd stats-exploratoires-ndour
pip install -r requirements.txt
jupyter lab notebooks/analyse.ipynb
```

Puis, dans Jupyter : **Noyau → Redémarrer et tout exécuter**.

Les chemins relatifs permettent de reproduire les analyses
sur différents ordinateurs sans modifier les chemins
d'accès aux données.

## Résultats clés

1. **Relation entre la consommation énergétique et les émissions de CO₂ :**

   En 2022, le coefficient de corrélation de Spearman est de
   0,9658, avec une p-valeur de 7,53 × 10⁻¹²⁰.
   Ce résultat indique une très forte association positive
   entre la consommation énergétique et les émissions
   de CO₂ par habitant.

2. **Disparités géographiques des émissions de CO₂ :**

   Sur la période 1990-2024, les émissions médianes de CO₂
   par habitant sont de 6,67 tonnes en Europe contre
   0,35 tonne en Afrique, soit un écart de 6,32 tonnes
   par habitant.

3. **Association entre la région géographique et le statut de pays moins avancé :**

   En 2022, le test du khi-deux donne une statistique
   de 72,45 et un V de Cramér de 0,5713.
   Le test par permutation confirme l'existence d'une
   association statistiquement significative, avec une
   p-valeur d'environ 0,0001.

### Visualisation principale

![Relation entre la consommation énergétique et les émissions de CO₂](figures/correlation_energie_co2.png)

**Lecture de la figure :** les pays ayant une consommation
énergétique par habitant élevée tendent également à présenter
des émissions de CO₂ par habitant plus importantes.

Cette association ne permet cependant pas d'établir
une relation de causalité.

## Limites

- **Valeurs manquantes :** certaines observations ne disposent
  pas de données sur la consommation énergétique ou les
  émissions de CO₂. Leur exclusion peut introduire un biais
  de sélection.

- **Absence de causalité :** les associations statistiques
  observées ne permettent pas de démontrer des relations
  de cause à effet.

- **Variables explicatives non étudiées :** le PIB, le niveau
  d'industrialisation et le mix énergétique pourraient
  contribuer à expliquer les différences observées entre
  les pays. Certaines de ces variables sont disponibles
  dans le jeu de données, mais n'ont pas été intégrées
  aux analyses réalisées.

- **Dépendance temporelle :** un même pays apparaît plusieurs
  fois entre 1990 et 2024. Les observations ne sont donc pas
  nécessairement indépendantes. Pour limiter ce problème,
  les tests statistiques ont été réalisés uniquement
  sur l'année 2022.

- **Pondération des pays :** les statistiques descriptives
  ne sont pas pondérées par la population. Les petits pays
  et les pays fortement peuplés ont donc le même poids
  dans les comparaisons.

## Répartition du travail

Ce projet a été réalisé individuellement par Fassar Ndour.

Les différentes étapes du projet comprennent :

- La présentation du jeu de données.
- Le nettoyage et la préparation des données.
- L'analyse descriptive des variables quantitatives.
- L'analyse descriptive des variables qualitatives.
- Les croisements de variables et les visualisations.
- La réalisation des tests statistiques.
- La rédaction de la conclusion et des limites.
- La rédaction du README.
- La gestion du dépôt GitHub.

## Usage de l'IA

**Outil utilisé :** ChatGPT (OpenAI).


ChatGPT a été utilisé comme outil d'accompagnement
tout au long du projet pour :

- Comprendre les concepts et les méthodes statistiques.
- Générer, expliquer et corriger du code Python.
- Calculer les statistiques descriptives.
- Réaliser les visualisations graphiques.
- Comprendre les conditions d'application des tests statistiques.
- Mettre en œuvre le test de Spearman et le test du khi-deux.
- Calculer les tailles d'effet et réaliser un test par permutation.
- Comprendre les commandes Git et GitHub.

### Parties concernées

| Partie | Utilisation de l'IA |
|---|---|
| Partie 1 | Préparation et nettoyage des données |
| Partie 2 | Statistiques descriptives et visualisations |
| Partie 3 | Analyse des variables qualitatives |
| Partie 4 | Croisements de variables et corrélations |
| Partie 5 | Tests statistiques et test par permutation |


Les codes proposés ont été exécutés dans Jupyter Notebook.


## Sources

### Données

Our World in Data. *CO₂ and Greenhouse Gas Emissions dataset*
et *Energy dataset*.
https://github.com/owid/co2-data ;
https://github.com/owid/energy-data.
Licence CC BY 4.0.

- **Licence :** https://creativecommons.org/licenses/by/4.0/
- **Date d'extraction :** 15/12/2026.
- **Fiche du jeu de données :**
  [co2_energie](catalogue/co2_energie/FICHE.md).

### Bibliothèques Python

- Pandas : https://pandas.pydata.org/
- NumPy : https://numpy.org/
- Matplotlib : https://matplotlib.org/
- Seaborn : https://seaborn.pydata.org/
- SciPy : https://scipy.org/
- Statsmodels : https://www.statsmodels.org/

### Assistance IA

- ChatGPT (OpenAI) :
- Utilisation : génération et correction du code Python,
  compréhension des méthodes statistiques