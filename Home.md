This is the wiki about Game Jolt API for Godot 4.

## LET'S START
### Downloading
To start using the Game Jolt API you'll need to download the files from the Releases page or from the [`godot4-implementation`](https://github.com/ItsNL/godot4-gj-api/tree/godot4-implementation).


***

![image](https://user-images.githubusercontent.com/109873547/189488256-d7c8abc1-aa79-4523-b440-368fa5e84e50.png)


As you can see in orange, the branch is `godot4-implementation`. Then you can download it by cloning it (red) using git or you can download a ZIP file (purple)

***

### Installing
Once you have it downloaded you have to add the src folder (in yellow) into your `addons` folder inside your project. Rename `src` to `gjapi_plugin` as you can see in the image:

![image](https://user-images.githubusercontent.com/109873547/189488374-1d58f4b8-fada-48f2-9576-ff387dcf70d2.png)

Now, go to `Project`->`ProjectSettings`->`Plugins`
![image](https://user-images.githubusercontent.com/109873547/189488509-91f88028-7569-4e1c-8350-7987c905c3b8.png)

In the Game Jolt API for Godot 4, click on Enable.

![image](https://user-images.githubusercontent.com/109873547/189488577-a83c6a8f-4d97-4294-a5bc-7fa63b8f4e80.png)

***

### Ready to use
Add `GameJoltAPI` node in your scene.

![image](https://user-images.githubusercontent.com/109873547/189489325-bc3a6a0d-e360-4036-9c4d-fb3a344c8ed9.png)

If you're going to use it very frequently, it is better to have it in a singleton scene.

Your node should look something like this:

![image](https://user-images.githubusercontent.com/109873547/189489381-3bbd237a-39ec-479e-ac13-6bdeb85c2d76.png)



