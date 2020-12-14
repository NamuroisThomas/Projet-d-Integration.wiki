# 7.1-2-3 Sécurité 
Pour la sécurité, on a décidé d'implémenter des mots de passe hashé et salé à l'aide de CryptoJS avec la méthode SHA256, on a également implémenter un système de captcha sur la page de contact à l'aide de recaptcha.

Pour l'API, nous utilisons le CORS pour protéger les requêtes.


Ports ouverts : 
- 22 pour la connexion ssh
- 80 pour le script PHP
- 1720 pour Asterisk
- 3000 pour l'API
- 3306 pour la base de donnée MySQL
- 4200 pour le site web
- 8080 pour le monitoring et paramétrage de Jenkins

Tout les ports sont en TCP.

Pour bloquer des adresses IP malveillant, nous avons installer Fail2Ban sur notre serveur.

Nous utilisons pas d'utilisateur root pour avoir accès à notre serveur mais un compte non administrateur. Pour pouvoir modifier le serveur, on doit passer par la commande _sudo_

Pour la base de donnée, nous avons un utilisateur spécifique pour notre projet, mais il possède uniquement les droits de base sur les tables et rien d'autre (INSERT, DELETE, PUT, UPDATE).


***

# 7.4 Outils

## VirusTotal

VirusTotal est un site web qui analyse les fichiers suspects et facilite la détection rapide des virus ou autres logiciels malveillants.

![](https://github.com/NamuroisThomas/Projet-d-Integration/blob/master/CodeWeb/src/assets/img/svg/virusTotal.png)

