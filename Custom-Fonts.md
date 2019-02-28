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

6. Now, we need to add in a toggle so we can change the font in game. Head on over to our toggle settings area.

![Toggle Settings Highlighted](https://github.com/charliethegoldfish/BlogToGameFramework/blob/master/Wiki_Images/MenuController_ToggleSettingsHighlighted.png)