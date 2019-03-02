# Custom Trigger Warnings

**TW this project and wiki mentions self harm, suicide, eating disorders and withdrawals**

So you want to add some more trigger warnings, or just want to be able to filter more stuff out of your game. Brilliant! Let me show you how to do just that!

Let's pretend we want to add a new trigger warning for knives.

1. First of all, we need to add our new trigger warning to the enum that holds them all. Locate the **TriggerEnumHolder** script. You'll notice the code should look like below.

```c#
    public enum Triggers
    {
	SelfHarm = 5,
	Suicide = 10,
	EatingDisorder = 15,
	Withdrawals = 20
    }
```
2. Let's add the new trigger warning to the end and the code should look like this now

```c#
    public enum Triggers
    {
	SelfHarm = 5,
	Suicide = 10,
	EatingDisorder = 15,
	Withdrawals = 20,
	Knives = 25
    }
```

3. Next go to the **TextLoader** object and locate the **Triggers to Filter** list.

![Trigger Filter List](https://github.com/charliethegoldfish/BlogToGameFramework/blob/master/Wiki_Images/TextLoader_triggers.PNG)

4. Time to add in the search parameters for the new trigger warning! We want to add all the words we want to pickup and tag as that trigger/filter. So for knives, we want both the word knife and knives.

![Triggers to filter](https://github.com/charliethegoldfish/BlogToGameFramework/blob/master/Wiki_Images/TriggersToFilter.PNG)

5. Now that we've defined what triggers to look out for, we need to load all our blog data in again. So go ahead and hit the **Load Posts** button.

![Load Posts](https://github.com/charliethegoldfish/BlogToGameFramework/blob/master/Wiki_Images/TextLoader_loadPosts.png)

6. Let's head on over to the **DialogHolder** object to see if our posts have correctly picked up our new trigger warning. As we can see below the new trigger has been assigned correctly.

![New Trigger](https://github.com/charliethegoldfish/BlogToGameFramework/blob/master/Wiki_Images/DialogHolder_NewTrigger.PNG)

7. Let's hit apply on the **TextLoader** and **DialogHolder** objects and move on to assigning some toggles to actually filter them out in game.

8. We need to write a bit more code for this last part. Locate the **MenuController** script and you should be able to find a section labelled "Trigger Settings". Let's take a look at the function we use for setting the withdrawals trigger.

```c#
    public void setWithdrawalsTrigger(bool filterOut)
    {
        SettingsController.instance.setTriggerSettings("Withdrawals", filterOut);
        if(GameController.instance.gameHasLoaded) SettingsController.instance.setTriggerFilters();
        loadSettings();
        SaveController.instance.saveSettings();
        RelayCentre.postMessage(Message.TriggerFilterUpdated);
    }
```

9. So let's write a new function for knives. It should look something like below, with "Knives" being whatever you've called your new trigger warning.

```c#
    public void setKnivesTrigger(bool filterOut)
    {
        SettingsController.instance.setTriggerSettings("Knives", filterOut);
        if(GameController.instance.gameHasLoaded) SettingsController.instance.setTriggerFilters();
        loadSettings();
        SaveController.instance.saveSettings();
        RelayCentre.postMessage(Message.TriggerFilterUpdated);
    }
```

10. Now we want to add add the physical toggles we're going to be using in game. There are two screens they appear on, both under **GameUI**. They are "FilterOptions" and "FilterOptionsToGame".

![Filters](https://github.com/charliethegoldfish/BlogToGameFramework/blob/master/Wiki_Images/FilterOptions.PNG)

11. Turn on one of them and it should look like below.

![Trigger Filter Screen](https://github.com/charliethegoldfish/BlogToGameFramework/blob/master/Wiki_Images/TriggersScreen.PNG)

12. Now duplicate one of the trigger warning toggles and name it according to your new trigger warning. Be sure of the order it is in so that it appears in the correct place in the UI.

![Triggers Order](https://github.com/charliethegoldfish/BlogToGameFramework/blob/master/Wiki_Images/TriggersOrder.PNG)

13. Now change the label under the toggle to reflect your new trigger warning as well.

![Label](https://github.com/charliethegoldfish/BlogToGameFramework/blob/master/Wiki_Images/TriggerWarning_label.PNG)

It should now look like this:

![Trigger Screen](https://github.com/charliethegoldfish/BlogToGameFramework/blob/master/Wiki_Images/TriggersScreen_new.PNG)

14. Finally for this toggle we want to hook up the function that will get called when it's used. Locate the toggle itself and the section where we can pick the function to call.

![Toggle Action](https://github.com/charliethegoldfish/BlogToGameFramework/blob/master/Wiki_Images/Trigger_Action.PNG)

15. Then pick that function we just wrote, making sure we pick it from the Dynamic Bool list.

![Toggle Action Pick](https://github.com/charliethegoldfish/BlogToGameFramework/blob/master/Wiki_Images/Trigger_ActionChoose.png)

16. That's it for this toggle, hit apply and then follow the same steps (11 - 15) to add a new toggle to the other screen!

17. Time to setup the toggle settings. Locate the **Toggle Settings** section on the **GameUI** object.

![Toggle Settings](https://github.com/charliethegoldfish/BlogToGameFramework/blob/master/Wiki_Images/MenuController_ToggleSettingsHighlighted.png)

18. Add in a new toggle setting and call it "Knives" or whatever you've called your new trigger warning. Make sure you hook up both toggles from the two screens into it like below.

![Filter Toggle Settings](https://github.com/charliethegoldfish/BlogToGameFramework/blob/master/Wiki_Images/Filter_ToggleSettings.PNG)

19. Now because we've added some more toggles, we have new text elements that need to be stored so the game can change fonts. This is super easy to do. On the **GameUI** object find the button "Find Text Objects" and go ahead and hit that!

![Find Text Objects](https://github.com/charliethegoldfish/BlogToGameFramework/blob/master/Wiki_Images/Menucontroller_buttonsHighlighted.png)

20. Now just hit apply on the **GameUI** prefab and we're done!