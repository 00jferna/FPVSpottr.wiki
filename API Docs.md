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

## USER (_/api/auth & /api/users_ )

### Get the Current User

Returns the information about the current user that is logged in.

- Require Authentication: true
- Request

  - Method: GET
  - URL: /api/auth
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
        "callsign": "coolbeanns",
        "profile_img": "photo.com"
      }
    }
    ```

### Log In a User

Logs in a current user with valid credentials and returns the current user's
information.

- Require Authentication: true
- Request

  - Method: POST
  - URL: /api/auth/login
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
        "callsign": "coolbeanns",
        "profile_img": "photo.com"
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

### Log Out a User

Logs out the current user.

- Require Authentication: false
- Request

  - Method: GET
  - URL: /api/auth/logout
  - Body: none

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "User logged out"
    }
    ```

### Sign Up a User

Creates a new user, logs them in as the current user, and returns the current
user's information.

- Require Authentication: false
- Request

  - Method: POST
  - URL: /api/auth/signup
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "username": "pilot",
      "callsign": "coolbeanns",
      "email": "noone@somewhere.com",
      "password": "password"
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

---

## Spots (_/api/spots_)

### Get all Spots

Returns all Spots

- Require Authentication: false
- Request
  - Method: GET
  - URL: /api/spots
  - Body: none
- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "Spots": [
        {
          "id": 1,
          "name": "race field",
          "desc": "a nice field",
          "lat": 00.000,
          "long":00.000,
          "address":,
          "type":"race",
          "owner":1,
          "status":"active",
          "preview_img":{
            {1:{
                "id":1,
                "url":"photo.com"
              }
            }
          }
          },
          {
            "id": 2,
            "name": "local park",
            "desc": "a quiet park",
            "lat": 00.000,
            "long":00.000,
            "address":,
            "type":"park",
            "owner":1,
            "status":"active",
            "preview_img":{
              {3:{
                  "id":3,
                  "url":"photo.com"
                }
              }
            }
        }
      ]
    }
    ```

### Get Spots by User ID

Returns all spots specified by User ID

- Require Authentication: false
- Request
  - Method: GET
  - URL: /api/spots/user/:id
  - Body: none
- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "UserSpots": {
        {1:{
          "id": 1,
          "name": "race field",
          "desc": "a nice field",
          "lat": 00.000,
          "long":00.000,
          "address":,
          "type":"race",
          "owner":1,
          "status":"active",
          "preview_img":{
            {1:{
              "id":1,
              "url":"photo.com"
              }
            }
          }
          },
          2:{
            "id": 2,
            "name": "local park",
            "desc": "a quiet park",
            "lat": 00.000,
            "long":00.000,
            "address":,
            "type":"park",
            "owner":1,
            "status":"active",
            "preview_img":{
              {3:{
                "id":3,
                "url":"photo.com"
                }
              }
            }
          }
        }
      }
    }
    ```

- Error response: Couldn't find a User with the specified id
  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:
    ```json
    {
      "message": "User couldn't be found",
      "statusCode": 404
    }
    ```

### Get a Spot by Spot ID

Returns the details of a Spot by specified Spot ID

- Require Authentication: false
- Request
  - Method: GET
  - URL: /api/spots/:id
  - Body: none
- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "id": 1,
      "name": "race field",
      "desc": "a nice field",
      "lat": 00.000,
      "long":00.000,
      "address":,
      "type":"race",
      "owner":1,
      "status":"active",
      "preview_img":{
        {1:{
            "id":1,
            "url":"photo.com"
          }
        }
      },
      "SpotImages":{
        {1:{
            "id":1,
            "url":"photo.com"
          },
          2:{
            "id":2,
            "url":"photo.com"
          }
        }
      },
    }
    ```

- Error response: Couldn't find a Spot with the specified id
  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:
    ```json
    {
      "message": "Spot couldn't be found",
      "statusCode": 404
    }
    ```

### Create a new Spot

Creates and returns new Spot

- Require Authentication: true
- Request

  - Method: POST
  - URL: /api/spots/create
  - Headers:
    - Content-Type: application/json
  - Body:

  ```json
    {
      "name": "race field",
      "desc": "a nice field",
      "lat": 00.000,
      "long":00.000,
      "address":,
      "type":"race",
      "owner":1,
      "status":"active",
      "preview_img":"photo.com"
    }

  ```

- Successful Response

  - Status Code: 201
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "id": 1,
      "name": "race field",
      "desc": "a nice field",
      "lat": 00.000,
      "long":00.000,
      "address":,
      "type":"race",
      "owner":1,
      "status":"active",
      "preview_img":{
        {1:{
          "id":1,
          "url":"photo.com"
          }
        }
      },
      "SpotImages":{
        {1:{
          "id":1,
          "url":"photo.com"
          }
        }
      }
    }
    ```

