# Variables
### private_key
Requires the Private Key of your Game Jolt game.

`private_key`: `String`

***

### game_id
Requires the ID of your Game Jolt game.

`game_id` : `String`

***

### auto_batch
Merge queued requests in one batch

`auto_batch` : `bool`

***

### verbose
Prints some information. More useful than `debug`
`verbose` : `bool`

***

### debug
Prints all the information received when `request_completed` is emitted.
`debug` : `bool`

***


***

# Methods
### init()
Initializes the API with the Private Game Key (`pk`) and the Game ID (`gi`)

`void init(pk : String, gi: String)`

***

## Users
### get_username()
Returns the username of the currently logged in user.

`String get_username()`: 

***

### get_user_token()
Returns the user token of the currently logged in user.

`String get_user_token()`

***

### auto_auth()
Automatically logs in the user. Only works with html5 games that are running in the Game Jolt website.

`void auto_auth()`

For Godot debugging, add in your url:
```
?gjapi_username=<yourusername>&gjapi_token=<yourtoken>
```

***

### auth_user()
Authenticates the user with the given credentials Before doing calls that deal with users in one way or another, you must authenticate a user to ensure that the username-token pair is valid.

`void auth_user(username : String, token : String)`

* token - your GameJolt token (not your password)
* username - your GameJolt username

***


### fetch_user()
Fetches some user information, like the profile url, username, profile picture, etc.

`void fetch_user(username : String, id : int)` 
* username - name of the user, whose information you'd like to fetch
* id - id of the user, whose information you'd like to fetch

### fetch_friends()
Fetches the user's friends.
`void fetch_friends()`

***

Still updating this wiki page
