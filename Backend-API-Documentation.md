# API Documentation and mock API
This is the blueprint of the API for sprint 3.
[API Documentation and Mock API](https://app.swaggerhub.com/apis/sammulto/DogDates/2.0.0#/)

# About protected API endpoints
Protected endpoints use Bearer Token for authorization.


# Current Supported API Calls

## Unprotected End point: /api/signup 

### `POST /api/signup` 
Create user
Parameters:
* email
* password
* ownerName
* dogName
* city
* description
* picture

## Unprotected End point: /api/auth/login

### `POST /api/auth/login` 
User log in
Parameters:
* email
* password

## Protected End point: /api/users

### `GET /api/users/:uid` 
Get the user by uid.   

### `PATCH /api/users/:uid` 
Update user's info by uid.   
Parameters:

* email
* password
* ownerName
* dogName
* city
* description
* picture

### `DELETE /api/users/:uid` 
Delete user's info by uid.   


-------------------------
# To Be Implemented API Calls

## Protected End point: /api/view

### `GET /api/view` 
Get next unviewd/unliked/un-disliked user's info


## Protected End point: /api/like

### `PATCH /api/like/:uid`
update the user's liked list
Parameters:
* Liked user's uid

## Protected End point: /api/match

### `GET /api/match/list/:uid` 
Get the list of users that have been matched with the current user

### `GET/api/match/:uid`
Get the matched user's info including email address by uid


# How to test this API
You can use [postman](https://www.postman.com/) to test the API, please install the desktop agent from postman if you're testing the API locally. The default address for this API is `http://localhost:5000`.