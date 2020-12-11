# Titre : NeedHelp?

# Besoins :

## 1. Accueil
- 1.1. Je dois pouvoir accéder à la page d'inscription à l'aide d'un bouton
- 1.2. Je dois pouvoir accéder à la page de connection à l'aide d'un bouton
## 2. Inscription
- 2.1. Je dois pouvoir avoir un formulaire à la création de mon compte 
- 2.2. Je dois pouvoir voir mon profil à tout moment
- 2.3. Je dois pouvoir modifier mon profil à tout moment
## 3. Connection
- 3.1. Je dois pouvoir entrer les données permettant de me connecter à mon compte
## 4. Demandes
- 4.1. Je dois pouvoir un bouton me permettant de créer une demande
- 4.2. Je dois avoir un formulaire me permettant de créer ma demande 
- 4.3. Je dois voir la totalité des demandes faites par les différents utilisateurs
- 4.4. Je dois pouvoir cliquer sur une demande pour voir les informations complémentaires de celle-ci, ainsi qu'un bouton me permettant d'accepter la demande
- 4.5. Je dois pouvoir filtrer les différents demandes en fonction de mes envies
## 5. Communication
- 5.1. Je dois avoir un chat écrit avec le commenditaire dans le cas où j'accepte la demande 
- 5.2. Je dois pouvoir appeler avec l'application le commenditaire dans le cas où j'accepte la demande 	
## 6. Localisation
- 6.1. Je dois avoir l'addresse(dans sa page d'information/via la communication) du commenditaire pour savoir oú me rendre
- 6.2. Je dois avoir un gps me guidant au lieu de la demande via l'application
## 7. Évaluation/Signalisation
- 7.1. Je dois pouvoir évaluer la prestation d'un utilisateur aprés qu'il ait réalisé sa tâche
- 7.2. Je dois pouvoir signaler un utilisateur en cas d'abus 
- 7.3. Je dois pouvoir ajouter une description à la signalisation
- 7.4. Je dois pouvoir supprimer/bloquer un utilisateur malveillant
- 7.5. je dois pouvoir contacter un administrateur du site en cas de problèmes ou de bugs.
	
# Userstories : 

### _**-US01 : inscription (web)**_

En tant qu’utilisateur, je souhaite pouvoir m’inscrire, afin de pouvoir me créer un compte et d'accéder aux fonctionnalités du site web.

<details>
<summary> Détail </summary>

_Description :_ <br>
L’inscription devrait se faire à partir d’un bouton présent sur le site web, il doit rediriger les utilisateurs à une page d’inscription présentant un formulaire où ils pourront rentrer des informations à leur sujet.
Par exemple : nom, prénom, adresse mail, téléphone, mot de passe ainsi qu’une confirmation du mot de passe pour être sûr de ne pas s’être trompé précédemment.
L’adresse mail et le numéro de téléphone sont unique donc si l'un d'eux est déjà présent dans la base de données, l'inscription sera refusée. 
Si le formulaire n’est pas rempli, le bouton d’envoi n’est pas cliquable. 
En cas de problème au niveau de la complétion du formulaire, le site web affichera un pop-up contenant un message d’erreur.
Lors de l’envoi, un pop-up avec le message « inscription complété. » et lorsque le bouton ‘ok’ du pop-up est cliqué, la page se rafraichi 

La méthode utilisé lors de l’inscription est la méthode post Inscription venant de l’API. Cette méthode demande à l’utilisateur de rentrer les informations suivantes : nom, prénom, téléphone, mail et mot de passe. <br>

