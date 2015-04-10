# Fun Runs 2K15 Technical Wiki

## Technical Design

### RESTful API Overview

The main design tenets of the API were to create a very flexible API, under the RESTful standards, with enough endpoints to allow users to easily access any cross-section of our data without having to do much filtering on their end. This is done to help ensure symmetry across the different branches of the API, and to let a user efficiently and effectively use the API without having to read the documentation.

### RESTful API Levels

The API is structured into multiple different levels, each of which has more options in a hierarchical manner. Currently, there is a root ‘/’ level, which serves as the entry-point; a pillar level (including ‘runs’, ‘themes’, and ‘challenges’), which acts as the entry-point for each pillar; an ID or object level (such as ‘run index 1’), which allows information retrieval about a particular object; and a related layer, which shows objects in other pillars related to the current object.

#### Root Level

The root level of the API exists at /api/ and lets users get information about how to use the API. Sending a GET request to this resource returns a JSON object containing the resource URLs for the different pillar API end-points. This level not only structures the API, but acts as a user-friendly introduction to using our API. The details: 

    {  
        "runs_url": "/runs",  
        "themes_url": "/themes",  
        "challenges_url": "/challenges"  
        "locations_url" : "/locations"
    }

The keys were chosen as such because they are descriptive and informs the user what they are able to do. These could be improved by adding API, entry-point, or another descriptor, but they are acceptable in their current state for Phase I.

#### Pillar Level

The pillar level is arguably the most interesting level of our API. It was initially designed to simply return the entire collection and then have resources below them that would act as filters. We decided to stray from that initial design because it would have ballooned the API and have been both less flexible and more confusing than the design we ultimately ended up with.

The old design would have had both /runs/prices/max/700/ and /runs/prices/min/20/ as resources; those two different filters would have been mutually exclusive. This pattern of mutual exclusivity and API enlarging would have been non-ideal, so we chose to take the 30+ API endpoints and filter them down to a few more flexible ones.

The current design allows for users to essentially query our database and get exactly what they expect. Each pillar has a series of parameters that can be specified when talking to the pillar resource that will filter the list of objects down to just those that match the query. If no parameters are supplied, the API simply returns the entire list. This design allows for more flexible querying, reducing the excess data on the receiving end and letting users be very granular with their requests.

For example, the runs resource can take any combination consisting between a theme ID, a challenge ID, a location ID, a minimum price, a maximum price, a minimum length, and a maximum length. These parameters are all optional, so the end-user can obtain the exact amount of data they want and essentially search our database.

In addition to these queries, these resources can be used to retrieve a single object of that pillar. By simply adding a /<id>/ to the end of the resource, the resource will deliver the object with that particular ID. This treats the pillar-level resource and its objects as, abstractly, a folder with its own files and folders.

Querying the API is not currently supported as there is a fundamental difference in structure between our current JSON representation and future database representation. Therefore, we are planning for the next phase by creating a more enriched API than we currently support.

#### Object Level

The object level is the smallest level of API. It exists solely so users can see and traverse the relationships connecting objects from different pillars, e.g. retrieving ‘Challenge’ objects that are related to a specific ‘Theme’.

###  Improvements to the API

There is room for improvement and extension upon the API than Phase I needed. Here is the link to our <a href="http://docs.funruns2k15.apiary.io/"> Apiary API </a>.

#### Overhaul Runs Data Structure

As it currently stands, almost all of the data stored in the runs objects are very long strings that have little demarcation, and are not stored in a way that is conducive to filtering, searching, or manipulating. The changes would consist of taking the current data and converting them to dictionaries and lists so they can be used quickly and easily by the users. Changes to be made in next phases:
* Changing the hosts, sponsors, and charities to arrays that contain the lists of those organizations.
* Changing how the dates, addresses, and cities are stored from strings to dictionaries with fields so users can grab just the fields they want, and so we personally can search and query our own data easier.
* Changing distance to be stored as a float in miles which can then be converted to whatever units we would want.
* Changing how the prices for a run are stored. Since there are different prices for different dates, we would need to figure out a way to store that data. We would likely use an array with dictionaries containing the start and end dates for each price, in addition to the price for that range. The dictionaries would be sorted by start date of each range.

#### Add More User-Friendly Queries Similar To The Root Level

A previous point in the overview of the API stated that users who had not read the documentation could use the API effectively. This has only been implemented for the root level request and not the lower ones. It would be ideal to include requests at each level that would let the user explore what they can do at each level - similar to navigating a file system. The help queries would return a list of resources they can access and what actions or parameters can be specified there.

Unfortunately, this creates a problem regarding the default behavior at each starting node in each level. It is an interesting problem because having the default at each level be a help request would overload their functionality and make the API possibly more confusing for experienced users, while catering to a small subset of people who decide to use our API without reading the documentation.

### Database Representation Through Pillars

For this first phase we wanted to formulate an idea of what the database for our next phase will look like. This is why our flask model shows the objects that will be used to populate our database. We made four classes that represent each of the pillars: “Fun Runs”, “Themes”, “Challenges”, and “Locations”. Each of these pillars have attributes that correspond to the information we need in our webpage. We then created relationships between the pillars. There is a one-to-many relationship between Location and Fun Runs since every Fun Run has one Location and a Location can have several Run Runs. The next relationship we created was between Fun Runs and Themes, since every Theme can have many Races, and a Race can have multiple Themes; we created a many-to-many relationship and to do this we needed to create a table that has a one-to-many relationship between the two pillars. We also needed many-to-many relationships between Fun Runs and Challenges as well as Challenges and Themes. For this, we also added a table for each of the many-to-many relationships.

### Database Implementation

In phase one of the project, we wrote the models for the database that represent our UML diagram. For phase two, it was time to make a functional database using the models created in the previous phase. The first thing we did was install PosgreSQL on the VM by executing sudo apt-get install postgresql postgresql-contrib. Other software that we needed to successfully get the database working were SQLalchemy and psycopg2. 

After we had everything installed, we created a database named models and created a user for that database named “bear”, which is the user we are accessing the VM with. Doing this allows us to directly connect to the database by running “psql -d models”. Using this way, we can interact with the database using SQL. 

SQLalchemy, Flask, and Python made it easy to create all the tables we need for our database. We ran our models.py that were created in phase one and after some debugging, we were able to create all the tables we needed in our database - representing our main pillars.

To populate the tables, we wrote a parser called parseApiHelpers.py. This file takes all the runs, locations, themes, and challenges we have already stored in json formatting and creates Python code to populate the database and generate the correct relationships between each race, theme, challenge, and location. We added the code generated by the parser to create_database.py and then ran that file which populated the database. Finally, we created a new_api_helpers.py that pulls data from the database to populate the webpage.

#### Locations

For the second phase, we implemented the aforementioned database.  We also added the locations pillar to our database and API. It is essentially another full pillar and acts similarly to the rest where a user can filter down the locations by a number of criteria. The locations has a one-to-many relationship with runs and allows users to find specific runs in their area and find things to do there. The object contains weather, landmarks, and altitude data to let users find cities they would like to run in and activities they could do while they are visiting.

![A UML diagram of our "pillars" of data](https://github.com/anwilliams93/cs373-idb/blob/master/documentation/wiki_images/UML.png)