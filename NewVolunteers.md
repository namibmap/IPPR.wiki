###Some info for new volunteers:

* Credentials for CartoDB, GitHub, etc. are by now in an Accounts email that needs to be forwarded to you. Ask someone if you don't have it yet.
* The mockups are in the mockup folder in this repo. 
* The is a Google Drive with the presentations, some old outdated spreadsheets sent by Lesedi, a user requirements doc that is also deprecated, and other stuff. 
* There is a slack channel in the WHFNP Slack team. Ask for an invite at help@womenhackfornonprofits.com and then look for #matchbox-ippr.
* Out project owner is Lesedi Bewlay (@lbewlay), based in Botswana.
* The live (staging) website is [here](http://45.55.35.212/ippr/license_holders.html).

###How to add code to the repo:
 
We are working on different branches:
* `master` contains the code that is delivered. We should only merge back to master when there is a new release of we have finalised a milestone. This is the code that would go in the server.
* `development` is the parent branch of all the work we do. The rest of the branches branch out from this one and once finished are merged back to it. 
* `feature/describingNameOfWhatYoureDoing` is the names of the branches we should be working on individually.

These are the steps to follow:
1. Create a new branch out of the development branch (so you first do `git checkout development`, then do `git checkout -b <new branch>`.
1. We are making the work in feature branches, meaining we name them `feature/whatevertheaimofthisbranchis`.
1. when finished, ask for a pull request and label it with needs_volunteer or assign to someone directly.
1. The person assigned looks through the code, makes comments, the author changes things if needed, and when ready, merges with develop and deletes the feature branch.

We meet face to face every week, so if there is a possibility of conflict between two branches, the best would be to solve the conflicts on the weekly meeting, or otherwise via Slack/Skype with the author the conflicting changes.

You can have a look at a graph of the current branches here: https://github.com/namibmap/IPPR/network

Also installing something like [SourceTree](https://www.sourcetreeapp.com) or similar could help if you prefer using a GUI instead of commands.

###Current Volunteers and roles:

* Ruta - Back-end/Front-end lead
* Elena - Project coordinator
* Karen - Front-end
* Funmi - Front-end/Back-end
* Francesca - Learning where to contribute. 
* Rhona - Front-end
* Raquel - Data visualization, database configuration and tech lead.
* Marta - 
* Riy - Will start mid November.
* Nivedita - Back-end developer. On holidays until November.