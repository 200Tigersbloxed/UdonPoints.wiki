Included with UdonPoints are some examples that you can find at `Assets/UdonPoints/Examples`. Included in this folder are two special classes called `PointsApplicator` and `InteractPointsApplicator`. These two components are incredibly powerful, allowing users to create many different systems such as buy doors, tycoons, coins, melee, etc. with *zero* scripting required.

## What is a PointsApplicator?

The PointsApplicator (Applicator) component allows simple arithmetic to be applied to Points Behaviours based on Udon Events. Here's what the component looks like.

![image](https://github.com/user-attachments/assets/6cad9977-60f5-4374-aab4-363b41789087)

*(note that these are not default values)*

## InteractPointsApplicator vs. PointsApplicator

The `InteractPointsApplicator` is the exact same as the `PointsApplicator` component, except that it's Application Event is always Interact. This allows the component to use VRChat's Interact system. Below is what the InteractPointsApplicator looks like.

![image](https://github.com/user-attachments/assets/40b9f657-18a5-4148-a59b-dd8cbe2346f2)

*(note that these are not default values)*

For the majority of this tutorial, both will be referred to as an "Applicator," since both do the same thing, one just has a different trigger.

## Options and Features

+ Application Event
  + The type of event to trigger
  + Expected Type: `ApplicationEvent`
    + `Interact`
    + `Trigger`
    + `Collider`
    + `Timed`
    + `Scripted`
+ Money Action
  + The operation to effect to the money
  + Expected Type: `MoneyAction`
    + `Add`
    + `Subtract`
    + `Multiply`
    + `Divide`
    + `Set`
+ Amount to Apply
  + Describes the amount to effect
  + Expected Type: `float`
+ Money Cooldown (`ApplicationEvent.Timed` only)
  + Cool down in-between money being given automatically
  + Expected Type: `float`
+ Needs Amount
  + Won't apply the action unless the Behaviour's money is equal to or greater than the Amount to Apply
  + Expected Type: `bool`
+ Hide After Collect
  + Hides a list of GameObjects when collected
  + Can't be used with Show After Collect
  + Expected Type: `bool`
+ Reappear Time (Hide After Collect only)
  + How long it takes for the GameObjects to reappear after being Hidden
  + Set to 0 to disable
  + Expected Type: `float`
+ Show After Collect
  + Shows a list of GameObjects when collected
    + Can also hide GameObjects when being shown
  + Can't be used with Hide After Collect
  + Expected Type: `bool`
+ Disappear Time (Hide After Collect only)
  + How long it takes for the GameObjects to disappear after being Shown
  + Set to 0 to disable
  + Expected Type: `float`
+ Objects To Hide
  + A list of GameObjects to Hide on either Hide After Collect or Show After Collect
  + Expected Type: `GameObject[]`
+ Objects To Show (Show After Collect only)
  + A list of GameObjects to Show on Show After Collect
  + Can't be used with Objects To Hide
  + Expected Type: `GameObject[]`
+ Persistence
  + Allows the Applicator's features to be saved
  + EXAMPLE: A player shows and object and rejoins. The object will still be shown.
  + Cannot be used with Networking
  + Expected Type: `bool`
+ Network Features
  + Allows the Applicator's features to be networked
  + EXAMPLE: When a player hides an item, it will be replicated over the network
  + Cannot be used with Persistence
  + Expected Type: `bool`
+ Exclude Owner (Touch Feature)
  + Excludes the owner from being able to apply to themselves
  + Expected Type: `bool`
+ Cool Down
  + Cool Down whenever a touch event is invoked
  + See Dodgeball example
  + Expected Type: `float`

## Examples

Given our current setup from the [Basic Setup](https://github.com/200Tigersbloxed/UdonPoints/wiki/Basic-Setup) guide, we will be utilizing the two examples given already in the Examples folder: Coin and Dodgeball. We will be using this system to allow players to take damage and collect money.

### Dodgeball

Navigate to the `Assets/UdonPoints/Examples/Dodgeball` directory, and drag the `Dodgeball.prefab` into the scene. Once present, simply unpack the prefab completely. Now, navigate to the inspector window and find the Applicator component. In there, it will ask you to select the Points Behaviours to apply to. For our demonstration, we are only going to select the `painPoints` behaviour. Once we have done that, we are all set!

![dfghbjdbfhg](https://github.com/user-attachments/assets/5b1a086d-c914-498c-b092-8152c4208c73)

This prefab allows users to pick up a dodgeball and throw it at each other. If it collides with a player (other than the owner), it will deduct 10 points from their `painPoints` behaviour. After deduction, the Applicator will go in a cool down state for that player for 5 seconds. If the Applicator raises the collision event again, before the 5 seconds ends, nothing will happen.

### Coin

Navigate to the `Assets/UdonPoints/Examples/Coin` directory, and drag one of the coin prefabs into the scene (see explanation below). Once present, simply unpack the prefab completely. Now, navigate to the inspector window and find the Applicator component. In there, it will ask you to select the Points Behaviours to apply to. For our demonstration, we are only going to select the `coins` behaviour. Once we have done that, we are all set!

![bhdfbhjdfg](https://github.com/user-attachments/assets/4613743e-98ae-4f33-9eca-69ab52609b05)

This prefab allows users to interact with a coin to collect 10 points. In our example, this gets added to the `coins` behaviour. After collecting, the coin will disappear for 30 seconds.

#### Coins Explained

As you may have noticed, there are four different Coin prefabs to select from. Here's all of those prefabs and an explanation of what they do differently.

+ `InteractCoin.prefab`
  + A Coin that can be interacted with by clicking it.
+ `InteractPersistentCoin.prefab`
  + A Coin that can be interacted with by clicking it.
  + This coin's state will save.
    + EXAMPLE: If a player clicks it then rejoins, it will still be hidden.
+ `TriggerCoin.prefab`
  + A Coin that can be interacted with by entering its trigger.
+ `TriggerPersistentCoin.prefab`
  + A Coin that can be interacted with by entering its trigger.
  + This coin's state will save.
    + EXAMPLE: If a player clicks it then rejoins, it will still be hidden.

## Finishing Up

And there we have it! Now all that's left is for you to design your scene and implement some mechanics with the API. Please keep in mind that while Applicators are meant to be easy to use, there still is an expectation for the creator to write high-level code to integrate it with their systems.

## BONUS: Using the Scripting API

When using the `ApplicationEvent.Scripted` event, you will need to send a custom event. Here's how to do that with a button!

Simply create a new Applicator, set its Application Event to `Scripted`, then configure it how you like. After that, create your button and place it how you'd like. Under the `On Click()` category in the Button component, add a new event. For the object, select the GameObject with the Applicator that you just created, then select `No Function` and replace it with `UdonBehaviour SendCustomEvent (string)`. A text field should appear, and in there, type `_Fire`. That's it! Now you should be able to click that button to invoke the Applicator.

![dbhfgjbhjdgf](https://github.com/user-attachments/assets/e769b28a-d130-4e83-8792-de47c910d458)