- Error response: Body validation error
  - Status Code: 400
  - Headers:
    - Content-Type: application/json
  - Body:
    ```json
    {
      "message": "Validation Error",
      "statusCode": 400,
      "errors": {}
    }
    ```

### Update a Spot by Spot ID

Updates the details of a Spot by specified Spot ID

- Require Authentication: true
- Require Authorization: true
- Request

  - Method: PUT
  - URL: /api/spots/:id
  - Headers:
    - Content-Type: application/json
  - Body:

  ```json
    {
      "name": "race field",
      "desc": "a nice field",
      "lat": 00.000,
      "long":00.000,
      "address":,
      "type":"race",
      "owner":1,
      "status":"active",
      "preview_img":"photo.com"
    }

  ```

- Successful Response

  - Status Code: 201
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "id": 1,
      "name": "race field",
      "desc": "a nice field",
      "lat": 00.000,
      "long":00.000,
      "address":,
      "type":"race",
      "owner":1,
      "status":"active",
      "preview_img":{
        {1:{
            "id":1,
            "url":"photo.com"
            }
        }
      },
      "SpotImages":{
        {1:{
          "id":1,
          "url":"photo.com"
          }
        }
      }
    }
    ```

- Error response: Couldn't find a Spot with the specified id

  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:
    ```json
    {
      "message": "Spot couldn't be found",
      "statusCode": 404
    }
    ```

- Error response: Body validation error
  - Status Code: 400
  - Headers:
    - Content-Type: application/json
  - Body:
    ```json
    {
      "message": "Validation Error",
      "statusCode": 400,
      "errors": {}
    }
    ```

### Delete a Spot by Spot ID

Delete a Spot by specified Spot ID

- Require Authentication: true
- Require Authorization: true
- Request

  - Method: DELETE
  - URL: /api/spots/:id
  - Headers:
    - Content-Type: application/json
  - Body: none

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "id": 1,
      "message": "Successfully deleted",
      "statusCode": 200
    }
    ```

- Error response: Couldn't find a Spot with the specified id
  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:
    ```json
    {
      "message": "Spot couldn't be found",
      "statusCode": 404
    }
    ```

---

## Reviews (_/api/reviews_)

### Get Reviews by Spot ID

Returns all reviews specified by Spot ID

- Require Authentication: false
- Request
  - Method: GET
  - URL: /api/reviews/spot/:id
  - Body: none
- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "SpotReviews": {
        {1:{
            "id": 1,
            "reviewer": 1,
            "spot_id": 1,
            "review": "Nice field"
          },
          2:{
            "id": 2,
            "reviewer": 1,
            "spot_id": 1,
            "review": "A quiet place to fly"
          }
        }
      }
    }
    ```

- Error response: Couldn't find a Spot with the specified id
  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:
    ```json
    {
      "message": "Spot couldn't be found",
      "statusCode": 404
    }
    ```

### Get a Review by Review ID

Returns the details of a Review by specified Review ID

- Require Authentication: false
- Request
  - Method: GET
  - URL: /api/reviews/:id
  - Body: none
- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "id": 1,
      "reviewer": 1,
      "spot_id": 1,
      "review": "Nice field"
    }
    ```

- Error response: Couldn't find a Review with the specified id
  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:
    ```json
    {
      "message": "Review couldn't be found",
      "statusCode": 404
    }
    ```

### Create a new Review

Creates and returns new Review

- Require Authentication: true
- Request

  - Method: POST
  - URL: /api/reviews/create
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "reviewer": 1,
      "spot_id": 1,
      "review": "Nice field"
    }
    ```

- Successful Response

  - Status Code: 201
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "id": 1,
      "reviewer": 1,
      "spot_id": 1,
      "review": "Nice field"
    }
    ```

- Error response: Body validation error
  - Status Code: 400
  - Headers:
    - Content-Type: application/json
  - Body:
    ```json
    {
      "message": "Validation Error",
      "statusCode": 400,
      "errors": {}
    }
    ```

