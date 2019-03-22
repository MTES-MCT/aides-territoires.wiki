Cette page permet de lister quelques uns des problèmes techniques rencontrés lors de la récupération automatique de données (*scraping*) et les moyens mis en place pour les contourner.

## Introduction

Aides-territoires a pour but de centraliser les données concernant des aides proposées par de nombreux acteurs (Europe, régions, départements, Ademe, agences de l'eau, État via les services déconcentrés, etc.).

Pour ce faire, un des défis majeurs est d'accéder aux données, publiées par les apporteurs sous d'innombrables schémas différents.

## Détails techniques

Le site Aides-territoires fonctionne comme un répertoire d'« Aides » ; chaque Aide dispose de sa propre url sur le site.

Techniquement, une aide est modelisée par un jeu de données structuré par des « champs » prédéfinis. Ainsi, pour chaque aide, nous renseignons différents champs requis ou facultatifs : 

 - titre
 - description
 - apporteurs de l'aide
 - périmètre
 - conditions d'éligibilité
 - type d'aide
 - date d'ouverture du guichet pour le dépôt de dossier
 - …

Cette structure sert plusieurs objectifs : 

 - disposer de suffisamment de données sur chaque aide proposée sur le site ;
 - assurer un rendu suffisamment homogène.

## Objectif de récupération de données

Afin de remplir les objectifs du site, il nous faut référencer un très grand nombre d'Aides, proposées par de nombreux apporteurs.

Vue la quantité de données en jeu, il n'est pas possible d'assurer une saisie et mise à jour manuelle des aides présentes sur le site. Pour pallier cette impossibilité, nous avons mis en place un traitement automatisé de données qui nous permet de récupérer des aides publiées par différents apporteurs.

Chaque apporteur décide de publier ses aides d'une façon spécifique. Ainsi, il n'est pas possible de développer un mécanisme universel qui permettrait de récupérer des aides pour tous les apporteurs qui nous concernent. L'identification d'une nouvelle source de données donne lieu au développement d'un processus de traitement spécifique.

## Processus de mise en place d'un traitement automatique

La mise en place d'un processus automatique d'import de données depuis une source tierce est le suivant : 

1. Identifier la source de la donnée. À quelle(s) url(s) sont publiées les aides à importer ?
1. Évaluer la qualité de la donnée. L'apporteur publie-t-il suffisament de détail sur les aides pour que l'on puisse les re-publier ?
1. Évaluer le modèle de partage de données (API, publication sur site web, lien vers des pdfs). Quelle sera la complexité technique d'analyse et de récupération des données.
1. Évaluer la fréquence de mise à jour de données. À quel intervalle faut-il ré-importer les données ?
1. Mise en place d'une *pipeline* d'import des données.
   - Téléchargement et récupération des données.
   - Nettoyage et mise en forme des données.
   - Analyse et découpuage des données en différent champs structurés.
   - Import des données et création d'Aides dans notre propre base.
   - Envoi des données vers l'interface de contribution manuelle.

## Modèle de maturité du partage de données

En fonction du mode de publication mis en place par un apporteur donnée, le traitement décrit plus haut donnera un résultat plus ou moins qualitatif.



