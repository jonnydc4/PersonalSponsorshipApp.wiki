# Overview
This section will talk about the higher-level details of our backend. It will explain what /server does, its organization, and how to add to it.
# What it does
The /server directory holds the backend of our web app. It uses node.js and several other dependencies that can be seen in the package.json. In /server, we have our API endpoints/routes, logic for handling requests, and our model for connecting to our PostgreSQL database. 

# Organization and Info
## /src
In keeping with the Single Responsibility Principle(SRP) we have organized our src files to manage separate aspects of the backend.

### server.js
The server.js is what we use to run the backend. The are two key features 1. Uses routes.js for our API endpoints and 2. Uses the build directory for our static frontend build. Currently, everything should be hosted on http://localhost:3000/ when running the app.

### /routes
The routes dir is where we store our backend routes. Routes.js should not handle requests itself but should use functions in our userController.js or other controller files. In the future, we may want to make multiple route files to split up and address specific concerns/areas of our app.

### /controller
The controller dir is where we store the logic that handles the requests received by the routes in routes.js. Functions written here can be specific or reusable. Aim to write reusable and modular functions here. Although each request handler function will be specific, they will often use similar processes that can be made into reusable helper functions.

### /modal
The modal dir is where we will create operations that we want to happen between our controller and querying the database. We will most likely want to explore this more. For now, it is just a middleman between the controller.js and database.js.

### /database
The database dir is where we have our connection to the database and where we store all our query functions.

### /util
This is where we store our most reusable code so that all files can reference it for their operations.

## Package.json
This holds the project's metadata and handles dependency management. Under "dependencies" is where you can see what we are using for our app. Under "devDependencies" are tools that we are using only for development but not production.

## /node_modules
This directory is created when we use the "npm i" command to store all our dependencies. It is where the dependencies' code is stored.

## /build
This directory is created when the client makes its build. This is the static frontend that server.js is using.

## Disclaimer
All of this is subject to change so we want to be as flexible as possible. It is possible that later we will want to separate route, controller, and model files into multiple files (ex. loginController.js, influencerSearchController.js, etc.).

# How to Add