### Update a Review by Review ID

Updates the details of a Review by specified Review ID

- Require Authentication: true
- Require Authorization: true
- Request

  - Method: PUT
  - URL: /api/reviews/:id
  - Headers:
    - Content-Type: application/json
  - Body:

  ```json
  {
    "reviewer": 1,
    "spot_id": 1,
    "review": "Nice field"
  }
  ```

- Successful Response

  - Status Code: 201
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "id": 1,
      "reviewer": 1,
      "spot_id": 1,
      "review": "Nice field"
    }
    ```

- Error response: Couldn't find a Review with the specified id

  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:
    ```json
    {
      "message": "Review couldn't be found",
      "statusCode": 404
    }
    ```

- Error response: Body validation error
  - Status Code: 400
  - Headers:
    - Content-Type: application/json
  - Body:
    ```json
    {
      "message": "Validation Error",
      "statusCode": 400,
      "errors": {}
    }
    ```

### Delete a Review by Review ID

Delete a Review by specified Review ID

- Require Authentication: true
- Require Authorization: true
- Request

  - Method: DELETE
  - URL: /api/reviews/:id
  - Headers:
    - Content-Type: application/json
  - Body: none

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "id": 1,
      "message": "Successfully deleted",
      "statusCode": 200
    }
    ```

- Error response: Couldn't find a Review with the specified id
  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:
    ```json
    {
      "message": "Review couldn't be found",
      "statusCode": 404
    }
    ```

---

## Favorites (_/api/favorites_)

### Get all Favorites

Returns all public Favorites

- Require Authentication: false
- Request
  - Method: GET
  - URL: /api/favorites
  - Body: none
- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "Favorites": {
        {1:{
          "id": 1,
          "name": "Fav fields",
          "desc": "A list of my best fields",
          "visibility":true,
          "owner":{
            "id": 1,
            "username": "pilot",
            "callsign": "coolbeanns",
            "profile_img": "photo.com"
            },
          "Spots":{
            {1:{
                  "id": 1,
                  "name": "race field",
                  "desc": "a nice field",
                  "preview_img":{
                      {1:{
                          "id":1,
                          "url":"photo.com"
                          }
                      }
                  }
                },
              2:{
                  "id": 2,
                  "name": "local park",
                  "desc": "a quiet park",
                  "preview_img":{
                      {3:{
                          "id":3,
                          "url":"photo.com"
                          }
                      }
                  }
                }
              }
            }
          },
        2:{
          "id": 2,
          "name": "Fav parks",
          "desc": "My favorite local parks",
          "visibility":true,
          "owner":{
            "id": 1,
            "username": "pilot",
            "callsign": "coolbeanns",
            "profile_img": "photo.com"
          },
          "Spots":{
            {1:{
                  "id": 1,
                  "name": "race field",
                  "desc": "a nice field",
                  "preview_img":{
                      {1:{
                          "id":1,
                          "url":"photo.com"
                          }
                      }
                  }
                },
              2:{
                  "id": 2,
                  "name": "local park",
                  "desc": "a quiet park",
                  "preview_img":{
                      {3:{
                          "id":3,
                          "url":"photo.com"
                          }
                      }
                  }
                }
              }
            }
          }
        }
      }
    }
    ```

### Get Favorites by User ID

Returns all public Favorites specified by User ID

- Require Authentication: false
- Request
  - Method: GET
  - URL: /api/favorites/user/:id
  - Body: none
- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "UserFavorites": {
        {1:{
          "id": 1,
          "name": "Fav fields",
          "desc": "A list of my best fields",
          "visibility":true,
          "owner":{
            "id": 1,
            "username": "pilot",
            "callsign": "coolbeanns",
            "profile_img": "photo.com"
            },
          "Spots":{
            {1:{
                  "id": 1,
                  "name": "race field",
                  "desc": "a nice field",
                  "preview_img":{
                      {1:{
                          "id":1,
                          "url":"photo.com"
                          }
                      }
                  }
                },
              2:{
                  "id": 2,
                  "name": "local park",
                  "desc": "a quiet park",
                  "preview_img":{
                      {3:{
                          "id":3,
                          "url":"photo.com"
                          }
                      }
                  }
                }
              }
            }
          }
        }
      }
    }
    ```

- Error response: Couldn't find a User with the specified id
  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:
    ```json
    {
      "message": "User couldn't be found",
      "statusCode": 404
    }
    ```

