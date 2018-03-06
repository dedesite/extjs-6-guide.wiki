## Création d'un formulaire

Le but est de créer un formulaire qui s'affichera dans la partie principale de
notre application. On va utiliser pour cela un panel avec un layout de type form
en partant du squelette de base créé dans l'étape 1.

Il faudra créer dans `Application.js` :

* Contenant un panel avec un layout `form` ayant plusieurs champs de formulaire
  :
  * Un champ "Nombre de W/h consommés /j" de type number, d'une valeur minimale
    de 0 et maximal de 50000
  * Un champ "Nb. de jours d'autonomie", valeur par défaut 3, min 1, max 6
  * Un champ "Utilisation d'un onduleur ?" de type checkbox
  * "Profondeur maximale de décharge des batteries", défaut 50, min 0, max 90
  * "Voltage des batteries", de type spinner, défaut 12, step 6, min 6, max 24
  * "Capacité des batteries en Ah", default 100, min 10, max 1000
* Et un label qui affichera pour l'instant "<strong>Nombre de batteries
  nécessaires : </strong>"

## Définition d'un ViewModel

### Le `bind`

Le viewModel permet de "binder" l'affichage ou les propriétés des composants sur
des changements de valeur. Ici, ce qu'on cherche à faire c'est déclencher un
recalcul du nombre de batteries nécessaires dès qu'une des variables du
formulaire à changée.

On pourrait faire ça avec un ViewController et écouter sur les événements change
mais je me dis que c'est pas mal de passer par un ViewModel pour ça.

Pour que l'affichage du label fasse appel à un viewModel, on va légèrement
modifier la définition de son champs html on passe de ça :

```js
html: "<strong>Nombre de batteries nécessaires : 4</strong>";
```

à ça :

```js
bind: {
  html: "<strong>Nombre de batteries nécessaires : {updateBatteryNumbers}";
}
```

Ce qui est entre accolade peut-être soit une donnée du `ViewModel` soit ce qu'on
appelle une formula. C'est une fonction (qu'on va définir) qui sera appelée
automatiquement qu'une des variables qu'elle utilise changera de valeur.

### La `formula` updateBatteryNumbers

La syntaxe des formulas est pas des plus évidentes et j'invite à lire les guides
d'architecture
[View Models & bindings](http://docs.sencha.com/extjs/6.5.2/guides/application_architecture/view_models_data_binding.html)
et
[View Model internals](http://docs.sencha.com/extjs/6.5.2/guides/application_architecture/view_model_internals.html)
pour comprendre un peu plus de quoi il retourne. C'est assez obscure au début,
puis après ça fait sens, même si c'est pas génial comme syntaxe...

On pourrait créer un fichier à part pour le `ViewModel` mais pour l'instant on
ne veut avoir qu'une formulas donc on va la définir dans notre vue.

Il faut rajouter à la déclaration de notre Application, la déclaration du
viewModel avec la formula :

```js
/* Le viewModel se met généralement avant les items */
viewModel: {
  formulas: {
    updateBatteryNumbers: {
      /** Code de la formulas **/
    }
  }
}
/* Déclaration des items */
items: [
  ...
]
```

Pour faire le calcul du nombre de batteries nécessaires, nous avons besoin de la
valeur de tous les champs du formulaire.

On les récupère généralement via la fonction `get` passé à la formula comme ceci
:

```js
name: function (get) {
    var fn = get('firstName'), ln = get('lastName');
    return (fn && ln) ? (fn + ' ' + ln) : (fn || ln || '');
}
```

Cette syntaxe, dite implicite, à le mérite d'être assez compacte.

Je préconise d'utiliser une syntaxe bien moins sympa mais qui évite de gros
soucis (explications oral du formateur recquise mais disons que le
`get('firstName')` qu'on voit plus haut fait des choses assez horribles).

L'idée c'est de définir les dépendances de notre formula avant la fonction elle
même. Dans notre cas, notre formula dépend de tous les champs de notre
formulaire, il faut donc tous les lister en utilisant la `reference` qu'on leur
aura attribué. C'est ce que l'on appel le binding implicite.

Exemple :

```js
something: {
    bind: {
        firstName: '{firstName.value}', // firstName est ici une référence de champs
        lastName: '{lastName.value}'
    },
    get: function (params) {
        return params.firstName + params.lastName; // Evite d'avoir à utiliser la fonction `get`
    }
}
```

Note : pour les checkbox c'est pas `value` mais `checked` qu'on doit utiliser.

`updateBatteryNumbers` doit renvoyer le nombre de batteries qui sera affiché.

### Calcul du nombre de batteries

Vous pouvez utiliser un faux calcul pour l'exercice mais si ça vous intéresse,
voici le vrai calcul :

* consoParJour = Nombre de Watt/h consommés par jour auquel on ajoute une perte
  de 3% pour la ligne et de 10% en plus si on utlise un onduleur (nbWatt /
  0.97 \* 0.9)
* consoACouvrir = consoParJour \* nbJourAutonomie
* capaciteDeBatterieNecessaire = consoACouvrir / (profondeurMaximale / 100)
* nbAmpHeureNecessaires = capaciteDeBatterieNecessaire / voltageBatterie
* numBatteryNeeded = Math.ceil(nbAmpHeureNecessaires / capaciteBatterie)

### Se passer de `reference`

Jusqu'ici, on a utilisé les `references` de chaque champs de formulaire pour
récupérer la valeur dans la formula, ça fonctionne, mais le mieux est d'utiliser
les données du `ViewModel` et de les binder à la valeur du champs de formulaire.

Voici comment définir des données dans un `viewModel` :

```js
viewModel: {
  data: {
    nomDuChamps: valeur
  },
  formulas: {
    // ...
  }
}
```

Rajoutez donc pour chaque champs de formulaire une données avec une valeur par
défaut.

Ensuite, modifier le code de définition des `items` de la sorte :

* Enlever toutes les `reference`
* A la place `value` mettez un champs `bind` dans lequel vous mettre en `{}` le
  nom du champs du `viewModel` :

```js
bind: "{nomDuChamps}",
```

* Modifiez la formula pour qu'elle ne prenne plus les `value` des références
  comme dépendance mais directement le nom du champs du `viewModel`.

Tout devrait fonctionner comme avant.

### Dans un `Model`

Une autre manière de faire est d'utiliser les champs [`calculate`](http://docs.sencha.com/extjs/6.5.3/modern/Ext.data.field.Field.html#cfg-calculate) d'un `Model` et de référencer le `record` dans le `viewModel`.
