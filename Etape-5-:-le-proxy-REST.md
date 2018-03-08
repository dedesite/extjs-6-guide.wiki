## Création d'un serveur REST

Mettez dans la racine de votre dossier les fichiers suivants : 
* [package.json](https://raw.githubusercontent.com/dedesite/extjs-6-guide/step-5-store-and-server/package.json) pour les dépendances (juste express mais bon)
* [index.js](https://raw.githubusercontent.com/dedesite/extjs-6-guide/step-5-store-and-server/index.js) qui contient un petit serveur rest qui gère les appareils et leur consommation

puis faites un : 

`npm install`

Pour lancer le serveur faites un : 

`node index.js`

On utilisera toujours `sencha app watch` mais sans le serveur web : 

`sencha app watch -w=false`

## Rajouter le proxy

Modifiez le store des `Devices` pour qu'il utilise un [proxy](http://docs.sencha.com/extjs/6.5.3/modern/Ext.data.proxy.Proxy.html) : 
* de type 'rest'
* sur l'url définie dans `index.js`
* avec l'option `writeAllFields` à `true`

Un [exemple dans la doc ExtJs](http://docs.sencha.com/extjs/6.5.3/guides/core_concepts/data_package.html#core_concepts-_-data_package_-_creating_a_model)

# Rajouter des filtres

Placez un champs de recherche dans le panel d'admin et appliquez un filtre sur le store de la grille avec la valeur de celui-ci.

Doc sur les filtres [ici](http://docs.sencha.com/extjs/6.5.3/modern/Ext.data.AbstractStore.html#cfg-filters) et [la](http://docs.sencha.com/extjs/6.5.3/modern/Ext.util.Filter.html) et la belle méthode [filter](http://docs.sencha.com/extjs/6.5.3/modern/Ext.data.AbstractStore.html#method-filter).