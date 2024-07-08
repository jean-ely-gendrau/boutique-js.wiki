# 🏷️ Générer un certificat SSL avec MkCert

## **Description :**

Actuellement, notre serveur ne présente aucun certificat valide, ce qui entraîne des erreurs de sécurité. Pour résoudre ce problème et préparer notre environnement de développement à l'utilisation de certificats SSL valides, nous allons générer des certificats SSL auto-signés en utilisant MkCert. Chaque utilisateur devra installer MkCert, générer les certificats nécessaires et configurer leurs machines pour rediriger les requêtes vers la boucle locale. Enfin, nous mettrons à jour et reconstruirons les conteneurs Docker pour appliquer les nouvelles configurations.

![mkcert-ssl-err_cert_authority_invalid](https://github.com/jean-ely-gendrau/boutique-js/assets/150784008/f4a25b56-acd7-4c0c-b22c-6027a1bda0ae)


### Tâches à effectuer : 
1. 🏷️ **Générer un certificat SSL avec MkCert :**
 - Chaque utilisateur doit [installer MkCert ](https://github.com/FiloSottile/mkcert?source=post_page-----469036775818--------------------------------) 
    sur sa machine et exécuter les commandes suivante pour générer le certificat :
    
 ### Après l'installation de MkCert sur votre machine, vous devrez exécuter la commande pour mettre en place l'autorité de certification.
>[!TIP]
> Vous devez ouvrir une invite de commande en mode administrateur sous Windows pour cette commande.
 ```bash
  mkcert -install
 ```

 Résultat de l'installation de CA sur la machine locale:
 ```bash
  The local CA is already installed in the system trust store! 👍
  The local CA is already installed in Java's trust store! 👍
 ```

 🔧 Cette commande va créer un certificats de développement fiables localement :

>[!Important]
>Le nom de domaine `teacoffee.dock` et le domaine wildcar  `*.teacoffee.dock` ne peuvent être renommé sans modifier la 
>🏷️ Config `default.conf`
 ```bash
  cd ./docker-data/ssl
  mkcert -key-file key.pem -cert-file cert.pem teacoffee.dock *.teacoffee.dock
 ```
     
 - Les certificats générés sont prêts à être utilisés :
 ```bash
  Created a new certificate valid for the following names 📜
  - "teacoffee.dock"
  - "*.teacoffee.dock"

  Reminder: X.509 wildcards only go one level deep, so this won't match a.b.teacoffee.dock ℹ️

  The certificate is at "cert.pem" and the key at "key.pem" ✅

  It will expire on 5 October 2026 🗓
 ```
 ![ssl-docker-pem](https://github.com/jean-ely-gendrau/boutique-js/assets/150784008/b9c2a714-3a21-4dd9-9f4d-e3686d1d143c)

 - Après cela, des certificats seront émis pour le teacoffe.dock domaine et tous les sous-domaines que vous ajouterez 
     plus tard.
 ```bash
  mkcert teacoffee.dock  "*.teacoffee.dock"
 ```
 - Les certificats générés sont à votre disposition. :
 ```bash
  Created a new certificate valid for the following names 📜
  - "teacoffee.dock"
  - "*.teacoffee.dock"

  Reminder: X.509 wildcards only go one level deep, so this won't match a.b.teacoffee.dock ℹ️

  The certificate is at "./teacoffee.dock+1.pem" and the key at "./teacoffee.dock+1-key.pem" ✅

  It will expire on 5 October 2026 🗓
 ```    
 ![ssl-wildcard-docker-pem](https://github.com/jean-ely-gendrau/boutique-js/assets/150784008/1df788f5-f27d-423b-be0e-9188d830b859)


2. 🔄 **Rediriger les requêtes vers la boucle locale :**
 - Chaque utilisateur doit ajouter les entrées suivantes dans le fichier `hosts` pour rediriger les requêtes `*.teacoffee.dock` vers la boucle locale :
 >[!TIP]
 >Le fichiers `hosts` ce trouve dans C:/Windows/System32/drivers/etc/hosts , il dois être modifié en mode administrateur !
 ```bash
  127.0.0.1    teacoffee.dock
  127.0.0.1    jwt.teacoffee.dock
  127.0.0.1    node.teacoffee.dock
 ```

3. 🔄 **Exécutez ces commandes pour supprimer proprement les conteneurs Docker et les reconstruire. :**
 ```bash
  docker compose down
  docker compose up --build --wait -d
 ```

**Félicitation**

 ![secure-ssl-teacoffee](https://github.com/jean-ely-gendrau/boutique-js/assets/150784008/aec9a956-0be6-4516-9fd4-fe118f9e80c4)

Une fois ces étapes complétées, notre environnement de développement sera correctement configuré pour utiliser HTTPS, améliorant ainsi la sécurité et la conformité avec les futures configurations de production.