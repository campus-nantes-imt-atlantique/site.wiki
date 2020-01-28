## Déploiement en production 

Vous pouvez avoir accès au code de la production en vous connectant en SSH. Idéalement, une seule personne est responsable de la mise en production du site. Cependant, cela n'est pas une très bonne pratique. La seule personne qui devrait être responsable de la mise en production est Travis. C'est un outil permettant l'intégration et le déploiement continu du site web en production. Celui-ci n'a pas encore été mis en place, et nous devons donc pour le moment déployer le site web à la main.  

Pour la suite, il est important d'avoir contacté l'ancien résponsable pour avoir tous les credentials nécessaires au déploiement du site en production : ssh, infomaniak, base de données. [Anciens respos] (https://github.com/campus-nantes-imt-atlantique/site/wiki/Contact-et-contributeurs)


## Les étapes 

1. Récupérer la base de données de la production 

Cette première étape consiste à aller récupérer un export sql de la base de données présente en production. En effet, il est important de tester en local l'application avec les données de production pour voir si vos nouvelles fonctionnalités ne vont pas casser la base de données. Pour cela il faut se rendre sur le phpMyAdmin de l'hebergeur [PhpMyAdmin] (https://manager.infomaniak.com/v3/299833/hosting-web/361043/databases).
Ensuite, faire : ```Export > Go```.

Vous pouvez ensuite importer ce fichier sql dans votre base de données avec un outil de gestion de base de données. ( MySQL Workbench, SequelPRO ...). 

2.  Appliquer les migrations */!\ EN LOCAL /!\*

Vous devez ensuite générer les fichiers de migrations de la base de données.
 
(OPTIONNEL) Pour cela, supprimer les anciens fichiers de Migrations  : 
```bash
php bin/console doctrine:migrations:version --delete src/Migrations/Version*
```

Ensuite, il faut générer les migrations. 

```bash
php bin/console doctrine:migrations:diff
```

Appliquer les modifications 

```bash
php bin/console doctrine:migrations:execute --up <numVersion>
```

Vous pouvez aussi annuler les modifications avec 

```bash
php bin/console doctrine:migrations:execute --down <numVersion>
```

Il peut arriver que la migration ne se passe pas comme prévu. C'est souvent à cause des données déjà présentes dans la base de données qui sont incompatibles avec les changements que vous voulez effectuer sur les contraintes de la base de données. Dans ce cas, il faut corriger le script de migrations à la main pour réussir à avoir un script de migration qui se déroule bien. Vous pouvez créer votre script dans un logiciel de gestion de base de données puis l'intégrer au script de migration présent dans src/Migrations/Version<dateDeVotreVersion>. 

3. Uploader les nouveaux fichiers sur la production

Pour uploader les fichiers sur l'hebergeur, script de déploiement est présent dans le code de l'application (deploy.sh). Ce script permet de synchroniser vos fichiers locaux avec le site web présent sur la production. 

```bash
./deploy.sh
```

4. Appliquer les migrations sur la production

Vous devez ensuite appliquer les scripts de migrations créés auparavant mais cette fois-ci sur la production. Pour cela, il faut se connecter en ssh, et se rendre dans le dossier campus-imtatlantique pour effectuer la commande :
```bash
php bin/console doctrine:migrations:execute --up <numVersion>  
```

5. Vider le cache 

La dernière étape est la suppression du cache. Pour que symfony mettre à jour ses fichiers, il faut vider son cache : 
```
php bin/console cache:clear
``` 

6. Mise en garde 

Des commandes ne sont pas disponibles sur le serveur de production. Par exemple les fixtures. Cela est causé par la variable dans .env APP_ENV=PROD. 
