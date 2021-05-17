# REST api
REST api source code is in the `rest` project folder. The application uses in-memory database, which is started via the `mvn cargo:run` command, run from the rest folder.  
Below can be found examples of cURL commands available in the api. They will run on Linux OS, on Windows the special characters need to be escaped (or alternatively, Git Bash can be used).

## Swagger documentation
Api overview generated on the fly by swagger is available [here](http://localhost:8080/pa165/rest/swagger-ui.html) (when the api backend is running)
## Endpoints
### /houses
Get House by ID\
`curl -i -X GET http://localhost:8080/pa165/rest/houses/1`

Create a new house\
`curl -X POST -i -H "Content-Type: application/json" --data '{"name":"Home","street":"Nova","code":null,"city":"Slovak","postCode":"90801", "country":"Slovakia", "running": true, "portalUserId": 1}' http://localhost:8080/pa165/rest/houses/create`

Update the fields of the house\
`curl -X PUT -i -H "Content-Type: application/json" --data '{"name":"Home","street":"Nova","code":null,"city":"Slovak","postCode":"90801", "country":"Slovakia"}' http://localhost:8080/pa165/rest/houses/1`

Change running status\
`curl -X PUT -i -H "Content-Type: application/json" --data '{"running": false}' http://localhost:8080/pa165/rest/houses/running/1`

Delete one house by ID\
`curl -i -X DELETE http://localhost:8080/pa165/rest/houses/1`

Get all Houses for user with given ID\
`curl -i -X GET http://localhost:8080/pa165/rest/houses/findByUser/1`

### /meterlogs
Get meter log by ID\
`curl -i -X GET http://localhost:8080/pa165/rest/meterlogs/1`

Create a new meter log\
`curl -X POST -i -H "Content-Type: application/json" --data '{"logDate":"15-01-2020","logTime":"18:35:00","measure":15,"smartMeterId":1}' http://localhost:8080/pa165/rest/meterlogs/create`

Delete meter log by ID\
`curl -i -X DELETE http://localhost:8080/pa165/rest/meterlogs/1`