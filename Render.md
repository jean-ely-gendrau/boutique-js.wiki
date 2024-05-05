## Render

Chaque envoie de page du serveur vers le client est rendu par la classe Render. La classe Render est étendu de la classe SessionManager.

> [!WARNING]
> La classe Render est propre au domaine où elle est instanciée. Si une redirection vers une url extérieur est utilisé dans un controller il ne faut pas utiliser les méthodes de rendu de page de la classe Render.

## Propriété de la classe Render

```php
protected $params = [];
protected $seoConfig;
```
La proriété params est un tableau de valeur passé en paramètre des méthodes addParams, getParams et addSession.
La proriété seoConfig est une valeur mixe utilisé dans de la cadre de la configuration CEO.

***

## Méthode de la classe Render

### __contruct()

```php
public function __construct()
{
	$this->seoConfig = FileImportJson::getFile('config/seo.fr.json');
	$this->addParams('rendering', $this);
	parent::__construct();
}
```

* ` $this->seoConfig = FileImportJson::getFile('config/seo.fr.json');` dans le constructeur de la classe `Render` importe un fichier JSON nommé `seo.fr.json` situé dans le répertoire `config` en utilisant la méthode `getFile()` de la classe `FileImportJson`. Le contenu de ce fichier JSON est ensuite assigné à la propriété `seoConfig` de l'instance de classe `Render`. Cela permet à la classe d'accéder et d'utiliser les données de configuration SEO stockées dans le fichier JSON à travers ses méthodes et fonctions.

* `$this->addParams('rendering', );` dans le constructeur de la classe `Render` ajoute l'instance d'objet de la classe `Render` elle-même au tableau `` avec la clé `'rendering'`. Cela permet d'accéder à l'objet dans le processus de rendu du modèle en utilisant la clé `'rendering'`.

* `parent::__construct();` dans le constructeur de la classe `Render` appelle le constructeur de la classe parente (`SessionManager` dans ce cas). Cela permet à la classe `Render` d'hériter et d'utiliser les status de session, définie dans le constructeur de la classe parente.

***

### Méthode render

#### render()

```php
public function render($template, ...$arguments)
    {
        // Démarre la mise en mémoire tampon
        ob_start();

        // Ajoute par la méthode addParams() les données de seoConfig en fonction de la variable $template, sinon par la donnée par Default
        $this->addParams('seoConfig', $this->seoConfig->{$template} ?? $this->seoConfig->Default);

        // Fusionne les arguments avec les paramètres et les extrait dans des variables utilisables dans le template
        extract(array_merge($arguments[0], $this->params));

        // Inclusion du header en passant les données SEO
        require_once __DIR__ . '/../../element/header.php';

        // Inclusion de la barre de recherche
        require_once __DIR__ . '/../../element/search.php';

        // Inclusion du template
        require_once __DIR__ . "/../../template/{$template}.php";

        // Inclusion du footer
        require_once __DIR__ . '/../../element/footer.php';

        // Récupère le contenu mis en mémoire tampon et l'efface
        $content = ob_get_clean();

        // Retourne le contenu
        return $content;
    }
```
La méthode render prends en paramètre le nom du template à afficher `$template`, les valeurs ajoutées au tableau d’arguments `...$arguments` à fusionner avec les paramètres.

1. Elle démarre une mise en mémoire tampon `ob_start();`.

2. Elle récupère, fusionne les données SEO avec le tableau d'arguments `array_merge($arguments[0], $this->params)` et les extraits dans des variables utilisables dans le template `extract(array_merge($arguments[0], $this->params));`.

3. Ensuite l'ensemble des éléments et le template sélectionné sont inclus dans l'ordre d'affichage `require_once __DIR__ . '/../../element/header.php';`.

4. Le contenu mis en mémoire est enfin récupèrer et en la mémoire tampon est effacée `$content = ob_get_clean();` puis le rendu final du template `$content` est retourné.

***

#### defaultRender()

```php
public function defaultRender($template)
    {
        // Démarre la mise en mémoire tampon
        ob_start();

        // Ajoute par la méthode addParams() les données de seoConfig en fonction de la variable $template, sinon par la donnée par Default
        $this->addParams('seoConfig', $this->seoConfig->{$template} ?? $this->seoConfig->Default);

        // Fusionne les arguments avec les paramètres et les extrait dans des variables utilisables dans le template
        extract($this->params);

        // Inclusion du header
        require_once __DIR__ . '/../../element/header.php';

        // Inclusion de la barre de recherche
        require_once __DIR__ . '/../../element/search.php';

        // Inclusion du template
        require_once __DIR__ . "/../../template/{$template}.php";

        // Inclusion du footer
        require_once __DIR__ . '/../../element/footer.php';

        // Récupère le contenu mis en mémoire tampon et l'efface
        $content = ob_get_clean();

        // Retourne le contenu
        return $content;
    }
```
La méthode defaultRender prends en paramètre le nom du template à afficher `$template` et retourne le contenu final du template `$content` de manière similaire à la méthode `render` mais sans utiliser de controller.

***

#### addParams()

```php
public function addParams(mixed $values, mixed $params = null)
    {
        if (is_array($values)) {
            foreach ($values as $key => $value) {
                $this->params[$key] = $value;
            }
        } else {
            $this->params[$values] = $params;
        }
    }
```


## Instanciation

La classe Render est instancié uniquement dans l’index.php