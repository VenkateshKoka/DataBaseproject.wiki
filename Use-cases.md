Welcome to the DataBaseproject wiki!

The following are the descriptions to test the various use cases of the project.

1. USE CASE - Instructions to test a user related to another user: a user follows a critic.
  On profile page of every user, clicking "find users" button, enables list of users on the website, except the current  logged-in user(he can't follow/unfollow himself). Clicking on the user name link, redirects to a new page, where the logged-in user can follow or unfollow the other user. On following the another user, the current user can view the username, last name, email-id etc such details of other user.

2. USE CASE - Instructions to test a user searches for list of domain objects that match a criteria, search for movies with a title.
 On the home page, Which can be navigated by clicking on the "TV-DB" name on the top left to the page, in the navigation bar.  Now  the user can enter a movie name into search bar and can obtain the movie results details displayed by OMDB api. 

3. USE CASE - Instructions to test a user views details of a particular domain object listed in the search results, clicking on a particular movie displays more details of the movie.
 After Searching by a movie name, the results are displayed. On clicking any particular movie, opens up a new page with a detailed description of that particular movie.

4. USE CASE - Instructions to test a user views all domain objects related to the user: a critic sees all their movie reviews listed in their profile page.
 On the profile page of the critic, clicking the button "my reviews" takes the user to a page displaying all the movie reviews he created.

5. USE CASE - Instructions to test a user views all other users related to the user : user sees all other users they are following and sees users that are following them.
  On the profile page of every user, under two headings, "follows" and "followed by", information regarding the users who are followed by the current user and the users who follows the current user, is displayed respectively.

6. USE CASE - Instructions to test a user related to a domain object: a user bookmarks their favorite Movie.
   On  the detailed movie description page, the button "add movie to favorites" saves the movie to the list of favorite movies for the current user. These favorite movies can be seen in profile page, by clicking "Liked Movies".

7. USE CASE - Instructions to test a domain object related to another domain object : A comment object belonging to a movie. No restrictions on the number of comments for a particular movie.
  On the detailed movie description, there is option at the bottom of the page, enabling the user to comment on a particular movie. This comment object is then integrated to the movie object and whenever the movie is retrieved again, the comments are also displayed.

8. USE CASE - Instructions to test an admin creates a user
On the profile page of admin, travel to admin page by clicking the "Admin" on the top right section of page. Now the Admin page has "Users" displayed as a clickable link. Clicking the link, takes the admin, where CRUD operations on the user are made. Fills the details like username, password etc and click the "create" link below. This creates a new user. Default role is "USER".

9. USE CASE - Instructions to test an admin lists all users.
On the profile page of admin, travel to admin page by clicking the "Admin" on the top right section of page. Now the Admin page has "Users" displayed as a clickable link. Clicking the link, takes the admin, where all the users are displayed in the below part of page.

10. USE CASE - Instructions to test an admin edits/updates a particular user.
On the profile page of admin, travel to admin page by clicking the "Admin" on the top right section of page. Now the Admin page has "Users" displayed as a clickable link. Clicking the link, takes the admin, where CRUD operations on the user are made. Click the edit image displayed for each user and now fields above are populated with the user details. Now any changes to the user object can be made and now, clicking the "Update" button makes the user object to update it's  values.

11. USE CASE - Instructions to test an admin removes a user.
    On the profile page of admin, travel to admin page by clicking the "Admin" on the top right section of page. Now the Admin page has "Users" displayed as a clickable link. Clicking the link, takes the admin, where CRUD operations on the user are made. Click the remove image(cross) displayed for each user deletes the user.
