# API Routes

This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## Shelves

* A logged in user may update the status of a game guide they are viewing or add it to a custom shelf using a drop-down menu without causing a refresh/redirect. 
    * `POST /api/status/:id/`
