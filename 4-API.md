# API

La documentation de l'API a été faite avec Postman et est disponible à l'adresse suivante.
https://documenter.getpostman.com/view/10844583/TVmPBckR#98563ab7-2913-4c7f-9f76-f44947749084

L'API a également été testée via Postman. Des tests de rapidité, status et contenu ont été effectués.
![Test API](https://user-images.githubusercontent.com/50208294/102009683-61e8a980-3d39-11eb-8ca9-1633f8f3e2dc.PNG)




## Racine de l'API

Notre API se trouve sur notre serveur, elle est accesible via le port 3000 de celui-ci. <br>
L'URL d'accès est : ``` http://62.210.130.145:3000/ ```  ou  ``` needhelpephec.site:3000/ ```

## API méthodes GET
Les requêtes GET vont permettre d'obtenir les informations stockées dans la base de données, parfois il est possible de spécifier des paramètres afin de limiter les données qui sont retournées. Les informations retournées sont au format JSON avec un champ pour le code, le message d'erreur le cas échéant et les données.

### GET user by mail
Cette méthode permet de retourner les informations sur un utilisateur à partir de son adresse mail.<br>
L'URL d'accès est : ``` http://62.210.130.145:3000/utilisateur?mail=[mailUtilisateur] ``` <br>
Le paramètre qu'il faut fournir est l'email de l'utilisateur ''[mailUtilisateur]'' dont on veut les informations.<br>
Les informations retournées sont l'_idUtilisateur_, le _nomUtilisateur_, le _prenomUtilisateur_, le _mailUtilisateur_, le _telUtilisateur_, le _mdpUtilisateur_, l'_idStatus_, la _descriptionUtilisateur_ et le nombre d'_avertissementUtilisateur_ .


### GET mail Exist
Cette méthode permet de savoir si le mail passé en argument est déjà présent dans la base de données.<br>
L'API GET mail Exist se trouve sur l'URL : ``` http://62.210.130.145:3000/mailExist?mail=[mailUtilisateur] ``` <br>
Les informations retournées sont l'_idUtilisateur_, le _nomUtilisateur_, le _prenomUtilisateur_, le _mailUtilisateur_, le _telUtilisateur_, le _mdpUtilisateur_, l'_idStatus_, la _descriptionUtilisateur_ et le nombre d'_avertissementUtilisateur_ si le mail existe déjà, sinon un code erreur est retourné pour signifier que le mail n'existe pas dans la base de données.



### GET demandes
Cette méthode permet de récupérer les différentes demandes présentes en base de données. Elle peut prendre des paramètre ou non. Son URL principale est  ``` http://62.210.130.145:3000/demandes ```.
Aucun paramètre n'étant spécifié, toutes les demandes seront retournées.

Les informations retournées pour chaque demande sont l'_idDemande_, le _titreDemande_, la _descriptionDemande_, la _dateDemande_, le _nom et prénom_ de l'utilisateur faisant la demande, le _nomCatégorie_ à laquelle la demande appartient, l'_idCodePostal_, le _defraiementDemande_, le status _accepteDemande_, le _nom et prénom_ de l'utilisateur ayant accepté la demande.

Afin de limiter les résultats, on peut spécifier des paramètres : 
- l'id de la demande
- l'id de la catégorie à laquelle les demandes appartiennent
- l'id du code postal auquel les demandes apparatiennent
- l'id de l'utilisateur ayant fait la demande

#### GET demandes by id 
Cette méthode permet de récupérer les données sur une demande particulière sur base de son id.<br>
L'API GET demandes by id se trouve sur l'URL : ``` http://62.210.130.145:3000/demandes?idDemande=[id] ```, le paramètre [id] permet de spécifier l'id de la demande.

#### GET demandes by idCategorie
Cette méthode permet de récupérer les différentes demandes qui ont une catégorie spécifiée.<br>
L'API GET demandes by idCateg se trouve à l'URL : ``` http://62.210.130.145:3000/demandes?idCateg=[idCateg] ```, le paramètre [idCateg] est l'id de la catégorie dont on souhaite les demandes.

#### GET demandes by idCodePostal
Cette méthode permet de récupérer les différentes demandes qui ont un code postal spécifique.<br>
L'API GET demandes by idCodePostal se trouve à l'URL : 


## API POST

### POST inscription

L'API POST inscription se trouve sur l'URL : ``` http://62.210.130.145:3000/inscription```

dans le cadre du projet cela nous permettra d'envoyer les données du formulaire d'inscription vers la table utilisateur  

### POST demande 

L'API POST inscription se trouve sur l'URL : ``` http://62.210.130.145:3000/demandes```

dans le cadre du projet cela nous permettra d'envoyer les données du formulaire de création de demande d'aide vers la table demandes 

### POST demandeAccepte by demande

dans le cadre du projet cela nous permettra d'envoyer à la base de données le fais que la tache est acceptée par un autre utilisateur 

### POST avertissements by mail

dans le cadre du projet cela nous permettra de mettre un avertissement à un utilisateur en fonction de son mail
--> cet avertissement 


## API DELETE


