## Installation du projet  

```bash
git clone https://github.com/campus-nantes-imt-atlantique/site
```

```bash
cd site
```

Avec composer.phar ou composer si installé sur votre pc pour installer les dépendances

```bash
./composer.phar install          (OU : composer install )
```

Créer la base de données

Penser à bien avoir un serveur mysql de lancé avec Wamp/Mamp ou docker.

Commande docker : `docker run -e MYSQL_ROOT_PASSWORD=root -p 3306:3306 mysql:5.7`

Si vous devez changer les credentials de la base de données c'est dans le fichier .env

```bash
php bin/console doctrine:database:drop --force
```

```bash
php bin/console doctrine:database:create
```

Création du schema
```bash
php bin/console doctrine:schema:create
```

Charger les données dans la base (les fixtures)

```bash
php bin/console doctrine:fixtures:load
``` 
- Entrer yes

(Vous pouvez aussi utiliser le script database.sh du projet pour résumer ces commandes.)

### Lancer le serveur

`php bin/console server:run`

### Lancer son serveur avec un accès réseau depuis un téléphone par exemple 

`php bin/console server:run 0.0.0.0`