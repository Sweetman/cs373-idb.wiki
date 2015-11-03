# Data Models
We've utilized three major entities within our data model: Champion, Summoner, and Featured Game with a single sub-entity, Champion_Abilities. Note that these entities and their attributes are subject to change as we transition from phase to phase and will be updated accordingly. 

**Figure 4. Simplified UML Class Diagram**

![UML Data Model 1](http://res.cloudinary.com/dx4at2j5f/image/upload/v1446077986/HardCarryWiki/hard_carry_simplified_uml.png)

**Figure 5. Complete UML Class Diagram**

![UML Data Model 2](http://res.cloudinary.com/dx4at2j5f/image/upload/v1446077986/HardCarryWiki/hard_carry_complete_uml.png)

Figure 4 and 5 both provide UML samples of our data model. These models provide a simplified means of understanding our data set by illustrating the associations, multiplicity, and the relationships between each entity found within our data model. Figure 4 shows a simplified model of our data set, accentuating the main entities: Champion, Summoner, and Featured Game while Figure 5 accentuates the relationship between a Champion and its 4 abilities. From these data models, we can clearly observe the following relationships:

**Champion:Summoner (M:M):** Throughout the course of a game, a champion can be chosen by multiple summoners. (Here, we will not distinguish between casual and ranked gameplay. Duplicate champions are not allowed in ranked matches). Multiple summoners can choose multiple champions.

**Champion:Featured Game (M:M):** A featured game can consist of many champions due to the fact that each summoner must select a champion. A champion can be chosen throughout many featured games.

**Summoner:Featured Game (M:M):** A summoner can be displayed in many featured games while a featured game consists of two teams of summoners.


## Oracle Data Model 
**Figure 6. Oracle Logical Model**

![Oracle Logical Model](http://res.cloudinary.com/dx4at2j5f/image/upload/v1446174575/HardCarryWiki/DataModel.png)

### Champion
**Description:**
A champion is a person or being that has been summoned to wage battle in League of Legends on the Fields of Justice. They are the player-controlled characters in League of Legends, each bringing their own unique set of abilities, traits and characteristics. Their fighting styles and attributes dictate their uses and roles within a game.

**Attributes:**
* **id (integer):** The assigned ID of the champion, arbitrarily assigned by our database.
* **name (string):** The name of the champion.
* **allytips (array):** An array of tips. These tips are used for champions that are on the given champion's team and provide helpful guidelines as how to work together most effectively/efficiently.
* **enemytips (array):** An array of tips. These tips are used for enemies of this champion and describe methods of countering this given champion.
* **championId (integer):** The assigned id of the champion, assigned by the RIOT API.
* **imageFileName (string):** The file path name for obtaining the champion's icon.
* **lore (string):** The lore/story of the champion.
* **partype (string):** This describes the type of the champion such as: jungler, support, tank, spell-caster, etc.
* **title (string):** The title of the champion.
* **attack (integer):** Specific stat for the champion.
* **defense (integer):** Specific stat for the champion.
* **magic (integer):** Specific stat for the champion.
* **difficulty (integer):** Specific stat for the champion.
* **passive_description (string):** A description of the passive ability.
* **passive_image_file_name (string):** The image path name for the champion's passive ability's icon.
* **passiveName (string):** The name of the champion's passive ability.
* **armor (double):** Specific stat for the champion.
* **armorperlevel (double):** Specific stat for the champion.
* **attackdamage (double):** Specific stat for the champion.
* **attackdamageperlevel (double):** Specific stat for the champion.
* **attackrange (double):** Specific stat for the champion.
* **attackspeedoffset (double):** Specific stat for the champion.
* **attackspeedperlevel (double):** Specific stat for the champion.
* **crit (double):** Specific stat for the champion.
* **critperlevel (double):** Specific stat for the champion.
* **hp (double):** Specific stat for the champion.
* **hpperlevel (double):** Specific stat for the champion.
* **hpregen (double):** Specific stat for the champion.
* **hpregenperlevel (double):** Specific stat for the champion.
* **movespeed (double):** Specific stat for the champion.
* **mp (double):** Specific stat for the champion.
* **mpperlevel (double):** Specific stat for the champion.
* **mpregen (double):** Specific stat for the champion.
* **mpregenperlevel (double):** Specific stat for the champion.
* **spellblock (double):** Specific stat for the champion.
* **spellblockperlevel (double):** Specific stat for the champion.
* **numberOfSkins (integer):** The total number of skins for the given champion. This is used in querying for the images within our image cloud.


### Featured Games
**Description:**
The League of Legends main webpage displays a set of 5 "featured games" per hour. These appear to be a randomly selected set of games that hosts a variety of different game types including: custom games, matched/ranked games, or tutorial games. The nature of this featured set accentuates the E-sports nature of the game and thus serves as a main entity within our data model.

**Attributes:**
* **id (integer):** The assigned ID of the featured game, arbitrarily assigned by our database.
* **gameId (long):** The assigned ID of the featured game, arbitrarily assigned by the RIOT API.
* **gameLength (long):** The total length of the game, amount of time in seconds that has passed since the game started.
* **gameMode (string):** The game mode (Legal values: CLASSIC, ODIN, ARAM, TUTORIAL, ONEFORALL, ASCENSION, FIRSTBLOOD, KINGPORO)
* **gameStartTime (long):** The game start time represented in epoch milliseconds
* **gameType (string):** The game type (Legal values: CUSTOM_GAME, MATCHED_GAME, TUTORIAL_GAME)
* **mapId (string):** The ID of the map

### Summoners
**Description:**
A player in League of Legends takes on the role of a summoner who can select and possess the power to bring forth a Champion into battle in the Fields of Justice. A Summoner also possesses a unique set of abilities, skills, runes, and masteries that can significantly impact individual gameplay. However, these unique characteristics are not the main focus of our web-application and thus are not present in our data models.

**Attributes:**
* **id (integer):** The assigned ID of the summoner, arbitrarily assigned by our database.
* **summonerId (integer):** The assigned ID of the summoner, arbitrarily assigned by the RIOT API.
* **name (string):** The summoner's name.
* **profileIconId (integer):** The ID of the summoner icon associated with the summoner. This will be used in pulling the image out of our image cloud.
* **summonerLevel (long):** The summoner's level associated with the summoner.
* **bot (boolean):** A boolean flag, determining whether the player/summoner was a bot or not.
* **championId (long):** The ID of the champion played by this summoner within a particular featured game.
* **teamId (long):** The team ID of the summoner, indicating the participant/summoner's team.

# PostgreSQL
For our database backend, we've decided to use PostgreSQL. In many respects, PostgreSQL is very similar to an Oracle database such as in performance and database structure/architecture. Despite having constructed our data models using [Oracle Data Modeler](http://www.oracle.com/technetwork/developer-tools/datamodeler/overview/index.html), we were able to easily translate these and replicate them into our Postgres database due to their inherent similarities. The major key difference that we found is the following: PostgreSQL allows for server-side scripting and user-defined functions and supports many advanced data types, many of which are not-supported in an Oracle database. Because PostgreSQL is an open-source database, there's an inherent need by the development community to expand on the capacity and capabilities of the database with other extensions, toolkits, frameworks, sequences (SQLAlchemy), etc.

#SQLAlchemy
SQLAlchemy provides a magical abstraction that, in short, essentially removes the SQL out of traditional database management systems. It allows you to construct Python objects, which can ultimately be mapped to any relational database tables. It also provides a unique querying system, allowing you to load objects and attributes using SQL generated from these mappings. In respects to our project, SQLAlchemy works closely in conjunction with PostgreSQL, providing a level of abstraction that allows us to modify the database by simply calling class methods like “add”, “query”, “create”, etc, removing the heavy lifting traditionally involved in writing SQL queries. The source code for our SQLAlchemy generated database can be found [here](https://github.com/Sweetman/cs373-idb/blob/master/models.py).