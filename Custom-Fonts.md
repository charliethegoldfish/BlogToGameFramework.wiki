# Custom Fonts

So you want to add a new font? Let's go through that process!

Let's pretend we want to add the new font Telegrama.

1. First we go to the **MenuController** which can be found on the **GameUI** object. Then we want the section **Fonts To Choose From**.

![Fonts Highlighted](https://github.com/charliethegoldfish/BlogToGameFramework/blob/master/Wiki_Images/MenuController_FontsHighlighted.png)

2. Then we go ahead and add in Telegrama as a new font and link up the font we want to use.

![New font](https://github.com/charliethegoldfish/BlogToGameFramework/blob/master/Wiki_Images/MenuController_FontsNew.PNG)

3. Next we need to write a bit of code so that we can change the fonts in game. Let's take a look at what the code is for changing to Open Dyslexic. (This can be found in the MenuController script)

```c#
    public void changeFontToDyslexic(bool selected)
    {
        if(!selected) return;
        
        changeFont("OpenDyslexic");
        SaveController.instance.settings.setBool("Font_Arial", false);
        SaveController.instance.settings.setBool("Font_OpenDyslexic", true);
        RelayCentre.postMessage(Message.SaveGame);
    }
```

4. So we need to write something fairly similar to that.

```c#
    public void changeFontToTelegrama(bool selected)
    {
        if(!selected) return;

        changeFont("Telegrama");
        SaveController.instance.settings.setBool("Font_Arial", false);
        SaveController.instance.settings.setBool("Font_OpenDyslexic", false);
        SaveController.instance.settings.setBool("Font_Telegrama", true);
        RelayCentre.postMessage(Message.SaveGame);
    }
```

5. Then we need to just add this line into the other two functions that change the fonts.
```c#
SaveController.instance.settings.setBool("Font_Telegrama", false);
```

6. Next we want to add an actual toggle in the game so we can change the font! Locate the **TextOptions** object under **GameUI**.

![Text Options Highlighted](https://github.com/charliethegoldfish/BlogToGameFramework/blob/master/Wiki_Images/GameUI_TextOptions.PNG)

9. Turn on the **TextOptions** object and you should be able to see the screen below.

![font screen](https://github.com/charliethegoldfish/BlogToGameFramework/blob/master/Wiki_Images/TextOptions_Screen.PNG)

8. Take a look inside the **TextOptions** object and you'll find the toggles for the two fonts we already have.

![font toggles](https://github.com/charliethegoldfish/BlogToGameFramework/blob/master/Wiki_Images/GameUI_TextOptionsHighlighted.png)

9. Now duplicate one of them and change it's name to the font you're adding. In this case we're going to call it Telegrama.

10. We also want to change the label on the toggle so it says "Telegrama" in game.

![Font Toggle Label](https://github.com/charliethegoldfish/BlogToGameFramework/blob/master/Wiki_Images/TextOptions_Label.PNG)

11. The UI should now be looking something like this

![Font UI](https://github.com/charliethegoldfish/BlogToGameFramework/blob/master/Wiki_Images/TextOptions_Screen02.PNG)

12. Lastly for this toggle setup is making sure we have the right function hooked up for when you click on it. Click on the Telegrama (or whatever you named your font) object and then find the **On Value Changed** section.

![Toggle Action](https://github.com/charliethegoldfish/BlogToGameFramework/blob/master/Wiki_Images/FontAction_highlighted.png)

13. Click on the above highlighted area to select what action we want to occur when the toggle is clicked on. We want to call that function we wrote earlier! Make sure you are picking from the _Dynamic Bool_ section, as these are the ones that will pass in the toggle bool value we want.

![Toggle Action Select](https://github.com/charliethegoldfish/BlogToGameFramework/blob/master/Wiki_Images/TextOptions_Selection.png)

14. Before we hit apply on this prefab there is one more step we need to take. We need to update our list of stored text objects so that we update them all when we change fonts. So locate this button below in the **MenuController** and hit it.

![Find Text Objects Button](https://github.com/charliethegoldfish/BlogToGameFramework/blob/master/Wiki_Images/Menucontroller_buttonsHighlighted.png)

15. Hit apply on the prefab so we don't lose any of our changes!

16. We still have one more thing to do though. While you can go ahead and load up the game and watch the fonts change, these changes won't be saved properly yet. We need to setup the settings for the new toggle we have added. Go ahead and locate the **Toggle Settings** in the **MenuController**.

![Toggle Settings Highlighted](https://github.com/charliethegoldfish/BlogToGameFramework/blob/master/Wiki_Images/MenuController_ToggleSettingsHighlighted.png)

17. We want to add a new toggle setting like below. Call it _Font_Telegrama_ and hook up that toggle we just setup earlier.

![Toggle Settings](https://github.com/charliethegoldfish/BlogToGameFramework/blob/master/Wiki_Images/ToggleSettings.PNG)

18. Lastly hit apply on the **GameUI** prefab and that's it!

Now we're done!!