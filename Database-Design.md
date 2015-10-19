# Data Models
We've utilized three entities within our data model: Activities, Athletes, and Clubs. Notes that these entities and their attributes are subject to change as we transition from phase to phase. We've implemented the following relationships between each of these three entities along with a simple justification:

M:M (Athlete:Activity)
* An athlete can perform many activities
* An activity can be composed of multiple athletes

M:M (Athlete:Club)
* An athlete can belong to multiple clubs
* A club can be be composed of multiple athletes

## Oracle Data Model 
![Oracle Data Model](http://res.cloudinary.com/dx4at2j5f/image/upload/v1445224209/strava_data_model.png)

### Company
**Description:**

**Attributes:** 
* **id** _(Integer)_ - 
* **resource_state** _(Integer)_ - 
* **firstname** _(VARCHAR, 255)_ - 
* **lastname** _(VARCHAR, 255)_ - 
* **profile_medium** _(VARCHAR, 4000)_ - 
* **profile** _(VARCHAR, 4000)_ - 
* **city** _(VARCHAR, 255)_ - 
* **state** _(VARCHAR, 255)_ - 
* **country** _(VARCHAR, 255)_ - 
* **sex** _(VARCHAR, 255)_ - 
* **created_at** _(VARCHAR, 255)_ - 
* **updated_at** _(VARCHAR, 255)_ - 
* **follower_count** _(Integer)_ - 
* **friend_count** _(Integer)_ - 
* **athlete_type** _(Integer)_ - 
* **measurement_preference** _(VARCHAR, 255)_ - 
* **email** _(VARCHAR, 255)_ - 
* **ftp** _(Integer)_ - 
* **weight** _(FLOAT)_ - 
* **clubs** _(BLOB)_ - 
* **bikes** _(BLOB)_ - 
* **shoes** _(BLOB)_ - 

### Activity
**Description:**

**Attributes:**
* **id** _(Integer)_ - 
* **external_id** _(VARCHAR, 255)_ - 
* **upload_id** _(Integer)_ - 
* **name** _(VARCHAR, 255)_ - 
* **description** _(VARCHAR, 4000)_ - 
* **distance** _(VARCHAR, 255)_ - 
* **moving_time** _(Integer)_ - 
* **elapsed_time** _(Integer)_ - 
* **total_elevation_gain** _(FLOAT)_ - 
* **type** _(VARCHAR, 255)_ - 
* **start_date** _(VARCHAR, 255)_ - 
* **start_date_local** _(VARCHAR, 255)_ - 
* **timezone** _(VARCHAR, 255)_ - 
* **location_city** _(VARCHAR, 255)_ - 
* **location_state** _(VARCHAR, 255)_ - 
* **location_country** _(VARCHAR, 255)_ - 
* **achievement_count** _(Integer)_ - 
* **kudos_count** _(Integer)_ - 
* **comment_count** _(Integer)_ - 
* **athlete_count** _(Integer)_ - 
* **trainer** _(BOOL)_ - 
* **commute** _(BOOL)_ - 
* **manual** _(BOOL)_ - 
* **private** _(BOOL)_ - 
* **workout_type** _(BOOL)_ - 
* **average_speed** _(FLOAT)_ - 
* **max_speed** _(FLOAT)_ - 
* **average_cadence** _(FLOAT)_ - 
* **average_temp** _(FLOAT)_ - 
* **average_watts** _(FLOAT)_ - 
* **kilojoules** _(FLOAT)_ - 
* **device_watts** _(BOOL)_ - 
* **average_heartrate** _(FLOAT)_ - 
* **max_heartrate** _(FLOAT)_ - 
* **calories** _(FLOAT)_ - 
* **has_kudoed** _(BOOL)_ - 
* **resource_state** _(Integer)_ - 

### Member
**Description:**
 
**Attributes:**
* **id** _(Integer)_ - 
* **resource_state** _(Integer)_ - 
* **name** _(VARCHAR, 255)_ - 
* **profile_medium** _(VARCHAR, 4000)_ - 
* **description** _(VARCHAR, 4000)_ - 
* **club_type** _(VARCHAR, 255)_ - 
* **sport_type** _(VARCHAR, 255)_ - 
* **city** _(VARCHAR, 255)_ - 
* **state** _(VARCHAR, 255)_ - 
* **country** _(VARCHAR, 255)_ - 
* **private** _(BOOL)_ - 
* **member_count** _(Integer)_ - 