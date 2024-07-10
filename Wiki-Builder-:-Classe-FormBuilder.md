# Wiki: Utilisation de la Classe FormBuilder

Cette classe permet de générer des formulaires dynamiques en PHP.

## Liste des méthodes

| Méthode               | Arguments                                                             | Description                                                                                      |
|:---------------------:|:----------------------------------------------------------------------|:-------------------------------------------------------------------------------------------------|
| `setClassForm`        | `string $class_form`                                                  | Définit la classe CSS du formulaire.                                                             |
| `setClassActionGroup` | `string $class_action_group`                                          | Définit la classe CSS du conteneur des boutons et des liens en bas du formulaire.                |
| `setMethod`           | `string $method`                                                      | Définit la méthode HTTP du formulaire (`GET` ou `POST`).                                         |
| `setAction`           | `string $action`                                                      | Définit l'URL de soumission du formulaire. Si non définie, les données seront envoyées à la même page. |
| `addElementAction`    | `string $type`, `string $id`, `string $name`, `array $options` (optionnel) | Ajoute des boutons ou des liens en bas du formulaire.                                            |
| `addField`            | `string $type`, `string $id`, `string $name`, `string $label`, `array $options` (optionnel) | Ajoute des champs au formulaire. Types supportés : `textarea`, `select`, `text`, `password`, `email`, `image`, `date`, `month`, `number`, `checkbox`, `range`, `reset`, `file`. |

### Paramètres des méthodes

#### 1. `addField()`

- Arguments spécifiques aux balises `input`/`textarea`/`select` :

| Option              | Type    | Description                                                                                                            |
|:-------------------:|:--------|:----------------------------------------------------------------------------------------------------------------------|
| `class-label-group` | `string` | Pour modifier l'apparence du conteneur contenant les éléments `label` et `input`. Exemple : `['class-label-group' => 'ma-class ma-class2 ma-class3']` |
| `class-label`       | `string` | Pour modifier l'apparence du `label`. Exemple : `['class-label' => 'ma-class ma-class2 ma-class3']`                    |
| `class`             | `string` | Pour spécifier le style de l'`input`. Exemple : `['class' => 'ma-class ma-class2 ma-class3']`                         |
| `disabled`          | `bool`   | Pour désactiver l'`input`. Exemple : `['disabled' => true]`                                                           |
| `placeholder`       | `string` | Pour définir le placeholder de l'`input`. Exemple : `['placeholder' => 'mon placeholder']`                            |
| `attributes`        | `array`  | Pour définir des attributs supplémentaires. Voir : [MDN Web Docs](https://developer.mozilla.org/fr/docs/Web/HTML/Attributes). Exemple : `['attributes' => ['value' => '2024-04-10', 'min' => '2024-04-08', 'max' => '2024-04-14']]` |

- Arguments spécifiques à la balise `textarea` :

| Option      | Type   | Description                                              |
|:-----------:|:-------|:---------------------------------------------------------|
| `value-area` | `string` | Pour définir le texte contenu dans le `textarea`.       |

- Arguments spécifiques à la balise `select` :

| Option              | Type   | Description                                                                                         |
|:-------------------:|:-------|:---------------------------------------------------------------------------------------------------|
| `select-array-multi` | `bool`  | Si vrai, permet de passer un tableau multidimensionnel. À utiliser avec `options-keys`.              |
| `options-keys`      | `array` | Pour définir les clés des options dans un tableau multidimensionnel. Exemple : `['keyValue' => 'value_match', 'keyText' => 'text_match']` |
| `options-selected`  | `string` | Pour définir une option sélectionnée par défaut.                                                    |
| `options-select-array` | `array` | Tableau des options pour l'élément `select`. Accepte des tableaux simples, associatifs et multidimensionnels. |

### Exemple d'utilisation

```php
use Motor\Mvc\Builder\FormBuilder;

$formBuilder = new FormBuilder();
$formBuilder->setIdForm('example-form')
            ->setNameForm('exampleForm')
            ->setClassForm('form-class')
            ->setMethod('post')
            ->setAction('/submit')
            ->addField('text', 'username', 'username', 'Nom d\'utilisateur', ['placeholder' => 'Entrez votre nom'])
            ->addElementAction('submit', 'submit-btn', 'Envoyer', ['class' => 'btn-class']);

echo $formBuilder->render();

```

## Détails des paramètres

### Méthodes de `FormBuilder`

- **__construct**
  - **Description**: Définit la méthode du formulaire à `POST`.

- **render**
  - **Description**: Affiche le formulaire sur la page.
  - **Retour**: `string`

- **renderField**
  - **Paramètre**: `array $field`
  - **Description**: Affiche un champ du formulaire.
  - **Retour**: `string`

- **renderElementAction**
  - **Paramètre**: `array $elementAction`
  - **Description**: Affiche un bouton ou un lien du formulaire.
  - **Retour**: `string`

- **addSelectedOption**
  - **Paramètres**:
    - `array $optionsList`: Liste des options.
    - `array $optionSelectKey`: Clés des options.
    - `bool $optionsMulti`: Indique si c'est une sélection multiple.
    - `bool|string $isSelectedOption`: Option sélectionnée par défaut.
  - **Description**: Crée une liste d'options pour un élément select.
  - **Retour**: `string`

- **addValidationScript**
  - **Paramètre**: `mixed $script`
  - **Description**: Ajoute des règles de validation pour un champ.
  - **Retour**: `void`

- **setValidatorJS**
  - **Paramètre**: `ValidatorJS $validator`
  - **Description**: Définit une instance de ValidatorJS.
  - **Retour**: `void`
