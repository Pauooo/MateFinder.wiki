# Spécifications fonctionnelles

## Scenarii d'utilisation : user stories

### Accueil/Landing
* En tant qu'utilisateur non connecté j'ai besoin de deux boutons "sign-up"/"sign-in" afin de pouvoir choisir si je m'identifie ou si je crée un compte.

* En tant qu'utilisateur non connecté si j'ai cliqué sur "sign-up", j'ai besoin d'un formulaire de création de compte afin de me je crée un compte.

## Fonctionnalités et autorisations : use cases

## Description de l'interface : wireframes
* version beta 0.1
[premier modèle](https://github.com/Pauooo/MateFinder/blob/master/MF-coloredframes-v0.png)
   

## Les règles de gestion

* Un utilisateur ne peut pas faire deux recherches en même temps

# Spécifications techniques

## Technologies utilisées

### Back

* Techno principale : **NodeJS**
* **ExpressJS** (pour faciliter l'utilisation de NodeJS)
* **Socket.io** (pour l'échange avec le Front)
* **MongoDB** (Base De Données)
* https://nodemailer.com/about/
### Front

* Techno principale : **ReactJS**
* **Redux** (Gestion de state/Middleware)
* **React-Router** (Gestion des vues)
* **Socket.io-client** (pour l'échange avec le Back)

## Dictionnaire des données

| Name    |     Type     |   Default      | Other |
| ------------- | -------------   | --------- | --------- |
| **Users**       |          |         |  |
| id     | *int* |  | Auto-increment |
| username | *VARCHAR(255)* |  |  |
| email | *VARCHAR(255)* |  |  |
| password | *VARCHAR(255)* |  |  |
| room_id | *int* | -1 |  |
| date_signup | *DATE* | current date |  |
| **Rooms** |  |  |  |
| id | *int* |  | Auto-increment |
| max_user | *int* |  |  |
| current_user | *int* |  |  |
| open | *bool* | true |  |
| **Messages** |  |  |  |
| id | *int* |  | Auto-increment |
| user_id | *int* |  |  |
| room_id | *int* |  |  |
| message | *VARCHAR(255)* |  |  |
| date | *DATE* | current date |  |
| ip_address | *int* |  |  |
| **Games** |  |  |  |
| id | *int* |  | Auto-increment |
| name | *VARCHAR(255)* |  |  |
| formats | *VARCHAR(255)* |  |  | |

## Modèle conceptuel des données


![MCD - MateFinder](https://github.com/Pauooo/MateFinder/blob/master/docs/MCD%20-%20MateFinder.svg)
