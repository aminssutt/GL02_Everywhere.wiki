# Manuel Utilisateur pour la CLI de Gestion de Salles de Classes

Bienvenue dans le manuel utilisateur pour la CLI de gestion de salles de classes. Ce document vous guidera à travers les différentes fonctionnalités offertes par la CLI, vous expliquant comment utiliser chaque commande et ce que vous pouvez attendre de chaque fonctionnalité.

## Table des Matières

1. [Introduction](#introduction)
2. [Installation](#installation)
3. [Utilisation](#utilisation)
    - [Vérification de la Syntaxe d'un Fichier .CRU](#vérification-de-la-syntaxe-dun-fichier-cru)
    - [Recherche de Salles Associées à un Cours](#recherche-de-salles-associées-à-un-cours)
    - [Capacité d'une Salle](#capacité-dune-salle)
    - [Disponibilité d'une Salle](#disponibilité-dune-salle)
    - [Salles Disponibles pour un Créneau Horaires](#salles-disponibles-pour-un-créneau-horaires)
    - [Génération d'un Fichier iCalendar](#génération-dun-fichier-icalendar)
    - [Taux d'Occupation des Salles](#taux-doccupation-des-salles)
    - [Classement des Salles](#classement-des-salles)
4. [Exemples d'Utilisation](#exemples-dutilisation)

## Introduction

La CLI de gestion de salles de classes est un outil conçu pour aider les administrateurs et les enseignants à gérer efficacement les salles de classe. Elle permet de vérifier la syntaxe des fichiers .CRU, de rechercher des salles associées à des cours, de vérifier la capacité et la disponibilité des salles, de générer des fichiers iCalendar, et bien plus encore.

## Installation

Pour utiliser la CLI, vous devez d'abord l'installer. Assurez-vous d'avoir Node.js installé sur votre machine. Ensuite, suivez ces étapes :

1. Clonez le dépôt GitHub :
    ```sh
    git clone https://github.com/aminssutt/GL02_Everywhere.git
    ```
2. Accédez au répertoire du projet :
    ```sh
    cd GL02_Everywhere
    ```
3. Installez les dépendances :
    ```sh
    npm install
    ```

## Utilisation

### Vérification de la Syntaxe d'un Fichier .CRU

Pour vérifier la syntaxe d'un fichier .CRU, utilisez la commande suivante :

```sh
node cli.js check <chemin_du_fichier>
```
 - <chemin_du_fichier> : Chemin vers le fichier .CRU que vous souhaitez vérifier.

### Recherche de Salles Associées à un Cours
Pour rechercher les salles associées à un cours spécifique, utilisez la commande suivante :

```sh
node cli.js rechercheSalle <chemin_du_fichier> <nom_du_cours>
```
 - <chemin_du_fichier> : Chemin vers le fichier .CRU.
 - <nom_du_cours> : Nom du cours pour lequel vous souhaitez rechercher les salles.

### Capacité d'une Salle
Pour obtenir la capacité d'une salle spécifique, utilisez la commande suivante :
```sh
node cli.js capaciteSalle <chemin_du_fichier> <nom_de_la_salle>
```
- <chemin_du_fichier> : Chemin vers le fichier .CRU.
- <nom_de_la_salle> : Nom de la salle dont vous souhaitez connaître la capacité.

### Disponibilité d'une Salle
Pour vérifier la disponibilité d'une salle spécifique, utilisez la commande suivante :

```sh
node cli.js disponibiliteSalle <chemin_du_fichier> <nom_de_la_salle>
```
- <chemin_du_fichier> : Chemin vers le fichier .CRU.
- <nom_de_la_salle> : Nom de la salle dont vous souhaitez vérifier la disponibilité.

### Salles Disponibles pour un Créneau Horaires
Pour rechercher les salles disponibles pour un créneau horaire spécifique, utilisez la commande suivante :

```sh
node cli.js sallesDisponibles <chemin_du_fichier> <creneau_horaire>
```
 - <chemin_du_fichier> : Chemin vers le fichier .CRU.
 - <creneau_horaire> : Créneau horaire pour lequel vous souhaitez rechercher les salles disponibles (format HH:MM-HH:MM).

### Génération d'un Fichier iCalendar
Pour générer un fichier iCalendar pour un cours spécifique sur une période donnée, utilisez la commande suivante :

```sh
node cli.js genererICalendar <chemin_du_fichier> <date_debut> <date_fin> <nom_du_cours>
```
 - <chemin_du_fichier> : Chemin vers le fichier .CRU.
 - <date_debut> : Date de début de la période (format YYYY-MM-DD).
 - <date_fin> : Date de fin de la période (format YYYY-MM-DD).
 - <nom_du_cours> : Nom du cours pour lequel vous souhaitez générer le fichier iCalendar.

### Taux d'Occupation des Salles
Pour générer un graphique du taux d'occupation des salles, utilisez la commande suivante :

```sh
node cli.js tauxOccupation <chemin_du_fichier>
```
 - <chemin_du_fichier> : Chemin vers le fichier .CRU.

### Classement des Salles
Pour obtenir un classement des salles en fonction de leur capacité, utilisez la commande suivante :

```sh
node cli.js classementSalles <chemin_du_fichier> <ordre>
```
 - <chemin_du_fichier> : Chemin vers le fichier .CRU.
 - <ordre> : Ordre de classement (asc pour ascendant, desc pour descendant).

## Exemples d'Utilisation
### Exemple 1 : Vérification de la Syntaxe d'un Fichier .CRU

```sh
node cli.js check ./data.cru
```
### Exemple 2 : Recherche de Salles Associées à un Cours
```sh
node cli.js recherche-salle ./data.cru MC01
```
### Exemple 3 : Capacité d'une Salle
```sh
node cli.js capacite-salle ./data.cru P202
```
### Exemple 4 : Disponibilité d'une Salle
```sh
node cli.js disponibilite-salle ./data.cru B101
````
### Exemple 5 : Salles Disponibles pour un Créneau Horaires

```sh
node cli.js salles-disponibles ./data.cru 08:00-12:00
```
### Exemple 6 : Génération d'un Fichier iCalendar
```sh
node cli.js generer-icalendar ./data.cru 2024-10-01 2024-10-31 MC01
```
### Exemple 7 : Taux d'Occupation des Salles
```sh
node cli.js taux-occupation ./data.cru
```
### Exemple 8 : Classement des Salles
```sh
node cli.js classement-salles ./data.cru desc
```