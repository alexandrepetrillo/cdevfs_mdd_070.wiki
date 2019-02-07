## Exercice : Jeu de rôle (modélisation UML diagramme de classe)
Tous les personnes ont un nom et un niveau

Deux grandes catégories : magiciens et cogneurs

Les magicien ont besoin de « mana », ils disposent d’une certaine quantité et d’une capacité maximale

Les cogneurs sont soit des guerriers soit des rôdeurs.

Les guerriers doivent accumuler de la rage

Les rôdeurs sont toujours accompagnés d’un familier qui possède son propre nom et son propre niveau. ils sont liés à la 

vie à la mort, si l’un meurt l’autre aussi



## Exercice Decorator pattern
Soit la classe Email, 
avec un constructeur prenant le paramètre "texte" de type String 
et la méthode envoyer() qui écrit dans la console le contenu de l'email
On souhaite ajouter les fonctionnalités suivantes : 
1. envoyer un texte avec signature ajoutée automatiquement
1. envoyer un texte avec un "Bonjour madame, monsieur" ajouté automatiquement
1. envoyer un texte avec une signature et un "Bonjour madame, monsieur" ajoutés automatiquement
Proposer une solution utilisant le Decorator Pattern : UML + code JAVA (ou pseudo code) + code pour produire l'envoi des 3 messages cités

## Exercice Iterator pattern
Soit la classe ArbreBinaire possedant le constructure new ArbreBinaire(String etiquette)
et les propriétés (get/set) filsGauche et filsDroit de type ArbreBinaire, 
et le getter de le propriété etiquette
A l'aide du pattern iterator proposez une conception permettant d'itérer sur chaque noeud de l'arbre
UML + code JAVA (ou pseudo code) + code pour créer un arbre et le parcourir, en le parcourant on écrira dans la console le nom de l'étiquette



## Exercice : Jeu de rôle avec classe multiples (modélisation UML diagramme de classe)
Tous les personnes ont un nom et un niveau
Deux grandes capacités  : la magie et la force, la 1er requiert de la mana, la 2nd de la rage 
Trois types de personnages : magiciens, guerriers et paladin
Les magiciens ne peuvent faire que la magie grâce à leur mana
Les guerriers ne peuvent utiliser que la force grâce à leur rage
Les paladins peuvent faire les deux grâce à leur mana et leur rage

## Exercice Civilization (modélisation UML diagramme de classe)
Modéliser les villes dans un jeu similaire à Civilization :
Chaque ville possède:
un nom
Un nombre d’habitants
Des coordonnées (x,y)
Des bâtiments qui possèdent les propriétés:
un nom de type unique (bibliothèque, baraquement, …)
Une file de bâtiments à construire
On souhaite disposer des méthodes suivantes:
ajouter une ville
retrouver une ville par ses coordonnées
pour une ville, itérer sur l’ensemble de ses bâtiments 
