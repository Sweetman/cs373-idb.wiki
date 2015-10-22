# Background
* **API:** An API (Application-web-service) serves as an interface or higher level abstraction into a software/web application that provides access to a set of resources through a set of routines, tools, and protocols in an easy-to-use manner. 
* **REST:** REST is a simple, stateless architecture often used for an API that communicates over HTTP and uses the same "verbs" as a web browser to retrieve the data, which is often returned as a JSON object. 
* **Apiary:** [Apiary](https://apiary.io/) is a website that offers testing, collaboration, and blueprints for API documentation.

![https://apiary.io/how-it-works](http://res.cloudinary.com/dx4at2j5f/image/upload/v1445461500/apiary_quote.png)

# Our API
Our RESTful API handles requests for our three main data models: Champion, Ability, and Item. The user can request all entries for a given model as a list or specify a single entry by its id/primary key. The documentation for our API can be found [here](http://docs.leagueidb.apiary.io/) and within the repo([Source](https://github.com/Sweetman/cs373-idb/blob/master/apiary.apib)). Currently, our web application only supports HTTP GET requests made to our API.

## Champions
Champions are playable characters with unique abilities. There are two use cases for Champions.

* **List all Champions:**
`/api/champions/ [GET]` This request will return a list of all Champions in the database.

* **Retrieve a Champion by name:**
`/api/champions/{champ_name} [GET]` This request will return information for an individual Champion identified by its name. If there is no Champion with the specified name, the response will return a 404 Not Found error.

## Abilities
Abilities are the moves available to Champions. There are two use cases for Abilities.

* **List all Abilities:**
`/api/abilities/ [GET]` This request will return a list of all Abilities in the database.

* **Retrieve an Ability by ID:**
`/api/abilities/{ability_id} [GET]` This request will return information for an individual Ability identified by its ID. If there is no Ability with the specified ID, the response will return a 404 Not Found error.

## Items
Items augment a Champion's abilities and can be purchased throughout the course of a game. There are two use cases for Items.

* **List all Items:**
`/api/items/ [GET]` This request will return a list of all Items in the database.

* **Retrieve an Item by name:**
`/api/items/{item_name} [GET]` This request will return information for an individual Item identified by its name. If there is no Item with the specified name, the response will return a 404 Not Found error.