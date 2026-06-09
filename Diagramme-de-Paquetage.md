[![](https://img.plantuml.biz/plantuml/svg/SoWkIImgAStDuUKgI4pEJanFLV1EpCtFKwZcvQhbvK8JTV7nmP08I2qgpWIQafUSYbsJiuydXaH8Qd59CKmGOg6UdXt24Yi56vlCt8ByeX8xEruki6fy2k3s45834WQfGNOqI5bYSd9gSJ58cKDgNWemE000)](https://editor.plantuml.com/uml/SoWkIImgAStDuUKgI4pEJanFLV1EpCtFKwZcvQhbvK8JTV7nmP08I2qgpWIQafUSYbsJiuydXaH8Qd59CKmGOg6UdXt24Yi56vlCt8ByeX8xEruki6fy2k3s45834WQfGNOqI5bYSd9gSJ58cKDgNWemE000)

## Description :
Le paquetage **Kamon** contient les **vues** de l'application.
Il dépend de **KamonDLL** pour ses fonctionnalités.

Le paquetage **KamonCLI** contient l'application console. Il permet de jouer à l'application en textuel.
Il importe les fonctionnalités de **KamonDLL**.

Le paquetage **Tests** contient les tests unitaires de **KamonDLL**. C'est pour cela qu'il l'importe.

Le paquetage **KamonDLL** représente le modèle de l'application. Il contient la logique de l'application, les données et les composants réutilisables partagés par d'autres parties de l'application.

Le paquetage **Persistance** gère la gestion du stockage et de la récupération des données. **KamonDLL** y accède, pour sauvegarder ou charger l'état d'une partie ou d'autres informations.