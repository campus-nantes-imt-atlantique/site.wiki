## Déploiement en production 

Vous pouvez avoir accès au code de la production en vous connectant en SSH. Idéalement, une seule personne est responsable de la mise en production du site. Cependant, cela n'est pas une très bonne pratique. La seule personne qui devrait être responsable de la mise en production est Travis. C'est un outil permettant l'intégration et le déploiement continu du site web en production. Celui-ci n'a pas encore été mis en place, et nous devons donc pour le moment déployer le site web à la main.  

Un script de déploiement automatisé est présent dans le code de l'application (deploy.sh). Ce script permet seulement de synchroniser vos fichiers locaux avec le site web présent sur la production. 


## Les étapes 

1. Récupérer la base de données de la production 

Cette première étape consiste à aller récupérer un export sql de la base de données présente en production. En effet, il est important de tester en local l'application avec les données de production pour voir si vos nouvelles fonctionnalités ne vont pas casser la base de données. Pour cela il faut se rendre sur le phpMyAdmin de l'hebergeur [PhpMyAdmin] (https://manager.infomaniak.com/v3/299833/hosting-web/361043/databases).