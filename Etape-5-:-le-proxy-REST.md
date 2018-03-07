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

# Rajouter des filtres

Vous pouvez jouer avec les filtres sur le store de la grille.