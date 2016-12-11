# LaCWRUmosa User Manual
Welcome to the LaCWRUmosa wiki! This wiki serves as the user manual for our project so that you can find the best places to cry with your friends.

## Accessing the website
After you have set up the project (see the README), run the server with the command `rails server` and access it by your IP address or localhost, e.g. `127.0.0.1:3000`. You will need to log in with your CWRU username and password to use the site.

After you log in, the home page will show your friends' recent check-ins and upcoming events.

## Friends
When you first join LaCWRUmosa, you won't be connected to any of your friends. Let's change that! Click on "Friends" in the menu, then "See all users". You can see a list of all users or search by different criteria. If you click on a user, you can send a friend request to them. If they accept, you will become friends, and they will show up on your friends list.

When other people send you friend requests, they will show up on the "Friend Requests" page. You can accept or reject their requests on that page.

## Places to Cry
You can find places to cry in several different ways. If you click on the "Locations" page, you can see a list of all locations as well as search through them. From there, you can also click on "Locations Near Me" at the bottom of the page to find places to cry using geolocation. 

Some places are indoors, so Indoor Locations are related to Locations with an "is-a" relationship. You can list, search, and create Indoor Locations in the same way as Locations by clicking on "Indoor Locations" on the "Locations" page.

You can add new places to cry by clicking on "New Location" on the "Locations" page. You can input longitude and latitude manually, or you can click on the "Autopopulate my location" button to let your browser handle geolocation. If the new location is indoors, you should create a new indoor location first to include more information! If you made a mistake when creating a location, you can edit it later. 

When you are viewing a location, you can rate it with an upvote or downvote. You can also check in to that location if you are crying there now. 

## Events
You can see and search all events on the "Events" page. An event consists of a location (where to cry) and a time (when to cry). 

If you want to cry with your friends, you can create a new event by clicking "Create a new event" on the "Events" page and choosing a time and place. Once you create an event, you can invite your friends by typing their Case ID in the text field and clicking "Invite". 

If you find an event you like, you can RSVP to it. If a friend invites to an event, you can see their invitation on the "Invitations" page. If you change your mind after responding, you can also update your RSVP status!