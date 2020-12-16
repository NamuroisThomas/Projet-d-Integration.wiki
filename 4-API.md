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
L'API GET demandes by idCodePostal se trouve à l'URL : ``` http://62.210.130.145:3000/demandes?codePostal=[idCodePostal] ```, le paramètre [idCodePostal] est le code postal dont on souhaite les demandes.

#### GET demandes by idUtilisateur
Cette méthode permet de récupérer les différentes demandes d'un utilisateur spécifique.<br>
L'API GET demandes by idUtilisateur se trouve à l'URL : ``` http://62.210.130.145:3000/demandes?utilisateur=[idUtilisateur] ```, le paramètre [idUtilisateur] est l'id de l'utilisateur dont on souhaite les demandes.

### GET demandes acceptées
Cette méthode permet de récupérer les différentes demandes déjà acceptées, présentes en base de données.
L'API GET demandes acceptées se trouve à l'URL : ``` http://62.210.130.145:3000/demandeAcceptee ```.

### GET demandes non acceptées
Cette méthode permet de récupérer les différentes demandes pas encore acceptées, présentes en base de données.
L'API GET demandes non acceptées se trouve à l'URL : ``` http://62.210.130.145:3000/demandeNonAcceptee ```.

### GET demandes defraiement
Cette méthode permet de récupérer les différentes demandes ayant un défraiement, présentes en base de données.
L'API GET demandes defraiement se trouve à l'URL : ``` http://62.210.130.145:3000/demandeDefraiement```.






## API POST

### POST inscription
Cette méthode permet d'inscrire un nouvel utilisateur dans la base de données.<br>
L'API POST inscription se trouve sur l'URL : ``` http://62.210.130.145:3000/inscription```. Le formulaire passé en argument doit contenir les champs suivants : 
- formInscriptionNom : qui contient le nom du nouvel utilisateur
- formInscriptionPrenom : qui contient le prénom du nouvel utilisateur
- formInscriptionMail : qui contient le mail du nouvel utilisateur
- formInscriptionTel : qui contient le numéro de télephonne du nouvel utilisateur
- formInscriptionMdp : qui contient le condensat du mot de passe du nouvel utilisateur

### POST profil
Cette méthode permet à un utilisateur de modifier certaines données de son profil.<br>
L'API POST profil se trouve à l'URL : ``` http://62.210.130.145:3000/profil```. Le formulaire passé en argument doit contenir les champs suivants :
- formProfilIdUtilisateur : l'id de l'utilisateur dont il faut changer les données 
- formProfilMailUtilisateur : permettant de changer son adresse mail
- formProfilTelUtilisateur : permettant de changer son numéro de téléphone
- formProfilDescriptionUtilisateur : permettant de changer sa description

### POST demande 
Cette méthode permet d'ajouter une demande dans la base de données.<br>
L'API POST demande se trouve sur l'URL : ``` http://62.210.130.145:3000/demande```. Le formulaire passé en argument doit contenir les champs suivants : 
- formDemandeTitre : le titre de la demande
- formDemandeDescription : la description plus précise de la demande
- formDemandeDate : la date pour laquelle on souhaite que la demande soit faite
- formDemandeIdUtilisateur : l'id de l'utilisateur qui fait la demande
- formDemandeIdCategorie : l'id de la catégorie à laquelle la demande appartient
- formDemandeDefraiement : si la demande propose un défraiement ou non
- formDemandeIdCodePostal : le code postal du lieu où la demande se fait

### POST accepteDemande by idDemande
Cette méthode permet d'attribuer une demande à un aidant.<br>
L'API POST accepteDemande se trouve à l'URL :  ``` http://62.210.130.145:3000/accepteDemande```. Le formulaire passé en argument doit contenir les champs suivants : 
- formAccepteDemandeIdAccepteur: l'id de l'utilisateur qui accepte la demande
- formAccepteDemandeIdDemande : l'id de la demande qui est acceptée

### POST desaccepteDemande by idDemande
Cette méthode permet de désattribuer une demande.<br>
L'API POST desaccepteDemande se trouve à l'URL :  ``` http://62.210.130.145:3000/desaccepteDemande```. Le formulaire passé en argument doit contenir les champs suivants : 
- formAccepteDemandeIdDemande : l'id de la demande qui est acceptée


## API DELETE
### DELETE demande by id
Cette méthode permet de supprimer une demande de la base de données.<br>
L'API DELETE demande se trouve à l'URL : ``` http://62.210.130.145:3000/demande?idDemande=[idDemande]``` , le paramètre [idDemande] permet de spécifier l'id de la demande que l'on souhaite supprimer.

