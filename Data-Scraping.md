#RIOT API

The majority of our data was pulled directly from the [RIOT API](https://developer.riotgames.com/). In order to obtain an API key, it required creating a League of Legends account and simply logging into the developer web application. After obtaining this API key, we were able to access the vast majority of the League of Legends data necessary in creating our web application. However, some of the visual data including arts/icons were unavailable directly through the API but could be accessed through the [Data Dragon Tool](http://ddragon.leagueoflegends.com/tool/).
The RIOT API implements a RESTful web service, allowing us to simply execute HTTP requests to gain access to their resources/data. Simply by changing the URL encodings and query parameters, we were able to access specific sets of information for Champions, Summoners, and Featured Games. The full API reference can be found [here](https://developer.riotgames.com/api/methods) which provides numerous examples and sample queries, along with their associated outputs, making data scraping a rather simple but tedious process.

**Figure 7 - Setting Query Parameters**

![Query Parameters](http://res.cloudinary.com/dx4at2j5f/image/upload/c_scale,w_588/v1445503262/lol_query_param.png)

The RIOT API provides an interactive GUI (seen in Figure 7) that makes testing and experimenting with their data relatively easy. The biggest set-back is understanding what parameters to set if you're unfamiliar with the data set and what it requires to make the query. However, overall, the GUI provides a super interactive means of obtaining data and served as the starting point of developing our own data-scraper which can be found [here](https://github.com/Sweetman/cs373-idb/blob/dev/getdata.py).

**Figure 8 - Acquiring Request URL**

![Request URL](http://res.cloudinary.com/dx4at2j5f/image/upload/v1445503262/lol_request.png)
By having the GUI displayed above in Figure 7 generate samples of our web requests, it made data scraping relatively simple and easy to work with as we realized that it was merely a matter of changing the query parameters.

**Figure 9 - Response Body**

![Response Body](http://res.cloudinary.com/dx4at2j5f/image/upload/v1445503262/lol_response_body.png)
By understanding the GUI and how the REST calls were made, we were able to generate a simple program to data scrape the website based off the Champion, Summoner, and Featured Games ids that we needed. For each of the HTTP requests that were made to the RIOT API, we received a JSON resource that was passed into our ETL (Extract-Transform-Load) tool and eventually fed into our PostgreSQL database.

**Figure 10 - Automated Bash Scripts/Data-Crawler**
![Bash Scripts](http://res.cloudinary.com/dx4at2j5f/image/upload/v1446101558/HardCarryWiki/bash_script.png)

Since the "Featured Games" were displayed in intervals of one hour, we wrote some pretty simple bash scripts to run on a local server and make requests infinitely at one hour intervals. The data was stored in a generic text file and later parsed to produce a JSON, which was also passed into our ETL tool. 