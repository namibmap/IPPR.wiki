###Some info for new volunteers:

* __Credentials__ for CartoDB, GitHub, etc. are by now in an _Accounts_ email that needs to be forwarded to you. Ask someone if you don't have it yet.
* The __mockups__ are in the mockup folder of the master branch in this repo.
* The __data__ is in the data folder of the master branch in this repo.
* There is a Google Drive with the presentations, some old outdated spreadsheets sent by Lesedi, a user requirements doc that is also deprecated, and other stuff. You can ask someone to share that if you are curious.
* There is a __Slack__ channel in the WHFNP Slack team. Ask for an invite at help@womenhackfornonprofits.com and then look for the #matchbox-ippr channel. Notifications sent by GitHub are in #matchbox-ippr-notific
* Our project owner is __Lesedi Bewlay__ (@lbewlay), based in Botswana. We normally talk once a month via Skype.
* The __live__ (staging) __website__ is [here](http://45.55.35.212/ippr/license_holders.html).

###How to add code to the repo:
 
We are working on __different branches__:
* `master` contains the code that is delivered. We should only merge back to master when there is a new release of we have finalised a milestone. This is the code that would go in the server.
* `develop` is the parent branch of all the work we do. The rest of the branches branch out from this one and once finished are merged back to it. 
* `feature/describingNameOfWhatYoureDoing` is the names of the branches we should be working on individually.

These are the __steps to follow__ to add code to the repo:

1. __Identify an issue__ you want to work on or __create a new one__ for the development you want to do [here](https://github.com/namibmap/IPPR/issues).
 1. If you want to work on an issue, filter by the __label__ `needs_volunteer`, choose an issue, remove the `needs_volunteer` label and assign it to yourself.
 1. If you identify an issue that is __not recorded yet__ but __you can't work on it__ for whatever reason, create an issue with the `needs_volunteer` label for others to do. You can optionally add more labels that apply and assign it to a milestone you consider.
1. Create a __new branch out of the `develop` branch__ (so you first do `git checkout develop`, then do `git checkout -b <name of new branch>`.
 1. We are making the work in __feature branches__, meaning we name them `feature/whatevertheaimofthisbranchis`.
1. When finished, ask for a __pull request__ and label it with `needs_volunteer` or assign to someone directly.
1. The person assigned looks through the code, makes comments, the author changes things if needed, and when ready, __merges with `develop` and deletes the feature branch__. See all PRs [here](https://github.com/namibmap/IPPR/pulls?utf8=✓&q=is%3Apr).

We meet face to face every week, so if there is a possibility of __conflict__ between two branches, the best would be to solve the conflicts on the weekly meeting, or otherwise via Slack/Skype with the author the conflicting changes.

You can have a look at a __graph of the current branches__ here: https://github.com/namibmap/IPPR/network

Also installing something like __[SourceTree](https://www.sourcetreeapp.com)__ or similar could help if you prefer using a GUI instead of commands.

###Current Volunteers and roles:

The number of volunteers changes often since people come and go. We try to __get more volunteers__ in the general WHFNP meetups, and people are more or less present in the project depending on their work schedule, holidays, etc. We don't really need a weekly commitment as long as you share what you are doing and when you plan to be away. 

Some of us support the idea of __self-organising teams__ and therefore don't have/want a project manager. Raquel started the project being the tech lead because of her expertise on Open Source projects and because the data work she does impacts all parts of the architecture of the project. Now the project is all set up and different volunteers are taking charge of different areas, so the tech leadership is shared amongst several people: Ruta, Funmi, Nivedita and Raquel, as of Nov 2015.

This is the list of active volunteers as of Nov 2015:

* Raquel - Data analysis, visualisation and stuff.
* Ruta - Back-end/Front-end dev
* Nivedita - Just came back from holidays, getting up to speed with things.
* Karen - Front-end dev
* Funmi - Front-end/Back-end dev
* Francesca - Data, wants to learn Python.

These are inactive volunteers that might join again later on:

* Elena - Product management - temporarily away.
* Riy - Waiting to hear from her.

Roles we'd like to fulfil:

* UX - the web could benefit from some prettifying.
* NodeJS expert - Ruta would like to have someone checking our NodeJS code and improve the back end work.