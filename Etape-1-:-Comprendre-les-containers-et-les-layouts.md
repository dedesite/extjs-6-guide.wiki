## Ajouter un joli titre et un menu

Sencha Cmd nous a créé une application minimaliste. C'est bien car cela évite de
commencer avec trop de fichiers et permet de faire ce que l'on veut par la
suite, mais bon on va pas bien loin avec ça.

La première chose à faire c'est de créer une classe qui dérive de
`Ext.Application` afin de spécifier le fonctionnement de notre application.

Vous allez donc créer un dossier `app` dans lequel on mettra tous les fichiers
relatif à notre application. C'est une convention en ext car il est possible de
découper l'application en `packages` et dans ce cas là on aurait aussi un
dossier du même nom.

Créer ensuite un fichier `Application.js` dedans et mettez ce contenu :

```js
"use strict";

Ext.define("App.Application", {
  extend: "Ext.app.Application",

  name: "App",

  requires: ["App.*"],
  launch() {
    Ext.Viewport.add({
      xtype: "panel",
      header: {
        title: "La maison autonome"
      },
      html: "Hello World!",
      padding: 20,
      items: [
        {
          xtype: "toolbar",
          docked: "left",
          items: [
            {
              xtype: "button",
              text: "Soleil"
            }
          ]
        }
      ]
    });
  }
});
```

Maintenant modifier votre fichier `app.js` de cette manière :

```js
"use strict";
/*
 * This call registers your application to be launched when the browser is ready.
 */
Ext.application({
  name: "App",

  extend: "App.Application"
});
```

Ouvrez votre navigateur... ça a tout de suite plus de gueule non ?

## Explication du code

Décorticons ce code ligne par ligne.

### Use strict

`"use strict";`

