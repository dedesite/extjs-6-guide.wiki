Ce guide est le support d'une formation ExtJs 6.5 que je vais donner à Paris du 4 au 6 décembre 2017.

J'ai décidé de le mettre sur GitHub et en licence Creative Commons afin de permettre à tout le monde de le réutiliser et aussi de le modifier.

# Qu'est ce que ExtJs ?

## ExtJs c'est

### Un framework (cadriciel pour les puristes) applicatif full js

Cela signifie que contrairement à beaucoup d'autres frameworks, il n'y a pas besoin d'écrire de l'html/css pour la création et l'agencement des vues. Tout se fait en javascript.

### Plutôt vieux

La première version étant sortie en 2007, c'est beaucoup dans le monde du web. Son gros atout à l'époque, et encore aujourd'hui pour beaucoup de clients, était d'être compatible internet explorer 6 et 7. ExtJs rendait alors possible la création d'applications métier complexes, proches d'une ergonomie de logiciels de bureau, sur le web. Là où faire un site avec un layout dynamique relevait de l'exploit pour quiconque faisait de l'html et du css.


### Inspiré de frameworks natifs

ExtJs tire sa philosophie de framework applicatifs natifs et a longtemps cherché à s'affranchir le plus possible de l'html et du css. On retrouve donc des concepts de Layout très similaire à ce qui peut se faire en Swing (Java) et une approche très orientée objet que l'on retrouve aussi dans Qt (C++) et Java.

### Open source : oui mais non

