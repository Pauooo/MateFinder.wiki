# Présentation du projet

## Contexte 

De nombreux jeux vidéos en ligne se jouent en équipe et il est parfois difficile de trouver des partenaires de jeux au moment où l'on souhaite y jouer. 


## Objectifs

L'application web MateFinder a pour objectif d'offrir un service en ligne de mise en relation immédiate de joueurs. Un joueur ou un groupe de joueur peuvent rechercher un ou des partenaires de jeu en fonctions de certans critères. Si des partenaires sont trouvés, les joueurs sont mis en relation grâce à une chatroom. 
Pendant le temps de la recherche des partenaires, le joueur se verra proposer des billets d'actualités ou du contenu informatif en lien avec sa recherche (jeu et langue principalement).


## Public visé

Le public visé est un public de particuliers ayant comme centre d'intérêt les jeux vidéo. 


## Lexique

* **Utilisateur/User**

Dans ce document, les termes utilisateur ou user désigneront l'utilisateur final qui fera la recherche de partenaire.

* **Matching**


* **Landing Page** ou **Landing**

Page d'accueil du site

# Arborescence - Plan du site

Le site MateFinder sera une application web monopage (single-page application) cependant elle aura l'architecture qui suit.
![schéma de l'architecture](https://github.com/Pauooo/MateFinder/blob/master/docs/architecture.svg)

Chaque rectangle blanc représente une vue et les flèches qui vont d'un rectangle à un autre seront des actions effectuées par l'utilisateur. 

# Identification

La landing est la seule "vue" de l'application où l'utilisateur n'est pas connecté. C'est sur la landing que l'utilisateur va pouvoir être dirigé soit vers l'interface d'identification s'il possède un compte, soit vers l'interface de création de compte s'il n'en possède pas.

### Création de compte

Lors de la création de compte l'utilisateur devra renseigner les champs suivants : 
* pseudo,
* e-mail,
* mot de passe,
* confirmation du mot de passe

Si ces champs sont correctement remplis, une confirmation de l'inscription s'affichera puis l'utilisateur sera redirigé vers l'interface de lancement de la recherche de partenaire de jeu.

### Identification

Lors de l'identification, l'utilisateur devra renseigner son pseudo et son mot de passe. Si les champs sont correctement remplis, l'utilisateur sera redirigé vers l'interface de lancement de la recherche de partenaire de jeu.
L'utilisateur pourra réinitialiser son mot de passe s'il clique sur "J'ai oublié mon mot de passe" 

# Fonctionnalités

## Recherche d'un partenaire de jeu

## Contenus adapté à la recherche du joueur

## Chatroom

## Modification du profil de l'utilisateur
