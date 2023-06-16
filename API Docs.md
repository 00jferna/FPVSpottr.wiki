## AUTHENTICATION/AUTHORIZATION

### All endpoints that require authentication

All endpoints that require a current user to be logged in.

- Request: endpoints that require authentication
- Error Response: Require authentication

  - Status Code: 401
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Authentication required",
      "statusCode": 401
    }
    ```

### All endpoints that require proper authorization

All endpoints that require authentication and the current user does not have the
correct role(s) or permission(s).

- Request: endpoints that require proper authorization
- Error Response: Require proper authorization

  - Status Code: 403
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Forbidden",
      "statusCode": 403
    }
    ```

---

## USER (_/api/session_)

### Get the Current User

Returns the information about the current user that is logged in.

- Require Authentication: true
- Request

  - Method: GET
  - URL: /api/session
  - Body: none

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "user": {
        "id": 1,
        "username": "pilot",
        "callsign": "coolbeanns"
      }
    }
    ```

### Log In a User

Logs in a current user with valid credentials and returns the current user's
information.

- Require Authentication: false
- Request

  - Method: POST
  - URL: /api/session
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "username": "pilot",
      "password": "secret password"
    }
    ```

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "user": {
        "id": 1,
        "username": "pilot",
        "callsign": "coolbeanns"
      }
    }
    ```

- Error Response: Invalid credentials

  - Status Code: 401
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Invalid credentials",
      "statusCode": 401
    }
    ```

- Error response: Body validation errors

  - Status Code: 400
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Validation error",
      "statusCode": 400,
      "errors": {
        "username": "Username is required",
        "password": "Password is required"
      }
    }
    ```

### Sign Up a User

Creates a new user, logs them in as the current user, and returns the current
user's information.

- Require Authentication: false
- Request

  - Method: POST
  - URL: /api/users
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "id": 1,
      "username": "pilot",
      "callsign": "coolbeanns",
      "email": "noone@somewhere.com"
    }
    ```

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "id": 1,
      "username": "pilot",
      "callsign": "coolbeanns",
      "token": ""
    }
    ```

- Error response: User already exists with the specified username

  - Status Code: 403
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "User already exists",
      "statusCode": 403,
      "errors": {
        "username": "User with that username already exists",
        "email": "User with that email already exists"
      }
    }
    ```

- Error response: Body validation errors

  - Status Code: 400
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Validation error",
      "statusCode": 400,
      "errors": {
        "email": "Invalid email",
        "username": "Username is required",
        "callsign": "Callsign is required"
      }
    }
    ```

    ***

---

## Spots (_/api/spots_)

### Get all Spots
### Get a Spot by Spot ID
### Create a new Spot
### Update a Spot by Spot ID
### Delete a Spot by Spot ID

---

## Reviews (_/api/reviews_)

### Get Reviews by Spot ID
### Get Review by Review ID
### Create a new Review
### Update a Review by Review ID
### Delete a Review by Review ID

---

## Favorites (_/api/favorites_)

### Get all Favorites
### Get Favorites by User ID
### Get Favorite by Favorite ID
### Create a new Favorite
### Update a Favorite by Favorite ID
### Delete a Favorite by Favorite ID

---

## Groups (_/api/groups_)

### Get all Groups
### Get Groups by User ID
### Get Group by Group ID
### Create a new Group
### Update a Group by Group ID
### Delete a Group by Group ID

---

## Images (_/api/images_)

### Get all Images

### Get Images by User ID
### Get Images by Spot ID
### Get Images by Group ID

### Create a new Image
### Update a Image by Image ID
### Delete a Image by Image ID

---

## Videos (_/api/videos_)

### Get all Videos

### Get Videos by User ID
### Get Videos by Spot ID
### Get Videos by Group ID

### Create a new Video
### Update a Video by Video ID
### Delete a Video by Video ID