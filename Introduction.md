# League Of Legends
![League Of Legends Wallpaper](http://res.cloudinary.com/dx4at2j5f/image/upload/v1445298474/league_wallpaper.png)

League of Legends, one of the most popular games in the world with over 70 million players worldwide, is a competitive, online game published by RIOT games. It combines a blend of the speed and intensity offered by both an RTS (real-time strategy) and RPG (role-playing game) in the form of a MOBA (multiplayer online battle arena). Players or "summoners" take the roles of a "champion" in a team-based battle (3v3 or 5v5) on the Fields of Justice with the goal of destroying the opponent's nexus. Each champion is equipped with its own unique characteristics and playing style, offering an almost endless variety of replay-ability. With an ever-expanding selection of champions to choose from, League of Legends tailors to both casual and professional players in every skill level and bracket.

# Problem(s) and Purpose
As an entry-level player or "noob" who's unfamiliar with the mechanics (macro vs micro) and characteristics (RTS, MOBA, RPG) of the game that define League of Legends, the game itself can be rather difficult to learn. From a gaming perspective, it's important to know and understand the difference between 'micro' and 'macro', where 'micro' refers to an individual's mechanical play, including the ability to aim/hit shots, dodge enemies and their skills, as well as layering CC (crowd-control) abilities.'Macro', on the other hand, might refer to the decision making abilities based off of the progression of the map/game. Many of these mechanics can be learned through experience or simply by playing CO-OP or against an AI. However, one of the biggest factors that distinguishes a player's ability and skills is knowledge of each champion's abilities and item selections that can be bought throughout the game. 

**Figure 1 - Non-Essential Data**
![Official League of Legends Wiki](http://res.cloudinary.com/dx4at2j5f/image/upload/v1445301937/league_of_legends_wiki.png)

**Figure 2 - Unintuitive/Bland Interface**
![Official League of Legends Wiki](http://res.cloudinary.com/dx4at2j5f/image/upload/v1445302448/league_of_legends_cluttered_data.png)

Many of the wikis provided for League of Legends champions are simply put, insufficient and rather difficult to interpret. [leagueoflegends.wikia](http://leagueoflegends.wikia.com/wiki/List_of_champions) offers a wide variety of basic information relevant to learning the game, but the interface is cluttered and presents champion data such as the basic attributes (attack, defense, ability, difficulty) that are generally more useless than helpful to beginner players (as represented in Figure 1). Figure 2 displays information about the particular abilities of a champion and can be a little overwhelming. Therefore, the goal of our web application serves to analyze and display data in the most informative and intuitive manner. Rather than cluttering each champion's attributes into a single table cell, we plan to offer individual pages for each champion, providing the most important attributes, skills and details of the champion.

In addition, the wiki leaves out a majority of the artwork and skins associated with each champion. Therefore, we want to provide and present the skins and splash art available for each of the champions.

**Figure 3 - Cluttered Forums**
![Official League of Legends Forums](http://res.cloudinary.com/dx4at2j5f/image/upload/c_scale,w_700/v1445303093/league_of_legends_forums.png)

Figure 3 is the perfect representation of what most of us have experienced at least once in our lifetimes: cluttered forums. It's often very difficult to get this right and more often than not, the search feature simply doesn't work or fails to pull the page that you're looking for. In order to resolve this issue, we plan on providing a lot of the data that's explained within the forums such as the best items to buy for a particular champion, lane usage, as well as where to spend ability points.

# Use Cases
Ideally, our web application will be geared towards beginners and casual players. However, by providing more specific sets of information such as build guides or even general counter guides for specific champions, we are inherently supporting more advanced/ranked players as well.

* **Beginners:**
One of the most attractive aspects of League of Legend stems from its visual and social appeal. A lot of the forums and wikis fail to provide these aspects, therefore our web application will be geared towards informing and teaching beginners the basics of the game as well as introducing the story behind the champions through their skins/splash pages, lore, as well as their specialities within the game.

* **Casual:**
For the more casual players, it's imperative to be knowledgeable of each champion and the items that can be bought throughout the course of the game. Our web application ultimately serves as a quick handbook and reference tool for searching up the abilities, strengths and weaknesses of particular champions as well as the recommended paths to take within a battle.

* **Advanced/Ranked:**
This would include gamers who have exceeded the beginner/casual perspectives and are fully understanding of the basic mechanics of the game. By working with and data scraping multiple sources ([ChampionSelect](http://www.championselect.net/champions/)) and ([SoloMid](http://www.solomid.net/)), we can provide particular information such as builds, counter tips, performance and matches, as well as leader boards for certain champions.
