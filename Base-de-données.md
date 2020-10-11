# Schéma de la base de données
![Diagramme](https://user-images.githubusercontent.com/50208294/95002360-46dc1980-05d3-11eb-95dc-e0a090df40a4.PNG)


# Explications du diagramme
La table _utilisateurs_, elle contient tous les utilisateurs qui se sont inscrits sur l'application. Dans cette table, nous retrouvons : 
- _idUtilisateur_ : il s'agit d'un _int_, il permet de le représenter de manière unique, il s'auto-incrémente.
- _nomUtilisateur_ :  il s'agit d'un _varchar_, c'est le nom de l'utilisateur.
- _prenomUtilisateur_ : il s'agit d'un _varchar_, c'est le prénom de l'utilisateur.
- _mailUtilisateur_ : il s'agit d'un _varchar_, c'est l'adresse mail de l'utilisateur, elle sert à identifier l'utilisateur lors de la connexion.
- _telUtilisateur_ : il s'agit d'un _int_, c'est le numéro de téléphone de l'utilisateur, elle servira à que l'utilisateur valide un code qui lui sera envoyé.
- _mdpUtilisateur_ : il s'agit d'un _varchar_, il permet de stocker le mot de passe que l'utilisateur utilisera lors de sa connexion.
- _idStatus_ : il s'agit d'un _int_, il fait référence à la table _status_, il sert a déterminer le status préféré de l'utilisateur
- _descriptionUtilisateur_ : il s'agit d'un _text_, il permettra à l'utilisateur de se décrire.
- _avertissementUtilisateur_ : il s'agit d'un _int_, il contiendra le nombre d'avertissement reçu par l'utilisateur. Si celui-ci excéde 5, l'utilisateur ne pourra plus se connecter.

La table _demandes_, elle contient toutes les demandes que les utilisateurs peuvent créer sur l'application. Dans cette table, nous retrouvons : 
- _idDemande_ : il s'agit d'un _int_, il permet de représenter de manière unique chaque demande, il est auto-incrémenté.
- _titreDemande_ : il s'agit d'un _varchar_, c'est le titre de la demande.
- _descriptionDemande_ : il s'agit d'un _text_, c'est une description complète de la demande.
- _dateDemande_ : il s'agit d'une _date_, c'est la date à laquelle la demande doit être faite.
- _idUtilisateur_ : il s'agit d'un _int_, il fait référence à la table _utilisateur_, il permet de savoir qui a créé la demande.
- _idCategorie_ : il s'agit d'un _int_, il fait référence à la table _categories_, il permet de savoir dans quelle catégorie se situe la demande.
- _defraiementDemande_ : il s'agit d'un _int_, qui agire comme un booléen pour déterminer si le demandeur est prêt à défraier l'aideur.
- _idCodePostal_ : il s'agit d'un _int_, il fait référence à la table _codepostal_, il permet de savoir dans quelle commune la demande se situe.

La table _evaluations_, elle contient les évaluations que les utilisateurs peuvent donner lorsqu'une demande est finie. Dans cette table, nous retrouvons : 
- _idEvaluation_ : il s'agit d'un _int_, il permet de représenter de manière unique une évaluation, il est auto-incrémenté.
- _idDemande_ : il s'agit d'un _int_, il fait référence à la table _demandes_, il permet de savoir quelle demande est évaluée.
- _idUtilisateur_ : il s'agit d'un _int_, il fait référence à la table _utilisateurs_, il permet de savoir quel utilisateur fait l'évaluation. Cet utilisateur doit également avoir participé à la demande.
- _noteEvaluation_ : il s'agit d'un _int_, il permet de savoir la note attribuée à la prestation réalisée.
- _descriptionEvaluation_ : il s'agit d'un _text_, il permet d'ajouter une description à la note.


La table _categories_, elle contient les différentes catégories d'aide parmis lesquelle une demande peut être créée. Dans cette table, nous retrouvons : 
- _idCategorie_ : il s'agit d'un _int_, il permet de représenter de manière unique une catégorie, il est auto-incrémenté.
- _nomCategorie_ : il s'agit d'un _varchar_, il nomme la catégorie.

La table _codepostal_, elle contient tous les codes postaux de Belgique afin de pouvoir situer la demande. Dans cette table, nous retrouvons : 
- _idCodePostal_ : il s'agit d'un _int_, il reprend les codes postaux officiels belges.
- _nomVille_ : il s'agit d'un _varchar_, il traduit le code postal en une ville, un village.
- _province_ : il s'agit d'un _varchar_, il situe la ville, village dans sa province.

La table _status_, elle contient les différents status qu'un utilisateur peut avoir en utilisant notre application. Dans cette table, nous retrouvons : 
- _idStatus_ : il s'agit d'un _int_, il permet d'identifier de manière unique un status.
- _nomStatus_ : il s'agit d'un _varchar_, il traduit l'_idStatus_ en un status.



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
