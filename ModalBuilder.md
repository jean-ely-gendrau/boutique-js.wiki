# ModalBuilder

Création de du pull request suite à la finalisation de la nouvelle fonctionnalité.

Cette fonctionnalité implémente une fenêtre du type modal de TailwindCss, le but est de pouvoir créer une modal et son bouton en quelque paramètre. 

La gestion se fait par la CLASS, lors du rendu de la modale l'id sera liée au data-toogle de FlowBite pour l'ouverture et fermeture de la fenêtre.

- Crée des fenêtres du type modal avec du contenu Static.
- Crée des fenêtres du type modal avec du contenu Dynamics (pour ce faire utilisé une fonction JS qui fait appel de la méthode et injectait la contenue de votre composant hydraté de ses données directement dans le Body de la fenêtre Modal).

## Voici un exemple d'implémentation rapide simple :

```php
  $newModal = new ModalBuilder(<p>Sample Modal Body</p>);
  
   echo $newModal->renderOpenButton('Connect')];
```

## Voici un exemple d'implémentation avancé :

```php
  $newModal = new ModalBuilder();
    $newModal
      ->setIdModal('sample-modal-advance')
      ->addHeader('modal-sample-head', '<h2>Sample Title</h2>')
      ->addBody(
        '<p>modal-sample-body</p>',
        'Sample Body',
      )
      ->addFooter('modal-sample-footer', '<p>Sample Footer Text</p>', [], 'footer');


    echo $newModal->renderOpenButton('Achat immédiat');
```

N'hésitez pas à me faire part de vos commentaires, suggestions d'amélioration ou d'utilisation.