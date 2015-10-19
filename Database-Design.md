# Data Models
We've utilized three entities within our data model: Activities, Athletes, and Clubs. Notes that these entities and their attributes are subject to change as we transition from phase to phase. We've implemented the following relationships between each of these three entities along with a simple justification:

**Figure #. UML Class Diagram**
![UML Data Model](http://res.cloudinary.com/dx4at2j5f/image/upload/v1445236453/strava_uml.png)

M:M (Athlete:Activity)
* An athlete can perform many activities
* An activity can be composed of multiple athletes

M:M (Athlete:Club)
* An athlete can belong to multiple clubs
* A club can be be composed of multiple athletes

## Oracle Data Model 
**Figure #. Oracle Logical Model**

![Oracle Logical Model](http://res.cloudinary.com/dx4at2j5f/image/upload/v1445236922/strava_logical_model.png)

**Figure #. Oracle Relational Model**
![Oracle Relational Model](http://res.cloudinary.com/dx4at2j5f/image/upload/v1445236922/strava_relational_model.png)

### Athlete
**Description:**
Athletes are composed soley of Strava users and communicty, and Strava users are athletes. These athletes are found globally and may include both runners, cyclists, swimmers, both amateur and professional.

**Attributes:** 
* **id** _(Integer)_ 
* **resource_state** _(Integer)_  
* **firstname** _(VARCHAR, 255)_  
* **lastname** _(VARCHAR, 255)_  
* **profile_medium** _(VARCHAR, 4000)_ - URL to a 62x62 pixel profile picture
* **profile** _(VARCHAR, 4000)_ - URL to a 124x124 pixel profile picture
* **city** _(VARCHAR, 255)_  
* **state** _(VARCHAR, 255)_  
* **country** _(VARCHAR, 255)_  
* **sex** _(VARCHAR, 255)_ - ‘M’, ‘F’ or null
* **created_at** _(VARCHAR, 255)_  
* **updated_at** _(VARCHAR, 255)_  
* **follower_count** _(Integer)_  
* **friend_count** _(Integer)_  
* **athlete_type** _(Integer)_ - athlete’s default sport type: 0=cyclist, 1=runner
* **measurement_preference** _(VARCHAR, 255)_ - ‘feet’ or ‘meters’
* **email** _(VARCHAR, 255)_  
* **ftp** _(Integer)_  
* **weight** _(FLOAT)_  
* **clubs** _(BLOB)_ - array of summary representations of the athlete’s clubs
* **bikes** _(BLOB)_ - array of summary representations of the athlete’s bikes
* **shoes** _(BLOB)_ - array of summary representations of the athlete’s shoes

### Activity
**Description:**
Activities are the base objects for Strava runs, rides, swims, etc. These activities can be based on an individual basis for a single user but may also encompass a group of multiple users. It should be noted that multiple attributes within the activity model are relevant to a single set of activities (e.g. average_watts which pertains to "rides" only).

**Attributes:**
* **id** _(Integer)_  
* **external_id** _(VARCHAR, 255)_ - provided at upload
* **upload_id** _(Integer)_  
* **name** _(VARCHAR, 255)_  
* **description** _(VARCHAR, 4000)_  
* **distance** _(VARCHAR, 255)_ - meters
* **moving_time** _(Integer)_ - seconds
* **elapsed_time** _(Integer)_ - seconds
* **total_elevation_gain** _(FLOAT)_ - meters
* **type** _(VARCHAR, 255)_ - activity type, ie. ride, run, swim, etc.
* **start_date** _(VARCHAR, 255)_  
* **start_date_local** _(VARCHAR, 255)_  
* **timezone** _(VARCHAR, 255)_  
* **location_city** _(VARCHAR, 255)_  
* **location_state** _(VARCHAR, 255)_  
* **location_country** _(VARCHAR, 255)_  
* **achievement_count** _(Integer)_ - 
* **kudos_count** _(Integer)_ 
* **comment_count** _(Integer)_  
* **athlete_count** _(Integer)_ - number of athletes taking part in this “group activity”. >= 1
* **trainer** _(BOOL)_ 
* **commute** _(BOOL)_  
* **manual** _(BOOL)_ 
* **private** _(BOOL)_  
* **workout_type** _(BOOL)_ - for runs only, 0 -> ‘default’, 1 -> ‘race’, 2 -> ‘long run’, 3 -> ‘intervals’
* **average_speed** _(FLOAT)_ - meters per second
* **max_speed** _(FLOAT)_ - meters per second
* **average_cadence** _(FLOAT)_ - RPM, if provided at upload
* **average_temp** _(FLOAT)_ - degrees Celsius, if provided at upload
* **average_watts** _(FLOAT)_ - rides only
* **kilojoules** _(FLOAT)_ - rides only, uses estimated power if necessary
* **device_watts** _(BOOL)_ - true if the watts are from a power meter, false if estimated
* **average_heartrate** _(FLOAT)_ - only if recorded with heartrate, average over moving portion
* **max_heartrate** _(FLOAT)_ - only if recorded with heartrate
* **calories** _(FLOAT)_ - kilocalories, uses kilojoules for rides and speed/pace for runs
* **has_kudoed** _(BOOL)_ - if the authenticated athlete has kudoed this activity
* **resource_state** _(Integer)_ - indicates level of detail

### Club
**Description:**
Clubs represent groups of athletes on Strava. 

**Attributes:**
* **id** _(Integer)_ 
* **resource_state** _(Integer)_ - indicates level of detail
* **name** _(VARCHAR, 255)_  
* **profile_medium** _(VARCHAR, 4000)_ - URL to a 62x62 pixel profile picture
* **profile** _(VARCHAR, 4000)_ - URL to a 124x124 pixel profile picture
* **description** _(VARCHAR, 4000)_  
* **club_type** _(VARCHAR, 255)_ - casual_club, racing_team, shop, company, other
* **sport_type** _(VARCHAR, 255)_ - cycling, running, triathlon, other
* **city** _(VARCHAR, 255)_ 
* **state** _(VARCHAR, 255)_  
* **country** _(VARCHAR, 255)_  
* **private** _(BOOL)_ 
* **member_count** _(Integer)_  