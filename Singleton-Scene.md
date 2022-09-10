It is very useful to have an individual scene for managing the whole processes of the Game Jolt API.
This is how to make one and some tips.

***

## Creating a scene with the Game Jolt API
1. Create a new scene
2. Add `GameJolt API` node to the scene tree. (Not as the scene root)
3. Save the scene.
You should have something like this:

![image](https://user-images.githubusercontent.com/109873547/189489839-02c68292-3c3d-4e08-8a90-e6f92f14f8d0.png)

### Recommendations:
* Have a `Control` or a `CanvasLayer` as the scene root. This is going to be helpful if you want to show some UI e.g. to show trophies notifications.
* Save the scene in a folder like "_Singletons_" or "_GameJolt_".
* Choose a descriptive name for the file's name and the scene's name. For example _GameJoltManager_

***

## Setting the scene as a singleton
1. Go to `Project->Project Settings`
2. Choose `Autoload`.
3. In the path field search for your scene.
4. In the node name use a short and descriptive name. Like "GameJolt" or "GJ"
5. Click `Add`
6. Make sure `Global Variable` is **enabled**

It should look something like this:

![image](https://user-images.githubusercontent.com/109873547/189490142-5808d8f9-5a92-4d86-81fb-9f3b9aaab7a4.png)

***

## Making the connections
If you try to use the singleton you won't be able to do anything. This is because the GameJoltAPI node is not the parent of the scene. To fix this, you'll have to create some functions.

1. Add a new script to the scene root node
2. Name it whatever you want, but remember it should be descriptive.

![image](https://user-images.githubusercontent.com/109873547/189490353-ea6557bc-4e68-4a89-b3f9-a4a3163d44a2.png)

3. Open the script.

### Starting
You can delete the `_process(delta)` because you'll probably not use it.
1. Reference the `GameJoltAPI` node that is in your scene:
`@onready var GJ = $GameJoltAPI`
2. Create two constants. `PrivateKey `and `GameToken`:
```
const privateKey = "your_private_key"
const gameToken = "your_game_token"
```


### First method - Initialize the API.
To use the API you have to initialize it. In our script we are going to create a method that connects with the `init()` method the node has.
Inside of, call the `init()` method of the `GameJoltAPI `node passing the PrivateGameKey and the GameToken

```
func init():
	GJ.init(privateKey, gameToken)
```

It is recommended to call `init()` on `_ready()` method so that you don't have to worry if it is initialized or not.

### Logging in and opening sessions.
First, we need two variables to save the username and the token.
```
var username : String
var token : String
```

Then we need a method that can be called from everywhere and call the `auth_user()` method.
```
func log_in():
	GJ.auth_user(username, token)
```

This is an example that can be useful if you want to print some information. The `await` line waits until `gamejolt_request_completed` is emitted.
```
func log_in():
	print("Logging in as: ", username)
	GJ.auth_user(username, token)
	await GJ.gamejolt_request_completed
	print("Logged in")
```

This is not going to work, because you have to open the session.
You can do this in two ways:
1. Create a method `open_session()` and call it every time you need it
2. Open the session in the same function and ping it so that it never closes (until the game is closed)

Method 2: (This method will also help you to know how many people is playing from your Game Dashboard in GameJolt)
```
func log_in():
	print("Logging in as: ", username)
	GJ.auth_user(username, token)
	await GJ.gamejolt_request_completed
	print("Logged in")
	GJ.open_session()
	await GJ.gamejolt_request_completed
	GJ.ping_session()
```

### Connecting the signal
You'll have to connect the `gamejolt_request_completed` signal
1.Click on your `GameJoltAPI` node
2.Connect the signal from the `Node` tab
![image](https://user-images.githubusercontent.com/109873547/189491700-a8ce232b-3a14-4d19-b3be-9b9aef978d99.png)
Now, in your script there should be something like this:
![image](https://user-images.githubusercontent.com/109873547/189491725-7d4bf3d4-6d6b-47f1-a2c1-fb4619544b3d.png)


### Other methods. (Achieving trophy)
You can do the same with every method so that everything is connected.
```
func achieve_trophy(trophy_id : int):
	GJ.set_trophy_achieved(trophy_id)
```


### Note:
Everything will work if you don't use the `await`. The API automatically queues everything. But it is recommended if you want to debug easier.