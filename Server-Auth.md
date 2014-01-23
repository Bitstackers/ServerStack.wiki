The authentication service handles login for the users and hands out token based on identity/user mappings set in the database.

# Create a new token

`POST /token/create`
With the object body: `{ type : (oauth2 | plain | kerberos), returnURL : URL, [credentials] }` will create a new token using either by pass-through of supplied credentials to a backend, or by redirecting them non-headless to an OAuth provider.

## Success

The token will be returned via the `setToken` parameter to the **returnURL**.

### Example response.

HTTP status: **307 Redirect returnURL?setToken=<new token>**

## Failure - There is an error in the request body

### Example response.

HTTP status: **401 Bad request**

```json
{
   "status"      : "bad request",
   "description" : "Invalid, missing or malformed parameters"
 }
```

## Failure - The backend did not validate the user.

### Example response

HTTP Status: **403 Forbidden**

```json
{
   "status"      : "forbidden",
   "description" : "Authentication failed."
 }
```

# Retrieving the user associated with a token

`GET /token/<token>`

## Success

The user object associated with the token is returned in the body of the response.

### Example response.

HTTP status: **200 OK**

```json
{}
```

## Failure - no user is associated with the token.

An empty object is returned, along with a "not found" status.

### Example response.

HTTP status: **404 Not found**

```json
{}
```

# Validate the existence of a user

`GET /token/<token>/validate`

This method is a shorter/faster version of the `GET /token/<token>` method that does not require database interaction.

## Success

An empty object is returned along with a success status.

### Example response.

HTTP status: **200 OK**

```json
{}
```
## Failure - no user is associated with the token.

An empty object is returned, along with a "not found" status.

### Example response.

HTTP status: **404 Not found**

```json
{}
```

# Invalidate a token

`GET /token/<token>/invalidate`

## Success

An empty object is returned along with a success status.

### Example response.

HTTP status: **200 OK**

```json
{}
```
## Failure - no user is associated with the token.

An empty object is returned, along with a "not found" status.

### Example response.

HTTP status: **404 Not found**

```json
{}
```
