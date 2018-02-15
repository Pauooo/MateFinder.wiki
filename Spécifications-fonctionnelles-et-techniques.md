# Spécifications fonctionnelles

## Scenarii d'utilisation : user stories

## Fonctionnalités et autorisations : use cases

## Description de l'interface : wireframes
   
## Les règles de gestion

* Un utilisateur ne peut pas faire deux recherches en même temps

# Spécifications techniques

## Technologies utilisées

outils et librairies: 

## Dictionnaire des données

Users
* id
* username
* email
* password
* room_id : par défaut -1 car pas dans une room, une fois qu'il est mis dans une room : entier positif
* date_signup

Rooms
* id
* max_users
* current_users
* open

Messages
* id
* user_id
* room_id
* message
* date
* ip_address
 
Games
* id
* name
* min_players
* max_players

## Modèle conceptuel des données

![MCD](https://github.com/Pauooo/MateFinder/blob/master/docs/MCD%20-%20MateFinder.svg)

