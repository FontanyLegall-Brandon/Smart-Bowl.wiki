# SmartBowl 

SmartBowl est un distributeur de nourriture intelligent et connecté. Il permet de contrôler et d'ajuster l'alimentation de son animal de compagnie et ceux même lorsque le propriétaire est absent.

## Modèle 3D

![](https://zupimages.net/up/19/39/b3te.png)

## Architecture Logicielle

![](https://github.com/FontanyLegall-Brandon/Smart-Bowl/blob/master/misc/images/Archi_logicielle.png)

## Architecture Matérielle

![](https://github.com/FontanyLegall-Brandon/Smart-Bowl/blob/master/misc/images/Archi_materielle.png)

## 1er Sprint
Nous prévoyons pour ce premier sprint de concevoir la logique primaire du distributeur à savoir la distribution automatique lorsque la gamelle est vide.

Nous réaliserons donc la brique logicielle embarquée dans le distributeur ainsi que les interfaces nécessaire pour les actionneurs / capteurs requis pour le produit.

Nous devrons donc implémenter les interfaces pour :
* Un capteur de force pour la gamelle
* Un capteur/émetteur ultrason pour mesurer le taux de remplissage du réservoir
* Un collier sur le chat qui permet d'identifier le chat ainsi que sa position 
* Une caméra devant la gamelle permettant au pripriétaire de prendre son chat en photo
* Un distributeur de croquette à quantité x
* Deux capteur de fin de course


Dans les cas où le sprint serait trop court, nous pourrons par la suite intégrer un service Amazon au projet permettant de commander de manière automatique des victuailles pour l'animal une fois le réservoir vide.