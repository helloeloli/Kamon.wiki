## Patron de conception :

### Le patron modèle-vue-contrôleur:
KamonDLL est le modèle il est indépendant mais n'affiche rien.
Kamon et KamonCLI sont la partie vue en console ou en graphique. Le but est juste d'afficher pour l'utilisateur. 
KamonCLI est aussi le contrôleur car il capte ce que l'utilisateur fait et le transforme en commande pour le modèle. 
### Le patron Utility Class: 
La classe Tools suit le patron Utility Class. Il permet de regrouper des méthodes qui sont utilisées dans plusieurs cases. Cela évite qu'elles soient répétées
### Le patron façade:
Le patron façade est Game car KamonCLI n'a besoin d'appeler que les méthodes de Game et toutes les autres classes sont gérées dans ces méthodes. Il n'y a que Player qui n'est pas géré directement par Game.

## Dépendances:

Kamon, KamonCLI et Tests dépendent tous de KamonDLL pour avoir accès à la logique du jeu. 
KamonDLL dépend de Persistance pour la gestion des données.
