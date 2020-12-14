# Sécurité

## Sécurité serveur
Ports ouverts : 
- 22 pour la connexion ssh
- 80 pour le script PHP
- 1720 pour Asterisk
- 2000 pour Asterisk
- 3000 pour l'API
- 4200 pour le site web
- 8080 pour le monitoring et paramétrage de Jenkins<br>
Tout les ports sont en TCP.<br>
![Port scanner](https://user-images.githubusercontent.com/50208294/102093886-f75f6880-3e21-11eb-94ac-1f264b9b25a1.PNG)


Pour bloquer des adresses IP malveillantes, nous avons installé Fail2Ban sur notre serveur pour éviter qu'une attaque brute force soit utilisée sur notre connexion SSH.

Nous n'utilisons pas d'utilisateur root pour avoir accès à notre serveur mais un compte non administrateur. Pour pouvoir modifier le serveur, on doit passer par la commande _sudo_ .

## Sécurtié web
Pour la sécurité, nous avons décidé d'implémenter des mots de passe hashés et salés à l'aide de CryptoJS avec la méthode SHA256, nous avons également implémenté un système de captcha sur la page de contact à l'aide de recaptcha.

Pour l'API, nous utilisons le CORS pour protéger les requêtes.

## Sécurité base de données
Pour la base de données, nous avons un utilisateur spécifique pour notre projet, mais il possède uniquement les droits de base (SELECT, INSERT, UPDATE, DELETE) sur les tables et rien d'autre.


***

# Outils

## VirusTotal

VirusTotal est un site web qui analyse les fichiers suspects et facilite la détection rapide des virus ou autres logiciels malveillants.

![](https://github.com/NamuroisThomas/Projet-d-Integration/blob/master/CodeWeb/src/assets/img/svg/virusTotal.png)

