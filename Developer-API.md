UdonPoints provides a Developer API for developers to easily integrate UdonPoints into their projects. This document will go over the available attributes and operations, and how to use them.

## Starting

Before starting, you should follow the rule of thumb that anything you do should go through the `UdonPointsManager` class. If you are accessing or mutating data from any other class, you are probably doing more work than is necessary.

When creating an UdonSharpBehaviour that will interact with UdonPoints, the very first attribute to appear should be a Manager. Here is a very basic example.

```cs
using UdonPoints;
using UdonSharp;

// Don't sync
[UdonBehaviourSyncMode(BehaviourSyncMode.None)]
public class Demo : UdonSharpBehaviour
{
    // This will be set by the user
    public UdonPointsManager Manager;
}
```

Notice how we also set `UdonBehaviourSyncMode` to `BehaviourSyncMode.None`. This is on purpose, because there is no way to mutate other player's money from the API; everything must happen locally.

## Selecting a Behaviour

When working with the manager, you may see arguments reference `UdonPointsBehaviour`s. These specific behaviours are used to access and mutate points. There are plenty of ways to access behaviours, but let's go over the easy ways.

### Attributes

The easiest, and most optimal way, to access a behaviour is to just create an attribute! Here's an example from our demo above.

```cs
using UdonPoints;
using UdonSharp;

[UdonBehaviourSyncMode(BehaviourSyncMode.None)]
public class Demo : UdonSharpBehaviour
{
    public UdonPointsManager Manager;
    // User will then set the Behaviour
    pulbic UdonPointsBehaviour TargetBehaviour;
}
```

Easy!

### Search

If you can't reference the behaviour directly, you can reference it by name. Here is an example that finds the behaviour by the name `coins`.

```cs
using UdonPoints;
using UdonSharp;

[UdonBehaviourSyncMode(BehaviourSyncMode.None)]
public class Demo : UdonSharpBehaviour
{
    public UdonPointsManager Manager;
    pulbic UdonPointsBehaviour TargetBehaviour;
    public UdonPointsBehaviour AnotherBehaviour;

    public void Start()
    {
        AnotherBehaviour = Manager.GetBehaviourFromName("coins");
    }
}
```

This demo sets `AnotherBehaviour` to the behaviour found by the Manager.

### Reversing Managers

Finally, in some scenarios, you may have the Behaviour, but not the Manager. Since the manager is required for most actions, it is also referenced by the Behaviour. The example below finds the manager from the behaviour and caches it.

```cs
using UdonPoints;
using UdonSharp;

[UdonBehaviourSyncMode(BehaviourSyncMode.None)]
public class Demo : UdonSharpBehaviour
{
    // Assume Manager is null
    public UdonPointsManager Manager;
    // Assume TargetBehaviour is not null
    pulbic UdonPointsBehaviour TargetBehaviour;
    // Assume AnotherBehaviour is null
    public UdonPointsBehaviour AnotherBehaviour;

    public void Start()
    {
        // References our Manager
        Manager = TargetBehaviour.Manager;
        // Finds the Behaviour from Manager
        AnotherBehaviour = Manager.GetBehaviourFromName("coins");
    }
}
```

> [!NOTE]
>
> This assumes that all coins referenced are under the same Manager. Referencing another Manager from a Points Behaviour is not possible.

Now that we have our Manager and Behaviour(s) referenced, we can now move on to working with the components.

## Mutating Money

Let's start by creating a method to double our money.

```cs
using UdonPoints;
using UdonSharp;

[UdonBehaviourSyncMode(BehaviourSyncMode.None)]
public class Demo : UdonSharpBehaviour
{
    public UdonPointsManager Manager;

    public void DoubleMoney()
    {
        // Effects all Behaviours
        Manager.EffectMoney(MoneyAction.Multiply, (decimal) 2);
    }
}
```

In the operation `DoubleMoney()`, we tell our Manager to Multiply all Points Behaviours by 2. Since UdonPoints specifically works in decimals, you should prefer to use decimals when you can. This is why we specify a decimal instead of something like a float.

However, sometimes we may only want to effect a specific behaviour. In the example below, we add a Behaviour attribute which gets assigned by the user.

```cs
using UdonPoints;
using UdonSharp;

[UdonBehaviourSyncMode(BehaviourSyncMode.None)]
public class Demo : UdonSharpBehaviour
{
    public UdonPointsManager Manager;
    public UdonPointsBehaviour TargetBehaviour;

    public void DoubleMoney()
    {
        // Effects all Behaviours
        Manager.EffectMoney(MoneyAction.Multiply, (decimal) 2);
    }
    
    public void DoubleOneBehaviour()
    {
        // Effects one Behaviour
        Manager.EffectMoney(MoneyAction.Multiply, (decimal) 2, TargetBehaviour);
    }
}
```

