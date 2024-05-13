## Conteneur Docker

Dans cette évolution du projet, Docker est utilisé pour gérer des conteneurs. La structure du projet est organisée en plusieurs couches, chacune représentant un service distinct :

1. **Service Backend PHP** :
   - Situé dans le répertoire `backend-php`.
   - Comprend divers sous-répertoires pour la configuration, les éléments, le moteur MVC, les fichiers publics, le code source, les styles, les templates, etc.
   
2. **Service Node** :
   - Situé dans le répertoire `node-service`.
   - Comprend des sous-répertoires pour les composants, les images, les routes, les templates, etc.

## Structure du Repository

La nouvelle structure du repository est organisée comme suit :
```arduino
.
├── backend-php
│ ├── config
│ ├── element
│ ├── motorMVC
│ ├── public_html
│ ├── src
│ ├── styles_import
│ ├── template
│ ├── templateMail
│ └── vendor
├── docker-data
│ ├── dump
│ ├── images
│ ├── nginx_conf
│ └── php_conf
└── node-service
├── components
├── images
├── router
└── templates
```


Chaque répertoire contient des sous-répertoires spécifiques pour organiser les différents composants du service correspondant.

Cette nouvelle structure est plus modulaire et permet une meilleure gestion des dépendances et des services, facilitée par l'utilisation de Docker pour l'isolation des environnements et la gestion des conteneurs.

### Pour bien démarrer avec Docker

1. Commencez par télécharger la dernière version du projet ou faites un `git pull`.
2. Accédez au **Trello de l'équipe pour télécharger le fichier zip de secrets Docker**.
> [!WARNING]
> Le dossier "secrets" avec ses secrets doit être placé dans le répertoire "docker-data".
```arduino
├── docker-data
│   ├── dump
│   ├── images
│   ├── nginx_conf
│   ├── php_conf
│   └── secrets
│       ├── api_key_stripe.txt
│       ├── charset_mysql.txt
│       ├── database_mysql.txt
│       ├── dsn_mysql.txt
│       ├── host_mysql.txt
│       ├── password_mysql.txt
│       ├── password_root_mysql.txt
│       ├── port_mysql.txt
│       └── user_mysql.txt
```

Si vous n'êtes pas membre de l'équipe ou si vous n'avez pas accès au Trello, créez simplement le dossier "secrets" dans le répertoire "docker-data" et créez ensuite chaque secret :

```bash
echo user_sql > user_mysql.txt
```

3. Ensuite, accédez au dossier "backend-php" dans le terminal :

```bash
cd backend-php
npm install
composer install
```

4. Puis, accédez au dossier "node-service" dans le terminal :

```bash
# À partir du dossier backend-php
cd ..
cd node-service
npm install
```

5. Créez ensuite votre image Docker à partir de la racine du projet où se trouve le docker-compose :

```bash
docker compose up -d
```

Félicitations ! Vous venez de générer l'image Docker du projet. 🚀 
À partir de maintenant, accédez au dossier backend-php et lancez la commande :

```bash
npm start
```

## Pour arrêter proprement Docker :
```bash
docker compose down
```

## Pour supprimer complètement le projet :
```bash
docker compose down --volumes
```
Cela supprime les volumes créés.

> [!CAUTION]
> Attention : si vous avez effectué des enregistrements en base de données, vous devrez sauvegarder vos données. Sinon, lors de la création du nouveau > conteneur Docker, vous reviendrez à l'état initial.
