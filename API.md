# API

## Racine de l'API

Notre API se trouve sur notre serveur, elle est accesible via le port 3000 de celui-ci. L'URL d'accès est :  
``` http://62.210.130.145:3000/ ```  ou  ``` needhelpephec.site:3000/ ```

## API méthodes GET
Les requêtes GET vont permettre d'obtenir les informations stockées dans la base de données, parfois il est possible de spécifier des paramètres afin de limiter les données qui sont retournées.
### GET user by mail
Cette méthode permet de retourner les informations sur un utilisateur à partir de son adresse mail.
L'URL d'accès est : ``` http://62.210.130.145:3000/utilisateur?mail=[mailUtilisateur] ```
Le paramètre qu'il faut fournir est l'email de l'utilisateur dont on veut les informations.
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


