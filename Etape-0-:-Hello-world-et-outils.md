## Étape 0 : Hello world et outils

## Introduction

Dans cette première étape, nous allons créer notre première application ExtJs en
utilisant Sencha Cmd et mettre en place nos différents outils d'aide à la
production qui sont ESLint et prettier.

## Étapes

* Installez Sehttps://www.sencha.com/products/extjs/cmd-download/ncha Cmd (à [télécharger ici](https://www.sencha.com/products/extjs/cmd-download/))
* Copiez le sdk extjs dans un répertoire comme cela
  `C:\Users\Myname\sencha-sdks\ext-6.5.3`
* Configurer sencha cmd afin qu'il sache où trouver le SDK : 

`sencha config --prop sencha.sdk.path=C:\Users\Me\sencha-sdks --save`
* Allez dans le répertoire de l'application
* Créez votre application : 

`sencha app init --ext@6.5.3 --modern App`
* Lancez votre application : 

`sencha app watch`
* Configurez votre éditeur de texte avec prettier :
  * `npm install -g prettier`
  * installer le bon plugin pour votre éditeur
    https://prettier.io/docs/en/editors.html
  * Configurer la bonne indentation (2 espaces, pas de tab). Peu importe ce que
    vous préférez, l'idée c'est d'avoir un code consistant avec le reste de la
    communauté Js et autant avoir la même configuration qu'un maximum de gens,
    même si ce n'est pas la config par défaut de ExtJs...
  * Ajouter aussi le "format on save" c'est plus pratique
* Configurez votre éditeur de texte avec ESLint
  * `npm install -g eslint`
  * installer le bon plugin pour votre éditeur :
    https://eslint.org/docs/user-guide/integrations
* Ouvrez votre navigateur à cette adresse : `http://localhost:1841/`
* Faire en sorte que ESLint ne vous dise plus rien :)

_Note: Nous utilisons le nom générique "App" pour l'application afin de générer
un namespace court._

Vous pourrez par la suite modifier le nom de l'application dans le fichier
`app.json` généré par Sencha Cmd.

## Utilisation de ES6

Depuis la version 6.5 du Sencha Cmd, il est possible d'utiliser la plupart des
fonctionnalités d'ES6, ce qui était impossible avant à cause de l'utilisation de
Rhino pour la compilation du javascript. Sencha Cmd utilise maintenant Google
Closure qui est "ES6 friendly".

Même si l'utilisation d'ES6 est encore peu répandue dans la communauté ExtJs,
j'ai fais le choix de l'utiliser exclusivement pour l'ensemble de ce guide.
C'est, à mon avis, une amélioration majeure du langage qui est déjà adopté par
une majorité de frameworks.

## A propos de prettier

J'ai aussi décidé d'utiliser l'outil de formatage de code
[prettier](https://prettier.io/) afin de pouvoir se concentrer sur le code et de
ne pas se poser la question de comment on le format. Je ne suis pas forcément
toujours d'accord avec les choix qu'ils ont fait, mais je me dis que si tout le
monde utilise prettier, le code javascript va gagner en lisibilité et en
"portabilité".

## A propos de ESLint

[ESLint](https://eslint.org/) est un outil très répandu dans la communauté
JavaScript. Il permet de détecter (et parfois corriger) les éventuelles erreurs
de styles ou de programmation ainsi que les mauvaises utilisations du langage.
C'est un réel atout pour garder un code consistant.

Je l'ai configurer en mode "ES6".
