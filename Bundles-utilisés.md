
## Bundles symfony utilisés
 
EasyAdminBundle : Permet de créer une interface d'administration des entitiés doctrine pour permettre aux administrateurs non développeurs du site de mettre à jour les données du site depuis la page http://localhost:8000/admin (Ou en cliquant dans le lien du footer). 
[Documentation EasyAdminBundle](https://symfony.com/doc/master/bundles/EasyAdminBundle/index.html).
Comme indiqué dans la documentation, pour modifier les paramètres du Bundle ou ajouter vos entités il faut se diriger dans ```config/packages/easy_admin.yaml```

login:    `admin`<br />
password: `admin`

FOSUserBundle : Permet de gérer la création d'utilisateur, la connexion, l'inscription etc. ([Documentation FOSUserBundle](https://symfony.com/doc/current/bundles/FOSUserBundle/index.html)).

Vich\UploaderBundle: Permet l'upload de fichier sur la plateforme avec le stockage des informations du fichier en base de données.

DataDogAuditBundle: Permet de stocker en base de données toutes les actions efféctuées sur la base de donnée du site web et de les visualiser sur l'interface admin. 

