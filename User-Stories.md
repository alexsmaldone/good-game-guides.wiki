## Users
### Sign Up
* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
    * When I'm on the `/signup` page:
        * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
        * I would like the website to log me in upon successful completion of the sign-up form.
            * So that I can seamlessly access the site's functionality
    * When I enter invalid data on the sign-up form:
        * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
        * So that I can try again without needing to refill forms I entered valid data into.

### Log in
* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
    * When I'm on the `/login` page:
        * I would like to be able to enter my email and password on a clearly laid out form.
        * I would like the website to log me in upon successful completion of the log-in form.
            * So that I can seamlessly access the site's functionality
    * When I enter invalid data on the log-in form:
        * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
            * So that I can try again without needing to refill forms I entered valid data into.

### Demo User
* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
    * When I'm on either the `/signup` or `/login` pages:
        * I can click on a Demo User button to log me in and allow me access as a normal user.
            * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out
* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
    * While on any page of the site:
        * I can log out of my account and be redirected to a page displaying log out confirmation and links to the Home page or to Sign in again.
            * So that I can easily log out to keep my information secure.

## Game Guides
* As a logged in user, I want to be able to view the game guides.
    * When I'm on the `/game-guides/:id` page:
        * I can update the play status of the game guides on their shelves.
            * So that I can organize and keep track of the guides for future reference.

## Shelves
### Viewing Shelves
* As a logged in user I want to be able to view guides on their specified shelves.
    * When I'm on the `/shelves/:id` page:
        * I can view the games I've placed into said shelf.
            * So that I can easily find guides I'm looking for.

### Creating Custom Shelves
* As a logged in user I want to be able to create custom shelves.
    * When I'm on the `/shelves` page:
        * I can click "Add shelf" to create a custom shelf.
            * So that I can organize guides in my preferred way.

### Updating Custom Shelves
* As a logged in user I want to be able to edit my shelf names.
    * When I'm on the `/shelves` page:
        * I can click "Edit" to change the name of the shelf.
            * So that I can organize guides in my preferred way.

### Removing Guides from Shelves
* As a logged in user I want to be able to remove guides from shelves.
    * When I'm on the `/shelves/:id` page:
        * I can select the button to remove the guide from the shelf.
            * So that I no longer have to view that guide.

### Deleting Custom Shelves
* As a logged in user I want to be able to remove shelves.
    * When I'm on the `shelves/edit` page:
        * I can select the button to remove the shelf from my list of shelves.
            * So that I no longer view that shelf.

## Reviews