In the new operation `DoubleOneBehaviour()`, we now double the money for the user-specified TargetBehaviour attribute. But, what if we want to effect multiple behaviours? We can simply do that by creating an array and passing that in for our argument.

```cs
using UdonPoints;
using UdonSharp;

[UdonBehaviourSyncMode(BehaviourSyncMode.None)]
public class Demo : UdonSharpBehaviour
{
    public UdonPointsManager Manager;
    public UdonPointsBehaviour TargetBehaviour;
    public UdonPointsBehaviour[] SomeBehaviours;

    public void DoubleMoney()
    {
        // Effects all Behaviours
        Manager.EffectMoney(MoneyAction.Multiply, (decimal) 2);
    }
    
    public void DoubleOneBehaviour()
    {
        // Effects one Behaviour
        Manager.EffectMoney(MoneyAction.Multiply, (decimal) 2, TargetBehaviour);
    }
    
    public void DoubleSomeBehaviours()
    {
        // Effects some Behaviours
        Manager.EffectMoney(MoneyAction.Multiply, (decimal) 2, SomeBehaviours);
    }
}
```

In the new `DoubleSomeBehaviors()` operation, we now effect an array of Behaviours. Since `behaviours` is a `params` argument, the following code is also a valid way to write the operation.

```cs
using UdonPoints;
using UdonSharp;

[UdonBehaviourSyncMode(BehaviourSyncMode.None)]
public class Demo : UdonSharpBehaviour
{
    public UdonPointsManager Manager;
    public UdonPointsBehaviour TargetBehaviour;
    public UdonPointsBehaviour AnotherBehaviour;

    public void DoubleMoney()
    {
        // Effects all Behaviours
        Manager.EffectMoney(MoneyAction.Multiply, (decimal) 2);
    }
    
    public void DoubleOneBehaviour()
    {
        // Effects one Behaviour
        Manager.EffectMoney(MoneyAction.Multiply, (decimal) 2, TargetBehaviour);
    }
    
    public void DoubleSomeBehaviours()
    {
        // Effects two Behaviours
        Manager.EffectMoney(MoneyAction.Multiply, (decimal) 2, TargetBehaviour, AnotherBehaviour);
    }
}
```

We have now explored all the ways we can mutate money. All you have to do is change arguments to the methods to fit your use-case.

## Accessing Money

The Manager also provides useful functions to access not only Local values, but Networked values for all players.

> [!IMPORTANT]
>
> When accessing Players (`VRCPlayerApi`), **ALWAYS** use `Manager.PlayerList`. These are the players that the Manager can see. Trying to reference a Player that is not present in PlayerList may cause issues.

In the example below, we write a function to see if we have the most money in the world.

```cs
using UdonPoints;
using UdonSharp;
using VRC.SDKBase;

[UdonBehaviourSyncMode(BehaviourSyncMode.None)]
public class Demo : UdonSharpBehaviour
{
    // User assigned behaviour. Will pull money from here
    public UdonPointsBehaviour TargetBehaviour;

    // Auto-selected Manager based on Behaviour
    private UdonPointsManager manager;

    public bool IsRichest()
    {
        // Sanity-check in-case the component has not Started yet or a value is incorrect
        if (manager == null) return false;
        // Get our money value
        decimal localMoney = manager.GetMoney(TargetBehaviour);
        // Create a temporary value
        bool richest = true;
        // Iterate through all players
        foreach (VRCPlayerApi player in manager.PlayerList)
        {
            // Don't include yourself!
            if(player.isLocal) continue;
            // Get the remote player's money
            decimal playerMoney = manager.GetMoney(player, TargetBehaviour);
            // If they are poorer than us, check the next player
            if(playerMoney < localMoney) continue;
            // Someone is richer than us
            richest = false;
            break;
        }
        // Return our final value
        return richest;
    }

    // Reference the Behaviour's Manager
    private void Start() => manager = TargetBehaviour.Manager;
}
```

## Wrapping Up

Now you know how to reference managers and behaviours, access local and networked values, and mutate local values. That wasn't too bad, right?

## UdonPoints Reference UML

![hbdfbghjdf](https://github.com/user-attachments/assets/27d8aed8-2185-47a0-9e1a-006ac5c6ea71)