### Get a Favorite by Favorite ID

Returns the details of a public Favorite by specified Favorite ID

- Require Authentication: false
- Request
  - Method: GET
  - URL: /api/favorites/:id
  - Body: none
- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "id": 1,
      "name": "Fav fields",
      "desc": "A list of my best fields",
      "visibility":true,
      "owner":{
        "id": 1,
        "username": "pilot",
        "callsign": "coolbeanns",
        "profile_img": "photo.com"
        },
      "Spots":{
        {1:{
              "id": 1,
              "name": "race field",
              "desc": "a nice field",
              "preview_img":{
                  {1:{
                      "id":1,
                      "url":"photo.com"
                      }
                  }
              }
            },
          2:{
              "id": 2,
              "name": "local park",
              "desc": "a quiet park",
              "preview_img":{
                  {3:{
                      "id":3,
                      "url":"photo.com"
                      }
                  }
              }
            }
          }
        }
      }
    ```

- Error response: Couldn't find a Favorite with the specified id
  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:
    ```json
    {
      "message": "Favorites couldn't be found",
      "statusCode": 404
    }
    ```

### Create a new Favorite

Creates and returns new Favorite

- Require Authentication: true
- Request

  - Method: POST
  - URL: /api/favorites/create
  - Headers:
    - Content-Type: application/json
  - Body:

  ```json
  {
    "name": "Fav fields",
    "desc": "A list of my best fields",
    "visibility": true
  }
  ```

- Successful Response

  - Status Code: 201
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "id": 1,
      "name": "Fav fields",
      "desc": "A list of my best fields",
      "visibility": true
    }
    ```

- Error response: Body validation error
  - Status Code: 400
  - Headers:
    - Content-Type: application/json
  - Body:
    ```json
    {
      "message": "Validation Error",
      "statusCode": 400,
      "errors": {}
    }
    ```

### Update a Favorite by Favorite ID

Updates the details of a Favorite by specified Favorite ID

- Require Authentication: true
- Require Authorization: true
- Request

  - Method: PUT
  - URL: /api/favorites/:id
  - Headers:
    - Content-Type: application/json
  - Body:

  ```json
  {
    "name": "Fav fields",
    "desc": "A list of my best fields",
    "visibility": true
  }
  ```

- Successful Response

  - Status Code: 201
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "id": 1,
      "name": "Fav fields",
      "desc": "A list of my best fields",
      "visibility": true
    }
    ```

- Error response: Couldn't find a Favorite with the specified id

  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:
    ```json
    {
      "message": "Favorites couldn't be found",
      "statusCode": 404
    }
    ```

- Error response: Body validation error
  - Status Code: 400
  - Headers:
    - Content-Type: application/json
  - Body:
    ```json
    {
      "message": "Validation Error",
      "statusCode": 400,
      "errors": {}
    }
    ```

### Add a Spot to a Favorite

Adds a Spot to a Favorite and returns the Favorite

- Require Authentication: true
- Request

  - Method: POST
  - URL: /api/favorites/:id/add/:id
  - Headers:
    - Content-Type: application/json
  - Body: none

- Successful Response

  - Status Code: 201
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "id": 1,
      "name": "Fav fields",
      "desc": "A list of my best fields",
      "visibility": true
    }
    ```

- Error response: Body validation error
  - Status Code: 400
  - Headers:
    - Content-Type: application/json
  - Body:
    ```json
    {
      "message": "Validation Error",
      "statusCode": 400,
      "errors": {}
    }
    ```

### Delete a Favorite by Favorite ID

Delete a Favorite by specified Favorite ID

- Require Authentication: true
- Require Authorization: true
- Request

  - Method: DELETE
  - URL: /api/favorites/:id
  - Headers:
    - Content-Type: application/json
  - Body: none

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "id": 1,
      "message": "Successfully deleted",
      "statusCode": 200
    }
    ```

- Error response: Couldn't find a Favorite with the specified id
  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:
    ```json
    {
      "message": "Favorites couldn't be found",
      "statusCode": 404
    }
    ```

### Delete a Spot from a Favorite

Delete a Spot from a Favorite by specified Favorite ID

- Require Authentication: true
- Require Authorization: true
- Request

  - Method: DELETE
  - URL: /api/favorites/spot/:id
  - Headers:
    - Content-Type: application/json
  - Body: none

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "id": 1,
      "message": "Successfully deleted",
      "statusCode": 200
    }
    ```

