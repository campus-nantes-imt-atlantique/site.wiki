L'interface d'administration est disponible à l'adresse : https://campus-imtatlantique.fr/admin. 

## Menu Divers 

Vous pouvez dans cette section modifier les différentes chaînes de caractères du site web :

Les sections du site : BDE, BDS, BDA, JE (Junior Entreprise), PE (Pouple Enchaîné).

| content_key  | description  |
|--------------|--------------|
|  section_feature |  Rapide description des fonctionnalités présentes sur la section concernée. Cette description est affichée à l'accueil |
|  description |  Description de la section du site concernée qui sera affichée dans la première page de votre section |
| navigation_description | Description plus courte qui sera affichée dans l'entête bleu de toutes les pages de votre section (Sauf les pages dynamiques) |

## Ajouter une page à la section de mon bureau (Page dynamiques)

Si vous souhaitez ajouter une page dans dans la section de votre site, par exemple dans la section BDS, voici le protocole à suivre : 

1. Vous souhaitez ajouter une page pour donner les informations le tournoi du cartel. 
2. Vous devez vous rendre dans la section Pages dynamiques de l'interface d'administration > Créer Pages Dynamiques.  
3. Entrez le nom de la page qui apparaitra dans le menu de navigation à gauche (Ex: Le cartel). 
4. Mettre le contenu de la page. Ici vous pouvez mettre du html, avec des images etc... ( Vous pouvez aussi insérer du style css).
5. Mettre la description de la page qui va s'afficher dans le header bleu du site. 
5. La page créée sera ensuite affichée dans la section que vous aurez selectionné lors de la création. 

Vous pouvez aussi uploader des images directement sur le serveur du site des bureaux pour les utiliser dans votre code html. Pour cela, il faut : 
1. Se rendre dans la section Images de l'interface d'administration
2. Mettre en ligne son image
3. Cliquer sur sa miniature dans la liste des images
4. Clique droit -> Voir l'image ( Afficher l'image / Agrandir l'image ). 
5. Coller l'url de votre navigateur dans votre balise img : 
```html
<img src="https://campus-imtatlantique.fr/img/images/<IMAGE_NAME>"/>
```

## Poulpe Enchaîné

Documentation pour publier un article du poulpe enchaîné via l'interface d'administration. 

[PDF](https://github.com/campus-nantes-imt-atlantique/site/raw/develop/publication_journal.pdf).
