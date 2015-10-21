# Background
* **API: ** An API (Application-web-service) serves as an interface or higher level abstraction into a software/web application that provides access to a set of resources through a set of routines, tools, and protocols in an easy-to-use manner. REST is an architecture
* **REST:** REST is an architecture often used for an API that communicates over HTTP and uses the same "verbs" as a web browser to retrieve the data, which is returned as a JSON object. 
* **Apiary:** Apiary is a website that offers testing, collaboration, and blueprints for API documentation.

Our API is based off a RESTful service model that's documented with [Apiary](https://apiary.io/).

# Our API
The API handles requests for our three main models: Champions, Abilities, Items. The user can request all of a model to be listed or specify one to be retrieved by its Primary Key. The documentation can be found on [Apiary](http://docs.leagueidb.apiary.io/) and also in this repo as `apiary.apib`.

## Champions
Champions are playable characters with unique abilities. There are two use cases for Champions.

* List all Champions
`/api/champions/ [GET]` This request will return a list of all Champions in the database.


* Retrieve a Champion by name
`/api/champions/{champ_name} [GET]` This request will return information for an individual Champion, identified by their name. If there is no Champion with the specified name, the response will be a 404.

## Abilities
Abilities are the moves available to Champions. There are two use cases for Abilities.

* List all Abilities
`/api/abilities/ [GET]` This request will return a list of all Abilities in the database.

* Retrieve an Ability by ID
`/api/abilities/{ability_id} [GET]` This request will return information for an individual Ability, identified by its ID. If there is no Ability with the specified ID, the response will be a 404.

## Items
Items augment a Champion's abilities. There are two use cases for Items.

* List all Items
`/api/items/ [GET]` This request will return a list of all Items in the database.

* Retrieve an Item by name
`/api/items/{item_name} [GET]` This request will return information for an individual Item, identified by their name. If there is no Item with the specified name, the response will be a 404.