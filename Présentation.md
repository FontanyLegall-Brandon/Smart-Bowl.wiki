# SmartBowl 

SmartBowl est un distributeur de nourriture intelligent et connecté. Il permet de contrôler et d'ajuster l'alimentation de son animal de compagnie et ceux même lorsque le propriétaire est absent. SmartBowl pourrait aussi être utiliser pour dresser son chat en utilisant des signaux sonores pour lui faire comprendre d'aller manger, avec en plus un système de deuxième réservoir avec des friandises.

## Modèle 3D

![](https://zupimages.net/up/19/39/b3te.png)

## Architecture Logicielle

![](https://github.com/FontanyLegall-Brandon/Smart-Bowl/blob/master/misc/images/Archi_logicielle.png)

## Architecture Matérielle

![](https://github.com/FontanyLegall-Brandon/Smart-Bowl/blob/master/misc/images/Archi_materielle.png)

## API 
* Météo
* Amazon delivery
* Veterinary service
* Vocal assistant (as Alexa, Google Home)
* Twitter (tweet cat's photography)

## 1er Sprint
Nous prévoyons pour ce premier sprint de concevoir la logique primaire du distributeur à savoir le système d'ouverture de la gamelle lorsque le chat s'approche de cette dernière.

Nous réaliserons donc la brique logicielle embarquée dans le distributeur ainsi que les interfaces nécessaire pour les actionneurs / capteurs requis pour le produit.

Nous devrons plus tard implémenter les interfaces pour :
* Une caméra pour la gamelle (pour voir s'il reste de la nourriture, qui permet au propriétaire de prendre son chat en photo et de détecter si il y a du mouvement devant la gamelle)
* Un capteur/émetteur ultrason pour mesurer le taux de remplissage du réservoir
* Un collier sur le chat qui permet d'identifier le chat ainsi que sa position  
* Un distributeur de croquette à quantité x
* Deux capteur de fin de course (pour freiner le mouvement de la gamelle quand on l'ouvre ou qu'on la ferme)


Dans les cas où le sprint serait trop court, nous pourrons par la suite intégrer un service Amazon au projet permettant de commander de manière automatique des victuailles pour l'animal une fois le réservoir vide.