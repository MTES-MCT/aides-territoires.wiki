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

## Modèle de maturité du partage de données



