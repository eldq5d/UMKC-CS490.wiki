#GitHub User Finder#

The purpose of this project was to create an app which would make a call to the GitHub API (https://api.github.com/.) and display some basic profile information for any user when searched by username. In this exercise our calls were synchronous, but in future cases we will use asynchronous calls.

We started the exercise with the search engine and basic page layout already complete:
![githubsearch](https://github.com/eldq5d/UMKC-CS490/blob/master/Wiki%20Images/Screen%20Shot%202017-09-13%20at%2010.25.55%20PM.png?raw=true)

There were three key functions missing:
1. getGitHubInfo: create an instance of XMLHttpRequest class and send a GET request using it. The function should finally return the object(it now contains the response).
1. showUser: set the contents of the h2 and the two div elements in the div '#profile' with the user content. I created several other div containers to accommodate for some additional information as well.
1. noSuchUser: set the elements such that a suitable message is displayed if a user inputs an invalid username.

Once these were complete, we got the final outcome: a successful return and display of information for a given GitHub user search.
![successfulsearch](https://github.com/eldq5d/UMKC-CS490/blob/master/Wiki%20Images/Screen%20Shot%202017-09-13%20at%2010.32.59%20PM.png?raw=true)