## Task 1 #
Task:
Create an app which makes asynchronous calls to the GitHub API and displays some information about a user when any user is searched by user name. Include a registration page and a login page before directing users to the "home" search page.

For the login and registration pages, I went for very simple, direct design. From either page a user can redirect themselves back to the login or registration page, respectively.

So if a new user lands on the login page, they can head to the register page first before signing in to the GitHub search, and vice-versa, if a registered user finds themselves on the register page, they can bypass and go straight to the login page and then onto the search page. Below are images of the login, register, and search pages:

Login page:
![lab2.1 - login](https://github.com/eldq5d/UMKC-CS490/blob/master/Wiki%20Images/Lab2.1%20-%20login.png?raw=true)

Register page:
![lab2.1 - register](https://github.com/eldq5d/UMKC-CS490/blob/master/Wiki%20Images/Lab2.1%20-%20register.png?raw=true)

Search/Home page:
![lab2.1-search_home](https://github.com/eldq5d/UMKC-CS490/blob/master/Wiki%20Images/Lab2.1%20-%20search.png?raw=true)

After a user inputs a user name and hits enter, the app makes several asynchronous calls to the GitHub API and returns several pieces of information from the user's profile, including five of their followers and five of their repositories. A sample search result is seen in the below image:
![lab2.1-results](https://github.com/eldq5d/UMKC-CS490/blob/master/Wiki%20Images/Lab2.1%20-%20results.png?raw=true)

There is also a function built in so that if the user searches a username that doesn't exist, they will get an appropriate error message telling them so. See image below for what this will look like:
![lab2.1-error](https://github.com/eldq5d/UMKC-CS490/blob/master/Wiki%20Images/Lab2.1%20-%20error.png?raw=true)

## Task 2 #
Task:
Develop a Tic-Tac-Toe game with Angular JS

Users are presented with an empty board and a start button which upon clicking will active the code allowing the spaces to be marked by one of the markers - either an X or and O.

New game:

![lab2.2-start](https://github.com/eldq5d/UMKC-CS490/blob/master/Wiki%20Images/Lab2.2%20start.png?raw=truel)

Mid-game:

![lab2.2-mid](https://github.com/eldq5d/UMKC-CS490/blob/master/Wiki%20Images/Lab%202.2%20-%20middle.png?raw=true)

Users can take turns placing their markers in the spaces until someone has won, or a tie occurs.

![lab2.2-won](https://github.com/eldq5d/UMKC-CS490/blob/master/Wiki%20Images/Lab%202.2%20-%20won.png?raw=true)

At this point, a message is displayed notifying the user(s) of which player, either X or O, has won the game. I intended to include a restart button with this app as well, but ran out of time to complete this task - I may come back and update that later.
 