The cellar / API backend distributes a web service which provides the data to the client application in JSON or XML format.

This REST API responds to the following commands:


| URL           | Method        | Action        |
| ------------- | ------------- | ------------- |
| GET |	/api/wines | Find all the wines in the database
| GET |	/api/wines/search/Chateau | Search for wines whose name contains ‘Chateau’
| GET |	/api/wines/10 | Find the wine whose id == 10
| GET |	/api/wines/grapes | Find the different grape varieties in the database
| GET |	/api/wines/regions | Find the different regions of the database
| POST | /api/wines | Add a wine to the database
| PUT |	/api/wines/10 | Modifies the data of the wine whose id == 10
| DELETE |	/api/wines/10 | Remove the wine with the id == 10