# CrudManager

La class CrudManager gérait toutes les requêtes à la base de données CRUD. Si aucune des méthodes proposée ne vous convient créer simplement la vôtre à l'intérieur, vous avez les méthodes statices pour créer la chaîne SQL de la requête.

## Méthode de la class CrudManager

### __construct()

Cette méthode prend 2 paramètres obligatoires et un optionnel

- string $tableName   (nom de la table)
- string $objectClass (objet du modèle de données a utilisé)
- $configDatabase = null (optionnel pour une connexion externe)

```php
    public function __construct(
        string $tableName,
        string $objectClass,
        $configDatabase = null,
    ) {
        parent::__construct($configDatabase);
        $this->_tableName = $tableName;
        $this->_objectClass = $objectClass;
        $this->_dbConnect = $this->linkConnect();
    }
```
### getConnectBdd()

Cette méthode peut-être appeler pour retourner un objet de connexion PDO afin de crée de nouvelle requêtes personnaliser à la base de données auquel la class CrudManager ne peut répondre.

```php
    public function getConnectBdd(): object
    {
        return $this->_dbConnect;
    }
```

### getByLike()

La méthode getByLike est juste un exemple. Si le commentaire est rouge, c'est simplement dû à un addon ou la configuration de l'IDE (vs code)

```php
public function getByLike(mixed $search, string $columnLike): array
    {

    }
```

### getById()

Cette méthode prend un paramètre obligatoire, elle permet d'aller chercher un élément dans la base de données selon l'id.

* paramètres 
    - string id

> [!WARNING]
> Cette méthode est à modifier pour réponde à l'implémentation du NATURAL JOIN 

Il faudra certainement modifier les paramètres transmis pour s'adapter ce que l'on souhaite 
chercher dans la base de données, id_user,id_product,id_order,id_catagory
peu être que l'on pourrait ajouter un switch à l'intérieur avec une valeur transmise en paramètre pour faire le choix.

```php
    public function getById(string $id): object
```

### getAll()

Cette méthode prend un paramètre optionnel, elle permet de récupérer tous les résultats de la table instancié par le constructeur.

* paramètres :
    - ?array $select = null

> [!TIP]
> Exemple pour sélectionner que le nom est la description da la table category.
> On passe un tableau en paramètres ['name','description']
> Juste le nom : ['name']

```php
 public function getAll(?array $select = null): array
```

### getByEmail()

Cette méthode prend un paramètre obligatoire, elle permet de retourner les résultats par rapport au mail de l'utilisateur.

* paramètres :
    - string $email (email de l'utilisateur)

```php
 public function getByEmail(string $email): object
```

### create()

Cette méthode prend deux paramètres obligatoires, elle permet de créer un enregistrement sur la table initialisé par le constructeur.

* paramètres :
    - object $objectClass (class modèles de données instanciées avec les données à enregistrer)
    - array $param (paramètre de la class modèle à enregistrer dans la bdd exemple ['name','description','price','quantity','images'])

```php
  public function create(object $objectClass, array $param): void
```

### update()

Cette méthode prend deux paramètres obligatoires, elle permet de modifier un enregistrement sur la table initialisé par le constructeur.

* paramètres :
    - object $objectClass (class modèles de données instanciées avec les données à mettre à jour)
    - array $param (paramètre de la class modèle à enregistrer 
      dans la bdd exemple avec id_product obligatoire pour la mise à jour
      ['id_product','name','description','price','quantity','images'])

> [!WARNING]
> Cette méthode est à modifier pour réponde à l'implémentation du NATURAL JOIN 

Il faudra certainement modifier les paramètres transmis pour s'adapter ce que l'on souhaite 
mettre à jour dans la base de données, id_user,id_product,id_order,id_catagory
peu être que l'on pourrait ajouter un switch à l'intérieur avec une valeur transmise en paramètre pour faire le choix.

```php
  public function update(object $objectClass, array $param): void
```

### delete()

Cette méthode prend deux paramètres obligatoires, elle permet de supprimer un enregistrement sur la table initialisé par le constructeur.

* paramètres :
    - object $objectClass (class modèles de données instanciées avec l'id seulement des données à supprimer)
    - array $param (paramètre de la class modèle à enregistrer 
      dans la bdd exemple avec id_product obligatoir pour la suppression
      ['id_product'])

> [!WARNING]
> Cette méthode est à modifier pour réponde à l'implémentation du NATURAL JOIN 

Il faudra certainement modifier les paramètres transmis pour s'adapter ce que l'on souhaite 
supprimer dans la base de données, id_user,id_product,id_order,id_catagory
peu être que l'on pourrait ajouter un switch à l'intérieur avec une valeur transmise en paramètre pour faire le choix.

```php
  public function update(object $objectClass, array $param): void
```