- Error response: Couldn't find a Favorite with the specified id
  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:
    ```json
    {
      "message": "Spot/Favorite Combination couldn't be found",
      "statusCode": 404
    }
    ```

---

## Groups (_/api/groups_)

### Get all Groups

Returns all public Groups

- Require Authentication: false
- Request
  - Method: GET
  - URL: /api/groups
  - Body: none
- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "Groups": {
        {1:{
          "id": 1,
          "name": "Racers",
          "desc": "a group of racers",
          "visibility": true,
          "type":"race",
          "owner":1,
          "preview_img":{
            {1:{
                "id":1,
                "url":"photo.com"
              }
            }
          }
          },
          2:{
            "id": 2,
            "name": "Freestylers",
            "desc": "a group of freestyle pilots",
            "visibility": true,
            "type":"freestyle",
            "owner":1,
            "preview_img":{
              {3:{
                  "id":3,
                  "url":"photo.com"
                }
              }
            }
          }
        }
      }
    }
    ```

### Get Groups by User ID

Returns all Groups specified by User ID

- Require Authentication: false
- Request
  - Method: GET
  - URL: /api/groups/user/:id
  - Body: none
- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "UserSpots": {
        {1:{
          "id": 1,
          "name": "Racers",
          "desc": "a group of racers",
          "visibility": true,
          "type":"race",
          "owner":1,
          "preview_img":{
            {1:{
                "id":1,
                "url":"photo.com"
              }
            }
          }
          },
          2:{
            "id": 2,
            "name": "Freestylers",
            "desc": "a group of freestyle pilots",
            "visibility": true,
            "type":"freestyle",
            "owner":1,
            "preview_img":{
              {3:{
                  "id":3,
                  "url":"photo.com"
                }
              }
            }
          }
        }
      }
    }
    ```

- Error response: Couldn't find a User with the specified id
  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:
    ```json
    {
      "message": "User couldn't be found",
      "statusCode": 404
    }
    ```

### Get a Group by Group ID

Returns the details of a Group by specified Group ID

- Require Authentication: false
- Request
  - Method: GET
  - URL: /api/groups/:id
  - Body: none
- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "id": 1,
      "name": "Racers",
      "desc": "a group of racers",
      "visibility": true,
      "type":"race",
      "owner":1,
      "preview_img":{
        {1:{
            "id":1,
            "url":"photo.com"
          }
        }
      }
    }
    ```

- Error response: Couldn't find a Group with the specified id
  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:
    ```json
    {
      "message": "Group couldn't be found",
      "statusCode": 404
    }
    ```

### Create a new Group

Creates and returns new Group

- Require Authentication: true
- Request

  - Method: POST
  - URL: /api/groups/create
  - Headers:
    - Content-Type: application/json
  - Body:

  ```json
  {
    "name": "Racers",
    "desc": "a group of racers",
    "visibility": true,
    "type": "race",
    "owner": 1,
    "preview_img": "photo.com"
  }
  ```

- Successful Response

  - Status Code: 201
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "id": 1,
      "name": "Racers",
      "desc": "a group of racers",
      "visibility": true,
      "type":"race",
      "owner":1,
      "preview_img":{
        {1:{
            "id":1,
            "url":"photo.com"
          }
        }
      }
    }
    ```

- Error response: Body validation error
  - Status Code: 400
  - Headers:
    - Content-Type: application/json
  - Body:
    ```json
    {
      "message": "Validation Error",
      "statusCode": 400,
      "errors": {}
    }
    ```

### Update a Group by Group ID

Updates the details of a Group by specified Group ID

- Require Authentication: true
- Require Authorization: true
- Request

  - Method: PUT
  - URL: /api/groups/:id
  - Headers:
    - Content-Type: application/json
  - Body:

  ```json
  {
    "name": "Racers",
    "desc": "a group of racers",
    "visibility": true,
    "type": "race",
    "owner": 1,
    "preview_img": "photo.com"
  }
  ```

