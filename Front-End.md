# Design Goals & Inspiration

###Visual Appeal
After doing quite a bit of researching into the makings and the creation of League of Legends, we discovered some pretty inspiring things. The first notable thing was simply the artwork, design, and the mood of the Champions. League of Legends offers an interesting design scheme that’s almost unparalleled with any other MOBA or MMO. All the champions are unique and offer a personality that many people can relate to, ranging from painstakingly adorable creatures to bad-asses. There’s a variety of resources and fan made wallpapers, icons, and banners that continue to expand upon the game. The challenge we encountered was figuring out the best way to utilize some of these resources and incorporate them into our web application.

###Our Inspiration
The second notable feature was [Dev Blog: The Design Values of League of Legends](http://na.leagueoflegends.com/en/news/game-updates/features/dev-blog-design-values-league-legends). This developer blog talks about their efforts to be more user-oriented/friendly. Some of the themes addressed included: mystery, meaningful choices, counter-play, team-play, clarity, and evolution. Riot’s goals for this game was loyalty; an inherent desire to serve its ever-growing fan-base. In our design, we attempt to capture that same feeling by using an element of mystery. This was our inspiration for using a darker theme and arranging our content outside the norms and conventions. The challenge, from a UX and UI perspective was being able to incorporate these themes and still provide the ease and fluidity of a modern, well-designed web application.

#[This is my design](https://www.youtube.com/watch?v=7JJKwd7TMpo)
### Phase 1 - BlackTie Template
In lieu of the time we had on working on the front end of this project we used a layout template from [BlackTie](http://blacktie.co/). The theme we chose to build on was [**Instant – Personal Portfolio Theme**](http://blacktie.co/2014/05/instant-personal-portfolio-theme/)

![BlackTie](http://res.cloudinary.com/dx4at2j5f/image/upload/v1446707476/HardCarryWiki/Black_Tie_Theme.png)

> **Instant – Personal Portfolio Theme**
> Theme Information
> Framework Used: Bootstrap 3.1.1
> **Instant** is a 3 pages theme created specially for freelancers wanting to showcase their work with a nice and minimal style. Comes with an index/portfolio page, an about page and a project page. Easy to configure. Got your portfolio page in minutes.

This description does not exactly describe our intents for the website, but it's a great bare bones template that worked with our splash page needs. What attracted us most to this layout is the clear navigation bar, which doesn't detract from our splash, and the flow of the generic users 'portfolio items'. The intent of this project is to create tables and columns with our data, but from a design perspective it would have been neat to arrange the data in a sorted way similar to the structure of the 'portfolios'.

### Phase 2 - HTML5 Up! Template

![Solid State](http://res.cloudinary.com/dx4at2j5f/image/upload/v1446707476/HardCarryWiki/Solid_State_Theme.png)

During our transition from Phase 1 to Phase 2 of development, we encountered a series of issues with the initial template (BlackTie) that were difficult to resolve (bootstrap specific issues i.e floating headers, design conflicts, etc), forcing us to select a new template for Phase 2. [HTML5 UP](http://html5up.net/) offers a variety and selection of different unique, modern bootstrap templates. The most difficult part was simply deciding which template served our needs the best and would easily reflect/display our data set. Ultimately, we decided on using the [Solid State](http://html5up.net/solid-state) template.

# Embedded Media
League of Legends is a visual game that relies on the distinct nature and characteristics of each of its champions to attract gamers. Due to its international popularity as an E-Sports game, there's plenty of social-media and feeds that we can directly pull from and incorporate into our web application.

### Twitter Feeds
Twitter has a unique feature that allows developers/users to embed timelines and feeds into any web application. These [embedded timelines](https://dev.twitter.com/web/embedded-timelines) provided an easy way to isolate and embed multiple Tweets on a website in a compact, single-column view. It also provides the functionality to allow users to directly Tweet back or tap into any worldwide conversation around a topic, group, or user. We've utilized this resource to allow users to be updated with the latest Tweets from pro-gamers from the E-Sports community as well as the League Of Legends team directly.

### YouTube videos
Each League of Legends' champion has its own "Champion Spotlight" video created by the RIOT team. By embedding each of these videos on their associated Champion's page, we can serve to better educate newer players and provide further understanding of how to play each Champion. 

### Champion Skins/Wallpaper
One of the most unique characteristics of League of Legends is the ability for users to purchase/obtain skins for specific champions. Unfortunately, these skins were not provided directly by RIOT's developer API and had to be obtained through the League of Legends [Data Dragon Tool](http://ddragon.leagueoflegends.com/tool/). Because the tool and the API are two independent, separate entities, we have to manually update the skins for each Champion in the web application. However, the skins and wallpaper used greatly enhance the personality and nature of the game. 

## Our Tools/Resources
Many of the images that we've utilized within our web application are selectively chosen by the League Of Legends fanbase at [DeviantArt](http://www.deviantart.com/). The customizations, filters, and changes made to these images were done using [Adobe Photoshop CC](http://www.adobe.com/products/photoshop.html?sdid=KKQIN&kw=semgeneric&ttsrccat=sem-ww-di-ps-brand&skwcid=AL!3085!3!75414088218!e!!g!!adobe%20photoshop%20cc&s_kwcid=AL!3085!3!75414088218!e!!g!!adobe%20photoshop%20cc&ef_id=ViLC6QAAAZt6cQ8a:20151022041704:s) and brushes also found at DeviantArt.

![hardcarry.me](http://res.cloudinary.com/dt00l9fzb/image/upload/v1445502291/hardcarry-icon.png)