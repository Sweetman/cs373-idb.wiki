# Background
* **API:** An API (Application-web-service) serves as an interface or higher level abstraction into a software/web application that provides access to a set of resources through a set of routines, tools, and protocols in an easy-to-use manner. 
* **REST:** REST is a simple, stateless architecture often used for an API that communicates over HTTP and uses the same "verbs" as a web browser to retrieve the data, which is often returned as a JSON object. 
* **Apiary:** [Apiary](https://apiary.io/) is a website that offers testing, collaboration, and blueprints for API documentation. 

![https://apiary.io/how-it-works](http://res.cloudinary.com/dx4at2j5f/image/upload/v1445461500/apiary_quote.png)

# Our API
Our RESTful API handles requests for our three main data models: Champion, Summoner, and Featured Game. The user can request all entries for a given model as a list or specify a single entry by its id/name/primary key. The documentation/blueprint for our API can be found [here](http://docs.leagueidb.apiary.io/) and within the repo([Source](https://github.com/Sweetman/cs373-idb/blob/master/apiary.apib)). Currently, our web application only supports HTTP GET requests made to our API.

## Champions
Champions are playable characters with unique abilities. There are two use cases for Champions:

* **List all Champions:**
`/api/champions/ [GET]` This request will return a list of all Champions in the database.

* **Retrieve a Champion by name:**
`/api/champions/{champ_name} [GET]` This request will return information for an individual Champion identified by its name. If there is no Champion with the specified name, the response will return a '404 Not Found' error.

## Abilities
Abilities are sub-attributes of Champions. These are the special spells that are unique to a particular Champion. There are two use cases for Abilities:

* **List all Abilities:**
`/api/abilities/ [GET]` This request will return a list of all Abilities in the database.

* **Retrieve an Ability by name:**
`/api/abilities/{ability_id} [GET]` This request will return information for an individual Ability identified by its ID. If there is no Ability with the specified ID, the response will return a '404 Not Found' error.

## Summoners
Summoners are actual players that command and control Champions. There are two use cases for Summoners:

* **List all Summoners:**
`/api/summoners/ [GET]` This request will return a list of all Summoners in the database.

* **Retrieve a Summoner by ID:**
`/api/summoners/{summoner_id} [GET]` This request will return information for an individual Summoner identified by its ID. If there is no Summoner with the specified ID, the response will return a '404 Not Found' error.

## Featured Games
Featured games are a randomly selected set of games sponsored on the League of Legends main webpage. There are two use cases for Featured Games:

* **List all Featured Games:**
`/api/featured-games/ [GET]` This request will return a list of all Featured Games in the database.

* **Retrieve a Featured Game by name:**
`/api/featured-games/{gameId} [GET]` This request will return information for an individual Featured Game identified by its ID. If there is no Featured Game with the specified name, the response will return a '404 Not Found' error.