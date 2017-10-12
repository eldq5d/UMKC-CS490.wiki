## Task 1 #

Create an application which will display the desired location's weather.

The UI definitely needs some work, but here is what I had at the time of submitting the assignment. I had intended to go in and figure out how to load the image for each icon code and I spent several hours digging through tutorials before finally giving up. So, a very VERY basic weather search:

On load:
![](https://github.com/eldq5d/UMKC-CS490/blob/master/Wiki%20Images/Lab3.2.png?raw=true)

And after searching (you can see the icon code displayed next to the weather description here):
![](https://github.com/eldq5d/UMKC-CS490/blob/master/Wiki%20Images/Lab3.2%20search.png?raw=true)

## Task 2 #

Get the face book friends list using face book API and visualize them through D3.JS

I ran into several issues when attempting to complete this lab. The Facebook friends API recently changed and we finally discovered we were not going to be able to utilize their friend list. So we then tried several other social media networks, but each one posed a similar obstacle for me: authentication. I eventually figured out how to download a full follower list for any given Twitter user through this site, which ran the authentication for me: https://apigee.com/console/twitter

It's actually a pretty cool tool; good to know it's out there in a pinch. 
So I downloaded the followers list for a user, quickly realized it was INCREDIBLY long and reduced the number to the 50 most recent followers. Because of the round-about way I went to get this list, the connections in the map are only connected to the central account. But I was able to successfully implement the d3 force-directed graph to display the users, complete with twitter icons and account names:
![](https://github.com/eldq5d/UMKC-CS490/blob/master/Wiki%20Images/Lab3.1.png?raw=true)