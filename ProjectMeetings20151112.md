###Attendees:
* Karen
* Ruta
* Francesca
* Raquel

###Summary:
* Karen and Francesca wanted to learn more on git to be more confident to push changes to the repo, so we spent most of the time doing some learning and examples.
* We had little time to discuss the project:
  * Ruta raised NodeJS CartoDB library bug:
     ```a new JSON object is created for each db query and if you pipe all responses into a single file you get an invalid JSON that can't be parsed since it contains more than one JSON object; at the moment I'm going round it by creating a new JSON file for each query which is not ideal```
  * We reviewed the relationship between PELs, Concessions, Companies and License Holdings and built a SQL to show how all the information is related. See [issue #24](https://github.com/namibmap/IPPR/issues/24). 
  

###Actions:
* More git training in next meeting
* Organise face2face meetings for next week, preferably before the general meeting (i.e. 17 Nov). Also after the meeting since some of us can't make 17th Nov. __Needs volunteer__.
* __Raquel__ to ask Lesedi for anonymised and more complete dataset. At the moment none of the companies listed in the new database matches any of the existent PELs, so we had to make up some data to showcase this. Why is these dataset incomplete? Is it being manually done?
* __Raquel__ to populate response.json in a way only one query (or the least number possible of queries) is done to workaround NodeJS' CartoDB library bug.
* Create agenda for face2face meetings to make sure things get discussed. Please fill in wiki's templates for meetings. __Needs volunteer__ that keeps track of this stuff.
* Ruta reports the live website is not working. __Needs volunteer__ to look after this.
* We need a domain for the website. __Needs volunteer__ to ask Lesedi about this.
