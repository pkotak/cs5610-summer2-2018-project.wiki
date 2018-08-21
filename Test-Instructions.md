# Test-Instructions

* Open your browser and enter URL as: 
> https://localhost:3000/ or https://the-movie-network.herokuapp.com
This opens The Movie Network for you. Welcome!

## API's used
* TMDB - The Movie Data Base
* NYT - New York Times

## Create Users based on Roles
* Click on the Registration tab on the top right corner of the page. Create a user with user type 'Fan' (Role 1) by entering the username, password and leaving the Enter User Type drop-down with the default option.

After submission of the form, the login window appears. Again click on Registration window and repeat these steps for creating the 'Actor' (Role 2) and Critic (Role 3) users by selecting the appropriate drop-down options.

* After creating the above users, click on The Movie Network logo at the top to go to the homepage of the application.
***

## Exploring The Movie Network

### Anonymous 
* Whenever any anonymous user types in a keyword and clicks on the Search button on the navigation bar, the page loads up with popular movies containing the search keyword.
* The role of the API is just to fetch and populate the movies based on queries by the user.
* The anonymous user can freely browse movies and view more details about the popular movies by clicking on the View button on the movie cards.
* Movies which are playing in the cinema are listed in the column on the right side of the page.
* The anonymous user can click on the View button to view more details about it including a link to the official website of the movie, its trailer, critic reviews posted on The Movie Network and some recommendations based on the movie details being viewed.
* The anonymous user can click on the Discover tab on the navigation bar to view a list of movies by adding filters like popularity and revenue incurred either in ascending or descending order by selecting the options in the Sort By and Order drop-downs and clicking on the Go button.
* The anonymous user can click on the News tab on the navigation bar to view the top news related to the movie world. This news is rendered from the New York Times API. Clicking on the title of the news story takes the user to the detailed story in the New York Times Website.
* Similarly, clicking on the Trending tab displays the trending topics from the world of entertainment.
* Clicking on the external reviews tab displays the latest reviews posted on the New York Times.
* If the anonymous user wants to either like, bookmark, write a movie review, promote the movie by posting events related to it (in case of an actor), follow another user/actor or like/dislike any movie, he/she can navigate to the Login tab in the navigation bar and login as either Fan/Critic/Actor.
#### One-to-Many relations:
1. A Movie can have many News related to it.
***
### Fan
* Click on _Registration_ tab and register as a fan by entering username and passwords and "Fan" user type. After registering as a Fan, you will be prompted to login with the credentials you used to register. After logging in you will get navigated to the Profile Page of the fan, with cards having different functionalities. 
Initially, you might not see any results when you click on the view button of any card as the user data is empty. In order to view the data, list of favorite movies:
* Click on 'The Movie Network' logo which will bring us to the home page.
* Then navigate to the Discover page from the navigation bar. Favorite and/or bookmark any number of movies. 
* Now navigate back to 'alice's Page' and click on view favorites/bookmarks. The movies will show up.
***
> [USER SEARCHES FOR A LIST OF DOMAIN OBJECTS THAT MATCH A CRITERIA]
* Type a movie title and click on _Search_ button. The page will be loaded with the popular movies with keywords from the entered title.

> [USER RELATED TO A DOMAIN OBJECT]
* Navigate to the Discover Tab to like or bookmark a movie out of the ones out of the ones already loaded or you can search for any movie by title and then like or bookmark that movie.
* When you are inside the _Search Actor_ page, you can follow any actor out of the ones already loaded or you can search for an actor by name and follow him/her.
* Liking or bookmarking a movie adds the movie into the user's Favorite Movies list and Watchlist respectively which can be viewed when navigated to the My Page tab. The movies can be disliked or unwatched from the respective Favorite Movies and Watchlist cards.
#### Many-to-Many relations:
1. A fan can like many movies and a movie can be liked by many fans.
2. A fan can watchlist many movies and a movie can be watchlisted by many fans.
3. A fan can follow many actors or critics and a critic or actor can be followed by many fans.
***
> [USER RELATED TO ANOTHER USER]
* If you have multiple registered users as in your database, you will be able to see all of them, fans, critics and actors alike, in the _Explore_ tab next to the My Page tab and from there on, you can explore their content and follow them too.
***
* You can go to the _My Page_ tab and click on any of the cards to see the above results reflected.
***
> [A USER VIEWS DETAILS OF A PARTICULAR DOMAIN OBJECT LISTED IN THE HOME/SEARCH RESULT]
* Fan can click on the View button of a movie card in Home tab to see that particular movie's summary, its cast, trailer, critic reviews and some recommendations.
***
> [USER VIEWS ALL DOMAIN OBJECTS RELATED TO USER]
* In each of them, you can revert the actions you took eg. you can unfollow another fan, an actor or a critic, or remove a liked or a bookmarked movie, etc.
***
> [A USER VIEWS ALL OTHER USERS RELATED TO THE USER]
* You can also see all the Fans you are following, all the Fans you are followed by and all the Actors and Critics you are following.
***
* Click on _Logout_ tab to continue as another user.

