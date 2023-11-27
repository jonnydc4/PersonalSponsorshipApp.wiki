# Overview

## Responsibilities
The model.js is the middleman between a controller and the database. It can handle errors for failed queries and process data for successful ones.

## Strategy
The model.js is used in every controller and allows access to database operations. Its functions use database.js functions to make queries and return the results so that it can process the data that can then be used by the controllers.

## Organization
The functions are divided into sections based on what type of database operation they perform.
The sections are:
* Create
* Read
* Update
* Delete


## How to Add
1. Make sure to follow the organizational pattern above.
2. Follow the general internal pattern of the other functions.
3. If something serious needs changing, please mention the issue in a team meeting and in the meantime add a new helper function to solve your problem.
