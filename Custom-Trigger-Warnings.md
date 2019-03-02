# Custom Trigger Warnings

**TW this project and wiki mentions self harm, suicide, eating disorders and withdrawals**

So you want to add some more trigger warnings, or just want to be able to filter more stuff out of your game. Brilliant! Let me show you how to do just that!

Let's pretend we want to add a new trigger warning for knives.

1. First of all, we need to add our new filter to the enum that holds them all. Locate the **TriggerEnumHolder** script. You'll notice the code should look like below.

```c#
    public enum Triggers
    {
	SelfHarm = 5,
	Suicide = 10,
	EatingDisorder = 15,
	Withdrawals = 20
    }
```
2. Let's add the new trigger to the end and the code should look like this now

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

2. Time to add in the search parameters for the new trigger! We want to add all the words we want to pickup and tag as that trigger/filter. So for knives, we want both the word knife and knives.

![Triggers to filter](https://github.com/charliethegoldfish/BlogToGameFramework/blob/master/Wiki_Images/TriggersToFilter.PNG)

3. Now that we've defined what triggers to look out for, we need to load all our blog data in again. So go ahead and hit the **Load Posts** button.

![Load Posts](https://github.com/charliethegoldfish/BlogToGameFramework/blob/master/Wiki_Images/TextLoader_loadPosts.png)

4. Let's head on over to the **DialogHolder** object to see if our posts have correctly picked up our new trigger warning. As we can see below the new trigger has been assigned correctly.

![New Trigger](https://github.com/charliethegoldfish/BlogToGameFramework/blob/master/Wiki_Images/DialogHolder_NewTrigger.PNG)

5. Let's hit apply on the **TextLoader** and **DialogHolder** objects and move on to assigning some toggles to actually filter them out in game.