_Maquette :_ <br>
![inscription](https://github.com/NamuroisThomas/Projet-d-Integration/blob/BrianL/CodeWeb/src/assets/img/svg/inscription.png)
<br>
(François Temmerman). 
</details>

---

### **_-US01 Bis : inscription (mobile)_**

En tant qu’utilisateur, je souhaite avoir accès à un formulaire [d'inscription](https://github.com/NamuroisThomas/Projet-d-Integration/blob/master/Documents/Maquettes%20appli/inscription.JPG) afin de pouvoir créer mon compte et d’avoir accès aux différentes fonctionnalités de l’application mobile.

<details>
<summary> Détail </summary>

_Description :_ <br>
L’inscription devrait se faire à partir d’un bouton présent sur [l'accueil](https://github.com/NamuroisThomas/Projet-d-Integration/blob/master/Documents/Maquettes%20appli/Accueil.JPG) de l'application, il doit rediriger les utilisateurs à une page d’inscription présentant un formulaire où ils pourront rentrer les informations suivantes à leur sujet.
nom, prénom, adresse mail, téléphone, mot de passe ainsi qu’une confirmation du mot de passe pour être sûr de ne pas s’être trompé précédemment.
L’adresse mail et le numéro de téléphone sont unique donc si l'un d'eux est déjà présent dans la base de données, l'inscription sera refusée. 
Si le formulaire n’est pas rempli, le bouton d’envoi est cliquable, mais un message d’erreur « saisie incorrecte » apparaitra au-dessus du bouton. 
En cas de problème au niveau de la complétion du formulaire, l'application affichera un message d’erreur « saisie incorrecte ».

La méthode utilisée lors de l'inscription est la récupération des informations via des classes java, ainsi que l'utilisation d'un script php afin d'envoyer directement sur la base de données.

</details>

---
	
### **_-US02 : connexion (web)_**

En tant qu’utilisateur, je souhaite pouvoir me connecter à mon compte sur le site, afin d'avoir accès à toutes les fonctionnalités de celle-ci.

<details>
<summary>Détail</summary>

_Description :_ <br>
La connexion devrait se faire à partir d’un bouton présent sur le site web, il doit rediriger les utilisateurs à une page de connexion présentant un formulaire où ils pourront rentrer leur adresse mail et leur mot de passe afin de pouvoir avoir accès à leur compte.
Si l’un des champs n’est pas complet, le bouton de connexion n’est pas cliquable.
Si l’adresse mail n’est pas connue, le site affiche un pop-up avec l’information « mail inexistant vous devez créer un compte. ». 
Si l’adresse est correcte, mais que le mot de passe est incorrect, le site affiche un pop-up avec l’information « mot de passe incorrect. ». 
Lors de l’envoi, un pop-up s’affiche avec le message « connexion… » lorsque le bouton ‘ok’ du pop-up est cliqué, la page se rafraichi et un bouton de déconnexion apparait.  

La méthode utilisé lors de la connexion est la méthode GET mailExist de venant de l’API. Cette API va rechercher toutes les informations d’un utilisateur en fonction du mail envoyé. 

_Maquette :_ <br>
![connexion](https://github.com/NamuroisThomas/Projet-d-Integration/blob/BrianL/CodeWeb/src/assets/img/svg/connexion.png)
![deconnexion](https://github.com/NamuroisThomas/Projet-d-Integration/blob/BrianL/CodeWeb/src/assets/img/svg/deconnexion.png)
<br>

</details>

---

### **_-US02 bis : connexion (mobile)_**

En tant qu’utilisateur, je souhaite pouvoir me [connecter](https://github.com/NamuroisThomas/Projet-d-Integration/blob/master/Documents/Maquettes%20appli/Connexion.JPG) à mon compte sur l'application mobile, afin d'avoir accès à toutes les fonctionnalités de celle-ci.

<details>
<summary> Détail </summary>

_Description :_ <br>
La connexion devrait se faire à partir d’un bouton présent sur la page d'accueil de l’application mobile, il doit rediriger les utilisateurs à une page de connexion présentant un formulaire où ils pourront rentrer leur adresse mail et leur mot de passe afin de pouvoir avoir accès à leur compte.
Si l’un des champs n’est pas complet, le bouton de connexion est cliquable, mais un message d’erreur apparaîtra « saisie incorrect ».
Si l’adresse mail n’est pas connue, l’application affiche un message avec l’information « mail inconnu ». 
Si l’adresse est correcte, mais que le mot de passe est incorrect, l’application affiche un pop-up avec l’information « mot de passe incorrect. ».  

Dans cette situation nous allons, via le script php et une classe java, comparer les informations encodés dans l'application par l'utilisateur, avec les informations présentes dans la bases de données. L'utilisateur pourra se connecter seulement si les informations qu'il a encodé correspondent à une des entrées dans la base de données.<br>
Critère d'acceptation: <br>
Dans le premier écran de l'application, un bouton "Connexion" est présent, celui-ci dirige vers un nouvel écran permettant de se connecter. Deux champs sont présent, le champs "mail" doit être rempli afin de correspondre à une adresse mail contenue dans la base de données, si, celle-ci est incorrect, lors de la validation de connexion, un pop-up doit apparaître annonçant que le mail est incorrect.<br>
Si le mail est correct mais que le mot de passe est incorrect, un pop-up doit également apparaître. Si le mot de passe est correct, le connexion se déroule normalement et mène à un écran "home" contenant par défaut la listes des demandes.<br>
Le champs mail, doit obligatoirement reçevoir un string de type mail (exemple@exemple.com), et le champ mot de passe peut reçevoir n'importe quel chaîne de caractère.
(Simon Magnes)

 </details>

---

### **_-US03 : Demande d’aide (web)_**

En tant qu’utilisateur, je souhaite pouvoir afficher une demande d'aide sur le site, afin que celle-ci soit afficher dans la liste des demandes et qu'une personne puisse l'accepter. 
<details>
<summary> Détail </summary>

_Description :_ <br>
L'accès à la page de demande se fait via le bouton "<-" Demander une aide "->" situé dans la barre de navigation.<br>
Cette page présente un formulaire dans lequel l’utilisateur peut écrire les informations concernant sa demande. Les champs Intitulé, Description, Catégorie, Date, Défraiement et Code postal sont obligatoires. Afin de faciliter l'encodage et le tri par la suite, un menu déroulant est disponible pour la catégorie, le code postal et le défraiement. Un calendrier permet de choisir la date.
Si l’un des champs n’est pas rempli, le bouton "<-" Enregistrer "->" n’est pas cliquable. 
Lors de l’envoi un pop-up annonce que la tâche est envoyée à la base de données.

La méthode utilisée pour l’introduction des demandes est la méthode POST demande de l’API. Cette méthode demande les informations suivantes : l'id de l'utilisateur, titre de la demande, description de la demande, catégorie, défraiement et code postal. <br>
L'URL de la méthode est : 
- "http://62.210.130.145:3000/demande"

_Critères d'acceptation :_<br>
Quand on clique sur le bouton "<-" Demander une aide "->" dans la barre de navigation, on arrive sur le formulaire.<br>
Tous les champs doivent être remplis pour pouvoir envoyer la demande, sinon le bouton "<-" Enregistrer "->" est bloqué.<br>
Les différents champs : 
- L'intitulé est un champ texte de maximum 50 caractères
- La description est un champ texte sans maximum de caractères
- La catégorie est un menu déroulant des catégories déjà présentes dans la base de données
- La date est un champ date avec la possibilité d'utiliser un calendrier
- Le défraiement est un menu déroulant avec soit Oui soit Non
- Le code postal est un menu déroulant dans lequel on peut écrire le début d'un code postal pour filtrer ceux affichés<br>


Un pop-up affiche que la demande est bien introduite dans la base de données.<br>

_Maquette :_ <br>
![demaide des aides](https://github.com/NamuroisThomas/Projet-d-Integration/blob/BrianL/CodeWeb/src/assets/img/svg/demandeAide.png)
<br>
(Gaëtan Gortz)
</details>

---

### **_-US03 Bis : demande d’aide (mobile)_**

En tant qu’utilisateur, je souhaite pouvoir créer une [nouvelle demande d'aide](https://github.com/NamuroisThomas/Projet-d-Integration/blob/master/Documents/Maquettes%20appli/NouvelleDemande.jpg) dans l'application, afin que celle-ci soit affichée dans la liste des demandes et qu'une personne puisse l'accepter.

<details>
<summary> Détail </summary>

_Description : _ <br>
La création d'une nouvelle demande d’aide devrait se faire à partir d’un bouton présent sur la liste des demandes, il doit rediriger les utilisateurs à une page présentant un formulaire dans lequel l’utilisateur peut écrire des informations concernant leur demande à savoir nom de tâche, description, défraiement, catégorie de la tâche, le code postal du lieu dans lequel la tâche a été demandé.

Lors de la création d'une nouvelle demande, nous récupérons et traitons les informations grâce à des class java. Pour envoyer les informations sur la base de données, nous passons par un script php;<br>

Critères d'acceptation :<br>
La fonctionnalité est valide lorsque l'utilisateur pourra avoir accès à un formulaire de demande d'aide via un bouton "nouvelle demande". Le formulaire devra contenir les champs suivant:<br>
* Le titre de la demande via un champ texte.
* La description via un champ texte.
* Le montant du défraiement via un champ texte.
* La catégorie correspondant à la demande via une liste des catégorie disponibles prédéfinie.
* Le code postal de la zone ou la demande se passe.

Un bouton "Nouvelle demande" doit permettre de valider la demande et de l'envoyer à la base de données et un bouton "Annuler" doit permettre d'annuler la création de la demande.
(Thomas Namurois) 
</details>

---

### **_-US04 : Liste demande d’aide (web)_**

En tant qu’utilisateur, je souhaite avoir un affichage contenant une liste des demandes faites par les autres utilisateurs, afin de pouvoir entreprendre les démarches pour pouvoir les aider.

<details>
<summary> Détail </summary>

_Description :_ <br>
Le bouton "Liste des aides" pour y accéder se trouve dans la barre de navigation. <br>
L’affichage en question ne doit pas contenir toutes les demandes en une seule page, cela ralentirait l’affichage du au nombre conséquent de demandes attendues par le client, on a donc décidé d'entre mettre 10 demandes par pages. <br>
Cet affichage doit se faire sous la forme de liste affichant le titre, la date, la catégorie, un bouton détail et un bouton pour accepter la demande.<br>
Au dessus de la liste, plusieurs boutons aligné qui sert à filtrer les demandes. Les différents boutons sont : "tout", "ordre par date du plus récent au plus ancien", "désordre par date du plus ancien au plus récent", "si il y a un défraiement", "demande accepté", et une liste déroulante avec toutes les catégories. <br>

_Critères d'acceptation :_ <br>
En cliquant sur les différents boutons de filtrage, la liste de demande se réorganise automatiquement, le bouton "tout" nous affiche toutes les demandes qui ne sont pas accepté encore, le bouton par ordre de date nous affiche toutes les demandes non-accepté du plus récent au plus ancien, le bouton désordre par date nous affiche du plus ancien au plus récent, le bouton "demande accepté" nous affiche les demandes déjà accepté par d'autres utilisateurs/aidant et une liste déroulante où se trouve toutes les catégories et qui nous affiche les listes selon la catégorie choisi. <br>
Le bouton détail sur les demandes de la liste nous renvoie dans une autre page où se trouve les informations complémentaires de la demande et le bouton "accepte demande" nous accepte la demande, si on clique ce bouton, un pop-up "demande accepté" apparaît et ensuite rafraîchit la page pour que la demande ne se trouve plus sur les différents filtre à part celle de "demande accepté". <br>
Plusieurs boutons sont disponible en bas de la pages comme "<-" pour revenir à la page précédente, "->" page suivante et des chiffres pour aller à la page de tel chiffre. Les boutons sont grisé et non-cliquable dans les cas impossible (impossible d'aller à la page suivante si on se trouve à la dernière page, la page 6 n'existe pas si il y a moins de 60 demandes,...etc.) <br>
Si il y a une erreur dans l'accès à l'API, le site renvoie un message pour prévenir les utilisateurs, à l'endroit où doit apparaître les listes, de revenir plus tard.

Les méthodes utilisées pour l’affichage de la liste sont les méthodes GET venant de l’API. <br>
URL : 
- "http://62.210.130.145:3000/demandes" renvoies toutes les demandes existantes.
- "http://62.210.130.145:3000/demandeDefraiement" renvoie les demandes qui ont un défraiement.
- "http://62.210.130.145:3000/demandeNonAcceptee" renvoie toutes les demandes disponible où les aidants peuvent encore accepté.
- "http://62.210.130.145:3000/demandeAcceptee" renvoie les demandes déjà accepté par des aidants.
- "http://62.210.130.145:3000/demandes?idCateg=x" renvoie les demandes de telle catégorie selon l'id qu'on rentre. <br>

_Maquette :_ <br>
![liste de demande](https://github.com/NamuroisThomas/Projet-d-Integration/blob/BrianL/CodeWeb/src/assets/img/svg/listeDemande.png)
<br>
(Brian Luk)

</details>

---

### **_-US04 Bis: Liste demande d’aide(mobile)_**

En tant qu’utilisateur, je souhaite avoir un affichage contenant une [liste des demandes](https://github.com/NamuroisThomas/Projet-d-Integration/blob/master/Documents/Maquettes%20appli/ListeDemande.jpg) faites par les autres utilisateurs, afin de pouvoir entreprendre les démarches pour pouvoir les aider.

<details>
<summary> Détail </summary>
_Description :_ <br>

L'affichage en question n'affichera que certaines informations relatives aux demandes. Les utilisateurs ne verrons que le titre, la catégorie, et la date de publication de la demandes avec la possibilité d'en accepter grâce à un bouton. Il sera aussi possible de se déconnecter via un bouton et par le même système, accéder à la création d'une nouvelle demande. Pour chaque demande dans la liste, il est affiché un bouton qui permettra d'accepter la demande, la date de cette demande et le titre de celle-ci.
</details>

---

### **_-US04.1 : Détail liste (web)_**

En tant qu’utilisateur, je souhaite pouvoir recevoir plus d’information au sujet d’une demande dans la liste de demande d’aide, afin d’avoir une idée concrète de la tâche à accomplir ou encore de pouvoir entrer en communication avec l’utilisateur.
<details>
<summary> Détail </summary>
_Description :_ <br>
Lors de l’affichage de la liste des demandes d’aide, un bouton détail présent dans chaque demande est cliquable pour réunir plus d’information sur la demande comme par qui elle est accepté, la description de la demande, qui est l'auteur de la demande,...etc.
Ce bouton mène vers une page contenant toutes les informations de la demande, ainsi que des informations sur l’utilisateur (nom, prénom).<br>

_Critères d'acceptation :_ <br>
Un bouton "retour à la liste" se trouve en dessous des informations afin de faciliter la navigation de l’utilisateur et nous permet de revenir à la page précédente. <br>
Si il y a une erreur dans l'accès à l'API, le site renvoie un message pour prévenir les utilisateurs à l'endroit où doit apparaître les détails de revenir plus tard.

La méthode utilisée pour l’affichage des détails est la méthode GET demande by id venant de l’API. <br>
URL : 
- "http://62.210.130.145:3000/demandes?idDemande=x" Cette méthode renvoi toutes les informations d’une demande via l'id qu'on rentre. <br>

_Maquette :_ <br>
![detail des demandes](https://github.com/NamuroisThomas/Projet-d-Integration/blob/BrianL/CodeWeb/src/assets/img/svg/detail.png)
<br>
(Brian Luk)
</details>

---

### **_-US04.1 Bis : Détail liste(mobile)_**

En tant qu’utilisateur, je souhaite pouvoir recevoir plus d’information au sujet d’une demande dans la liste de demande d’aide, afin d’avoir une idée concrète de la tâche à accomplir ou encore de pouvoir entrer en communication avec l’utilisateur.
<details>
<summary> Détail </summary>

_Description :_ <br>
Lors de l’affichage de la liste des demandes d’aide, nous voudrions rendre les demandes cliquables. Lorsqu'une demande est sélectionner, on arrive sur une nouvelles page reprenant les informations suivantes: la date où la demande à été introduite, le titre de la demande, la description de la demandes, le défraiement, le code postal et la catégorie de cette demande.  .

Il faudra donc récupérer les informations via le script php et les traiter via les classes java adéquates pour enfin les afficher sur l'application.
</details>

---

### **_-US04.2 : Tri liste_**

En tant qu’utilisateur, je souhaite pouvoir trier les demandes d’aide, afin de pouvoir plus facilement choisir parmi les demandes celles que je peux accomplir. 

<details>
<summary> Détail </summary>

_Description :_ <br>
Ce tri doit se faire sous plusieurs critères soit par catégorie de demande, soit la compensation ou non de la tâche, soit par date (croissant ou décroissant) d’inscription de la tâche.  

La méthode utilisée pour le tri est la méthode GET demande (avec ou sans paramètre) venant de l’API. Cette méthode renvoi toutes les demandes trier dans l’ordre d’inscription de la tâche dans la base de données lorsque l’on introduit aucun paramètre. Un tri est faisable sur les catégories, les codes postaux, les id de tache et les dates.   

URL est la même que l'US04 : liste demande d'aide : <br>
- "http://62.210.130.145:3000/demandes" renvoies toutes les demandes existantes.
- "http://62.210.130.145:3000/demandeDefraiement" renvoie les demandes qui ont un défraiement.
- "http://62.210.130.145:3000/demandeNonAcceptee" renvoie toutes les demandes disponible où les aidants peuvent encore accepté.
- "http://62.210.130.145:3000/demandeAcceptee" renvoie les demandes déjà accepté par des aidants.
- "http://62.210.130.145:3000/demandes?idCateg=x" renvoie les demandes de telle catégorie selon l'id qu'on rentre.<br>
(Brian Luk)
</details>

---

### **_-US05 : Communication textuel_**

En tant qu’utilisateur, je souhaite pouvoir entrer en communication avec la personne que j’aide/ qui m’aide, afin de pouvoir discuter avec lui de ses disponibilités, de la compensation ou encore de pouvoir communiquer plus précisément mon adresse. Je souhaite donc avoir un bouton me permettant d'être mis en lien avec la personne qui m'aide/la personne que j'aide, redirigeant vers une page de chat pour pouvoir s'échanger des messages écrits et communiquer les informations nécessaires pour la tâche à effectuer. Je souhaite sur cette page pouvoir avoir toute les conversations que j'ai avec les différentes personnes.

<details>
<summary> Détail </summary>

_Description:_ <br>

L’utilisateur doit pouvoir entrer en contact avec un autre utilisateur par le biais d’un chat de communication écrit.<br>

_Critères d'acceptation :_ <br>
- Avoir un bouton redirigeant vers le chat <br>
- Pouvoir voir les conversations des personnes avec qui je suis en contact <br>
- Pouvoir envoyer un message écrit à une personne <br>
- Pouvoir supprimer une conversation <br>
</details>

---
### **_-US05.1 : Communication vocal(VoIp)_**

En tant qu’utilisateur, je souhaite pouvoir discuter avec la personne qui m’aide/ que j’aide par le biais de message ou d’appel vocaux, afin de me faire une idée plus concrète de qui est la personne que j’aide/ qui m’aide.

<details>
<summary> Détail </summary>

_Description:_ <br>

le client souhaite un application qui permet à ses utilisateurs de communiquer ensemble via un chat vocal.<br>
Par le biais de l'installation d'un SIP qui sera relié au serveur VOIP sur le site web, le client pourra communiquer en appel vocal avec un autre client.<br>
_Critères d'acceptation :_ <br>

- cliquer sur le bouton symbole de téléphone permet de lancer l'appel vocal/vidéo. <br>
- En vocal être capable de couper son son et de le relancer. <br>
- En vocal pouvoir raccrocher. <br>
(Maxime De Cock)<br>
</details>

---

### **_-US05.2 : Communication vidéo(VoIp)_**

En tant qu’utilisateur, je souhaite pouvoir voir la personne avec qui je discute afin de mieux discerner qui est le personne que j'aide/qui m'aide.

<details>
<summary> Détail </summary>

_Description:_ <br>

le client souhaite un application qui permet à ses utilisateurs de communiquer ensemble via un chat vidéo.<br>
Par le biais de l'installation d'un SIP qui sera relié au serveur VOIP sur le site web, le client pourra communiquer en appel vidéo avec un autre client.
_Critères d'acceptation :_ <br>

- cliquer sur le bouton symbole de téléphone permet de lancer l'appel vidéo. <br>
- En vocal être capable de couper la vidéo et de la relancer. <br>
</details>

---

### **_-US06 : profil (web)_**

En tant qu’utilisateur, je souhaite pouvoir modifier ma page de profil, afin de modifier mes informations ou ajouter de nouvelle information à mon sujet. 

<details>
<summary> Détail </summary>

_Description :_ <br>
Les utilisateurs doivent être connecté à leur compte afin de pouvoir modifier leur profil, ils pourront modifier leur information à propos de leur mot de passe, description, numéro de téléphone et adresse mail.

La méthode utilisée pour l’affichage du profil est la même que pour la connexion à savoir GET mailExist qui renvoi toutes les informations de l’utilisateur en fonction de son mail.

_Maquette :_ <br>
![profil](https://github.com/NamuroisThomas/Projet-d-Integration/blob/BrianL/CodeWeb/src/assets/img/svg/profil.png)
<br>
</details>

---

### **_-US06 BIS : profil (mobile)**

En tant qu’utilisateur, je souhaite accéder à mon profil afin de vérifier les informations me concernant et/ou modifier celles-ci. 

<details>
<summary> Détail </summary>

_Description :_ <br>
Afin d'accéder à mon profil, je dois être connecter. Sur la page home de l'application en cliquant sur le bouton profil, on accède à une nouvelle page contenant un formulaire déjà rempli avec nos informations reprenant les champs suivants: nom, prénom, mail, numéro de téléphone et mot de passe. Ces champs sont éditable pour permettre à un utilisateurs de modifier les information de son profil.  <br>

La page doit comporter un bouton modifier, qui lorsqu'il sera cliqué, vérifiera si les champs sont correctement remplis. <br>
Si ils sont mal rempli, un pop-up affichera un message d'erreur <br>
Si ils sont rempli correctement, les information modifiées seront envoyé à la base de donnée via le script php. <br>

_Maquette :_ <br>
![profil](https://github.com/NamuroisThomas/Projet-d-Integration/blob/master/Documents/Maquettes%20appli/ListeDemande.jpg)
<br>
</details>

---

### **_-US07 : Mes demandes (web)_**

En tant qu'utilisateur ,je souhaite avoir la possibilité d'avoir une liste de toutes les demandes d'aides que j'ai émises, afin d'y avoir accès plus facilement accès, pour un meilleur contrôle.

<details>
<summary> Détail </summary>

_Description:_ <br>
Il faudra que l'utilisateur ayant posté une ou plusieurs demande, puisse depuis la barre de navigation, sélectionner un bouton mes offres qui dirige l'utilisateur vers un nouvel écran contenant la liste de ses propres demandes construite de la même manière que la liste de toutes les demandes.

Il aura à disposition un bouton lié à une demande permettant de la supprimer si elle est accompli ou si elle est a pas pu être accepté avant la date limite. <br>

_Maquette :_ <br>
![mes demandes](https://github.com/NamuroisThomas/Projet-d-Integration/blob/BrianL/CodeWeb/src/assets/img/svg/offre.png)
<br>
</details>

---
### **_-US07 : Mes demandes BIS (mobile)_**

En tant qu'utilisateur ,je souhaite avoir la possibilité d'avoir une liste de toutes les demandes d'aides que j'ai émises, afin d'y avoir accès plus facilement accès, pour un meilleur contrôle.

<details>
<summary> Détail </summary>

_Description:_ <br>
Il faudra que l'utilisateur ayant posté une ou plusieurs demande, puisse depuis l'écran, sélectionner un bouton mes demandes qui dirige l'utilisateur vers un nouvel écran contenant la liste de ses propres demandes construite de la même manière que la liste de toutes les demandes.

Il aura à disposition un bouton lié à une demande permettant de la supprimer. <br>

_Maquette :_ <br>
![mes demandes](https://github.com/NamuroisThomas/Projet-d-Integration/blob/master/Documents/Maquettes%20appli/ListeDemande.jpg)
<br>
</details>

---

### **_-US08 : clôture tache_**

En tant qu’utilisateur, je souhaite pouvoir conclure une demande lorsque la personne qui m’a aidé à fini la tâche, afin que cette tâche n’apparaisse dans les tâches en cours de l’utilisateur.

<details>
<summary> Détail </summary>

_Description :_ <br>
L’utilisateur doit-être capable de stopper la tâche qu’il a donné à un autre utilisateur lorsque celle-ci est finie. 
</details>

---

### **_-US09 : accepte demande_**

En tant qu’utilisateur, je souhaite pouvoir accepter une demande formulée par un autre utilisateur sur la page des listes des demandes, afin de commencer à aider mon prochain.
<details>
<summary> Détail </summary>

_Description :_ <br>
Lorsque l’utilisateur est en train de parcourir la liste de demande, l’utilisateur parcours la liste des demande et accepter la demande dans cette page 
</details>

---


### **_-US10 : demande acceptée (web)_**

En tant qu’utilisateur, je souhaite que lorsque je décide d’aider quelqu’un, je puisse afficher les demandes que j’ai accepté dans une liste, afin de savoir quelles tâches il me reste à accomplir.

<details>
<summary> Détail </summary>

_Description :_ <br>
Tout comme la liste de demande, l’utilisateur doit-être capable de voir celle(s) qu’il a acceptée(s), l’affichage sera le même que l’affichage de la liste de demande, avec l’accès à détails si l’utilisateur qui veut aider à oublier la tâche qu’il avait au préalable accepté. 
</details>

---

### **_-US10 BIS: demande acceptée (Mobile)_**

En tant qu’utilisateur, je souhaite que lorsque je décide d’aider quelqu’un, je puisse afficher les demandes que j’ai accepté dans une liste, afin de savoir quelles tâches il me reste à accomplir.

<details>
<summary> Détail </summary>

_Description :_ <br>
Lorsque on se trouve sur la, Il y a un bouton "En cours", lorsque l'on clique sur celui-ci, on est redirigé vers une page contenant une liste contenant uniquement les demandes que l'on a accepté. Cette liste suit le même principe d'affichage que la liste complète des demandes d'aide <br>

_Maquette :_ <br>
![mes demandes](https://github.com/NamuroisThomas/Projet-d-Integration/blob/master/Documents/Maquettes%20appli/ListeDemande.jpg)
<br>

</details>

---

### **_-US11 : notation_**

En tant qu’utilisateur, je souhaite pouvoir noter la personne qui m’a aidé lorsque je conclu la tâche, afin de pouvoir valoriser son travail aux autres utilisateurs.

<details>
<summary> Détail </summary>

_Description : _ <br>
Lorsque l’utilisateur arrête la tâche il faut qu’un pop-up ou un message apparaisse afin de pouvoir noter la personne qui l’a aidé. 
</details>

---

### **_-US12 : contact_**

En tant qu’utilisateur, je souhaite avoir un page ou je pourrais contacter les administrateurs, afin de les prévenir si je rencontre un problème ou un bug. 

<details>
<summary> Détail </summary>

_Description :_ <br>
À la simple pression d’un bouton l’utilisateur doit pouvoir se rendre sur une page nommé « page de contact » et en rentrant des informations de type adresse mail, nom, Prénom ainsi qu’une description du problème rencontré, doit pouvoir envoyer un mail à l’équipe. 
<br>

_Maquette :_ <br>

![contact](https://github.com/NamuroisThomas/Projet-d-Integration/blob/BrianL/CodeWeb/src/assets/img/svg/contactPage.png)
<br>

</details>

---

### **_-US13 : signalisation_**

En tant qu’utilisateur, je souhaite pouvoir signaler un autre utilisateur, afin de prévenir un abus ou un acte inapproprié.

<details>
<summary> Détail </summary>

_Description :_ <br>
L’utilisateur doit pouvoir envoyer un signalement aux administrateurs avec une description de la raison du signalement. 
Après coup, les administrateurs décideront de bannir ou bloquer l’utilisateur en question 
En cas de signalement abusif l’utilisateur pourrait voir son compte supprimé ou bloqué.
</details>

---

### **_-US14 : localisation_**

En tant qu’utilisateur, je souhaite avec son accord obtenir des informations plus précises au sujet de la localisation de la personne que j’aide afin de pouvoir me rendre plus facilement au lieu de rendez-vous.

<details>
<summary> Détail </summary>

_Description :_ <br>
Les utilisateurs doivent avoir accès à une information de géolocalisation et un guidage GPS doit pouvoir se lancer lorsque la personne qui aide veut pouvoir se rendre chez la personne qu’il/elle aide. <br>
</details>

---

- US?? : En tant qu'utilisateur, je souhaite pouvoir bloquer un utilisateur, afin de ne plus communiquer avec celui-ci.

- US?? : En tant qu'utilisateur, je souhaite avoir un bouton de deconnexion, afin de mieux sécuriser mon compte.

- US?? : En tant qu'utilisateur, je dois pouvoir avoir une liste de toutes les demandes acceptées en cours, afin de voir les informations des demandes à tout moment.












