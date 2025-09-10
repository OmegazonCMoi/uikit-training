## Exercice 1 : 
- **Targets** : Une target est égal a une unité de construction au sein d'un projet. Elle va venir décrire une manière spécifique de compiler, lier et assembler un produit logiciel particulier à XCode. Chaque targets est composé de d'informations précises sur les fichiers sources à inclure, les ressources associées, les dépendances nécessaires, ainsi que les paramètres de compilation et d’exécution.

- **AppDelegate**: Point d'entrée de l'application qui gère le lancement, la mise en arrière plan, la fermteture etc..
- **SceneDelegate**: Fichier permettant de gérer une scène qui est une interface de l'application. Celui§ci permet de gérer plusieurs fenêtres dans l'application.
- **ViewController**: Controller permettant de gérer la vue de l'application tout en ayant la possibilité d'y ajouter une logique métier pour gérer les interactions utilisateur, modifier l’affichage, réagir aux événements, etc.
- **Main** : Fichier visuel où l'on construis l’interface utilisateur en mode graphique. On y places des boutons, labels, vues, etc., et on connecte les actions à notre ViewController.
- **Assets**: Endroit où l'on placera toutes les images, icônes de l'application. Permet de gérer facilement les ressources avec différentes résolutions.
- **LaunchScreen**: C’est l’écran de lancement affiché brièvement au démarrage de l’app.
- **Info**: Fichier de configuration au format plist qui contient des paramètres importants pour ton app, comme le nom de l’app, les permissions demandées (accès caméra, localisation…), la version etc..

- **Simulateur** : Le simulateur est un outil qui permet de reproduire l'environnement d'un appareil Apple comme un iPhone ou un Apple Vision directement sur le Mac. Cette application simule le fonctionnement de l'appareil sans avoir l'appareil physique souhaité. L'outil nous permets donc d'interargir avec comme lorsque nous utilisons l'appareil de basE.

## Exercice 2 :

- Cmd + R : Permet de rebuild le projet et donc de voir les modifications apportées à ce projet.
- Cmd + Shift + O : Ouvre un popup dans le style de Spotlight ayant pour fonction d'ouvrir des fichiers, retrouver des fonctions etc plus simplement.
- Le raccourci permettant d'indenter le code automatiquement est Ctrl + I
- Le raccourci permettant d'indenter le code automatiquement est Cmd + /


## Exercie 1 :

L’intérêt d’une propriété statique en programmation est de permettre de stocker une donnée partagée par toutes les instances d’un type (classe, structure ou énumération), ou même accessible sans créer d’instance du tout.


## Exercice 2 :

La méthode dequeueReusableCell(withIdentifier:) est essentielle pour les performances d'une application iOS utilisant une UITableView, car elle permet de réutiliser les cellules au lieu de les recréer à chaque fois qu'elles apparaissent à l’écran.


## Exercice 3 : 

1. Nous avons ajouté un NavigationController pour permettre la navigation entre plusieurs écrans dans l’application. Nous avons ajouté un NavigationController pour permettre la navigation entre plusieurs écrans dans l’application.

2. La NavigationBar est l’élément visuel affiché en haut de l’écran (avec le titre, les boutons, etc.). Le NavigationController, lui, est le composant qui contrôle cette barre et gère la navigation entre les vues.


## Exercice 1 :

Un Segue est une transition entre deux écrans (ViewControllers) dans une application iOS utilisant un storyboard. Il sert à passer d’un écran à un autre de manière visuelle et automatique, en définissant la navigation entre les vues dans Interface Builder sans écrire de code supplémentaire. Le segue peut être déclenché par un bouton, un événement, ou programmé en code.


## Exercice 2 :

Une constraint (ou contrainte) est une règle qui définit la position, la taille ou l’alignement d’une vue par rapport à une autre vue ou à son conteneur. Elle sert à organiser l’interface de façon flexible et adaptative sur différents écrans et orientations. Les contraintes sont les éléments de base d’AutoLayout, le système d’Apple qui gère automatiquement la disposition des vues en fonction de ces règles.
