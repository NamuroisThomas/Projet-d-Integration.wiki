# API

## Méthode et pourquoi
###### explication à faire
api en externe (route)
pourquoi ce genre ?

## Racine de l'API

la racine de notre API se trouve sur l'URL: 
``` http://62.210.130.145:3000/ ```  
## API GET

Les requêtes GET vont permettre d'obtenir les informations stockées dans la base de données.
### GET user by mail

L'API GET user by mail se trouve sur l'url: ``` http://62.210.130.145:3000/utilisateur?mail=[mailUtilisateur] ```

Obtention du nom et du prénom de l'utilisateur sur base de son mail dans la table utilisateurs

### GET mdp by mail

L'API GET mdp by mail se trouve sur l'url: ``` http://62.210.130.145:3000/utilisateur?mail=[mailUtilisateur] ```

Obtention de mot de passe de l'utilisateur sur base de son mail dans la table utilisateurs

### GET demande all

L'API GET demande all se trouve sur l'url: ``` http://62.210.130.145:3000/demandes ```

obtention d'une liste de toute les demandes 

### GET demande by id 

L'API GET demande by id se trouve sur l'url: ``` http://62.210.130.145:3000/demandes?idDemande=[id] ```

obtention d'une demande sur base de son id dans la table demande 

### GET mail Exist

L'API GET mail Exist se trouve sur l'url: ``` http://62.210.130.145:3000/mailExist?mail=[mailUtilisateur] ```

obtention de toutes les données d'un utilisateur sur base du mail, permet aussi de voir si le mail à déjà été encodé dans la base de donnée 

## API POST

### POST inscription

L'API POST inscription se trouve sur l'url: ``` http://62.210.130.145:3000/mailExist?mail=[mailUtilisateur] ```

dans le cadre du projet cela nous permettra d'envoyer les données du formulaire d'inscription vers la table utilisateur  

### POST demande 

dans le cadre du projet cela nous permettra d'envoyer les données du formulaire de création de demande d'aide vers la table demandes 

### POST demandeAccepte by demande

dans le cadre du projet cela nous permettra d'envoyer à la base de données le fais que la tache est acceptée par un autre utilisateur 

### POST avertissements by mail

dans le cadre du projet cela nous permettra de mettre un avertissement à un utilisateur en fonction de son mail
--> cet avertissement 


## API DELETE