- Successful Response

  - Status Code: 201
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "id": 1,
      "name": "Racers",
      "desc": "a group of racers",
      "visibility": true,
      "type":"race",
      "owner":1,
      "preview_img":{
        {1:{
            "id":1,
            "url":"photo.com"
          }
        }
      }
    }
    ```

- Error response: Couldn't find a Group with the specified id

  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:
    ```json
    {
      "message": "Group couldn't be found",
      "statusCode": 404
    }
    ```

- Error response: Body validation error
  - Status Code: 400
  - Headers:
    - Content-Type: application/json
  - Body:
    ```json
    {
      "message": "Validation Error",
      "statusCode": 400,
      "errors": {}
    }
    ```

### Delete a Group by Group ID

Delete a Group by specified Group ID

- Require Authentication: true
- Require Authorization: true
- Request

  - Method: DELETE
  - URL: /api/groups/:id
  - Headers:
    - Content-Type: application/json
  - Body: none

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "id": 1,
      "message": "Successfully deleted",
      "statusCode": 200
    }
    ```

- Error response: Couldn't find a Group with the specified id
  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:
    ```json
    {
      "message": "Group couldn't be found",
      "statusCode": 404
    }
    ```

---

## Images (_/api/images_)

### Get Images by User ID

Returns all Images specified by User ID

- Require Authentication: false
- Request
  - Method: GET
  - URL: /api/images/user/:id
  - Body: none
- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "UserImages": {
        {1:{
          "id":1,
          "url":"photo.com"
          }
        3:{
          "id":3,
          "url":"photo.com"
          }
        }
      }
    }
    ```

- Error response: Couldn't find a User with the specified id
  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:
    ```json
    {
      "message": "User couldn't be found",
      "statusCode": 404
    }
    ```

### Get Images by Spot ID

Returns all Images specified by Spot ID

- Require Authentication: false
- Request
  - Method: GET
  - URL: /api/images/spot/:id
  - Body: none
- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "SpotImages": {
        {1:{
          "id":1,
          "url":"photo.com"
          }
        3:{
          "id":3,
          "url":"photo.com"
          }
        }
      }
    }
    ```

- Error response: Couldn't find a Spot with the specified id
  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:
    ```json
    {
      "message": "Spot couldn't be found",
      "statusCode": 404
    }
    ```

### Get Images by Group ID

Returns all Images specified by Group ID

- Require Authentication: false
- Request
  - Method: GET
  - URL: /api/images/group/:id
  - Body: none
- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "GroupImages": {
        {1:{
          "id":1,
          "url":"photo.com"
          }
        3:{
          "id":3,
          "url":"photo.com"
          }
        }
      }
    }
    ```

- Error response: Couldn't find a Group with the specified id
  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:
    ```json
    {
      "message": "Group couldn't be found",
      "statusCode": 404
    }
    ```

### Create a new Image

Creates and returns new Image

- Require Authentication: true
- Request

  - Method: POST
  - URL: /api/images/create
  - Headers:
    - Content-Type: application/json
  - Body:

  ```json
  {
    "url": "photo.com",
    "user_id": 1,
    "spot_id": 1,
    "group_id": 1
  }
  ```

- Successful Response

  - Status Code: 201
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "id": 1,
      "url": "photo.com",
      "user_id": 1,
      "spot_id": 1,
      "group_id": 1
    }
    ```

- Error response: Body validation error
  - Status Code: 400
  - Headers:
    - Content-Type: application/json
  - Body:
    ```json
    {
      "message": "Validation Error",
      "statusCode": 400,
      "errors": {}
    }
    ```

### Update a Image by Image ID

Updates the details of a Image by specified Image ID

- Require Authentication: true
- Require Authorization: true
- Request

  - Method: PUT
  - URL: /api/images/:id
  - Headers:
    - Content-Type: application/json
  - Body:

  ```json
  {
    "id": 1,
    "url": "photo.com",
    "user_id": 1,
    "spot_id": 1,
    "group_id": 1
  }
  ```

- Successful Response

  - Status Code: 201
  - Headers:
    - Content-Type: application/json
  - Body:

  ```json
  {
    "id": 1,
    "url": "photo.com",
    "user_id": 1,
    "spot_id": 1,
    "group_id": 1
  }
  ```

- Error response: Couldn't find a Image with the specified id

  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:
    ```json
    {
      "message": "Image couldn't be found",
      "statusCode": 404
    }
    ```

- Error response: Body validation error
  - Status Code: 400
  - Headers:
    - Content-Type: application/json
  - Body:
    ```json
    {
      "message": "Validation Error",
      "statusCode": 400,
      "errors": {}
    }
    ```

### Delete a Image by Image ID

Delete a Image by specified Image ID