ExtJs (et d'autres produits Sencha) sont distribués sous un système de double licences. [https://www.sencha.com/legal/gpl/](GPLv3 (et gratuit)) pour tous les projets sous licence GPLv3, licence commerciale (et payante) pour tous les autres types de projets. C'est pas mal, beaucoup d'entreprises ont choisi ce modèle économique car il est vrai qu'il est difficile d'être rentable quand la seule activité qu'on a c'est de produire du code open source. Le souci, c'est que Sencha ne joue vraiment pas le jeu de l'open source. Tout d'abord, il faut demander un lien de téléchargement pour avoir les sources GPL sur leur site, ensuite celui-ci vous envoi l'avant dernière version version majeure, sans les correctifs (6.2.0 au lieu de 6.5.2 à l'heure où j'écris ces lignes) du framework, ce qui est plutôt naze. Ce rajoute à cela le fait qu'il n'y a pas de dépôt de sources publique, ni de moyen de remplir un bug ou de contribuer à la documentation. Bref, s'ils voulaient se couper d'éventuels retours et contributions que apporter la communauté libre, ils n'auraient pas pu faire mieux ! La licence GPL est donc plus une blague qu'autre chose et si vous voulez utiliser cet outil sérieusement, il faudra payer. Après, je comprends leur choix et je n'ai rien contre l'idée de payer pour un service de support. Je trouve simplement dommage qu'ils n'aient pas pousser l'ouverture un peu plus.

### Déroutant

Quand on vient de web, on peut vite être perdu en découvrant ExtJs. Pas d'html, pas ou peu de CSS, du javascript poussé avec un forte conception orientée objet qui n'est pas compatible avec la syntaxe ES6. On a clairement plus l'impression de coder une application de bureau en Qt ou en Java que de faire une application web !

### Vraiment complet

ExtJs n'est pas un simple outil de manipulation du DOM comme jQuery, ni de gestion de composant et de virtual dom comme React ou même comme Angular. Contrairement à tous ces outils, avec ExtJs on peut tout faire. Dans la plupart des cas, il n'y a pas besoin d'aller chercher une autre librairie ailleurs. Faire des tableaux dynamiques avec filtrage sur chaque colonne ? Afficher des graphes ? Toutes sorte de widgets ? Faire une Progressiv Web App ? Du drag and drop sur des composants haut niveau ? ExtJs sait tout faire ! Bon, pas tout bien, mais il a le mérite d'être complet et c'est un gros avantage quand on doit créer une application conséquente. Qui n'a pas passer énormément de temps à chercher le plugin jQuery qui va bien pour une tâche ? Là plus besoin de se poser cette question. Et si jamais vous ne trouvez pas votre bonheur dans l'ensemble des composants proposés, vous pouvez toujours créer le votre en agrégeant des composants de base. Une fois que vous maîtrisez l'outil, les possibilités sont infinies.

### Plutôt bien documenté

Contrairement a d'autres projets, ExtJs bénéficie d'une [documentation assez conséquente](http://docs.sencha.com/extjs/6.5.2/). L'API est très bien couverte et il est rare de trouver des erreurs. En revanche ça manque d'exemples d'utilisation concrets, il m'est arrivé de passer des heures à chercher quelque chose pour me rendre compte qu'il s'agissait simplement d'un paramètre à passer à ma classe. Paramètre bien documenté mais que je n'arrivais pas à trouver dans mes recherches. Ce qui est sans doute le plus frustrant quand on fait de l'ExtJs, c'est que la communauté est assez réduite et là où avec des frameworks plus connu, on peut palier les manques de documentation avec StackOverflow ou autre, ici c'est rarement le cas. Le [https://www.sencha.com/forum/](forum Ext) reste une valeur sûr où vous pourrez trouver de l'aide néanmoins.

### Compliqué

Comme beaucoup de frameworks qui cherchent à être polyvalents, cela se répartit souvent sur la complexité de l'outil. ExtJs n'échappe pas à cette règle et a un coût d'entrée assez conséquent. Hiérarchie de classe importante, layout multiples, gestion des données, MVC, MVVM, gestion des événements, du multi plateforme etc.

La philosophie monolithique et verticale du framework fait que l'articulation de tout ces éléments n'est pas fluide. Il n'y a qu'a regarder le code source des classes de base pour se rendre compte du nombre incroyables de cas à prendre en compte ! Il n'est pas rare de trouver des commentaires de plusieurs lignes expliquant la raison de telle ou telle modification dans le code. Le fait qu'un développeur ait pris la peine de détailler à ce point une modification est une bonne chose et montre sans doute le sérieux des employés de Sencha. En revanche, cela en dit long aussi sur l'imbrication des différents éléments du framework et de la difficulté à le maintenir...

### Compatible mobile

Avant ExtJs 6.0, il existait une version d'Ext spécifique au développement sur plateformes mobile (tablettes et ordiphone) : Sencha Touch. Cette version, assez proche de la philosophie d'Ext, avait une particularité qui était qu'elle se basait sur des standards du web plus récent car ciblant des navigateurs Safari et Chrome principalement.

Historiquement ExtJs ne se repose pas sur le navigateur et des directives CSS pour effectuer l'agencement (layout) des éléments de la page. Cela était du à la nécessité de supporter des navigateurs comme IE 6 qui n'avaient pas la capacité de gérer des propriétés CSS avancées. ExtJs devait donc gérer le positionnement de ses composants en javascript, ce qui plombait grandement les performances et ne permettait pas de bénéficier de tout un tas d'optimisation de rendu développées par les navigateurs.

Depuis la version 6.0, Sencha Touch et ExtJs ont fusionné en un seul et même framework : ExtJs. Il reste par contre toujours deux versions, appelés toolkit : "classic" et "modern".

La version classique comprend tous les composants graphiques historiques et hérite donc du système d'agencement en javascript.

La version modern comprend tous les composants graphiques issus de Sencha Touch et bénéficie donc d'un affichage plus performant, respectueux des standards et optimisé sur mobiles. Aujourd'hui, la version "modern" n'est pas encore à iso fonctionnalité avec la version "classic", se qui justifie encore la coexistence de ces deux toolkits.

Il est important de noter que les toolkits "classic" et "modern" partagent en revanche tout le reste du code indépendant de l'affichage. Ces fonctionnalités constituent le **"core"** de ExtJs.

## ExtJs n'est pas

### Super Sexy

Parler à un développeur javascript d'ExtJs, il y a peu de chance qu'il soit enthousiaste (à part si c'est un employé de Sencha...).

C'est sûr, comparé à un React, Vuejs ou autre, y à pas photo ! C'est sans doute moins bien pensé, moins sexy, pas communautaire, peu utilisé. Bref, y a mieux pour faire gonfler le CV !

Mais bon, il a le mérite d'être très complet et de permettre de créer des applications complexes sans avoir recours à d'autres librairies. Pour certains, c'est un confort. Pour d'autres, un cauchemar... quand on est fan de micro framework, des petits modules npm qui font une chose mais qui la font bien, ExtJs est la pire des choses.

C'est une question de point de vue et d'usage selon moi.

Quand on est une grosse industrie qui investit des millions dans le développement d'un logiciel qui est censé durer plusieurs années, il est difficile de se baser sur des outils parfois développés par une seule personne et dont le support dépend de la bonne volonté de celle-ci. Qui n'a pas déjà eu des problèmes de sécurité avec un module npm plus maintenu mais que vous utilisez dans toute votre application ?

### A la mode

Cela rejoins le point précédent. ExtJs est plutôt confidentiel dans l'éco système javascript et il est difficile pour les employeurs de trouver des profils compétents dans cette technologie.

### Pour tout le monde

Si votre besoin est de réaliser un site vitrine, même légèrement dynamique, un blog ou autre, ExtJs n'est pas pour vous. De même que si vous cherchez un outil pour réaliser un composant graphique réutilisable au sein d'une page HTML, ExtJs n'est pas forcément le bon choix.

ExtJs est bon pour faire des applications web plein écran, multiplate-forme, avec des agencements complexes et des éléments graphiques manipulant beaucoup de données (grilles, graphiques etc.).

## Particularités

### Framework "all-in-one"

Comme dis plus haut, ExtJs se démarque par la richesse des éléments graphiques proposés de base par le framework. Il permet de réaliser des applications complexes sans avoir recours à des modules externes.

### Pas ou peu d'Html

C'est un choix que peu de frameworks ont fait et cela constitue une vraie particularité. Si vous n'aimez pas l'HTML et le CSS, vous aimerez sans doute ExtJs :).

Bien sûr, ExtJs génère bien de l'html afin de pouvoir s'afficher dans votre navigateur mais cette tâche est délégué au framework. Le développeur n'utilise l'html que lorsqu'il veut mettre en page un contenu particulier dans son application, pas pour gérer son agencement.

### Pas ou peu de CSS

Encore une fois, vous n'avez pas à avoir recours à des classes CSS pour positionner les éléments de votre application. ExtJs, génère tout seul les classe qui vont bien en fonction de l'agencement que vous avez précisez dans votre Javascript. C'est sans doute encore plus pratique que d'utiliser twitter bootstrap.

En revanche, cela a le désavantage 