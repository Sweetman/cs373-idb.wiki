# Data Models
We've utilized three entities within our data model: Champion, Spell, and Item. Notes that these entities and their attributes are subject to change as we transition from phase to phase. We've implemented the following relationships between each of these three entities along with a simple justification:

**Figure #. UML Class Diagram**
![UML Data Model](http://res.cloudinary.com/dx4at2j5f/image/upload/v1445290633/yuml_data_model.png)

1:M (Champion:Item)
* A Champion can obtain multiple items during a game

1:M (Champion:Spell)
* A Champion has multiple spells at its disposal, including its passive abilities

## Oracle Data Model 
**Figure #. Oracle Logical Model**

![Oracle Logical Model](http://res.cloudinary.com/dx4at2j5f/image/upload/v1445283683/LoL_data_model.png)

### Champion
**Description:**

**Attributes:** 

### Spell
**Description:**

**Attributes:**

### Item
**Description:**

**Attributes:**