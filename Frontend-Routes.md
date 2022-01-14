# User-facing Routes

## `/login`

### Log in page

This page displays a log in form

* `GET /login`
* `POST /login`

## `/signup`

This page displays a signup form.

### Sign up page

* `GET /signup`
* `POST /signup`

## `/`

For logged out users, this page displays a shelf of a number of game guides which link to the game guide, in addition to sign up and login links. 
Logged in users can see a nav bar with links to the homepage, game guides, browse, and signout. The body of the page will display game guides they are currently playing and want to play which link to the game guide page.  

* `GET /`

## `/game-guides`

For logged out users, this page displays the navbar at the top with relevant links and the body displays the available game guides on the website in a table, with links to each of the game guides displayed. 



  