C'est une directive spéciale qui permet de préciser au navigateur que l'on veut
executer notre code javascript en mode "strict", ce qui permet au navigateur de
faire des optimisations et empêche l'utilisation de fonctions aujourd'hui
considérées comme dangeureuses. Tout code javascript récent devrait être écrit
en mode strict (ou en utilisant les modules ES6 qui sont en
[mode strict par défaut](http://exploringjs.com/es6/ch_modules.html#_browsers-scripts-versus-modules)).
Plus d'info sur le mode strict sur
[le site MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Strict_mode).

### Le modèle objet ExtJs

```js
Ext.define("App.Application", {
  extend: "Ext.app.Application",
```

`Ext.define` est la manière de définir une classe en ExtJs. Et oui, bien que le
mot clé `class` est arrivé il y a de cela quelques temps dans le monde Js, Ext
était là bien avant et ils ont créé leur propre implémentation de la
programmation orientée objet. C'était d'ailleurs très souvent le cas à l'époque
et ça l'est encore pour pas mal de frameworks
([emberjs par exemple](https://guides.emberjs.com/v2.16.0/object-model/classes-and-instances/#toc_defining-classes)).

On lui passe une déclaration (sous forme d'un objet javascript) qui contient les
différentes propriétés et méthodes de la classe ainsi que certaines
configurations nécessaires à la création de la classe. L'attribut `extend` par
exemple permet de préciser la classe mère (plus d'info
[ici](http://docs.sencha.com/extjs/6.5.2/modern/Ext.html#method-define)).

Ils ont aussi inventé leur propre système de module car, bien que cette
fonctionnalité existe nativement en javascript, elle est
[très récente](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/import#Browser_compatibility).

Pour Ext 7, Sencha souhaite évoluer vers un modèle objet plus standard et
utiliser les modules ES6 (plus d'info
[sur le blog de Sencha](https://www.sencha.com/blog/ext-js-and-es201567-modernizing-the-ext-js-class-system/)).

## Autres paramètres

`name: "App",`

Bon c'est le nom de votre application...

`requires: ["App.*"],`

Comme je vous le disais, Ext a développé son propre système de module et pour
pouvoir faire appel à des classes provenant d'autres fichier, on utilise
l'attribut `requires` auquel on passe le nom complet (namespace compris) des
classes que l'on veut utiliser.

Pour éviter d'avoir à le mettre chaque fois, on requiert toutes les classes du
namespace `App`. C'est un peu bourrin et sûrement que si vous voulez faire les
choses proprement, vous préférerez définir pour chaque classe quelles sont ses
dépendances, mais ça fonctionne bien et c'est ce qui est fait dans
[l'application d'exemple de ExtJs](https://github.com/sencha-extjs-examples/Coworkee).
Elle est censée montrer les bonnes pratiques alors j'ai fais pareil :).

`launch() {`

C'est la méthode appelé au moment où tous les élements de l'application (code,
images, etc.) ont été chargé, c'est généralement là qu'on créer notre vue
principale.

## La création de l'interface

`Ext.Viewport.add({`

Le `Viewport` est une classe spéciale d'ExtJs qui est le `Container` principal
de toute l'application. Il prend automatiquement toute la place disponible sur
la page et peu contenir d'autres éléments.

La méthode `add` permet justement de rajouter des éléments à ce `Container`.

Un `Container`, comme son nom l'indique, est un élément qui contient d'autres
éléments. Cela peut être d'autres `Container` ou des composants graphiques comme
les boutons, les grilles et autre composants qui s'affichent à l'écran.

Un `Container` permet de définir la manière dont les éléments graphiques vont
être agencés, ExtJs utilise le terme de `layout`.

Il y a plusieurs type de `layout`, nous allons y revenir bientôt, celui du
ViewPort est le layout `card` par défaut, cela signifie qu'il peut contenir
plusieurs éléments, mais qu'un seul sera affiché en même temps.

```js
{
  xtype: "panel",
  header: {
    title: "La maison autonome"
  },
  html: "Hello World!",
  padding: 20,
  items: [
    {
      xtype: "toolbar",
      docked: "left",
      items: [
        {
          xtype: "button",
          text: "Soleil"
        }
      ]
    }
  ]
}
```

Ici, on décrit le contenu de notre `ViewPort` (voir plus bas pour l'explication
de cette notation).

On veut créer un `Panel`, qui est un autre type de `Container`, qui a la
particularité d'avoir un `header` qui est un élément graphique qui se
positionnera directement en haut de notre page avec un style qui va bien.

C'est exactement ce qu'il nous faut pour le `header` de notre application.

Ensuite, on précise le contenu `html` de notre panel, un padding (c'est une des
rares propriété CSS que l'on défini dans la description d'un objet en ExtJs), et
enfin les `items`.

Ce sont les éléments que contient un `Container`. Ici, on précise que l'on veut
une toolbar qui s'affichera sur la gauche et on précise son contenu, un bouton
avec comme texte "Soleil".

Jusqu'ici c'est pas trop compliqué ? :)

Note 1 : On aurait pu créer la toolbar comme ça aussi, mais j'ai pensé que
c'était plus pédagogique de décomposer sa création

```js
lbar: [
  {
    xtype: "button",
    text: "Soleil"
  }
];
```

Note 2 : Le `xtype` est le type d'élément que l'on veut créer, il est utilisé
comme un raccourci permettant d'éviter d'écrire `Ext.Panel` par exemple.

## A propos du système "déclaratif"

ExtJs utilise principalement un système de notation que l'on dit "déclaratif",
c'est à dire que l'on défini des objets et les interfaces via une description
(contenue dans un objet javascript) plutôt qu'en appelant directement les
fonctions de l'API ExtJs.

On pourrait très bien écrire cette interface de cette manière, mais ce n'est pas
une pratique répandue :

```js
const button = Ext.create("Ext.Button", {
  text: "Soleil"
});

const toolbar = Ext.create("Ext.Toolbar", {
  docked: "left",
  items: [button]
});

const mainPanel = Ext.create("Ext.panel.Panel", {
  title: "La maison autonome",
  html: "Hello World!",
  items: [toolbar]
});

Ext.Viewport.add(mainPanel);
```

Avouez que c'est moins lisible !

Cela à l'avantage de devoir écrire moins de code et de se concentrer sur les
données qui changent.

En revanche, l'inconvénient est qu'il est souvent plus difficile de trouver
quand on fait une erreur dans la déclaration (mauvais nommage par exemple) que
quand on fait une erreur dans l'appel d'une fonction de l'API. Dans le premier
cas, il y a de forte chance qu'aucune erreur Js soit remontée et qu'on se
retrouve simplement avec une page blanche. Dans le second cas, on aura forcément
une erreur js si la fonction que l'on cherche a appeler n'existe pas par
exemple.

Autre inconvénient, quand on a des interface graphiques complexes avec beaucoup
d'interaction et des configuration particulières, le code source devient vite
illisible. Puis si on veut rajouter des éléments à un gros `Container` ou
changer la hiérarchie, c'est pas évident sans tout faire péter...

## A propos des layouts

Comme je l'ai dis, ExtJs agence ses éléments en fonction d'un `layout` qui est
défini dans un `Container`.

C'est la grosse différence de ExtJs par rapport aux autres frameworks Js actuels
(React, Angular...) qui se basent sur du Html et du Css pour faire la mise en
page. On pourrait se risquer à une analogie en disant que les `Container` sont
des `<div>` et le `layout` serait les styles `css` appliqués aux `<div>`.

C'est une manière de faire peu commune dans le Web qui est plus héritée des
frameworks applicatifs comme Swing (Java), ou Qt (C++). Cela permet de
s'affranchir de tout un tas de soucis liés au html et au css mais rend
l'inclusion d'éléments Extjs un peu complexe dans un site internet classique.

Ca tombe bien ExtJs est plutôt fait pour créer des applications métiers plein
écran. Ca n'aurait pas de sens de coder un blog ou site vitrine avec.

Ca a aussi le désavantage de rendre le DOM plus complexe car ExtJs crée plus de
`<div>` que qu'un développeur web le ferai manuellement.

## Faire joujou avec les layouts

Maintenant que l'on sait créer un panel avec des items dedans, on va tout
chambouler afin de jouer un peu avec le système de layout d'ExtJs et ainsi
comprendre les différentes fonctionnalités de mise en page.

Pour cet exercice, on va modifier le thème par défaut d'ExtJs afin de rendre
plus visible les différents panel et de réduire la taille de leur `header` pour
pouvoir en mettre plus.

La première chose à faire est de créer un fichier `app/Application.scss` dans
lequel on met ce contenu :

```css
$panel-header-background-color: grey;
$panel-border-color: red;
$panel-header-font-size: 10;
$panel-header-padding: 0px;
$panel-header-line-height: 0px;
$panel-header-min-height: 0px;
$panel-header-title-padding: 0px;
$panel-border-color: red;
```

Je ne rentrerai pas dans les détails sur ce que fais ce code, on verra les
thèmes plus tard.

Ensuite, vous allez modifier, temporairement, votre fichier `app/Application.js`
pour enlever la `toolbar`, le `padding` et le contenu `html` de cette manière :

```js
Ext.Viewport.add({
  xtype: "panel",
  header: {
    title: "La maison autonome"
  },
  items: []
});
```

Et à la place, on va rajouter toute sorte de panel avec des layouts spécifiques
dedans.

Le but du jeu est d'avoir quelque chose qui ressemble [cette image](https://raw.githubusercontent.com/dedesite/extjs-6-guide/step-1-layout/img/layout_game.png).

Pour vous aider, le type de layout utilisé ainsi que l'attribut flex est précisé
dans le titre du panel.

Vous trouverez plus d'information sur les layouts dans la documentation.

* [Guide sur les layouts et containers](http://docs.sencha.com/extjs/6.5.2/guides/core_concepts/layouts.html)
* [Doc API Ext.Container](http://docs.sencha.com/extjs/6.5.2/modern/Ext.Container.html)
* [Doc API de Ext.layout.Auto (classe mère de tous les layouts)](http://docs.sencha.com/extjs/6.5.2/modern/Ext.layout.Auto.html)
* [Doc API de Ext.layout.Box (utilisée pour les HBox et VBox)](http://docs.sencha.com/extjs/6.5.2/modern/Ext.layout.Box.html)

Pour le premier panel, celui que vous avez déjà, il faudrait donc rajouter
l'élément suivant :

```js
layout: {
  type: "vbox"
},
```

Ou tout simplement :

```js
layout: "vbox",
```

Pour que les bordures s'affichent, il faut aussi rajouter pour tous vos panels
ça :

```js
border: true,
```

Quand il y a écrit `flex`, c'est que l'attribut `flex` a été renseigné de cette
manière :

```js
flex: 1, // Il est possible de mettre un autre chiffre
```

La propriété `align` se précise dans la déclaration du layout de cette manière :

```js
layout: {
  type: "vbox",
  align: "center"
},
```

On verra les formulaires plus en détail après, mais voilà comment on défini un
champs de formulaire :

```js
{
  xtype: "textfield",
  label: "Last Name"
},
```

Enfin, il est possible de définir toute votre interface dans une seule
déclaration en précisant les sous-items de cette manière :

```js
items: [{
  xtype: "panel",
  ...,
  items: [{
    xtype: "panel",
    ...,
    items: [{
      ...
    }]
  }]
}]
```

Happy hacking !
