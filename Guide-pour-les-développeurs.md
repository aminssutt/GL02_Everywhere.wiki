# Guide pour les développeurs

## Table des Matières

1. [Organisation du Programme](#organisation-du-programme)
    - [Dépendances et modules](#dépendances-et-modules)
    - [Fichiers à modifier](#fichiers-à-modifier)
2. [Ajouter une Nouvelle Fonctionnalité](#ajouter-une-nouvelle-fonctionnalité)
    - [1. Mettre à Jour le Module Service](#1-mettre-à-jour-le-module-service)
    - [2. Ajouter une Nouvelle Commande CLI](#2-ajouter-une-nouvelle-commande-cli)
    - [3. Mettre à jour la documentation](#3-mettre-à-jour-la-documentation)
3. [Pistes d'Évolution](#pistes-dévolution)
    - [Amélioration de la Gestion des Erreurs](#amélioration-de-la-gestion-des-erreurs)
    - [Extension des Fonctionnalités](#extension-des-fonctionnalités)
    - [Optimisation des Performances](#optimisation-des-performances)
    - [Interface Utilisateur](#interface-utilisateur)

## Organisation du Programme
Le programme est organisé en plusieurs modules pour faciliter la maintenance et l'évolution du code. Voici une vue d'ensemble des principaux composants :

### Dépendances et modules
 - fs : Module Node.js pour les opérations de système de fichiers.
 - Parser : Module personnalisé pour analyser les fichiers .CRU.
 - Service : Module principal contenant la logique.
 - vega et vega-lite : Bibliothèques pour la génération de graphiques.
 - @caporal/core : Bibliothèque pour la gestion des commandes CLI.
### Fichiers à modifier
 - parser.js : Module pour analyser les fichiers .CRU.
 - service.js : Module contenant la logique métier.
 - cli.js : Fichier contenant la configuration des commandes CLI.
 - README.md : Documentation du projet

## Ajouter une Nouvelle Fonctionnalité
### 1. Mettre à Jour le Module Service
Ajoutez la logique de la nouvelle fonctionnalité dans le module Service. 
Créez une nouvelle méthode dans service.js contenant la logique.

### 2. Ajouter une Nouvelle Commande CLI
Ajoutez une nouvelle commande dans cli.js pour utiliser la nouvelle fonctionnalité via l'interface CLI. 

### 3. Mettre à jour la documentation
Mettez à jour le fichier README.md ainsi que le wiki GitHub pour ajouter la nouvelle fonctionnalité dans la documentation et le manuel utilisateur.

## Pistes d'Évolution
### Amélioration de la Gestion des Erreurs
 - Ajouter des messages d'erreur plus détaillés pour aider les utilisateurs à comprendre les problèmes.
 - Implémenter des logs pour faciliter le débogage.
### Extension des Fonctionnalités
 - Ajouter des commandes pour gérer les réservations de salles.
 - Intégrer des notifications pour les administrateurs lorsque des salles sont réservées ou libérées.
### Optimisation des Performances
 - Optimiser les algorithmes de recherche et de disponibilité pour améliorer les performances.
 - Utiliser des structures de données plus efficaces pour stocker les informations des salles.
### Interface Utilisateur
 - Développer une interface utilisateur web pour faciliter l'utilisation de la CLI.
 - Ajouter des fonctionnalités de visualisation pour les graphiques et les calendriers.