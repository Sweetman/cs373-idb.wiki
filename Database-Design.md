# Data Models
We've utilized three major entities within our data model: Champion, Ability, and Item. Sub-entities include: Champion_Skin, Champion_Passive, Champion_Info, Champion_Tag, Item_State, Item_Gold, Item_Tag which will not be discussed in detail here. Note that these entities and their attributes are subject to change as we transition from phase to phase and will be updated accordingly. We've implemented the following relationships between each of these three major entities given their justifications.

**Figure X. Simplified UML Class Diagram**

![UML Data Model 1](http://res.cloudinary.com/dx4at2j5f/image/upload/v1446077986/HardCarryWiki/hard_carry_simplified_uml.png)

**Figure X. Complete UML Class Diagram**
![UML Data Model 2](http://res.cloudinary.com/dx4at2j5f/image/upload/v1446077986/HardCarryWiki/hard_carry_complete_uml.png)

Figure 4 and 5 both provide UML samples of our data model. These models provide a simplified means of understanding our data set by illustrating the associations, multiplicity, and the relationships between each entity found within our data model. Figure 4 shows a simplified model of our data set, accentuating the main entities: Champion, Ability, and Item. From these data models, we can clearly observe the following relationships:

**Champion:Ability (1:M)**
A Champion possesses a number of abilities.

**Champion:Item (1:M)**
Throughout the course of a game, a Summoner can purchase many items for his/her champion.

## Oracle Data Model 
**Figure 6. Oracle Logical Model**

![Oracle Logical Model](http://res.cloudinary.com/dx4at2j5f/image/upload/v1446077986/HardCarryWiki/hard_carry_data_model.png)

### Champion
**Description:**
A champion is a person or being that has been summoned to wage battle in the League of Legends on the Fields of Justice. They are the player-controlled characters in League of Legends, all of them bringing their own unique set of abilities, traits and characteristics. They're fighting styles and attributes dictate their use and role in the Fields of Justice.

**Attributes:** 
* **name** 
     _(VARCHAR, 255)_ - The unique name of the Champion that acts as the primary key for this model. 
* **allytips** 
     _(BLOB)_ - A series of tips for allies of this Champion, provided in the form of an array of strings.
* **enemytips** 
     _(BLOB)_ - A series of tips for enemies of this Champion, provided in the form of an array of strings.
* **blurb** 
     _(VARCHAR, 255)_ - A short blurb or description about the Champion.
* **id** 
     _(VARCHAR, 255)_ - The unique id of the Champion. Given the dataset, this id will be the same as the ‘name’ of the champion and thus, can also serve as the primary key.
* **image** 
     _(VARCHAR, 255)_ - The image path and name to the Champion’s icon within our database/image cloud.
* **lore** 
     _(VARCHAR, 9999)_ - The unique story behind each of the Champions and their rise to join the League of Legends.
* **title** 
     _(VARCHAR, 4000)_ - The unique title given to each Champion.
* **champion_tag**: Entity that contains a set of tags that defines the type of the Champion and their main usage roles.
* **champion_skin**: Entity that contains the image path and name to the Champion's skins, loading, and splash pages.
* **champion_passive**: Entity that contains the champion’s passive ability.
* **champion_info**: Entity containing the attack, defense, difficulty, and magic attributes of the Champion.
* **champion_stat**: Entity containing an in-depth and detailed measure of each Champion's skill-set and abilities.

### Ability
**Description:**
A Champion’s abilities are a unique characteristic of each champion that separates them apart from the other champions. Its abilities can be characterized as Basic, Passive, and Ultimate which can determine the style or role a champion plays on a team in the Fields of Justice. Every champion has at least five unique abilities, four of which are learned throughout the course of the battle and requires leveling the champion to acquire/spending ability points, one of which is an innate passive ability that can't be leveled. There’s a 1:M relationship between Champion:Ability, as each champion possesses multiple abilities.

**Attributes:**
* **description** 
     _(VARCHAR, 4000)_ - A description of the Champion's Ability.
* **costType** 
     _(VARCHAR, 255)_ - The type of cost of the Ability (e.g. mana, energy)
* **id** 
     _(VARCHAR, 255)_ - The unique name of the Champion's ability that acts as the primary key for this model. 
* **image** 
     _(VARCHAR, 255)_ - The image path and name to the Champion’s abilities icon in our database/image cloud.
* **maxrank** 
     _(Integer)_ - The highest level of the ability. As a player increases the rank of a champion, ability points can be spent improving the strength and power of an ability, improving its rank.
* **spell_name** 
     _(Integer)_ - The unique name of the Champion's ability.

### Item
**Description:**
As the game progresses, players acquire currency in the form of gold and can spend it on powerful items to improve the champion’s performance. Each item provides a unique bonus such as faster movement, improved damage, increased durability, reduced ability cooldowns. There’s a 1:M relationship between Champion:Item respectively, as each player can purchase/obtain multiple items for their champion during the course of a game.

**Attributes:**
* **item_name** 
     _(VARCHAR, 255)_ - The unique name of the Item that acts as the primary key for this model. 
* **group** 
     _(VARCHAR, 255)_ - The grouping of the Item.
* **description** 
     _(VARCHAR, 4000)_ - A description of the Item and the exact stat bonuses provided to the Champion.
* **plaintext** 
     _(VARCHAR, 4000)_ - A short description of the Item.
* **image** 
     _(VARCHAR, 255)_ - The image path and name to the Item's icon in the database/image cloud.
* **item_stat**: The exact stats provided by the Item.
* **item_gold**: The base cost along with it's resell value.
* **item_tag**: A set of tags that defines the type of the Item which can be used to categorize the type of each item.

# PostgreSQL
For our database backend, we've decided to use PostgreSQL. In many respects, PostgreSQL is very similar to an Oracle database such as in performance and database structure/architecture. Despite having constructed our data models using [Oracle Data Modeler](http://www.oracle.com/technetwork/developer-tools/datamodeler/overview/index.html), we were able to easily translate these and replicate them into our Postgres database due to their inherent similarities. The major key difference that we found is the following: PostgreSQL allows for server-side scripting and user-defined functions and supports many advanced data types, many of which are not-supported in an Oracle database.

#SQLAlchemy
SQLAlchemy provides a magical abstraction that, in short, essentially removes the SQL out of traditional database management systems. It allows you to construct Python objects, which can ultimately be mapped to any relational database tables. It also provides a unique querying system, allowing you to load objects and attributes using SQL generated from these mappings. In respects to our project, SQLAlchemy works closely in conjunction with PostgreSQL, providing a level of abstraction that allows us to modify the database by simply calling class methods like “add”, “query”, “create”, etc, removing the heavy lifting traditionally involved in writing SQL queries. The source code for our SQLAlchemy generated database can be found [here](https://github.com/Sweetman/cs373-idb/blob/master/idb/models.py).