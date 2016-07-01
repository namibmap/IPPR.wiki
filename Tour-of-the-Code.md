Welcome to a tour of the code! Below is an explanation of the file structure of the website and how to find what you need on the Github repository.


#Branches

<img src="https://github.com/namibmap/IPPR/blob/develop/wiki/images/Branches.png?raw=true" width="300">


There are five branches currently but the only one that really matters is [develop](https://github.com/namibmap/IPPR/tree/develop). The code the website is currently based on lives here. This is where all the changes to the code are made in the current phase of development.

#[develop](https://github.com/namibmap/IPPR/tree/develop)
<img src="https://github.com/namibmap/IPPR/blob/develop/wiki/images/develop.png?raw=true" width="900">

This branch contains all the code for the website. Within the develop branch there are several files and folders:

###[data](https://github.com/namibmap/IPPR/tree/develop/data)

This folder contains data on concessions that was gathered from 
http://portals.flexicadastre.com/Namibia/. This is only part of the data on the website and is linked with the company data stored in the CartoDB database. 

###[mockups](https://github.com/namibmap/IPPR/tree/develop/mockups)

This folder contains the mockups [(definition here)](https://github.com/namibmap/IPPR/wiki/Glossary/#website-mockups) for the site.  

###[public](https://github.com/namibmap/IPPR/tree/develop/public)

<img src="https://github.com/namibmap/IPPR/blob/develop/wiki/images/Public%20folder.png" width="900">

This folder contains the [css](https://github.com/namibmap/IPPR/tree/develop/public/css), [fonts](https://github.com/namibmap/IPPR/tree/develop/public/fonts), and [js](https://github.com/namibmap/IPPR/tree/develop/public/js) folders.  

* [css:](https://github.com/namibmap/IPPR/tree/develop/public/css) contains the styling files for the frontend   
* [fonts:](https://github.com/namibmap/IPPR/tree/develop/public/fonts) contains icons and fonts for the frontend  
* [js:](https://github.com/namibmap/IPPR/tree/develop/public/js) contains helper files that process data on the frontend. display-concessions-map.js is used to process the JSON file into a visual map using the CartoDB API.

###[views](https://github.com/namibmap/IPPR/tree/develop/views)

<img src="https://github.com/namibmap/IPPR/blob/develop/wiki/images/Views.png?raw=true" width="900">

This folder contains the [pages](https://github.com/namibmap/IPPR/tree/develop/views/pages) and [partials](https://github.com/namibmap/IPPR/tree/develop/views/partials) folders, which contain all of the frontend files (in html and javascript) for displaying data on the webpages.

* [pages](https://github.com/namibmap/IPPR/tree/develop/views/pages): contains the main page (home page)
* [partials](https://github.com/namibmap/IPPR/tree/develop/views/partials): contains the rest of the pages