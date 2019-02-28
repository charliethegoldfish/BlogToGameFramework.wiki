# Custom Fonts

So you want to add a new font? Let's go through that process!

Let's pretend we want to add the new font Telegrama.

1. First we go to the **MenuController** which can be found on the **GameUI** object. Then we want the section **Fonts To Choose From**.

![Fonts Highlighted](https://github.com/charliethegoldfish/BlogToGameFramework/blob/master/Wiki_Images/MenuController_FontsHighlighted.png)

2. Then we go ahead and add in Telegrama as a new font and link up the font we want to use.

![New font](https://github.com/charliethegoldfish/BlogToGameFramework/blob/master/Wiki_Images/MenuController_FontsNew.PNG)

3. Next we need to write a bit of code so that we can change the fonts in game. Let's take a look at what the code is for changing to Open Dyslexic.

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

?. Now, we need to add in a toggle so we can change the font in game. Head on over to our toggle settings area.

![Toggle Settings Highlighted](https://github.com/charliethegoldfish/BlogToGameFramework/blob/master/Wiki_Images/MenuController_ToggleSettingsHighlighted.png)