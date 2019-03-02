# Getting Started!

**TW this project and wiki mentions self harm, suicide, eating disorders and withdrawals**

First of all, load up the project and the MainScene. Now have a bit of a look around to get your bearings. 

The main things we're going to be using are: 
1. **TextLoader** which can be found under **GameControl** in the **MainScene**
2. **DialogHolder** also under **GameControl**
3. **GameUI**

This project comes already setup with trigger warnings for suicide, self harm, eating disorders and withdrawals. If you want to add some of your own or tweak these please check out this [section](https://github.com/charliethegoldfish/BlogToGameFramework/wiki/Custom-Trigger-Warnings).

To make use of the trigger warnings being tagged on a post, that post needs to have "Trigger Warning: " up the top followed by which ever triggers are relevant. Just like the picture below.

![Blog Post](https://github.com/charliethegoldfish/BlogToGameFramework/blob/master/Wiki_Images/TriggerWarning_BlogPost.PNG)

It also comes setup with two fonts - Arial and Open Dyslexic. If you'd like to add more, please check out this [section](https://github.com/charliethegoldfish/BlogToGameFramework/wiki/Custom-Fonts).

Now let's move on to how you can get your content into the game!

Let's head on over to the **TextLoader**. There are two fields we want to use in it. URL's to Load and Main Url. You can see them highlighted in the pic below.

![Text Loader](https://github.com/charliethegoldfish/BlogToGameFramework/blob/master/Wiki_Images/TextLoader_painted.PNG)

Put the home url of your blog into Main Url, and then fill in the direct urls for each post into the Url's to Load section. 

Then all you need to do is hit the "Load Posts" button. 

![Load Posts](https://github.com/charliethegoldfish/BlogToGameFramework/blob/master/Wiki_Images/TextLoader_loadPosts.png)

Head over to the **DialogHolder** object to check if your posts have been loaded in correctly, and be sure to apply changes to the prefab if you're happy with it. It should look something like the image below.

![Dialog Holder](https://github.com/charliethegoldfish/BlogToGameFramework/blob/master/Wiki_Images/DialogHolder.PNG)

The game itself is all setup and ready to go so all you have to do is hit play to see it in action!

There is totally more customising you can do with the in game models, the UI sprites etc. Change as little or as much as you like. The idea of this is to help everyone quickly turn their blogs into interactive experiences.
