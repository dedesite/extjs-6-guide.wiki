## Intro

Dans ce TP, on va permettre à notre application d'avoir plusieurs vues accessible via le menu de gauche, puis on va créer notre première grille ainsi que notre premier store.

## Organisons un peu les choses

Jusqu'ici nous avons mis tout notre code d'interface dans la déclaration d'items de `app/Application.js`. Ca allait quand on avait qu'une seule vue mais comme on veut en rajouter une nouvelle, il vaudrait mieux mettre le code du calculateur du nombre de batterie à part.

On va donc créer un dossier `app/view` dans lequel on mettra toutes les vues spécifiques à notre application.

Ensuite, créez un fichier `app/view/BatteryCalculator.js` dans lequel on va mettre le code d'interface défini dans `app/Application.js` ainsi que le code du viewModel. Le fichier final doit ressembler à ça 
```js
"use strict";

Ext.define("App.view.BatteryCalculator", {
  extend: "Ext.Panel",
  layout: "vbox",
  xtype: "batterycalculator",
  viewModel: {
    formulas: {
      updateBatteryNumbers: {
        bind: {
          nbWattsHourConsumption: "{nbWattsHourConsumption.value}",
          nbAutonomyDays: "{nbAutonomyDays.value}",
          hasInverter: "{hasInverter.checked}",
          maxBatteryUnloadDepth: "{maxBatteryUnloadDepth.value}",
          batteryVoltage: "{batteryVoltage.value}",
          batteryCapacity: "{batteryCapacity.value}"
        },
        get(params) {
          const lineLoss = 0.97; // Appromimation
          const invertLoss = 0.9;
          const percent = 100;
          const totalLoss = params.hasInverter
            ? invertLoss * lineLoss
            : lineLoss;
          const consumptionPerDay = params.nbWattsHourConsumption * totalLoss;
          const consumptionToCovert = consumptionPerDay * params.nbAutonomyDays;
          const capacityNeeded =
            consumptionToCovert / (params.maxBatteryUnloadDepth / percent);
          const ampHourNeeded = capacityNeeded / params.batteryVoltage;
          const numBatteryNeeded = Math.ceil(
            ampHourNeeded / params.batteryCapacity
          );
          return numBatteryNeeded;
        }
      }
    }
  },
  items: [
    {
      xtype: "panel",
      layout: "form",
      items: [
        {
          xtype: "numberfield",
          label: "Nombre de W/h consommés /j",
          reference: "nbWattsHourConsumption",
          width: 400,
          value: 200,
          minValue: 0,
          maxValue: 50000
        },
        {
          xtype: "numberfield",
          label: "Nb. de jours d'autonomie",
          reference: "nbAutonomyDays",
          width: 400,
          value: 3,
          minValue: 1,
          maxValue: 6
        },
        {
          xtype: "checkboxfield",
          label: "Utilisation d'un onduleur ?",
          reference: "hasInverter"
        },
        {
          xtype: "numberfield",
          label: "Profondeur maximale de décharge des batteries",
          reference: "maxBatteryUnloadDepth",
          value: 50,
          minValue: 0,
          maxValue: 90
        },
        {
          xtype: "spinnerfield",
          label: "Voltage des batteries",
          reference: "batteryVoltage",
          value: 12,
          minValue: 6,
          maxValue: 24,
          stepValue: 6
        },
        {
          xtype: "numberfield",
          label: "Capacité des batteries en Ah",
          reference: "batteryCapacity",
          value: "100",
          minValue: 10,
          maxValue: 1000
        }
      ]
    },
    {
      xtype: "label",
      bind: {
        html:
          "<strong>Nombre de batteries nécessaires : {updateBatteryNumbers}</strong>"
      }
    }
  ]
});
```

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

Pour changer le panel principal d'un container ayant le layout `card`, on utilise la fonction [setActiveItem](file:///home/dede/Projects/Formations/ExtJS/docs/extjs/6.5.2/modern/Ext.Container.html#method-setActiveItem)

Pour récupérer le panel dans le controller, il faut avoir définit sa `reference` et ensuite utiliser la fonction [lookupReference](http://docs.sencha.com/extjs/6.5.2/modern/Ext.app.ViewController.html#method-lookupReference).

En fonction de la `reference` du bouton passé en paramètre de `onMenuClicked`, on choisira l'item que l'on voudra mettre en avant.

## La même chose avec un viewModel

Il est possible de faire sans le `viewController` et de faire avec un `viewModel` car le champs [activeItem](http://docs.sencha.com/extjs/6.5.2/modern/Ext.Container.html#cfg-activeItem) est bindable

## Première grid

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

### Créer un store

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

Modifier `app/view/AdminPanel` de la sorte : 
```js
store: {
  type: "devices"
}
```

Pour créer un bouton avec un icone (voir [ici](http://fontawesome.io/cheatsheet/) pour la liste des icones) : 
```js
{
  xtype: "button",
  iconCls: "x-fa fa-plus",
  text: "Ajouter"
}
```