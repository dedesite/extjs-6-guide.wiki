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

Puis il nous faut un moyen de changer le panel principal de l'application quand on clique sur les boutons du menu.

Nous allons créer pour cela un `ViewController` (voir [la doc à ce sujet](http://docs.sencha.com/extjs/6.5.2/guides/application_architecture/view_controllers.html)) afin de gérer les événements `click` sur chacun des boutons du menu.

Commençons par créer un fichier `app/view/ViewPortController.js` (Notre application étant contenu dans le `viewport` de l'application voir la fonction `launch`) comme suit : 
```js
Ext.define("App.view.ViewportController", {
  extend: "Ext.app.ViewController",
  alias: "controller.viewport"
});
```