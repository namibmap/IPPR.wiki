**Attendees :**

* Funmi
* Raquel
* Nivedita
* Lesedi

**Agenda :** 

1. Progress on first milestone: What's been done, what's left, challenges, what's needed from Lesedi to go on
2. Plans for next milestone: Should we keep on progressing on front end or should we stop for a moment, progress on data and improve the UX of the current site?

Additional Agenda Points

3. I vote for stopping for a moment and rethinking UX before it's too late. My preference would be having a central map and a section (footer or right/left hand side of the screen) for listing the companies/pels and displaying data related to selected areas in the map (ownership transfer, etc.).
4. More information on data will be needed to update CartoDB tables with the latest data from flexicadastre.
5. More details on where the data is coming from would be nice. The data has been claimed to be published, but we don't have the specific links to where that data is coming from. For example, the people's names and company shares and ownership data. How are those data gathered? I'd like to put a link to the data source in the popup that comes up when clicking on a concession.
6. Who are the other people in the repo we haven't added? Are they available for helping with development or data transformation from flexicadastre to the new model?

**Summary** 

- Point 2 & 3 : Progress with front-end and resolve all outstanding issues for 'milestone 1'. Lesedi confirmed that - we will not take-up the task of re-doing UX at the moment. May be could be reconsidered at later stages.
- Point 4 : Will be sent to Raquel from Lesedi
- Point 5 : Source of data is public.The source of the data is mostly coming from registry office with scanned documents and some publicly available information. But, we didn't get any update on specific links the data is extracted from. The data about Namibian companies comes from Namibia's registry office. The polygons and description data about concessions comes from Namibia's cadastre, and the data about changes in companies' leadership comes from a friend of Lesedi's who is a researcher on ... not sure if he said oil companies and stock exchange stuff? We went bit off topic while discussing this point. 
- Point 6 : Employees from Matchbox team
- Liaise with Karen to get an update on issues she is been working on and update the branch she is been working with all latest changes.  

**Action Points** 

Lesedi @lesedi 

* Update source documents to make sure they are uptodate
* Chat with new users regarding their approach and find out whether its feasible with our approach. Arrange a call with the entire team. Provide access to the repo for new users plus any development should be in separate branch that will branch off from current master
* A new wiki page with to be functionalities of current License Holders page to be create and updated 
* Map columns from Flexicadastre to MySQL tables

Raquel @raquel

* Issue #64 https://github.com/namibmap/IPPR/issues/64
* Issue #42 https://github.com/namibmap/IPPR/issues/42

Funmi @funmi

* Issue #40 https://github.com/namibmap/IPPR/issues/40
* Issue #41 https://github.com/namibmap/IPPR/issues/41

Nivedita @nsetru  

* Issue #72 https://github.com/namibmap/IPPR/issues/72
* Issue #69 https://github.com/namibmap/IPPR/issues/69
* Create a new issue for implementing search functionality and continue working on it
 