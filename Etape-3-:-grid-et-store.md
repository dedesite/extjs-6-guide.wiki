## Intro

Dans ce TP, on va permettre à notre application d'avoir plusieurs vues accessible via le menu de gauche, puis on va créer notre première grille ainsi que notre premier store.

## Organisons un peu les choses

Jusqu'ici nous avons mis tout notre code d'interface dans la déclaration d'items de `app/Application.js`. Ca allait quand on avait qu'une seule vue mais comme on veut en rajouter une nouvelle, il vaudrait mieux mettre le code du calculateur du nombre de batterie à part.

On va donc créer un dossier `app/view` dans lequel on mettra toutes les vues spécifiques à notre application.

Ensuite, créez un fichier `app/view/BatteryCalculator.js`.

Créez dedans une classe via `Ext.define` qui hérite de `Ext.Panel` dans lequel on va mettre : 
* le code d'interface défini dans `app/Application.js`, sauf la toolbar et le menu
* ainsi que le code du viewModel.
* Donner lui le xtype `batterycalculator`

On va utiliser le [layout card](http://docs.sencha.com/extjs/6.5.2/modern/Ext.layout.Card.html) comme layout principal de l'application afin de permettre de changer de page principale et pourquoi pas de faire des transitions entre.
Il faut donc remplacer la définition dans `app/Application.js` par:

```js
{
  xtype: "panel",
  layout: "card",
  reference: "mainpanel",
  flex: 1,
  items: [
    {
      xtype: "batterycalculator" // remarquez que ça prend quand même moins de place :)
    }
  ]
}
```

## Création d'une nouvelle vue et navigation dans le menu

L'idée c'est de créer un panel d'admin qui va nous permettre de renseigner la consommation des différents appareils électroménagers.

On va commencer par créer un fichier `app/view/AdminPanel.js` dans lequel on ne met pour l'instant rien : 
```js
"use strict";

Ext.define("App.view.AdminPanel", {
  extend: "Ext.Panel",
  xtype: "admin",
  html: "Admin panel"
});
```

On souhaite aussi rajouter un bouton dans le menu de notre `Application`, vous devriez y arriver sans aide.

Rajoutez aussi à votre layout `card` un item de `xtype` `admin`. Il ne sera pas affiché car le layout `card` n'affiche qu'un item à la fois.

Il nous faut donc un moyen de changer le panel principal de l'application quand on clique sur les boutons du menu.

Nous allons créer pour cela un `ViewController` (voir [la doc à ce sujet](http://docs.sencha.com/extjs/6.5.2/guides/application_architecture/view_controllers.html)) afin de gérer les événements `click` sur chacun des boutons du menu.

Commençons par créer un fichier `app/view/ViewPortController.js` (Notre application étant contenu dans le `viewport` de l'application voir la fonction `launch`) comme suit : 
```js
Ext.define("App.view.ViewportController", {
  extend: "Ext.app.ViewController",
  alias: "controller.viewport"
});
```

Pour lié la vue de notre application à ce `ViewContoller`, il suffit de définir l'attribut `controller` de cette manière dans `app/Application.js`:
```js
  viewport: { // Dans une vue classique, pas besoin de mettre le controller dans viewport
    controller: "viewport" // correspond à l'alias qu'on a définit dans le ViewController
  },
```
Pour écouter sur les événements du bouton (click ou touch), on utilise la propriété `handler` (à faire sur tous les boutons) : 

```js
{
 xtype: "button",
 text: "Solaire",
 reference: "solaire",
 handler: "onMenuClicked"
}
```

Note : si vous ne souhaitez pas répéter la définition du `handler` pour tous les boutons, il est possible de définir un comportement par défaut pour tous les `items` d'un container de cette manière : 

```js
{
  defaults: {
    handler: "onMenuClicked"
  }
}
```

Il suffit ensuite de définir un fonction `onMenuClicked` dans notre `ViewController` : 

```js
onMenuClicked(btn) {
  // Ici il faut changer le panel central
}
```

Pour changer le panel principal d'un container ayant le layout `card`, on utilise la fonction [setActiveItem](http://docs.sencha.com/extjs/6.5.2/modern/Ext.Container.html#method-setActiveItem)

Pour récupérer le panel dans le controller, il faut avoir définit sa `reference` et ensuite utiliser la fonction [lookupReference](http://docs.sencha.com/extjs/6.5.2/modern/Ext.app.ViewController.html#method-lookupReference).

En fonction de la `reference` du bouton passé en paramètre de `onMenuClicked`, on choisira l'item que l'on voudra mettre en avant.

## Première grid

Maintenant que l'on doit pouvoir afficher le contenu d'`AdminPanel` en cliquant
sur le bouton, créons notre première grille !

Notez que j'ai créé pour l'instant un `store` dans lequel j'ai mis des données
statiques.

```js
Ext.define("App.view.AdminPanel", {
  extend: "Ext.Panel",
  xtype: "admin",
  layout: "vbox",
  items: [
    {
      xtype: "grid",
      store: [
        {
          device: "Frigo",
          averageConsumption: 300
        },
        {
          device: "Ordinateur",
          averageConsumption: 100
        },
        {
          device: "Machine à laver",
          averageConsumption: 3000
        },
        {
          device: "Sèche linge",
          averageConsumption: 3000
        },
        {
          device: "TV LCD",
          averageConsumption: 200
        }
      ],
      flex: 1,
      columns: [
        { text: "Appareil", dataIndex: "device", width: 200 },
        {
          text: "Consommation moyenne",
          dataIndex: "averageConsumption",
          width: 250
        }
      ]
    }
  ]
});
```

### Créer un store à part

Créer un fichier `app/store/Devices.js` dans lequel on met le contenu du store de la grid.

```js
Ext.define("App.store.Devices", {
  extend: "Ext.data.Store",
  alias: "store.devices",
  fields: ["device", "averageConsumption"],
  data: [
    {
      device: "Frigo",
      averageConsumption: 300
    },
    {
      device: "Ordinateur",
      averageConsumption: 100
    },
    {
      device: "Machine à laver",
      averageConsumption: 3000
    },
    {
      device: "Sèche linge",
      averageConsumption: 3000
    },
    {
      device: "TV LCD",
      averageConsumption: 200
    }
  ]
});
```

Modifier `app/view/AdminPanel.js` de la sorte : 

```js
store: {
  type: "devices"
}
```

## Ajout d'appareil

Il serait bien de pouvoir rajouter des appareils à cette liste.

Pour ce faire, rajoutez au dessus de la `grid` une `hbox` qui contient 2 champs et un bouton : 
* Un champs texte qui contiendra le nom de l'appareil
* Un champs de type `number` qui contiendra sa consommation moyenne
* Un bouton d'ajout

Code pour créer un bouton avec un icône (voir [ici](http://fontawesome.io/cheatsheet/) pour la liste des icones) : 
```js
{
  xtype: "button",
  iconCls: "x-fa fa-plus",
  text: "Ajouter"
}
```
La valeur des champs doit être gérer par un `viewModel` comme on a fait dans l'étape précédente.

### ViewController

Afin de gérer les événements de la vue, créez un `ViewController` nommé `App.view.AdminPanelController` et relié le à la vue comme on a fait précédemment.

Ensuite rajoutez un `handler` sur le bouton qui appelera une fonction du `ViewController` et qui ajoutera les données du formulaire dans le store de la grille.

Pour ce faire, vous aurez besoin de plusieurs fonctions : 
* [component.getViewModel](http://docs.sencha.com/extjs/6.5.3/modern/Ext.Component.html#method-getViewModel) si vous avez stocké les données du formulaire dans un `viewModel`, sinon vous pouvez récupérer les valeurs des champs un `getValue`.
* [viewController.lookup](http://docs.sencha.com/extjs/6.5.3/modern/Ext.app.ViewController.html#method-lookup)
* [grid.getStore](http://docs.sencha.com/extjs/6.5.3/modern/Ext.grid.Grid.html#method-getStore)
* [store.add](http://docs.sencha.com/extjs/6.5.3/modern/Ext.data.Store.html#method-add)
* [store.sync](http://docs.sencha.com/extjs/6.5.3/modern/Ext.data.Store.html#method-sync)
* [viewModel.set](http://docs.sencha.com/extjs/6.5.3/modern/Ext.app.ViewModel.html#method-set) si vous avez utilisé un `viewModel`, sinon `setValue`.

A vous de jouer !

## Suppression d'appareil

Maintenant qu'on a fait l'ajout, il faut pouvoir les supprimer.

On va rajouter une colonne dans notre grille qui contiendra des `tools` qu'on représentera pas une icone.

Code de la colonne à rajouter : 

```js
        {
          width: 70,
          cell: {
            tools: {
              remove: {
                iconCls: "x-fa fa-remove red",
                handler: "onRemove",
                weight: 1
              }
            }
          }
        }
```

Voici la signature du handler : 

```js
onRemove(grid, info)
```

Pour récupérer le record concerné, il suffit de faire un : 

```js
info.record
```

Je vous laisse coder la fonction `onRemove`.

## Ajouter des routes

En vous inspirant de : 
* L'application d'exemple [Coworkee](https://github.com/sencha-extjs-examples/Coworkee/blob/master/client/app/view/main/MainController.js)
* Et de la [super documentation](http://docs.sencha.com/extjs/6.5.3/guides/application_architecture/router.html)

Implémentez une route pour chaque entrée de menu.