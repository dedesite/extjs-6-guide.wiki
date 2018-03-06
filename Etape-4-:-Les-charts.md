## Intro

Les graphiques (`charts`) ne sont pas inclus par défaut dans les projets ExtJs, il faut donc les rajouter en dépendance.

Pour faire cela, modifiez le fichier `app.json` : 
```js
"requires": ["font-awesome", "charts"],
```

Puis relancez le `sencha app watch`

## Graphique de production des panneaux photovoltaïques

### Un nouveau panel

On veut pouvoir afficher de manière graphique la production mois par mois d'un panneau photovoltaïque en fonction de sa localisation.

Pour cela, on va rajouter une entrée de menu ainsi qu'une nouvelle vue qu'on va créer dans le fichier `app/view/SolarChart.js`.

Pour l'instant, on ne met rien dans ce fichier à part les dépendances spécifiques aux graphiques.

```js
Ext.define("App.view.SolarChart", {
  extend: "Ext.Panel",
  xtype: "solarchart",
  requires: [
    "Ext.chart.CartesianChart",
    "Ext.chart.series.Bar",
    "Ext.chart.axis.Numeric",
    "Ext.chart.axis.Category"
  ],
  html: "Coucou"
});
```

Modifiez le fichier `ViewPortController` pour gérer la navigation vers cette nouvelle vue.

### Avec un graphique c'est mieux

On va créer un premier graphique "en baton" (type `bar` en ExtJs) avec des données simplifiées dans un premier temps.

Modifier le fichier `app/view/SolarChart.js` de la sorte : 
```js
layout: "fit",
items: [
  {
    xtype: "cartesian",
    reference: "chart",
    insetPadding: "20 10",
    store: {
      fields: ["month", "production"],
      data: [
	{month: "Janvier", production: 281},
	{month: "Février", production: 386},
	{month: "Mars", production: 474},
	{month: "Avril", production: 468},
	{month: "Mai", production: 479},
	{month: "Juin", production: 494},
	{month: "Juillet", production: 509},
	{month: "Aout", production: 504},
	{month: "Septembre", production: 476},
	{month: "Octobre", production: 386},
	{month: "Novembre", production: 293},
	{month: "Décembre", production: 257}
      ]
    },
    axes: [
      {
        type: "numeric",
        position: "left",
        minimum: 80,
        title: "Production (Wh/jour) panneau de 100W"
      },
      {
        type: "category",
        position: "bottom"
      }
    ],
    series: [
      {
        type: "bar",
        xField: "month",
        yField: "production"
      }
    ]
  }
]
```

Vous devriez avoir un joli petit graphique.

### Et un vrai store avec plus de données

C'est bien d'afficher ce graphique, mais on aimerait pouvoir saisir la ville que l'on veut et ainsi voir les données du graphique changer de manière dynamique.
Pour cela, on va créer un store dans lequel on placera nos données et notre graphique le référencera.

Pour commencer, créer un fichier `app/store/Photovoltaic.js` dans lequel vous mettrez le contenu du store décrit plus en rajoutant en début de fichier ce bout de code : 
```js
Ext.define("App.store.Photovoltaic", {
    extend: "Ext.data.Store",
    alias: "store.photovoltaic",
```

Puis modifiez le fichier `app/view/SolarChart.js` de la sorte : 
```js
store: {
  type: "photovoltaic"
},
```

Vous devriez avoir le même comportement.

### Des données triées par ville

Vous l'avez sans doute remarqué, les `charts` aiment bien des données bien formatés. Idéalement un tableau contenant un objet pour chaque élément du graphe (points, barres ou autre), chaque objet contenant les informations nécessaire à  l'affichage du graphique.

Or, ici nous voulons pouvoir spécifier des données formatées autrement, par exemple avec un tableau contenant la production annuel par ville.

Rajouter à votre fichier `app/store/Photovoltaic.js` la propriété suivante : 
```js
    rawData: [
        {
            city: "Lille",
            yearProduction: [
                116,
                180,
                301,
                396,
                384,
                389,
                387,
                350,
                329,
                230,
                131,
                107
            ]
        },
        {
            city: "Marseille",
            yearProduction: [
                281,
                386,
                474,
                468,
                479,
                494,
                509,
                504,
                476,
                386,
                293,
                257
            ]
        }
    ],
```

`rawData` n'est pas une propriété des `charts` et comme vous le voyez les données ne sont pas très bien formatées.

Ce qu'il faudrait faire c'est formater les données du store pour les rendre compatibles avec `charts` par exemple dans le constructeur de la classe.

Pour l'instant, on se contentera de prendre les données de la première ville (Lille) et on va supprimer `data` vu qu'on veut charger les données dynamiquement.

Rajoutez donc une fonction `constructor` dans votre store et appeler la fonction [setData](http://docs.sencha.com/extjs/6.5.2/modern/Ext.data.Store.html#method-setData) : 
```js
constructor(...args) {
  // remplace le callParent (incompatible avec strict mode)
  App.store.Photovoltaic.superclass.constructor.apply(this, args);

  // Faire sa tambouille ici pour formater correctement les données...

  this.setData(goodData);
}
```

### Pouvoir choisir sa ville

Il serait bien de pouvoir sélectionner dans une selectbox la ville que l'on souhaite et voir les données du graphique évoluer non ?

Pour cela, on va rajouter à notre fichier `app/view/SolarChart.js` une toolbar (propriété [tbar](http://docs.sencha.com/extjs/6.5.2/modern/Ext.Panel.html#cfg-tbar) du panel) et mettre dedans un [selectfield](http://docs.sencha.com/extjs/6.5.2/modern/Ext.field.Select.html), on va lui attribuer un `label`, et des options (pour l'instant que 2 villes) : 
```js
options: [{ text: "Lille", value: 0 }, { text: "Marseille", value: 1 }],
```

Il faut ensuite écouter sur l'événement change. La manière la plus simple de faire est de rajouter une propriété listeners : 
```js
listeners: {
  select: "onCityChange"
}
```

Il faudra aussi créer un viewController (dans un fichier `app/view/SolarChartController.js` par exemple) et déclarer `onCityChange` dedans. Puis référencer votre controller dans votre vue `controller: "solarchart",`.

Dans le `onCityChange`, récupérer le store de votre graphique en utilisant `lookupReference` puis `getStore` et appeler une fonction `selectCity` sur le store qui prend en paramètre la valeur de l'élément sélectionnée : 
```js
onCityChange(selector) {
  // ... récupération du store ...
  store.selectCity(selector.getValue());
}
```

Il ne vous reste plus qu'a coder `selectCity` qui va appeler formater les `rawData` du store comme il faut en fonction de l'index de la ville sélectionnée et appeler `setData`.