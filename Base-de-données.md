# Schéma de la base de données
![Diagramme](https://user-images.githubusercontent.com/50208294/95002360-46dc1980-05d3-11eb-95dc-e0a090df40a4.PNG)


# Explications du diagramme
La table _utilisateurs_, elle contient tous les utilisateurs qui se sont inscrits sur l'application. Dans cette table, nous retrouvons : 
- _idUtilisateur_ : il s'agit d'un _int_, il permet de le représenter de manière unique, il s'auto-incrémente.
- _nomUtilisateur_ :  il s'agit d'un _varchar_, c'est le nom de l'utilisateur.
- _prenomUtilisateur_ : il s'agit d'un _varchar_, c'est le prénom de l'utilisateur.
- _mailUtilisateur_ : il s'agit d'un _varchar_, c'est l'adresse mail de l'utilisateur, elle sert à identifier l'utilisateur lors de la connexion.
- _telUtilisateur_ : il s'agit d'un _int_, c'est le numéro de téléphone de l'utilisateur, elle servira à que l'utilisateur valide un code qui lui sera envoyé.
- _mdpUtilisateur_ : 
- _idStatus_ : 
- _descriptionUtilisateur_ : 
- _avertissementUtilisateur_ : 

La table _demandes_, elle contient toutes les demandes que les utilisateurs peuvent créer sur l'application. Dans cette table, nous retrouvons : 
- _idDemande_ : 
- _titreDemande_ : 
- _descriptionDemande_ : 
- _dateDemande_ : 
- _idUtilisateur_ : 
- _idCategorie_ : 
- _defraiementDemande_ : 
- _idCodePostal_ : 

La table _evaluations_, elle contient les évaluations que les utilisateurs peuvent donner lorsqu'une demande est finie. Dans cette table, nous retrouvons : 
- _idEvaluation_ : 
- _idDemande_ : 
- _idUtilisateur_ : 
- _noteEvaluation_ : 
- _descriptionEvaluation_ : 


La table _categories_, elle contient les différentes catégories d'aide parmis lesquelle une demande peut être créée. Dans cette table, nous retrouvons : 
- _idCategorie_ : 
- _nomCategorie_ : 

La table _codepostal_, elle contient tous les codes postaux de Belgique afin de pouvoir situer la demande. Dans cette table, nous retrouvons : 
- _idCodePostal_ : 
- _nomVille_ : 
- _province_ : 

La table _status_, elle contient les différents status qu'un utilisateur peut avoir en utilisant notre application. Dans cette table, nous retrouvons : 
- _idStatus_ : 
- _nomStatus_ : 



# Évolution de la base de données
## Première version de la base de données
Ceci est la première version de la base de données qui a été mise en ligne. Elle doit pouvoir répondre aux premières user stories que nous comptons développer. La base de données sera amenée à évoluer au cours des différents sprints.
<br>
La première table dont nous avons besoin est une table permettant de stocker les utilisateurs, afin que l'user story 03 puisse être accomplie. La table _utilisateurs_ permettra aussi la conenction (US04)
La seconde table dont nous avons besoin est la table _demandes_, afin que l'user story 06 puisse être accomplie.






# Choix de MySQL
Notre choix s'est porté sur l'utilisation de MySQL server pour créer notre base de données. Ce choix s'est fait sur plusieurs critères.<br>
Tout d'abord, c'est un langage que nous avons déjà beaucoup utilisé par le passé. C'est également une manière d'être sur que notre base de données puisse être maintenue sur le long terme car il est fort peu probable que Oracle fasse faillite.
Les documentations et faq concernant MySQL sont nombreux, ce qui permet de trouver facilement les réponses à nos questions.