- Require Authentication: true
- Require Authorization: true
- Request

  - Method: DELETE
  - URL: /api/images/:id
  - Headers:
    - Content-Type: application/json
  - Body: none

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "id": 1,
      "message": "Successfully deleted",
      "statusCode": 200
    }
    ```

- Error response: Couldn't find a Image with the specified id
  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:
    ```json
    {
      "message": "Image couldn't be found",
      "statusCode": 404
    }
    ```

---

## Videos (_/api/videos_)

### Get Videos by User ID

Returns all Videos specified by User ID

- Require Authentication: false
- Request
  - Method: GET
  - URL: /api/videos/user/:id
  - Body: none
- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "UserVideos": {
        {1:{
          "id":1,
          "url":"video.com"
          }
        3:{
          "id":3,
          "url":"video.com"
          }
        }
      }
    }
    ```

- Error response: Couldn't find a User with the specified id
  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:
    ```json
    {
      "message": "User couldn't be found",
      "statusCode": 404
    }
    ```

### Get Videos by Spot ID

Returns all Videos specified by Spot ID

- Require Authentication: false
- Request
  - Method: GET
  - URL: /api/videos/spot/:id
  - Body: none
- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "SpotVideos": {
        {1:{
          "id":1,
          "url":"video.com"
          }
        3:{
          "id":3,
          "url":"video.com"
          }
        }
      }
    }
    ```

- Error response: Couldn't find a Spot with the specified id
  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:
    ```json
    {
      "message": "Spot couldn't be found",
      "statusCode": 404
    }
    ```

### Get Videos by Group ID

Returns all Videos specified by Group ID

- Require Authentication: false
- Request
  - Method: GET
  - URL: /api/videos/group/:id
  - Body: none
- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "GroupVideos": {
        {1:{
          "id":1,
          "url":"video.com"
          }
        3:{
          "id":3,
          "url":"video.com"
          }
        }
      }
    }
    ```

- Error response: Couldn't find a Group with the specified id
  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:
    ```json
    {
      "message": "Group couldn't be found",
      "statusCode": 404
    }
    ```

### Create a new Video

Creates and returns new Video

- Require Authentication: true
- Request

  - Method: POST
  - URL: /api/videos/create
  - Headers:
    - Content-Type: application/json
  - Body:

  ```json
  {
    "url": "video.com",
    "user_id": 1,
    "spot_id": 1,
    "group_id": 1
  }
  ```

- Successful Response

  - Status Code: 201
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "id": 1,
      "url": "video.com",
      "user_id": 1,
      "spot_id": 1,
      "group_id": 1
    }
    ```

- Error response: Body validation error
  - Status Code: 400
  - Headers:
    - Content-Type: application/json
  - Body:
    ```json
    {
      "message": "Validation Error",
      "statusCode": 400,
      "errors": {}
    }
    ```

### Update a Video by Video ID

Updates the details of a Video by specified Video ID

- Require Authentication: true
- Require Authorization: true
- Request

  - Method: PUT
  - URL: /api/videos/:id
  - Headers:
    - Content-Type: application/json
  - Body:

  ```json
  {
    "id": 1,
    "url": "video.com",
    "user_id": 1,
    "spot_id": 1,
    "group_id": 1
  }
  ```

- Successful Response

  - Status Code: 201
  - Headers:
    - Content-Type: application/json
  - Body:

  ```json
  {
    "id": 1,
    "url": "video.com",
    "user_id": 1,
    "spot_id": 1,
    "group_id": 1
  }
  ```

- Error response: Couldn't find a Video with the specified id

  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:
    ```json
    {
      "message": "Video couldn't be found",
      "statusCode": 404
    }
    ```

- Error response: Body validation error
  - Status Code: 400
  - Headers:
    - Content-Type: application/json
  - Body:
    ```json
    {
      "message": "Validation Error",
      "statusCode": 400,
      "errors": {}
    }
    ```

### Delete a Video by Video ID

Delete a Image by specified Video ID

- Require Authentication: true
- Require Authorization: true
- Request

  - Method: DELETE
  - URL: /api/videos/:id
  - Headers:
    - Content-Type: application/json
  - Body: none

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "id": 1,
      "message": "Successfully deleted",
      "statusCode": 200
    }
    ```

- Error response: Couldn't find a Video with the specified id
  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:
    ```json
    {
      "message": "Video couldn't be found",
      "statusCode": 404
    }
    ```
