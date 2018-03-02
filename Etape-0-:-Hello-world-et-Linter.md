## Introduction

Dans cette première étape, nous allons créer notre première application ExtJs en utilisant Sencha Cmd et mettre en place nos différents outils d'aide à la production qui sont ESLint et prettier.

## Utilisation de ES6

Depuis la version 6.5 du Sencha Cmd, il est possible d'utiliser la plupart des fonctionnalités d'ES6, ce qui était impossible avant à cause de l'utilisation de Rhino pour la compilation du javascript.
Sencha Cmd utilise maintenant Google Closure qui est "ES6 friendly".

Même si l'utilisation d'ES6 est encore peu répandue dans la communauté ExtJs, j'ai fais le choix de l'utiliser exclusivement pour l'ensemble de ce guide. C'est, à mon avis, une amélioration majeure du langage qui est déjà adopté par une majorité de frameworks.

## A propos de prettier

J'ai aussi décidé d'utiliser l'outil de formatage de code [prettier](https://prettier.io/) afin de pouvoir se concentrer sur le code et de ne pas se poser la question de comment on le format. Je ne suis pas forcément toujours d'accord avec les choix qu'ils ont fait, mais je me dis que si tout le monde utilise prettier, le code javascript va gagner en lisibilité et en "portabilité".

## A propos de ESLint

[ESLint](https://eslint.org/) est un outil très répandu dans la communauté JavaScript. Il permet de détecter (et parfois corriger) les éventuelles erreurs de styles ou de programmation ainsi que les mauvaises utilisations du langage. C'est un réel atout pour garder un code consistant.

Je l'ai configurer en mode "ES6".

## Sencha cmd

`sencha app watch`