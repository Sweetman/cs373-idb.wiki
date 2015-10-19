# Data Models
We've utilized three major entities within our data model: Champion, Ability, and Item. Sub-entities include: Champion_Skin, Champion_Passive, Champion_Info, Champion_Tag, Item_State, Item_Gold, Item_Tag which will not be discussed in detail in this report. Note that these entities and their attributes are subject to change as we transition from phase to phase and will be updated accordingly. We've implemented the following relationships between each of these three major entities along with a simple justification:

**Figure #. UML Class Diagram**

![UML Data Model](http://res.cloudinary.com/dx4at2j5f/image/upload/v1445291615/yuml_data_model.png)
http://yuml.me/edit/fd0f0773

1:M (Champion:Item)
* A Champion can obtain multiple items during a game

1:M (Champion:Ability)
* A Champion has multiple abilities at its disposal. By default, each champion has four set abilities.

## Oracle Data Model 
**Figure #. Oracle Logical Model**

![Oracle Logical Model](http://res.cloudinary.com/dx4at2j5f/image/upload/v1445291481/LoL_data_model.png)

### Champion
**Description:**
A champion is a being or person that has been summoned to wage battle in the League of Legends on the Fields of Justice. They are the player-controlled character in League of Legends. 

As the League of Legends was established to prevent further Rune Wars on Valoran, the neutral aligned summoners called forth exceptional individuals, referred to as "Champions", to battle on the Fields of Justice in order to settle disputes. These champions have joined the League for various reasons. Some are soldiers who have pledged their allegiance to a particular nation and fight in their nation's interests. Some are renowned warriors who seek to prove themselves against Valoran's most powerful beings. Some are prisoners of the League, forced to do the League's bidding as punishment. Some may even be strange creatures from other worlds, hoping to bring stability or further discord to Runeterra. For whatever the champion's reason, they have gained the interest of the League of Legends.

In order to join the League, a potential champion, who has proven to possess extraordinary qualities, must travel to the Institute of War to undergo a Judgement. There, a designated summoner will probe their mind in order to determine the individual's motives. In truth, the intentions of the potential champion has little bearing on whether they are accepted into the League or not. The primary purpose of the Judgement is to determine whether the individual is capable of exposing their mind to the summoner, which would allow the two to share their mental thoughts and act as one. Should the potential champion pass their Judgement, as well as agreeing to the call of the summon, they will have become an official League champion.

**Attributes:** 

### Ability
**Description:**
Abilities are what champions use on the Field of Justice. The unique nature of a champion's abilities set them apart from the other champions. A champion's abilities also determine the champion's role in his or her team, how the champion should be played, and what items, runes, and masteries should be gotten to maximize effectiveness. Summoner spells are not abilities.

Every champion has at least five unique abilities. Four of these abilities are learned over the course of a battle using ability points, and the fifth is an Innate Ability. One ability point is granted to every champion at the start of a game, and another point is earned by each champion every time they level up. A champion can level up individual abilities by spending subsequent ability points in those abilities which they have already learned.

Basic Ability: All champions feature three basic abilities, which are available from level 1 to a maximum of five ranks. Basic abilities cannot be ranked higher than half the level of the champion (rounded up), meaning a new rank is available every odd single-digit level, and requiring level 9 to max any individual skill.

Innate Ability: A champion’s innate ability passively affects the champion for the entire match. Every champion has one, and these abilities cannot be improved with ability points gained on level-up.

Ultimate Ability: A champion's fourth and feature ability is their ultimate. Summoners cannot invest skill points into their ultimates until at least champion level 6 and cannot again until levels 11 and 16, to a maximum of three ranks.

**Attributes:**

### Item
**Description:**
As the game progresses you’ll acquire gold you can spend on powerful items that improve your champions performance on the Fields of Justice. Items can provide all manner of useful bonuses such as faster movement, improved damage, increased durability, reduced ability cooldowns, etc. You can purchase items from the shop near the summoner platform where you spawn at the beginning of a game.
**Attributes:**