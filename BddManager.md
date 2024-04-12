## BddManager

Avant toutes connexions à la base de données vérifier le fichier '/config/config.json' à la racine du projet;
que toutes les informations de connexion sont exactes.

## Instancier une connexion à la base de données

> [!TIP]
> Dans la plupart des cas référait vous à la partie CrudManager qui étend les méthodes de BddManager.

Si l'implémentation de la class CrudManager ne répond pas à votre demande procéder ainsi.

```php
// Instance de la class BddManager
$connexion = new BddManager();

// Utilise la méthode linkConnect (connexion à la bdd),
// on enchaine avec la méthode prepare qui fait partie des méthodes de l'objet PDO
$req = $connexion
          ->linkConnect()
          ->prepare(
            'SELECT * FROM NOM_DE_TABLE'
            );

// Exécution de la requête, 'execute return bool', on peut donc vérifier si c'est Vrai avant fetchAll()
$result =['aucun résultat'];

if($req->execute($search)){
  $result = $req->fetchAll();
}
```
### Détail des méthods de la class

#### __construct()

Cette méthode prend un paramètre qui peut être omis, le paramètre config devra être un objet json de ce type
```json
{
      "dsn": "mysql",
      "bdd": "nom-de-bdd",
      "host": "localhost",
      "username": "root",
      "password": "",
      "port": "3306",
      "charset": "utf8mb4"
}
```

> [!IMPORTANT]
> $config = null est un paramètre optionnel, à utiliser si on souhaite, se connecter à une autre base de données. 
> En lui transmettant les paramètres de connexion

```php
  public function __construct($config = null)
  {
    if (empty($config)):
      // Si la config est null on charge le fichier à partir du dossier config
      $configs = json_decode(
        file_get_contents(
          __DIR__ . DIRECTORY_SEPARATOR . '../../config/config.json',
        ),
      );
      $config = $configs->database->pdo;
    endif;

    $this->dsn = "{$config->dsn}:dbname={$config->bdd};host={$config->host};port={$config->port}";
    $this->username = $config->username;
    $this->password = $config->password;
    $this->connect();
  }
```

#### linkConnect()

- Cette méthode retourne une instance de la class de connexion PDO
- Cela permet d'exécuter de communiquer à la base de données
- Afin de faire des requêtes SELECT/INSERT/UPDATE/DELETE

```php
 public function linkConnect()
  {
        return $this->link;
  }
```

#### connect()

Cette méthode instancie l'objet PHP PDO avec les propriétés définies par notre objet BddManager

```php
  private function connect()
  {
      $this->link = new \PDO($this->dsn, $this->username, $this->password);
  }
```