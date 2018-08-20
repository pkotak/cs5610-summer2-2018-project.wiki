# Project User Role 1: Fan: alice/alice

* Click on Login tab and login as a fan by entering username and password alice/alice.
* After logging in as the Fan, you will get navigated to your Home Page, with cards
having different functionalities. Initially, you might not see any data when you click
on any card as there is no data associated with the fan in the database. In
order to view the data, you will need to populate the user data by interacting with
the application (e.g like movie/add to watchlist).
* Clicking on the 'The Movie Network' icon in the navbar takes you to the home page where
you can search for movies and view upcoming movies in the carousel, popular movies as a grid and a list of now playing movies in the side bar.
* When you search for any movie, the grid will be populated using the search results.
* Clicking the view button on the movie card in the grid, the carousel item, or the link in the now playing list will take you to the Movie details page.
* Here you can view general information about the movie you clicked on. 
* Clicking on the Discover tab on the homepage, you'll be taken to the Discover Movies page where you can sort/filter movies by popularity/revenue and view. 
* Clicking on the heart icon will make you mark it as favorite, Clicking on the watchlist icon on its right will make you to add it to your watchlist.
* Fans can view the favorite movies and watchlist from his/her page. 
* Clicking on the Explore tab to see the list of all the registered users in the
database. Initially, you will see Bob as an actor. You can follow Actor and any
other user shown in the list. You can also click on buttons given to view any promotional events by the Actor.
* Click on Logout tab to continue as another user.

# Project Admin User: admin/admin
* Upon logging in, the admin can navigate to the admin panel from the navigation bar with admin specific pages.
* Admin can see a list of all users. Update and delete them too. This is displayed as a table and each row has edit and delete buttons.
* Admin has access to all the liked movies by any user, additionally the admin can remove any favorited movie by any user. This is available from the navigation bar. All movies are displayed as a list and have a delete button which will remove the movie from a user's favorite list.

# Project Actor User: bob/bob
* The actor like any fan can like and bookmark movies, actor has a special functionality of creating events which he will be performing at. This can be created from the profile page of the actor by clicking manage events. 

# Project Critic User: charlie/charlie
* A critic can post comments about a movie on the movie detail page.
* The critic profile page will display all the comments a critic has posted about any movie till date.

## Cardinalities and Enumerations
#### Many-to-Many Relationship
1. `Fan` to `Movie` (favorites)
2. `Fan` to `Movie` (watchlist)
3. `User` to `User` (fans can follow actors)

#### One-to-Many Relationship
1. `Critic` to `Review`
2. `Movie` to `Review`
3. `Movie` to `News`