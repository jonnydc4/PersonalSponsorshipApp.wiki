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
## Helper Functions
### Function Name: `query`

#### Description
Creates a connection to the database and performs a query.

#### Parameters
- `text` (`string`): The SQL query string to be executed. This should be a valid SQL command.
- `params` (`Array`, `optional`): An array of parameters to be passed with the SQL query. These parameters are used for parameterized queries to prevent SQL injection. This parameter is optional; if not provided, the query will be executed without parameters.

#### Returns
- `Object`: Returns the result of the SQL query execution. The structure of this object will depend on the query and the structure of the data in the database. Typically, it contains a rows property that holds the result set in an array format.

#### Raises
- `Error`: This function will throw an error if there's an issue connecting to the database, executing the query, or releasing the connection back to the pool. The error will contain details about what went wrong.

#### Examples
1. Without any params
```
const getJobTable = async () => {
    const queryText = 'SELECT * FROM jobs';
    return await query(queryText, [])
}
```
2. With Params
```
const getJobsByCompanyId = async (companyId) => {
    const queryText = 'SELECT * FROM jobs WHERE company_id = $1'
    return await query(queryText, [companyId]);
}
```

## User

### Function Name: `findUserByEmail`

#### Description
The `findUserByEmail` function asynchronously searches for a user in a PostgreSQL database by their email address. It utilizes a pre-defined query to retrieve the user's information from the `users` table. If a user with the specified email exists, their data is returned; otherwise, `undefined` is returned, indicating no matching user was found.

#### Parameters
- `email` (`String`): The email address of the user to search for. This should be a valid email address corresponding to a user in the `users` table.

#### Returns
- `Object` or `undefined`: If a user with the provided email address exists, an object containing the user's data is returned. If no user is found, the function returns `undefined`.

#### Raises
- There are no specific exceptions raised by this function itself, but it relies on the `query` function, which may throw an error if there's an issue with the database connection or query execution.

#### Examples
Using the `findUserByEmail` function to find a user by email:

```javascript

```

### Function Name: `updateUserPassword`

#### Description
The `updateUserPassword` function is designed to update the password of an existing user in a PostgreSQL database, identified by their email address. It performs this operation asynchronously, using a pre-defined SQL update query. The function assumes that a user matching the provided email exists in the `users` table.

#### Parameters
- `email` (`String`): The email address of the user whose password needs to be updated. This should correspond to an existing user in the database.
- `newPassword` (`String`): The new password that will replace the user's current password. This should adhere to any password policies or security standards in place.

#### Returns
- This function does not explicitly return a value. It performs the update operation and completes without returning any data.

#### Raises
- The function itself does not include explicit error handling. However, errors may be thrown by the underlying `query` function used for database interaction, particularly if there are issues with the database connection, query execution, or if the email does not match any user in the database.

#### Examples
Updating a user's password:

```javascript

```

## Job

## Job Map

## Company

## Influencer

## Notification


