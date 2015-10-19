# Data Models
We've utilized three major entities within our data model: Champion, Ability, and Item. Sub-entities include: Champion_Skin, Champion_Passive, Champion_Info, Champion_Tag, Item_State, Item_Gold, Item_Tag which will not be discussed in detail here. Note that these entities and their attributes are subject to change as we transition from phase to phase and will be updated accordingly. We've implemented the following relationships between each of these three major entities given their justifications.

**Figure #. UML Class Diagram**

![UML Data Model](http://res.cloudinary.com/dx4at2j5f/image/upload/v1445291615/yuml_data_model.png)
http://yuml.me/edit/fd0f0773

## Oracle Data Model 
**Figure #. Oracle Logical Model**

![Oracle Logical Model](http://res.cloudinary.com/dx4at2j5f/image/upload/v1445291481/LoL_data_model.png)

### Champion
**Description:**
A champion is a being or person that has been summoned to wage battle in the League of Legends on the Fields of Justice. They are the player-controlled characters in League of Legends. 

**Attributes:** 
* **name** 
     _(VARCHAR, 255)_ - The unique name of the Champion that acts as the primary key for this model. 
* **allytips** 
     _(BLOB)_ - 
* **enemytips** 
     _(BLOB)_ - 
* **blurb** 
     _(VARCHAR, 255)_ - 
* **id** 
     _(VARCHAR, 255)_ - 
* **image** 
     _(VARCHAR, 255)_ - 
* **key** 
     _(Integer)_ - 
* **lore** 
     _(VARCHAR, 9999)_ - 
* **partype** 
     _(VARCHAR, 255)_ - 
* **title** 
     _(VARCHAR, 4000)_ - 
* **champion_tag**
* **champion_skin**
* **champion_passive**
* **champion_info**







### Ability
**Description:**
A Champion’s abilities are a unique characteristic of each champion that separates them apart from the other champions. Its abilities can be characterized as Basic, Passive, and Ultimate which can determine the style or role a champion plays on a team in the Fields of Justice. Every champion has at least five unique abilities, four of which are learned throughout the course of the battle and requires leveling the champion to acquire/spending ability points, one of which is an innate passive ability that can be leveled. There’s a 1:M relationship between Champion:Ability, as each champion possesses multiple abilities.

**Attributes:**

### Item
**Description:**
As the game progresses, players acquire currency in the form of gold and can spend it on power items to improve the champion’s performance. Each item provides a unique bonus such as faster movement, improved damaged, increased durability, reduced ability cooldowns. There’s a 1:M relationship between Champion:Item respectively, as each player can purchase/obtain multiple items for their champion during the course of a game.

**Attributes:**
