The cellar / API backend distributes a web service which provides the data to the client application in JSON or XML format.

This REST API responds to the following commands:


| URL           | Method        | Action        |
| ------------- | ------------- | ------------- |
GET |	/api/wines |	Retrouve les vins de la base de données
GET |	/api/wines/10 |	Retrouve le vin dont l'id == 10
GET |	/api/wines?key=country&val=France&sort=year |	Filtre les vins de France triés par année
GET |	/api/wines/search?keyword=Chateau |	Recherche les vins dont le nom contient ‘Chateau’
GET |	/api/wines/10/comments |	Retrouve les commentaires du vin 10
GET |	/api/wines/countries |	Retrouve les différents pays
GET |	/api/wines/10/likes-count |	Retrouve le nombre de likes du vin 10
GET |	/api/users/5/likes/wines |	Retrouve les vins préférés de l’utilisateur 5
PUT |	/api/wines/10/like { "like" : true|false } |	Ajoute ou retire le vin 10 parmi ses préférés
POST |	/api/wines/10/comments { "content" : "some content" } |	Ajoute un commentaire pour le vin 10
PUT |	/api/wines/10/comments/3 { "content" : "some new content" } |	Modifie le commentaire 3 du vin 10
DELETE |	/api/wines/10/comments/3 |	Supprime le commentaire 3 du vin 10
POST |	/api/wines/10/pictures FormData |	Ajoute une image pour le vin 10
DELETE |	/api/wines/10/pictures/2 |	Supprime l’image 2 du vin 10
GET |	/api/wines/10/pictures Authorization |	Récupère les images supplémentaires pour le vin 10 (de 0 à 3 images stockées dans le dossier uploads)