### Actor
* Click on _Registeration_ tab and register as an Actor by entering username and password and "Actor" user type. After logging in as an Actor, you will be navigated to your Actor Page which will show you a card allowing you to manage your events by clicking on the Manage events button.
* Clicking on the Manage events button opens up a submission form below to add details for an event the Actor wants his followers to know about.
* The Actor can enter the Event name, location, date and a description of the event. Clicking on the Create event button submits the form and you can see the submitted event rendered as a card below in the Your Promotional Events section.
***
> [USER VIEWS ALL DOMAIN OBJECTS RELATED TO USER]
* In the Your Promotional Events section the Actor can edit or delete the events he has posted by clicking the edit or delete button respectively.
* Clicking on the edit button re-renders the card as a form which he/she can use to edit the details of the event and click the Update button to update the changes.
***
> [USER SEARCHES FOR A LIST OF DOMAIN OBJECTS THAT MATCH A CRITERIA]
* Actor can also search for movies.
***
* Click on _Logout_ tab to continue as another user.

### Critic
* Click on _Registration_ tab and register as a Critic by entering username and password and "Critic" user type. After Logging in as a Critic, you will be navigated to the Critic Page which will show you a card allowing you to manage your events by clicking on the Manage events button.
***
> [USER VIEWS ALL DOMAIN OBJECTS RELATED TO USER]
* Clicking on the Manage events button opens up the list of reviews written by the critic below.
***
* The Critic can edit or delete the reviews written by him by clicking on the Edit or Delete button.
* Clicking on the Edit button re-renders the card as a form which he/she can use to re-enter a new title or a new review and click the Update button to update the changes or Cancel button to cancel the changes.
***
> [USER SEARCHES FOR A LIST OF DOMAIN OBJECTS THAT MATCH A CRITERIA]
* The critic can also search and view details of any movie by title on the Home or the Discover page.
***
> [USER RELATED TO A DOMAIN OBJECT]
* Once the critic is in the Movie Details page after clicking on the View button of a movie card in the Home Page, he can see the form to submit a review (below the trailer widget) followed by the cards of reviews for that movie posted by him/her or other critics in The Movie Network.
* The Critic can draft his review and click on the Submit button to post it which will be populated in the card deck of reviews below for all the users to see.
#### One-to-Many relations:
1. A Critic can write a review on many movies.
2. A Movie can have many Reviews.
***
* Click on _Logout_ tab to continue as another user.
### Admin
> [AN ADMIN LISTS ALL USERS]
* Now login as Admin user by entering admin username and password already in the database. Once logged in, you will be navigated to the Admin page where you can view, edit or delete information regarding all the users of The Movie Network in the tabular format.
> [ADMIN CREATES A USER]
* At the top of the table the Admin can see a form to enter the details of a user he chooses to add and can click on the Create buttom to add that user into The Movie Network. This will reload the view automatically after submission with the updated view of the user created.
***
> [ADMIN EDITS A PARTICULAR USER]
* The Admin can see the Edit button to the right of every user entry which he can use to edit the information regarding a particular user. Clicking on the Edit button re-renders the user row as a form which can be used to enter the new data and then he/she can click on the Update button on the right to submit the changes. This will reload the view automatically after submission with the updated view of the user edited.
***
> [ADMIN REMOVES A USER]
* The Admin can see the Delete button to the right of every user entry which he can use to delete a particular user. This will delete the user from the database permanently and reload the view automatically.
***
* Additional functionalities for the Admin are that, he/she can view the list of all Movies liked by all the Fans and can Delete in the same fashion as he/she can delete the Users in the All Favourite Movies tab. 
***