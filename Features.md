`The cellar / API backend distributes a web service which provides the data to the client application in JSON or XML format. This REST API responds to the following commands:`
`URL      method	                   Action`
`GET	/api/wines	           Retrouve tous les vins de la base de données`
`GET	/api/wines/search/Chateau  Recherche les vins dont le nom contient ‘Chateau’`
`GET	/api/wines/10	           Retrouve le vin dont l'id == 10`
`GET	/api/wines/grapes	   Retrouve les différents cépages de la base de données`
`GET	/api/wines/regions	   Retrouve les différentes régions de la base de données`
`POST	/api/wines	           Ajoute un vin dans la base de données`
`PUT	/api/wines/10	           Modifie les données du vin dont l'id == 10`
`DELETE	/api/wines/10	           Supprime le vin dont l'id == 10`
