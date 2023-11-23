# Overview

## Responsibilities
The database.js handles all queries made to our database. 

## Strategy
We are using Postgres for our database so we use the npm library 'pg'. We have decided to use pools so we can manage multiple database connections at once.

## Organization
The functions are divided into sections based on which table they perform operations on. (Helper Functions at the top with no section ex. query)
The sections are:
* User
* Job
* Job Map
* Company
* Influencer
* Notification

## How to Add
1. Make sure to follow the organizational pattern above.
2. Follow the general internal pattern of the other functions.
3. Use the helper function 'query' in your new function to perform the actual query. (Unless absolutely necessary.)
4. If something needs changing, please mention the issue in a team meeting and in the meantime add a new helper function to solve your problem.

# Function Documentation
## Helper
### query()

## User

## Job

## Job Map

## Company

## Influencer

## Notification


